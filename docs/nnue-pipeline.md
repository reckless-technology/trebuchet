# NNUE training pipeline and the shipped net

Moved out of `CLAUDE.md` (issue #90). The rules in `~/.claude/skills/reckless-nnue/SKILL.md` apply; this is Trebuchet's side of them.

`datagen` (C) → the shared trainer in **[`nnue-training`](https://github.com/reckless-technology/nnue-training)**
→ quantized `.nnue` → `src/nnue.c` (engine). `data/` and `nets/` are gitignored.

**`nnue-training` is the single source for the NNUE** — the architecture, the king-bucket map, the
`RNNUE1` container, both trainers (bullet and PyTorch) and the data pipeline. Trebuchet is a consumer of it.
The split is **producer asserts, consumer verifies**: the trainer asserts what a net is, and this engine
verifies every header field against its own compiled constants and refuses loudly with no fallback. So
what lives here is the **loader** (`src/nnue.*`, with `src/crc64.h`), the stamper and net tools in
`tools/`, and the gates that answer the one question only this engine can — does this net load *and play*
here. Trebuchet's `trainer/` directory is **gone** (2026-10-31): its four files were byte-identical, or
one import line away from byte-identical, to `nnue-training`'s `spec/rnnue1.py` and its
`pytorch/features.py`, `train.py` and `verify.py` — exactly the duplication that repository exists to end. The venv and
`tools/setup-dev --training` went with it; make the training environment in a `nnue-training` clone, from
its own `pytorch/requirements.txt`.

**The one deliberate copy** is `tools/rnnue1.py`, verbatim `nnue-training/spec/rnnue1.py` (SHA-256
`e226c64b32bb79dd85613048816fc57d378c6b3dcdb620d2f55a8b61228e2683`) — **change it in both or in neither,
because the copies agreeing is the audit**, the same arrangement the three pawnstar repositories have
with `new-shape-signature.sh`. It is here because three of this repo's own tools import it and must run
on a GitHub-hosted runner with no network and no trainer environment: `tools/make_test_net.py` (CI's
synthetic net, two jobs), `tools/uci_check.py` (an independent reader of the header, to check the
engine's loader against), and `tools/stamp_net.py`, which writes a header from those constants and never
from an argument. It is stdlib-only for exactly that reason.

The shape is Trebuchet's (mirroring and output buckets were measured here) and the container is pawnstar's,
shared with every other Reckless chess engine (Jonny, 2026-10-27; skill `reckless-nnue`), so an
architecture change here is a change owed to all of them — see
`.claude/memory/trebuchet-goal-independence.md` for what that supersedes and why.

- **The contract is `nnue-training`'s `pytorch/features.py`** — feature indexing + quantization (QA=255,
  QB=64, scale=400, king-bucketed 768×8→1024→8 output heads, horizontal king mirroring, SCReLU).
  `src/nnue.c` must reproduce `feature_index`, `king_bucket`, `king_mirror`, `output_bucket`, and
  `integer_eval` **byte-for-byte**; how a net is trained is that repository's document, not this one.
  **The embedded net, since the release then numbered 3.0.0, is `nets/reckless-lc0-runf-sb870.nnue`**, trained
  entirely on **Leela Chess Zero self-play data** in the shared Reckless NNUE pipeline
  — hence a name that says the pipeline and the data, not this engine's. It loads unchanged
  (same shape and container; `nnuecheck` and the shared `verify.py` clean) and moves the bench signature
  1,390,606 -> **1,653,778**, which is an eval change, not a strength result. Figures measured for this net
  in pawnstar are pawnstar's and do not transfer. **Measured in Trebuchet afterwards, against `cap2`: +9.82
  Elo**, 95% +1.18 to +18.47 (4,000 games, single-threaded self-play at 8+0.08, concurrency 7, a Linux CI machine, 2026-10-30;
  NNUE_TRAINING.md has the rest). The bar is non-inferiority and the interval only just excludes zero, so it does
  not say the new data made the engine stronger. **The swap did not wait on that measurement**: the nets
  up to `cap2` were trained on **PlentyChess** self-play positions (by Yoshie2000, up to 2.15B),
  that data is no longer used, and removing the dependency is the point — so the match says what the
  change cost, not whether to make it. **`cap1` and `cap2` are REMOVED
  from the tree** as of the release then numbered 3.0.0 (git history preserves them, NNUE_TRAINING.md's "Provenance of earlier networks"
  says where); the only net in `nets/` is that release's, and
  nothing may point a build or a fixture at a PlentyChess-derived net again. The attribution stays in the
  documents deliberately — those nets were measurably stronger for that data; see NNUE_TRAINING.md
  "Provenance of earlier networks". `datagen` trained only the `v1`-`v5` pilots and the opening book.
  `cap2` = cap1's 1024-wide architecture retrained on **2.15B** of those positions: **+10 Elo
  fixed-depth SPRT over cap1**, val loss 0.013746 — every such measurement stands as made.
  Lineage, all on PlentyChess data: kb2 (+57, 650M) -> kb3 (+8, 1.4B) -> ob2
  (+14.7, output buckets) -> km1 (+14.3, mirroring) -> cap1 (+14.7 timed, 1024 hidden) -> cap2 (+10, 2.15B
  data). Data returns REOPENED at 1024 hidden after saturating at 512. Superseded nets are deleted from the tree once incompatible with the
  shipped engine's architecture (git history preserves them); the loader refuses a mismatch by name, from
  the header's own fields, rather than inferring it from a file's length.
- **Verification gate (never skip):** `nnue-training`'s `pytorch/verify.py --engine ./build/trebuchet` runs
  `nnueeval` and diffs against the Python reference — must be **0 cp** (bit-identical). Also check
  symmetry: `eval(pos) == eval(color-mirror)`. `./build/trebuchet nnuecheck <net>` is the engine-side gate
  and runs with no Python at all.
- **The trained net is a faithful executor** — if the engine plays badly, suspect the *net/data* (eval
  noise), not the loader. The pilot net loses to HCE because minimax amplifies leaf-eval noise; see the
  `trebuchet-nnue-pilot-status` memory. Fix = more/cleaner data + better training, not engine code.
- Every net change is still SPRT-gated (`tools/sprt.sh`, fastchess): `CAND_NET`/`BASE_NET` set `EvalFile`
  per side (unset ⇒ that side uses its embedded net). Fixed-depth matches isolate eval quality from NNUE's speed cost.
