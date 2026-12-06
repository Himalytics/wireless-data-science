# Public source catalogue

This catalogue supplies starting points. Recheck the current source, licence, access, fields, data grain, and method suitability before each build. Do not treat a proposed future source as already downloaded or analysed.

| Source | Appropriate uses | Important limit |
|---|---|---|
| [UCI Iranian Churn, ID 563](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset) | Classification and probability evaluation | CC BY 4.0; one telecom sample with an aggregated feature/label gap, not rolling dated customer snapshots |
| [FCC consumer complaints](https://catalog.data.gov/dataset/cgb-consumer-complaints-data) | Dated complaint-count forecasting and descriptive signals | Public government source; self-selected, unverified reports; no subscriber denominator or linked churn outcomes |
| [Ookla public network tiles](https://github.com/teamookla/ookla-open-data) | Geographic network-experience analysis | Aggregated geography, selection and weighting concerns; verify current licence/attribution and quarterly source version |
| [U.S. Census data](https://www.census.gov/data/developers.html) | Geographic population/context covariates | Validate geography, vintage, estimates, and margins of error; aggregate context is not individual behavior |
| [Criteo Uplift, official dataset](https://huggingface.co/datasets/criteo/criteo-uplift) | Experiment and uplift-method demonstrations | Dataset card lists CC BY-NC-SA 4.0; verify terms, assignment/outcome definitions, and eligible predictors; advertising results are not telecom retention effects |
| [UCI Online Retail, ID 352](https://archive.ics.uci.edu/dataset/352/online+retail) | Repeat-purchase/value and recommendation methods | CC BY 4.0; actual UK retail transactions; handle cancellations/returns and customer-selection issues; not wireless transactions |

A review-text source for project 10 will be selected and verified before implementation. Do not fabricate narratives from structured FCC issue labels or assume access to an account-gated dataset.

Project 5 verified publisher-hosted Criteo corrected **v2.1** access, fields, CC BY-NC-SA 4.0 terms, revision and SHA256 on November 23, 2026. Its [data card](../projects/05_uplift_policy/DATA_CARD.md) records the v1 advertiser-leakage erratum and the distinct limitation that nonuniform privacy subsampling prevents original-population incrementality recovery. Results remain advertising-benchmark method evidence, not telecom treatment effects.

Project 2 verified FCC dataset `3xyp-aqkj`, public-domain metadata ID `USGOV_WORKS`, API access and documented submission timestamps on November 2, 2026. Its [data card](../projects/02_complaint_forecasting/DATA_CARD.md) records the exact wireless phone scope, UTC date audit, anonymous source snapshot and historical-publication-vintage limitation.

Project 3 verified Ookla mobile quarter files 2025 Q4/2026 Q1 and CC BY-NC-SA 4.0 terms on November 9, 2026. Colorado tile centroids join to Census 2024 county boundaries; Vintage 2024 bulk population estimates supply context. The [data card](../projects/03_network_profiles/DATA_CARD.md) records source identities, spatial assignment, support exclusions, sampling and ecological limits. These quarters are historical observations, not a claim of latest carrier performance.
