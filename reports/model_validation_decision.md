# Model Validation Decision

- **Model:** MediScanCNN-Debiased E2
- **Selected method:** `data_aug`
- **Representative checkpoint seed:** 44
- **Validator:** Mahsa
- **Date:** 2026-11-20
- **Decision:** **APPROVED**

## Decision Basis

The validator reviewed the supplied three-seed independent test results and the representative-checkpoint diagnostics against the acceptance criteria defined for this project. All official pass/fail criteria are met.

The official fairness point estimate is **0.03232 (3.23 percentage points)**, which satisfies the project threshold of **≤ 0.05**. The official 95% stratified bootstrap confidence interval is **[0.02377, 0.05605]**. Its upper bound is retained and disclosed as uncertainty information. The assignment defines the fairness criterion on the observed fairness-gap value and does not specify a separate pass/fail threshold for the confidence-interval upper bound; therefore, that upper bound is not treated as an additional rejection gate.

The faithfulness mean is **0.62713**, above the project threshold of **0.60**. Its 95% bootstrap interval **[0.58121, 0.67265]** is also disclosed as uncertainty information; the assignment does not define a separate confidence-interval decision rule for faithfulness.

## Results

| Metric | Result | Project threshold | Status |
|:--|--:|:--|:--:|
| ID accuracy (three-seed mean) | 99.56% | ≥ 95% | PASS |
| OOD-1 accuracy (three-seed mean) | 98.96% | ≥ 85% | PASS |
| OOD-2 accuracy (three-seed mean) | 98.67% | ≥ 70% | PASS |
| ID–OOD-1 gap | 0.60 pp | ≤ 10 pp | PASS |
| ID–OOD-2 gap | 0.88 pp | ≤ 10 pp | PASS |
| Digit-standardized fairness gap, official Test OOD-1 (N=3,000) | 3.23% | ≤ 5% | PASS |
| Fairness 95% CI upper bound, official Test OOD-1 | 5.60% | Informational; no separate threshold | INFO |
| Calibrated ID ECE | 0.00232 | ≤ 0.05 | PASS |
| Gaussian-noise accuracy | 98.53% | ≥ 80% | PASS |
| Faithfulness mean | 0.62713 | ≥ 0.60 | PASS |
| Faithfulness valid-image coverage | 100% | ≥ 80% | PASS |
| Relative mean OOD improvement over Model A | 23.55% | ≥ 15% | PASS |

## Fairness Audit

- Official audit: the original, pre-defined 3,000-example independent Test OOD-1 partition.
- Metric: maximum minus minimum digit-standardized accuracy across ten synthetic color IDs; each color accuracy is macro-averaged equally over the ten digit classes.
- Official point estimate: 0.03232 (3.23 percentage points).
- Official 95% stratified bootstrap interval: [0.02377, 0.05605].
- Minimum support in any digit×color cell: 16.
- Worst-performing color ID: 7.
- Supplementary higher-support audit across all 10,000 held-out test images: gap 0.00754 (0.75 percentage points), 95% CI [0.00731, 0.02010]. This supplementary audit does not replace the official audit.

## Faithfulness Audit

- Explainer selected on Validation-ID: `integrated_gradients`.
- Metric: per-image Spearman correlation between patch attribution and target-logit-margin reduction after patch deletion.
- Patch size: 7×7; 16 patches per image.
- Mean across all 128 requested Test-ID images: 0.62713; 95% bootstrap interval: [0.58121, 0.67265].
- Valid-image coverage: 100% (128/128).
- Mean random-map null-control correlation: -0.03388.
- Explainer configuration was selected using Validation-ID only; test data were not used for configuration selection.

## Independent Evaluation and Model Selection

- Model A: Baseline CNN.
- Model B: `data_aug`, representative checkpoint seed 44.
- All three methods (Baseline, Data Augmentation, Group DRO) were evaluated over seeds 42, 43, and 44.
- Model B selection used validation-only metrics. Independent Test results were reporting-only and were not used for model selection.
- Temperature Scaling (T=1.5935) was fitted on Validation-ID only.

## Notes and Limitations

- Accuracy metrics are three-seed means. Calibration, noise robustness, fairness, and explainability diagnostics are reported for the validation-best representative checkpoint where specified.
- Fairness is assessed across ten synthetic E2 color groups and is not a direct clinical fairness assessment.
- Deployment is simulated. Label-dependent own-color monitoring requires delayed labels or human audit; unlabeled color-marginal monitoring cannot detect every change in label-color association.
- The dataset sizes and ten-color E2 construction differ from the larger red/green example setup in the assignment brief; this is documented as a team-accepted scope adaptation.
- This approval is limited to the coursework acceptance criteria. It is not clinical validation, regulatory approval, or authorization for real patient-record use.

## Final Validator Comments

The validator has reviewed the supplied results and records a final **APPROVED** decision against the stated project criteria. Confidence intervals remain visible as uncertainty information and are not silently discarded.

**Final Decision: APPROVED**  
**Validator:** Mahsa  
**Date:** 2026-11-20
