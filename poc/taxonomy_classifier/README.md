# Task B — Taxonomy text classifier (POC)

**Goal:** test whether a trained text classifier beats the current hand-written
keyword rules (`config/taxonomy.yaml` + `prospector/themes.py`) at tagging a
grant's purpose text with the right mission theme(s). Current keyword-based
baseline on the holdout set: **0.76 precision / 0.65 recall** (per
`docs/MODEL_CHANGELOG.md`, 2026-11-11).

## Data prep — do this first

You have 241 labeled lines (`analysis/taxonomy_eval/labels.csv`) plus a 101-line
holdout (`holdout.csv`/`holdout_labels.csv`) — but that's drawn from a pool of
**59,590 grant lines already ingested** into `data/prospector.db`. Under 1% of
what's already there has been labeled. Before training, label more lines from
the existing `grants` table (no new IRS data needed) — more labeled examples,
especially for themes that are currently rare in the sample, will matter more
than a cleverer model.

## Approach

- **Reuse the existing loader**, don't re-parse the label files differently —
  `analysis/taxonomy_eval/eval_themes.py`'s `_load_set()` already does this
  correctly, including multi-label handling (`gold_themes` is `;`-separated).
- **Features:** scikit-learn `TfidfVectorizer` on the purpose text.
- **Model:** `LogisticRegression` wrapped in `OneVsRestClassifier` (multi-label).
  **Do not use gradient boosting here** — TF-IDF produces wide, sparse feature
  vectors, and tree-based models generally underperform linear models on that
  shape of data. Logistic regression is the right fit for this task specifically.

## Evaluate against

Run on the **identical holdout set** the current taxonomy was scored on, using
the same precision/recall framing `eval_themes.py` already reports, so the
comparison to 0.76/0.65 is apples-to-apples.

## Done when

A write-up (add to this README) with: how many additional lines got labeled,
precision/recall per theme on the holdout set, a direct comparison to the
current keyword-based numbers, and which themes (if any) the classifier
clearly does better or worse on.
