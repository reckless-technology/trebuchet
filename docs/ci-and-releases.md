# CI, releases and hosted matches

Moved out of `CLAUDE.md` (issue #90). Read the section you need.

## Setting up a machine

**Setting up a machine.** `tools/setup-dev.ps1` (Windows) and `tools/setup-dev.sh` (Linux, macOS) install what
building, testing, debugging and formatting need - on Windows MSYS2 at `C:\msys64` with its CLANG64 clang, lld,
compiler-rt, llvm-tools, python and gdb, and make, git and zip; on Linux apt's clang, make, python3, git, zip and gdb;
on macOS Xcode's command-line tools - plus clang-format 22.1.8 through uv, the git hooks and the recommended VS Code
extensions, checking each first, so they are safe to run again; `-Check` / `--check` only reports. In VS Code they
are the `setup environment` and `check environment` tasks. There is no training environment to install here any
more: the trainers live in `nnue-training`, which carries its own `pytorch/requirements.txt`.

## CI and branch protection

CI (`.github/workflows/ci.yml`), `macos-check.yml` and the release run on GitHub-hosted runners, free for a public
repository, their images pinned by version (`ubuntu-24.04`, `windows-2025`, `macos-15`); each job installs what it
needs (apt's clang and LLVM, MSYS2's CLANG64 through `msys2/setup-msys2`, clang-format 22.1.8 from PyPI).

`main` is protected (ruleset: PR required, all four CI checks green on a branch up to date with `main`, no force
pushes). Land changes via branch → `gh pr create` → `gh pr merge --rebase` (never squash or a merge commit: GitHub
would commit as itself); direct pushes to main are rejected.

A versioned pre-commit hook (`.githooks/pre-commit`, enabled via `make hooks`) rejects commits whose staged
`src/*.{c,h}` are not clang-format-clean — always keep sources formatted (run `make format`).

**Use clang-format 22.1.8.** `make format` runs whatever `clang-format` is first on your PATH, and the
major version matters: a different one restyles code that is already correct, and then the hook refuses
files that were fine. The organization standardized on 22.1.8 on 2026-09-26 (Trebuchet's tree measured clean
under it, so no reformat was needed here; apt's `clang-format-18` is *not* it, and on Linux `~/.local/bin`
must precede `/usr/bin` for the right one to win). See `reckless-technology/claude-skills`, skill
`reckless-working-practice`.

**The Windows engines link MSYS2's runtime statically** (`RELEASE_LDFLAGS`, `-static` where `OS` is `Windows_NT`, on
`build/trebuchet` and `build/trebuchet-pext` alone): CLANG64's `-pthread` is `libwinpthread-1.dll`, and an engine importing
it does not start on a Windows without MSYS2 (0xC0000135). They import `KERNEL32.dll` and the UCRT's
`api-ms-win-crt-*.dll` API sets, Windows' own from Windows 10 on; `tools/windows-dependents.ps1` reads the PE import
tables itself and fails CI's Windows build and the release's on any other DLL.

## Versions and releases

**Versions and releases** (README, "Versions and releases"): the version is `MAJOR.MINOR.BUILD` from git alone - the
nearest annotated `vMAJOR.MINOR` tag and the commits since it (`tools/version.sh`, compiled in by the Makefile as
`TREBUCHET_VERSION_STRING`); nothing in the tree is edited to release and no bump commit follows. The marks up to
`v3.0` predate the rename and stay (published source offers link to them); `git describe` takes the nearest mark by
commits and not the highest number, so `v1.0` and the marks after it decide the version. Pushing a mark (`v1.1`)
runs `.github/workflows/release.yml`: built and gated on Linux, Windows and Apple silicon, the Windows engines
eSigner-signed (publishing runs only - each signing spends the allowance), the macOS one Developer ID-signed and
notarized, published as `v1.1.0`. `gh workflow run release.yml --ref <branch> -f dry_run=true` proves a change to it
without publishing or spending a Windows signing.

## Strength matches on hosted runners (`.github/workflows/match.yml`)

A match without a self-hosted machine: dispatch **Match** (`gh workflow run match.yml -R reckless-technology/trebuchet -f candidate_ref=<branch, tag or
commit> -f games=400 -f chunks=6`, or the Actions tab). It is a caller of pawnstar's shared `match-core.yml`, pinned to a **commit**
(never a branch, since the core checks out its tools at the ref it was called at; `docs/match-core.md` in Pawnstar is its guide). Its
`build` job builds the candidate and the baseline each once with `make ARCH=x86-64-v3` (clang from apt) and uploads them with the
opening set and a `manifest.json` as one artifact; the core plays disjoint slices of the openings in `chunks` parallel jobs and
pools them, and the pooled result (opening-corrected Elo with its 95 % bar, the pentanomial, per-chunk CPU and nps) is in the run
summary. Inputs: `candidate_ref`; `baseline_ref` (empty = the newest `vMAJOR.MINOR.PATCH` tag); `time_control` or a fixed
`depth`; `baseline_time_control` for time odds; `games`, `chunks`, `concurrency` (2: a hosted runner is two physical cores),
`hash_mb` (16, as `tools/sprt.sh`), `first_opening`. Each side plays **the net its own binary embeds** unless
`candidate_net_url` / `baseline_net_url` (each with its `_sha256`) give an `EvalFile`; Threads=1 and OwnBook=false on both.
`tools/match_preflight.py` runs in every chunk and fails it when a net is refused (trebuchet keeps playing the net it already
had, so a refused `EvalFile` would otherwise be played, and reported, as the wrong net).

* The openings are `tools/openings.pin`'s set, downloaded and verified against the pin's SHA-256 and handed to the core **with its
  `#` header**: the core strips comments itself (after verifying the hash), so no stripped copy is kept.
* It is a fixed-games match tested at the end, not a sequential SPRT (a sequential test cannot be split across chunks): use
  `tools/sprt.sh` for a true SPRT. A time-control result is only approximately comparable between runs, since a hosted
  runner's CPU model varies up to 1.7x; a fixed-`depth` match is deterministic across machines.
* The workflow is manual only. A workflow_dispatch file cannot be dispatched until it is on the default branch, so a change to it
  is dispatched from its branch with `--ref <branch>` after a temporary `push:` trigger gets it there, removed before merge.
