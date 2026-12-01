# econ5200-lab17-classification
# ECON 5200 Lab 17: Classification

## Objective
I examined why a model can accurately rank borrowers by default risk while producing inaccurate default probabilities, and how this affects lending decisions.

## Methodology
- Simulated 8,000 loans and trained logistic regression and random forest models.
- Compared model performance using AUC and Brier scores.
- Examined how balancing the training data affects predicted probabilities.
- Used Platt scaling and isotonic regression to improve calibration.
- Compared the financial costs of different classification thresholds.
- Implemented a function to calculate expected calibration error (ECE).

## Key Findings
- Logistic regression achieved an AUC of 0.8389, compared with 0.8232 for the random forest.
- Balancing the training data increased the forest's average predicted default probability to 38.8%, despite an actual default rate of 13.3%.
- Platt scaling reduced the balanced forest's Brier score from 0.1710 to approximately 0.0930.
- At the standard threshold, the uncalibrated model cost 791.7 per 1,000 decisions, compared with 508.3 after calibration.
- Expected calibration error fell from approximately 0.2613 to 0.0242 after calibration.

## Conclusion
A model can rank borrowers accurately without providing reliable default probabilities. Calibration matters because banks use these probabilities to make lending decisions. An uncalibrated model can lead to unnecessary loan rejections and higher costs.
