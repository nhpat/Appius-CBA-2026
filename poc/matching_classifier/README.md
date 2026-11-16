# Task A — Matching classifier (POC)

**Goal:** test whether a trained classifier beats the current single
similarity-threshold approach at telling "same org, different spelling" apart
from "different org, similar name" — the exact failure the peer/seed review
found (Park Foundation ↔ Spark Foundation at 96.8% similarity; Connecticut
Public Health Association ↔ Connecticut Association of Health Plans at 90.4%).

## Data prep — do this first

The ~40 labeled pairs in `docs/peer_seed_review/evaluate.py` (run it to regenerate
`outputs/peer_seed_review/*.csv`) are too thin to train on alone. Before building
anything, grow the labeled set two ways:

1. **Mine the BMF for near-duplicate names.** `data/prospector.db`'s `bmf` table
   has 335,779 real orgs already loaded — scan for name pairs that are probably
   the same org under a slightly different spelling, then hand-verify a sample
   of candidates (true/false) to add to the training set.
2. **Finish labeling `outputs/match_review_sample.csv`.** It was generated
   weeks ago for the recipient-matching hand-check and still has an empty
   `correct?` column. Filling it in gives real labeled examples for free.

## Approach

- **Features:** RapidFuzz (already in `requirements.txt`, see `prospector/names.py`
  for the existing `similarity()` helper) — generate several similarity
  variants per pair (`fuzz.ratio`, `fuzz.token_sort_ratio`, `fuzz.token_set_ratio`),
  plus name length difference and a shared-first-token flag.
- **Model:** scikit-learn `LogisticRegression` as the primary model — interpretable,
  appropriate for a small feature set and small dataset.
- **Gradient boosting, for comparison only:** scikit-learn's built-in
  `GradientBoostingClassifier` or `HistGradientBoostingClassifier`. Do not add
  XGBoost or LightGBM — unnecessary heavier dependencies for a dataset this size.
- **Validation:** `StratifiedKFold` cross-validation, not a single train/test
  split — too few examples for one split to be trustworthy.

## Evaluate against

The current flat-threshold approach (`similarity() >= 95` for seeds,
`>= 90` for peers, both in `prospector/score.py`/`config/model.yaml`). Report side
by side on the same pairs, specifically calling out Park/Spark and the
Connecticut pair.

## Done when

A write-up (add to this README) with: training set size and how it was grown,
cross-validated precision/recall, a direct comparison table against the flat
threshold on the known failure cases, and an honest limitations section.
