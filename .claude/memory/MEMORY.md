# Memory index

One line per memory. Full content lives in the linked file.

- [trebuchet-goal-independence](trebuchet-goal-independence.md) — goal met; the network, net format AND the trainer are now SHARED (nnue-training; `trainer/` removed here 2026-10-31), the search and source stay Trebuchet's own
- [pawnstar-reference-opponent](pawnstar-reference-opponent.md) — where the opponent, SPRT harness, GPU, and tooling live
- [training-setup](training-setup.md) — venv/torch, datagen command, GitHub remote + gh CI
- [trebuchet-nnue-pilot-status](trebuchet-nnue-pilot-status.md) — pipeline validated; pilot net loses to HCE on eval noise (not a bug)
- [pawnstar-gap-benchmarks](pawnstar-gap-benchmarks.md) — Elo gaps vs pawnstar: Trebuchet 1.0.0 +144.30 single-thread over Pawnstar 2.2.0 (lin-0, 2026-11-07); July's +111.75 single-thread and +107.5 at 8v8 are history; always pin pawnstar's Threads/OwnBook and match concurrency
- [trebuchet-eval-experiments](trebuchet-eval-experiments.md) — experiment log: buckets, data scaling, pawnstar-idea adoption (techniques don't transfer; fix measured costs)
- [search-speed-levers](search-speed-levers.md) — copy-make + 2KB accumulator is the dominant per-node cost; prune-before-make = +66 Elo
- [spsa-tuning](spsa-tuning.md) — SPSA search-param tuner (tools/spsa.py); first pass +26.5 Elo; tune fast tc, validate at 8+0.08
- [setwise-elegance-nonregression-gate](setwise-elegance-nonregression-gate.md) — elegance refactors ship on non-regression SPRT (ELO0=-5 ELO1=0), not the gain test
- [trebuchet-opening-book](trebuchet-opening-book.md) — self-play-built Polyglot book: recipe, gates, head-to-head lesson
- [sprt-progress-reporting](sprt-progress-reporting.md) — SPRTs report progress live; pin Threads/Hash/OwnBook explicitly on both engines
- [windows-bench-speed](windows-bench-speed.md) — Windows is not slower: the "gap" was E-cores, the 1024 net and v2's missing AVX2; how to measure fairly

- Naming, clang-format (org-wide pin **23.1.5** since 2026-12-08, 22.1.8 before), the `pgrep -f` self-match trap and the
  simple-config preference moved to `reckless-technology/claude-skills`, skill `reckless-working-practice` — none of them were about Trebuchet