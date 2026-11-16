# ML proof-of-concept — three isolated tasks

Exploring whether machine learning can improve three specific sub-problems found
during the real-data QA pass. This is **not** a production change — nothing here
touches `prospector/`, `config/model.yaml`, or `config/taxonomy.yaml`. Results get
written up in each task's own `README.md`; nothing here goes in
`docs/MODEL_CHANGELOG.md` unless the team separately decides to adopt something
into production.

## Ground rules

- **Isolation.** All code lives under `poc/`. Do not modify the production
  `prospector` package, client configs, or model/taxonomy config as part of this
  work — this is a side evaluation, not a shipped feature.
- **Dependencies go in `poc/requirements-poc.txt`**, not the main `requirements.txt`.
  Install with `pip install -r poc/requirements-poc.txt` on top of the normal venv.
- **Reuse existing labeled data and eval code.** Don't relabel data that already
  exists elsewhere in the repo, and don't write a new scoring metric when one is
  already built — see each task for exactly what to reuse.
- **State sample size honestly.** Match the tone of `docs/peer_seed_review/REPORT.md`
  — "exploratory," not "validated," until the numbers say otherwise.
- **Time-boxed.** Each task below is scoped to roughly 3-5 days. If it's running
  long, stop and report what you have rather than scope-creeping.

## The three tasks

| Task | Folder | Needs more months ingested first? |
|---|---|---|
| A — Matching classifier | `poc/matching_classifier/` | No — needs more *labeled pairs*, not more months (see its README) |
| B — Taxonomy text classifier | `poc/taxonomy_classifier/` | No — needs more *labeled purpose lines* from data already ingested |
| C — Graph-based peer discovery | `poc/peer_graph/` | **Yes** — ask the pipeline lead to ingest more 2026 batches before starting |

Task B has the least risk and the most reusable data/eval code already built by the
taxonomy workstream — start there if only one task can begin immediately.

See `docs/CLIENT_STATUS_REPORT.md` for the project-level context this POC responds to.
