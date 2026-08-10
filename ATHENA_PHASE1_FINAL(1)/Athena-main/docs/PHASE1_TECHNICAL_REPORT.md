# ATHENA OS — Phase 1 Technical Report

## Central question

Does adding event context to an individualized readiness model add measurable information beyond a generic readiness model?

## Product pipeline

Athlete inputs → validation → feature transformation → event context → model → prediction → uncertainty/coverage → explanation → session compatibility → safety routing.

## Readiness formulation

For an event group `g`, ATHENA computes normalized signals `x_k` and an explicit weighted score:

`R_raw = Σ_k w_(g,k) x_k`

The result is clipped to the 5–100 product scale. Health flags are safety overrides rather than predictors. This keeps safety logic distinct from the performance score.

## Model comparison

1. Mean baseline.
2. Generic linear model using wellness features.
3. Event-aware linear model using wellness features plus event-group indicators.

For externally supplied target data, the validation engine uses five-fold held-out evaluation. Standardization parameters are estimated from training folds only and then applied to the held-out fold.

## Metrics

- MAE
- RMSE
- Pearson correlation
- Residual standard deviation
- 90% normal-residual coverage as a simple uncertainty/coverage diagnostic
- Event/group breakdown where enough observations exist

## Ablation

Feature groups are replaced with neutral reference values and the event-aware model is re-evaluated. The change in MAE is reported as a sensitivity diagnostic, not as causal feature importance.

## Failure analysis

The application surfaces the largest absolute residuals, event/group labels, observed values and predictions. This is intended to make model weakness visible rather than hiding it behind a single score.

## Historical replay

Historical replay is explicitly retrospective. It records the information supplied as available before the event, reproduces ATHENA's output, and attaches a source/outcome note. It does not claim that ATHENA caused, prevented, diagnosed or predicted a real-world injury.

## Data leakage controls

- Training and test folds are separated.
- Standardization is fit on training data only.
- Target columns are never accepted as model inputs through the documented alias list.
- External sources are not silently merged into private athlete records.

## Uncertainty

The browser implementation reports residual-based coverage rather than pretending that a heuristic confidence score is calibrated probability. The product confidence indicator is therefore explicitly separated from statistical coverage.

## Privacy

Default storage is browser-local. No account or server is required for the core app. Users can export local data as JSON or research observations as CSV and can delete local storage from the validation center.

## Safety

ATHENA is not a medical device, diagnosis system, injury predictor, or medical clearance tool. Health flags can override performance recommendations and route users toward adult/professional help.

## Reproducibility

The codebase contains:

- `app.js` — product logic.
- `research-center.js` — research/validation engine.
- `data/engineering_qa_fixture.csv` — deterministic engineering test fixture, explicitly not research evidence.
- `docs/PUBLIC_DATA_SOURCES.md` — source provenance and intended use.
- `docs/TEST_REPORT.md` — static/runtime test record.
