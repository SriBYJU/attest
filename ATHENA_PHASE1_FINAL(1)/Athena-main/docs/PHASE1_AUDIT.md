# ATHENA Phase 1 — 20-Point Acceptance Audit

| # | Requirement | Implementation | Verification |
|---|---|---|---|
| 1 | Full audit | README + technical report + source inspection notes | Static source audit |
| 2 | Preserve ATHENA | Existing modules retained; research center added | HTML/ID regression check |
| 3 | Central technical contribution | Event-aware vs generic question is visible in Validation Center | UI + model code |
| 4 | Intelligence pipeline | Existing readiness + explicit research model pipeline | Code inspection + self-tests |
| 5 | Event-aware modeling | Generic and event-aware linear models with held-out CV | Cross-validation self-test |
| 6 | Public-data solution | World Athletics/MMASH/TFRRS source ladder + CSV importer | Source registry + importer |
| 7 | Research pipeline | Schema aliases, numeric cleaning, fold separation, train-only standardization | Model engine |
| 8 | Baselines | Mean baseline | Validation table |
| 9 | Validation Center | MAE, RMSE, correlation, coverage, chart | Runtime self-test |
| 10 | Ablation | Feature-group neutralization and ΔMAE | Runtime analysis |
| 11 | Failure analysis | Largest residuals | Runtime analysis |
| 12 | Historical replay | Pre-event input replay + source/outcome fields | Runtime UI |
| 13 | Explainability/confidence | Existing factors + product confidence language + statistical coverage | UI/model card |
| 14 | Existing tools upgraded | Existing event tools preserved; research layer adds analysis | Regression audit |
| 15 | Health/safety | Safety overrides and non-diagnostic language | Source inspection |
| 16 | Technical documentation | Technical report + model card + source registry | Docs package |
| 17 | Privacy/security | Local storage, export, deletion, no required backend | Source inspection |
| 18 | Testing | JS syntax, HTML duplicate-ID audit, deterministic browser self-tests | TEST_REPORT |
| 19 | UI/UX | Responsive research center, simple/deep layers | CSS/static inspection |
| 20 | Final QA/package | Complete file set + single-file build + documentation | Packaging audit |

## Evidence rule

“Implemented” means a feature exists in code and is wired to the interface. “Validated” is reserved for results obtained from legitimate data. The project never turns the engineering fixture into scientific evidence.
