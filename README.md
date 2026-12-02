# RealityAxis
**Predict. Observe. Falsify. Evolve.**

A technology and civilization foresight observatory, initialized 2026-12-02. Reality Engineering is a philosophical thesis, not an established scientific result.

## Run
Static HTML, CSS, JavaScript. No dependencies or API keys.
```sh
python3 -m http.server 8080
```
Open http://localhost:8080. For public hosting enable GitHub Pages from main/root or use any static hosting. Hosting has not been configured by this commit.

## Baseline
Seven falsifiable proxy forecasts with explicit deadlines and subjective priors are embedded in index.html. These are new operational definitions, not identical to the earlier qualitative civilization predictions. Do not reinterpret the proxies as proof of the broad thesis.

- RA-01 Physical Intelligence
- RA-02 Programmable Biology
- RA-03 Autonomous Science
- RA-04 Energy Abundance
- RA-05 Programmable Matter
- RA-06 Post-silicon Computing
- RA-07 Human–Machine Symbiosis

The C0–C7 Cybernetic Civilization Scale and long-horizon timeline remain speculative and unscored.

## Reality loop
1. Identify recent primary-source observations; check event date and publication date separately.
2. Look for both supporting and opposing evidence. Separate lab, pilot, commercial and unverified claims.
3. Append validated records to data/evidence.json, retaining all existing IDs and fields. Never rewrite the original forecast.
4. Click Sync reality in the web app to import new shared evidence. Local edits and revisions remain on the browser. Export snapshots for backup.
5. Review probability revisions explicitly with supporting evidence IDs, assumptions and rationale. Correlated observations are not independent.
6. Resolve against the published criterion; absence of evidence is not proof of failure. If data is inadequate, leave unresolved.
7. Report Brier score on resolved forecasts using their original priors: mean((p-y)^2). Do not treat seven long-horizon forecasts as sufficient calibration.

Evidence record shape:
```text
id: stable unique string
forecastId: RA-01 … RA-07
title: specific observed claim
url: primary source HTTPS URL
eventDate: YYYY-MM-DD
observedDate: YYYY-MM-DD
direction: support | oppose | neutral
strength: 1 | 2 | 3 (ordinal human assessment, not a likelihood ratio)
note: source publication date, quality, stage, limitations and rationale
```

Canonical observations are in data/evidence.json. The current local-first implementation does not sync probability revisions back to Git, restore full snapshots, authenticate users or crawl sources itself. Do not publish private data in this public repository.

## Roadmap
v0.2: canonical forecast registry, evidence schema, append-only review records, CI validation and automated ingest with deduplication.
v0.3: causal model, shorter testable leading indicators, calibrated probability updates and backtesting.
v0.4: multi-agent adversarial review, scenario dependencies, source quality and independent adjudication.
v1.0: longitudinal forecasting benchmark and public reality observatory.

No numerical prior is an empirically calibrated probability at initialization.
