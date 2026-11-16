# Task C — Graph-based peer discovery (POC)

**Not a classifier task.** No logistic regression, no gradient boosting here —
this uses graph algorithms, a different technique entirely.

**Goal:** demonstrate whether a funder-funder graph (built from shared grantees)
can algorithmically surface candidate peers, as a complement to the hand-maintained
peer lists in `config/clients/*.yaml`.

## Data prep — do this first, and it blocks starting

**This task needs more months of real data ingested before it's worth starting.**
One processing batch (`2026_TEOS_XML_09A`, currently the only one loaded) only
captures a fixed, fairly small slice of all real NY-area funders — each
foundation files once a year, so one month's batch won't produce a graph with
real co-funding structure. Ask whoever owns the pipeline/ingest role to pull in
additional 2026 monthly batches (`2026_TEOS_XML_01A` through `08A` are available)
before this task begins. Check with the team before ingesting, since it changes
the shared `data/prospector.db` snapshot everyone else is working from.

## Approach

- Build a funder-funder graph from `data/prospector.db`'s `grants`/`matches`
  tables: an edge between two funder EINs whenever they've both funded the same
  matched recipient, weighted by the number of shared recipients.
- Use **`networkx`** — no need for a heavier graph library (`igraph`,
  `graph-tool`) at this data scale.
- For a few funders already in a client's `peers` list (`config/clients/*.yaml`),
  surface the graph's top-N most-similar funders (via community detection,
  e.g. `networkx.algorithms.community.greedy_modularity_communities`, or simple
  neighbor-overlap/Jaccard similarity) and hand-check a few results for plausibility.

## Done when

A write-up (add to this README) with: how many months/funders went into the
graph, example output for at least one seed funder per client, and an explicit,
prominent caveat on how sparse the graph still is relative to what it would
need to be trustworthy — this demonstrates the mechanism, not a validated result.
