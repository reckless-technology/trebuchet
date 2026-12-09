# CLAUDE.md

Trebuchet is a from-scratch UCI chess engine in **C17** (about 7,800 lines in `src/*.{h,c}`, counted 2026-11-09;
ported from the original C++20, kept at git tag `cpp-final`): king-bucketed NNUE, Lazy SMP, an SPSA-tuned search and a
Polyglot opening book. It is **independent** of the three pawnstar ports (no bit-exactness with them), and it was
called Zenith until 2026-11-06: **never create a repository called `zenith`**, which would end the redirect old links
rely on. Measured single-thread: 1.0.0 is +144.30 Elo over Pawnstar 2.2.0, 95% +134.35 to +154.49 (8+0.08, a Linux CI
machine, 2026-11-07; conditions in `NNUE_TRAINING.md`, "Current release net"). Architecture: `docs/architecture.md`
and `README.md`; training: `NNUE_TRAINING.md`.

**Working practice** (naming, formatting, identity, push policy, evidence) is in
`~/.claude/skills/reckless-working-practice/SKILL.md`; SPRT, bench and tuning rules for the engines in
`~/.claude/skills/reckless-chess-engines/SKILL.md`; the net format and its rules in
`~/.claude/skills/reckless-nnue/SKILL.md`;
releases in `~/.claude/skills/reckless-releases/SKILL.md`. This file holds only what is specific to this repository.

## Build, test, run

`tools/setup-dev.ps1` / `tools/setup-dev.sh` install the toolchain and the hooks and are safe to run again (`-Check` /
`--check` only reports); what they install is in `docs/ci-and-releases.md`. `make hooks` sets `core.hooksPath`
once per clone; the pre-commit hook rejects staged `src/*.{c,h}` that `make format` would change.

```bash
make            # -> ./build/trebuchet   (clang -std=c17, -O3 -flto -march=native, whole-program single-shot compile)
make ARCH=x86-64-v2   # portable release build (overrides -march=native)
make debug      # -> ./build/trebuchet-debug (ASan+UBSan, -O1): use for any movegen/make_move correctness work
make pext       # -> ./build/trebuchet-pext (BMI2 PEXT sliding attacks; bit-identical, ~2% faster on Haswell+/Zen3+)
make datagen    # -> ./build/trebuchet-datagen + ./build/trebuchet-bullet2text  (standalone NNUE training-data tools)
make datagen-debug  # ASan+UBSan builds of both (outside src/, so `make debug` skips them)
make check      # EVERY gate (perft, bench signature, legalcheck, seecheck, fuzzcheck, bookcheck, embookcheck, the UCI
                #   front end, nnuecheck); mirrors CI; any failure aborts
make coverage   # LLVM line coverage of src/, FAILING under COVERAGE_MIN (95; CI's `coverage` job); details in
                #   docs/testing-and-sprt.md
python3 tools/uci_check.py ./build/trebuchet   # the UCI front end through pipes; a new UCI option or subcommand gets a
                #   check here, or coverage drops
./build/trebuchet perft         # movegen vs known counts (canonical, edge cases, 128-position Ethereal)
./build/trebuchet bench [depth] # fixed-depth node signature + nps (default depth 13); guards search determinism
./build/trebuchet legalcheck | seecheck | fuzzcheck | bookcheck | embookcheck   # the other gates
./build/trebuchet nnuecheck <net>   # CRC-64/XZ check value, then incremental accumulator == full refresh
./build/trebuchet license       # GPL notice + ODbL 1.0 training-data attribution (also a UCI command, and `licence`)
python3 tools/stamp_net.py <net>    # (re)stamp a weight payload into the shared RNNUE1 container
make baseline   # snapshot ./build/trebuchet -> ./build/trebuchet-base
tools/sprt.sh [rounds]   # self-play SPRT vs ./build/trebuchet-base (engines via CAND/BASE, not argv)
make tables     # regenerate src/generated/*.inc (Zobrist, ln, geometry, magics): deliberate
make format     # clang-format all sources in place (23.1.5 first on PATH: a different major restyles clean code)
make get-book   # download a free Polyglot book -> books/ (gitignored)
```

CI, `macos-check.yml` and the release run on GitHub-hosted images pinned by version. **`main` is protected**: a pull
request with all four CI checks green on a branch up to date with `main`, no force pushes. Merge with
`gh pr merge --rebase`, never squash or a merge commit (GitHub would commit as itself).

