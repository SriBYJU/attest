# ATHENA Phase 1 — Public Data & Evidence Sources

This file separates **external evidence** from ATHENA's engineering test fixture. The engineering fixture is deterministic and exists only to verify software behavior; it is not presented as real athlete evidence.

## 1. World Athletics database CSV

- Source: World Athletics Database as a CSV File, maintained by Thomas Camminady.
- Description: approximately 400,000 public athlete performances across many athletics events.
- Intended ATHENA use: event-context/performance analysis and historical performance exploration.
- Limitation: it does not contain the daily wellness variables needed to validate ATHENA's readiness score, so it is **not** used as proof that ATHENA predicts readiness.
- Source: https://world-athletics-database.camminady.dev/
- Raw data path documented by the source: https://raw.githubusercontent.com/thomascamminady/world-athletics-database/main/data/data.csv

## 2. PhysioNet MMASH

- Source: Multilevel Monitoring of Activity and Sleep in Healthy People (MMASH), PhysioNet, version 1.0.0.
- Description: 22 healthy participants with sleep, beat-to-beat, activity, accelerometry, psychological and related measurements.
- Intended ATHENA use: external recovery/sleep component analysis.
- Limitation: the sample is small and not a track-and-field athlete cohort; it cannot establish performance improvement or injury prevention.
- License: ODbL 1.0 as described by the dataset documentation.
- Source: https://physionet.org/content/mmash/1.0.0/

## 3. TFRRS CSV format

- Source: Track & Field Results Reporting Service CSV format documentation.
- Intended ATHENA use: reproducible adapter for meet-result CSV files when their use is permitted.
- Source: https://www.tfrrs.org/director/csv_test.html

## 4. CDC youth physical-activity guidance

Used only as a safety/evidence reference layer, not as model training data.

- https://www.cdc.gov/physical-activity-education/guidelines/index.html
- https://www.cdc.gov/physical-activity-education/staying-healthy/sleep.html

## Evidence rule

ATHENA never treats a public dataset as evidence for a claim that its variables cannot support. If a source lacks a target variable, the system routes it to the closest defensible analysis instead of fabricating the missing variable.
