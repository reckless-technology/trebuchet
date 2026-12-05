# Architecture

Moved out of `CLAUDE.md` (issue #90). Read the module you are changing.

Single translation unit per file, flat `src/`. Threads and the monotonic clock go through `platform.h`
(C11 `threads.h` with a pthread fallback for Apple/`__STDC_NO_THREADS__`).

**No globals.** All mutable engine state lives in an `Engine` aggregate (`engine.h`: the TT, a
`SearchShared` with the stop flag/params/LMR table, the eval cache, and the loaded NNUE net), created by
`engine_new()` / destroyed by `engine_delete()` in each executable's `main` and passed explicitly
(`uci_loop`/`run_bench`/`run_datagen` take `Engine *`; every `Searcher` carries `engine`). UCI session state (game, options, searcher pool, book) is a `UciSession` on
`uci_loop`'s stack. The Zobrist keys, Q28 ln table, and the leaper/geometry attack tables
(pawn/knight/king, BetweenBB/LineBB) are generated compile-time constants (`src/generated/*.inc`, from
`tools/generate_tables.py`, which also emits the 128 magic multipliers). The ONE exception:
`bitboard.c`'s ~850KB magic sliding-attack tables — deterministically filled from the constant multipliers
by `init_bitboards()` (idempotent, called lazily by `engine_new()`; no search, no PRNG) before any thread exists, read-only
after; kept file-scope because they sit on the hottest loads (see `bitboard.h`).

- **types.h** — `Color` (with `enemy_of`) and `Piece` — the one piece type, `NO_PIECE=0`, `PAWN=1` … `KING=6`
  (the mailbox stores it directly; color comes from the `colors` bitboards via `position_color_on`). Packed
  16-bit `Move` (from|to|flag, CPW flag encoding), value scale (`VALUE_MATE=32000`, `MAX_PLY=128`), and all
  the `<bit>`-based bitboard helpers (`lsb`/`pop_lsb`/per-direction `shift`/file+rank masks).
- **bitboard.\*** — generated-const pawn/knight/king attacks + `BetweenBB`/`LineBB`; sliding attacks via
  **magic bitboards** (`bishop_attacks`/`rook_attacks`) whose multipliers are generated offline and whose
  tables are filled deterministically at startup. Portable. A `TREBUCHET_USE_PEXT` compile
  switch (`make pext`) swaps the magic multiply-shift index for a BMI2 `_pext_u64` — bit-identical output
  (same bench signature), ~2% faster perft on Intel Haswell+/AMD Zen3+, but microcoded-slow on AMD Zen1/2,
  so magic stays the portable default and PEXT is opt-in for the fast-BMI2 microarch release variants.
- **position.\*** — board = `colors[2]` + `pieces[NUM_PIECES=7]` bitboards (indexed by `Piece`; the
  `pieces[NO_PIECE]` slot holds the incrementally-maintained occupied-squares bitboard, so
  `position_occupied` is one load) **plus** a `board[64]` piece-type mailbox, kept in sync. Incremental
  **Zobrist** `key` (`ZobristPiece[color][piece][sq]`, `ZobristEp[sq]`) + pawn-only `pawn_key`; the NNUE
  accumulator is embedded and updated
  in the add_piece/remove_piece/move_piece primitives. Copy-free oracles for the search: `position_is_move_legal` (checkers+pins;
  the copy-make `position_is_move_legal_slow` is the reference oracle it is validated against),
  `pinned_to_king`, `gives_check_fast`/`discovered_check_candidates` — all differentially validated by
  `legalcheck`. FEN I/O.
- **movegen.\*** — one masked setwise skeleton (`generate_moves`) instantiated twice: `generate_pseudo`
  (permissive masks — plain pseudo-legal emission into a caller-provided `Move[MAX_MOVES]` buffer,
  `MOVE_NONE`-terminated, returning the count) and `generate_legal` (real check-evasion + pin-ray masks baked
  into the target sets, per-destination king safety, full test only for en passant — no per-move filter pass;
  about 470-530 Mnps perft on an i9-13900HX, MSYS2 CLANG64 clang, Windows 11, 2026-11-09). The search uses `generate_pseudo` and filters with
  `position_is_move_legal` *before* pruning/make (the +66 Elo prune-before-make change); `generate_legal` serves
  perft/datagen/UCI parsing. `noisy_only` = captures+promotions.
- **eval.\*** — `evaluate(pos, cache)` returns centipawns from side-to-move POV (memoized in the engine's
  shared lockless `EvalCache`; NULL = uncached). Always the NNUE forward: every `Engine` holds a net — the
  **build-time-embedded** one (tools/embed_net.py -> build/embedded_net.o, from `NET` in the Makefile) by
  default, replaced by UCI `EvalFile` — a net that fails any of the container's checks is **refused** and the
  net already loaded keeps playing; nothing falls back. On a refused `setoption`, both the loader's reason
  (field, file's value, engine's value) and *which net is still playing* go out on **both** streams: as
  `info string` lines on stdout, where a GUI reads them, and on stderr, which a match harness keeps. The
  loader itself writes only to stderr, so `nnueeval`/`nnuecheck` stdout stays pure; the UCI layer repeats the
  line it is handed back (`NnueRefusal`). Startup prints nothing new. The hand-crafted
  PeSTO fallback was removed with the embedded default; git history keeps it. This single call site is the
  NNUE seam.
- **nnue.\*** — quantized **king-bucketed** (768×8 → 1024 → 8 output heads) SCReLU perspective net: the
  loader for the **shared `RNNUE1` container** every Reckless engine reads (skill `reckless-nnue`;
  `src/crc64.h` is its CRC-64/XZ), feature indexing, and the integer forward. The 64-byte header is checked
  field by field against this build's compile-time constants and the king-bucket map by digest, then the
  payload by length and checksum; **any mismatch is refused loudly with no fallback**. The retired `ZNNUE5`,
  `ZNNUE4` and `ZNNUE3` magics are no longer read (2026-10-27) — re-stamp with `tools/stamp_net.py`. A
  perspective whose own king sits on files e–h is **mirrored horizontally** (`square ^ 7`)
  onto files a–d before indexing; the (mirrored) king square then selects one of **8 king-input buckets**
  (4 files × 2 board-halves, from the one `KING_BUCKET_MAP` the container digests) offsetting its 768
  block, and total piece count selects one of 8 **material output buckets**. The accumulator is maintained **incrementally** (embedded in `Position`); a king move
  that changes a side's bucket *or* mirror state triggers `refresh_perspective`, accelerated by a per-thread
  **finny refresh cache** (owned by each `Searcher`, bound into its root position; per
  (perspective,mirror,bucket) cached accumulator + the board it was built from; rebuild applies only
  piece-diffs, per-entry net-pointer-guarded). The accumulator carries its net binding
  (`position_init(pos, net)`; NULL only for never-evaluated positions) — the net itself is heap-loaded and owned by the `Engine`.
  `nnueeval <net>` CLI reads FENs from stdin and prints evals (used by the verification gate).
- **datagen/** (top-level, outside `src/` and the engine binary) — the NNUE training-data tools, built by
  `make datagen` into two standalone executables (each has its own small `main`; both compile the engine core
  `src/*.c` minus `src/main.c` in the same single-shot whole-program style):
  `./build/trebuchet-datagen <games> <out> [seed] [nodes] [openingPlies]` self-plays from random openings and
  emits `fen;stm_score_cp;wdl` records (one per quiet position; fan out with `tools/datagen_parallel.sh`),
  and `./build/trebuchet-bullet2text <in.data> <out.txt> [maxRecords] [stride]` converts bulletformat binpacks
  to the same text.
- **tt.\*** — global, **lockless** for Lazy SMP: 16-byte `{key^data, data}` slots with the XOR torn-read
  guard, relaxed atomics, bit-field payload (`TTData`, signed depth), depth-preferred replacement with
  generation aging. Mate scores are stored distance-from-node: **always go through
  `score_to_tt`/`score_from_tt`** across the TT boundary.
- **search.\*** — the strength engine, all in `Searcher`: iterative deepening + aspiration windows,
  fail-soft PVS `negamax`, `qsearch` (SEE-pruned), ordering (TT move → MVV-LVA → killers → countermove →
  butterfly+continuation history), pruning/reductions (null-move, reverse-futility, futility, LMP, LMR,
  SEE pruning, IIR), check + singular extensions, mate-distance pruning, and a pawn-keyed eval
  **correction history**. All margins live in `SearchParams` (UCI-exposed spins, **SPSA-tuned** defaults;
  re-tune with `tools/spsa.py`). `static_exchange_eval()` is the local SEE.
- **uci.\*** — protocol loop + the CLI subcommands (`bench`/`perft`/`legalcheck`/`bookcheck`/`embookcheck`/
  `nnueeval`/`nnuecheck`). Search runs on a coordinator thread (`platform.h` shim); `stop`
  sets the shared atomic `search.is_stop_requested`. Options: `Hash`, `Clear Hash`, `Threads` (Lazy SMP, 1–256; default = half the logical CPUs, so each thread gets a real core on SMT machines),
  `Move Overhead`, `EvalFile`, `OwnBook`/`BookFile` (Polyglot; OwnBook defaults false — testing stays
  bookless), plus the SPSA-tunable search parameters. Prints a version banner (`src/version.h`:
  MAJOR.MINOR.BUILD from the git tags, stamped by the Makefile).

## Repetition / draw history

Draw detection needs the positions played *before* the search root. `uci.c` accumulates the pre-root keys in `game_hist`
(rebuilt on each `position` command) and hands them to each searcher's `hist_keys`. Inside `negamax`, the current
`pos.key` is `push_back`/`pop_back`-ed around each recursive call so `is_draw()` can scan back to the last irreversible
move. If you add a make/recurse site, maintain this `hist` push/pop or repetition detection breaks.
