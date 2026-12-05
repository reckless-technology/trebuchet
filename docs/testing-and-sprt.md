# Testing, the SPRT harness and the build

Moved out of `CLAUDE.md` (issue #90).

## The build

The build is **one `clang` invocation over all of `src/*.c`** so LTO sees everything — there are no
object files or per-file targets. `-march=native` is dev-only; a real release fans out per microarch.

## tools/sprt.sh

`tools/sprt.sh` runs **fastchess** (cutechess-cli is not installed here) from **the opening set pinned in
`tools/openings.pin`**: Pawnstar's `nnue/openings.epd` (6,433 positions) at a named commit with its SHA-256, which
the script fetches into `build/openings/`, verifies (a missing set or a mismatch stops the run) and strips of its
`#` comments. Pawnstar's set is used, not a copy kept here, so the engines share one set and a hosted-runner match has
a pinned source; the pin file is plain `KEY=VALUE` for a workflow to read too. `OPENINGS=<file>` overrides it for a
one-off and the run line says it is not the pinned set; `books/`'s Polyglot `.bin` files are not an opening set.
Tune via `TC` / `ELO0` / `ELO1` / `CONCURRENCY` / `HASH`. The script **pins `Threads=1`, `Hash`
(16 MB) and `OwnBook=false` per engine**: trebuchet's own Threads default is `platform_cpu_count() / 2`, so an
unpinned harness plays multi-threaded engines at a concurrency also sized from `nproc` and measures
scheduler noise. `CONCURRENCY` defaults to one game per physical core less one (`nproc / 2 - 1`, SMT
assumed).

## Commands

The long comments on `make check`, `make coverage` and `tools/uci_check.py`, and the book:

make check             # run EVERY gate below (perft, bench-signature, legalcheck, seecheck, fuzzcheck,
                       #   bookcheck, embookcheck, the UCI front end, nnuecheck) — mirrors CI; any failure aborts
make coverage          # LLVM source-based line coverage of src/ by those gates (+ CI's threaded UCI smoke), FAILING
                       #   under COVERAGE_MIN (95; CI's `coverage` job, Linux): instrumented engine in build/cov/,
                       #   report on stdout, build/cov/lcov.info + html/; src/ only — datagen/ and tools/ are
                       #   developer tools no release ships and are not measured; needs llvm-profdata/llvm-cov
                       #   (xcrun on macOS, MSYS2 llvm-tools, Linux: on PATH or clang's version, LLVM_SUFFIX=-18)
python3 tools/uci_check.py ./build/trebuchet  # the UCI front end through pipes: every option (shown to reach the
                       #   search by a fixed-depth node count), position/go forms, crafted books, moves/polykey/san/
                       #   applymoves vs hand-verified answers, nnueeval + loader verdicts, malformed input;
                       #   --terminal adds legalcheck on a pty (POSIX) for the progress line. A new UCI option or
                       #   subcommand gets a check here, or coverage drops

# books/trebuchet-book-r5.bin (committed) = Trebuchet's own self-play-built opening book with opponent coverage
#   (r4, built by tools/build_book.py) plus 1.d4 at the root (tools/add_book_moves.py), EMBEDDED in every
#   binary (Makefile BOOK_BIN -> tools/embed_book.py), so `OwnBook true` needs no BookFile; OwnBook stays
#   false by default — testing is always bookless. Display with tools/show_book.py.
