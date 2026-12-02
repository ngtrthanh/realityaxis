# RealityAxis — 30-day engine execution plan
Baseline: 2026-12-02. Target: 2027-01-01. Owner: repository maintainer. Dates and numerical targets are planning assumptions, not claims of completion.

## Architecture / KISS
Git is the canonical append-only ledger; static Pages is the public read model. Python standard-library batch jobs + JSON initially; no server, database, vector DB or paid LLM dependency. Existing ChatGPT weekly automation performs research and proposed updates. GitHub Actions validates and publishes. Cloudflare Pages is a fallback, not a second production deployment.

### Components
1. Source registry: primary sources by domain (IFR annual installations; FDA/EMA approvals; Crossref/Europe PMC and paper methods; IAEA/energy grid reports; audited product disclosures; semiconductor financial reports; trial registries/regulators). Record source owner, query, license, coverage, freshness and failures. Candidate ≠ verified evidence.
2. Ingestion: daily candidate fetch with timeouts, retries, source-specific rate limits, incremental cursor, DOI/URL normalization, content hash, publication/event/observed timestamps. Keep provenance and access date; don't ingest entire copyrighted texts.
3. Evidence adjudication: link candidate to a precise forecast; classify support/opposition/neutral, lab/pilot/commercial, independent evidence cluster, limitations, strength ordinal 1–3. Search for counterevidence and base rates; no probability calculation from raw hit counts. Duplicate ID or same claim/source is rejected, ambiguous records quarantined.
4. Forecast registry: immutable claim, deadline, resolution rule, initial probability, version, dependencies, owner, horizon; separate philosophical thesis from scored forecasts. Add 30/90/365-day falsifiable leading indicators and separate new IDs from RA-01…07.
5. Forecast engine: maintain proposed posterior and rationale per forecast; compare base-rate and no-change models. Only validated likelihood ratios from empirical or elicited models may update log odds; do not count correlated sources twice. Otherwise emit clearly subjective proposed probability or unchanged. Adversarial review and sensitivity intervals. No automatic resolution without matching criterion. No silent retroactive edits.
6. Reality engine: weekly snapshot, evidence IDs, prior/current proposal, delta, dissent, confidence in evidence, as-of date, next falsifier, model/rule version. Write append-only review entries, publish after validation. On failure, retain last known good snapshot; surface freshness and failure. Review record is a proposal, not an accepted probability revision.
7. Evaluation: Brier and log loss on resolved binary forecasts; calibration/reliability bins only with adequate samples, compare against frozen prior and base-rate benchmark, timestamp before outcome, no leakage. Track coverage, lead time, error/failure rate. Do not treat seven long-term forecasts as a calibrated sample.
8. Observatory: forecast/evidence/review timeline, proposed vs approved probabilities, source links, coverage, resolution, calibration, freshness. Local changes remain separate from canonical records.

## Milestones
| Window (ICT) | Delivery | Acceptance gate |
|---|---|---|
| Dec 2–5 | Pages deployment, immutable baseline export, review ledger, CI schema checks | public URL returns HTTP 200; evidence & review JSON load; original priors unchanged |
| Dec 6–12 | Source registry and candidate ingestion; weekly evidence review | at least 2 candidate sources/domain where available; provenance, duplicate/retry tests; zero fabricated evidence |
| Dec 13–19 | Forecast engine v0.3, proposed revisions, short horizon indicators | at least 21 new leading indicators with explicit resolution rules; deterministic replay; no change without rationale |
| Dec 20–26 | Backtest and independent adversarial review | temporal split, baseline comparison, correlated evidence tests, conflict and rollback test |
| Dec 27–Jan 1 | v1.0-alpha public observatory | end-to-end weekly run, public report, source failure visibility, reproducible snapshot and human adjudication |
No promise of calibration or production readiness by Jan 1; alpha is an integration milestone.

## Schedule (Asia/Bangkok)
Daily 07:00: candidate ingestion (target, not yet implemented).
Sunday 09:00: existing weekly ChatGPT review, verify evidence and publish subjective forecast proposals. No second duplicate task.
First Sunday monthly: review technology trend and benchmark.
First Sunday quarterly: red-team Reality Engineering thesis; document what changed and what would falsify it.
On Git push: validate and publish Pages. A GITHUB_TOKEN push cannot trigger another workflow; if batch job later commits via GITHUB_TOKEN, deploy within that same workflow or approved workflow dispatch.

## Canonical files
- data/evidence.json: existing evidence shape.
- data/reviews.json: append-only array, one review per run (unique id; asOf ISO date; summary; revisions array of {forecastId, previousProbability, proposedProbability, evidenceIds, rationale, counterargument}; no automatic mutation of baseline).
- data/forecasts.json: planned extraction of BASE; original definitions retained.
- data/sources.json, data/candidates/, data/resolutions.json, data/metrics.json: planned.
- engine/ and tests/: planned deterministic batch implementation.
- docs/engine-plan.md: this document.

## Deploy
GitHub Settings > Pages > Source > GitHub Actions. Workflow .github/workflows/pages.yml publishes only index.html and data/. If API access available, use authenticated gh CLI:
gh api --method POST repos/ngtrthanh/realityaxis/pages -f build_type=workflow
If a Pages site already exists, use PUT instead. Confirm deployment in Actions and open https://ngtrthanh.github.io/realityaxis/. Site is not considered live until verified. Cloudflare Pages alternative: connect this repo, framework preset None, build command empty, output directory / (or a curated public/ directory if needed), production branch main. Do not expose secrets. No CF account configuration has been performed.
