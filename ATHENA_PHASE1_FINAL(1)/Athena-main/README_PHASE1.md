# ATHENA OS — Phase 1 Final Project Package

This package is the complete Phase 1 software/research foundation for ATHENA OS.

## What is included

- Product application (`index.html`, `app.js`, `styles.css`)
- Research/validation engine (`research-center.js`)
- Offline single-file build (`ATHENA_OS_Single_File.html`)
- PWA manifest/service worker/icon
- Deterministic engineering fixture (`data/engineering_qa_fixture.csv`)
- Technical report
- Public data/evidence registry
- 20-point Phase 1 acceptance audit
- Test report
- Project pitch and existing founder materials

## Evidence policy

The engineering fixture is **not** research evidence. Public datasets are linked by provenance and routed to the closest defensible analysis based on the variables they actually contain. ATHENA never fabricates missing outcomes, athlete records, validation scores, injury-prevention effects, or causal claims.

## Public-data fallback ladder

1. Try the public World Athletics CSV adapter for event/performance context.
2. Use the MMASH source for recovery/sleep component analysis.
3. Accept TFRRS-format meet CSVs when legitimately supplied.
4. If an external endpoint is unavailable, automatically fall back to ATHENA's local check-in self-consistency audit and clearly label the result as engineering/product evidence—not external scientific validation.

This means the software does not stop at a blank “pending” state merely because one source is unavailable; it switches to the closest legitimate analysis while preserving the original research purpose.

## Run

Open `index.html` or serve the folder locally.

## Safety

ATHENA is not a medical device, diagnosis system, injury predictor, or medical clearance tool. Health flags can override performance recommendations and route the user toward appropriate adult/professional help.