## Rules of this repository

- **No strength change lands on intuition.** The gates and their order (perft, the `bench` signature, the pre-SPRT
  probe, an SPRT, non-regression bounds for a refactor, pinned options, SPSA) are in the `reckless-chess-engines` skill.
  Here: `./build/trebuchet perft` (never regress it), `./build/trebuchet bench`, and `tools/sprt.sh`
  (`ELO0=-5 ELO1=0 tools/sprt.sh` for non-regression). When you touch search or eval, run all three.
- **`tools/sprt.sh` pins `Threads=1`, `Hash` 16 MB and `OwnBook=false` per engine** and plays the opening set pinned in
  `tools/openings.pin`; a different set via `OPENINGS=` is a one-off. `OwnBook` stays false by default: testing is
  bookless.
- **No globals.** All mutable engine state lives in the `Engine` aggregate (`engine.h`), created by `engine_new()` and
  passed explicitly; the one exception is `bitboard.c`'s magic tables, filled by `init_bitboards()` before any thread
  exists.
- **Copy-make, not an undo stack**: search copies `Position` and discards the copy. Adding `unmake_move` is an
  architectural change, tried and measured slower (memory `search-speed-levers`).
- **A new make/recurse site in `negamax` maintains the `hist` push/pop** around the call, or repetition detection
  breaks.
- **Checkmate beats the fifty-move draw** (FIDE 5.1.1): at a clock of 100 or more, a side in check with no legal move is
  mated before `position_is_draw` runs; `tools/uci_check.py` holds it ("mate on the 100th ply").
- **Mate scores are `±(VALUE_MATE - ply)`**: test with `is_mate_score`, and cross the TT only through
  `score_to_tt`/`score_from_tt`. Search values are side-to-move-relative.
- **Continuation-history key** is `piece*64 + to` of the move that reached the node (range 768), indexed
  `prevPT*768 + curPT`. **Use `types.h`'s bit helpers** and the magic-bitboard functions, never a raw ray loop.
- **The Windows engines link MSYS2's runtime statically** (`RELEASE_LDFLAGS`), so they run without MSYS2;
  `tools/windows-dependents.ps1` fails CI on any other DLL.
- **`nnue-training` is the single source for the NNUE**: this repo holds the loader, `tools/stamp_net.py` and the gates.
  A net or shape change is owed to every Reckless engine (`~/.claude/skills/reckless-nnue/SKILL.md`). The loader
  **refuses a mismatched net loudly and never falls back**, and the net already loaded keeps playing.
- **`tools/rnnue1.py` is the one deliberate copy** of `nnue-training/spec/rnnue1.py`: change it in both or in neither,
  because the copies agreeing is the audit.
- **No build or fixture may point at a PlentyChess-derived net** (the nets up to `cap2` are removed from the tree);
  the embedded net is `nets/reckless-lc0-runf-sb870.nnue`, trained on Leela Chess Zero self-play data.
- **Verification gate for any net change, never skipped**: `nnue-training`'s
  `pytorch/verify.py --engine ./build/trebuchet` must report 0 cp; `./build/trebuchet nnuecheck <net>` is the
  engine-side gate. Every net change is still SPRT-gated.
- **If the engine plays badly with a net, suspect the net or data, not the loader** (memory
  `trebuchet-nnue-pilot-status`).
- **Never read the whole of `docs/`**; search it.

## Before you...

| Before you... | Read |
|---|---|
| change search, ordering, pruning or `SearchParams` | `docs/architecture.md` ("search", "tt"), `~/.claude/skills/reckless-chess-engines/SKILL.md` |
| change movegen, `position`, bitboards or the accumulator | `docs/architecture.md` (that module's entry), `make debug` |
| change the net, the loader, `stamp_net` or `rnnue1.py` | `docs/nnue-pipeline.md`, `~/.claude/skills/reckless-nnue/SKILL.md`, `NNUE_TRAINING.md` |
| run an SPRT, an SPSA tune or the coverage gate | `docs/testing-and-sprt.md`, `~/.claude/skills/reckless-chess-engines/SKILL.md` |
| run a hosted match, change a workflow or cut a release | `docs/ci-and-releases.md`, `~/.claude/skills/reckless-releases/SKILL.md` |
| touch the opening book | `docs/testing-and-sprt.md` ("Commands"), `books/README.md`, memory `trebuchet-opening-book` |
| learn why a design choice was made | `.claude/memory/MEMORY.md` |
