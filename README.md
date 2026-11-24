# MediScan E2 — Final Project Handoff

**Final validation:** APPROVED  
**Independent validator:** Mahsa  
**Date:** 2026-11-20

## Main deliverables

- `project3.ipynb` — Jupyter notebook with model/data pipeline and final validator logic.
- `assignment/پروژه عملی هفته چهارم.pdf` — original assignment brief.
- `mediscan_e2_full_run_from_scratch_v4_outputs/` — complete project outputs, checkpoints, data snapshots, figures, source module, reports, and logs.
- `final_deliverables/report.docx` and `final_deliverables/report.pdf` — final technical report.
- `final_deliverables/presentation.pptx` — 10-slide presentation for a 10-minute oral review.
- `final_deliverables/model_validation_decision_APPROVED.md` — validator decision record.

## Reproduction

The notebook uses seeds 42, 43, and 44 and compares Baseline, balanced Data Augmentation, and Group DRO. Running all notebook cells from scratch retrains all nine method/seed combinations and regenerates derived outputs. Do not run all cells merely to inspect the final report; the supplied checkpoints and outputs are already included.

## Final decision logic

The official fairness criterion is applied to the observed digit-standardized fairness-gap point estimate (≤ 5 percentage points). The official point estimate is 3.23 percentage points and passes. The 95% bootstrap interval [2.38, 5.60] percentage points is retained as uncertainty information. The assignment does not specify a separate confidence-interval upper-bound pass/fail threshold. The final independent validator decision is APPROVED against the project rubric.

## Scope and safety limitations

E2 is a synthetic ten-color Colored MNIST stress test. It uses 43,000 train, 7,000 validation, 10,000 independent test, and 10,000 deployment examples. This differs from the larger red/green example configuration in the original assignment brief; the deviation is documented in the report and datasheet. The benchmark is not clinical validation and is not for diagnosis, patient identification, or real hospital deployment.

## Data versioning

DVC is initialized and versions v1.0, v1.1, and v1.2 are tracked locally. No DVC remote storage is configured.
