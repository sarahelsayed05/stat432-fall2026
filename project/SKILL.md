---
name: svm-classification-analysis
description: Conduct reproducible support vector machine classification analyses with justified statistical decisions, adaptive hyperparameter tuning, leakage-safe validation, and verified interpretation across datasets.
---

# Support Vector Machine Classification Analysis


Developed from the svm-one-page skill introduced in Homework 9.

## Objective

Conduct a statistically justified SVM classification analysis rather than simply maximizing predictive performance.

The workflow must adapt to the dataset, research question, prediction setting, and available computational resources. Every major analytical decision should be supported by evidence or statistical reasoning.

## 1. Understand the Prediction Problem

Before fitting a model:

- Identify the research question, unit of observation, response variable, and intended prediction time.
- Examine sample size, missingness, duplicate observations, predictor distributions, and class balance.
- Determine whether the response is binary or multiclass.
- Identify continuous, ordinal, binary, and nominal categorical predictors.
- Investigate unusual values before treating them as errors or missing observations.
- Explain whether SVM is an appropriate method for the problem.

Do not assume that numerically encoded variables are quantitative.

## 2. Prevent Data Leakage

Determine whether each predictor would be available when a prediction is intended to occur.

Exclude:

- Variables directly derived from the response.
- Information collected after the intended prediction time.
- Identifiers that introduce artificial predictive relationships.
- Variables whose measurement process reveals the outcome.

When predictor availability is uncertain, explain the uncertainty and consider a conservative exclusion.

Distinguish genuine prospective prediction from retrospective identification of an existing outcome.

## 3. Establish a Validation Strategy

Reserve a held-out test dataset before model development when the sample size permits.

- Use stratified splitting for independent classification observations.
- Use group-based or temporal splitting when observations are dependent or time ordered.
- Use nested cross-validation when a separate holdout is impractical.
- Document random seeds and the number of observations in each subset.

When comparing models or feature sets, use identical training observations, testing observations, and validation folds.

Do not use test performance to select predictors, kernels, hyperparameters, or classification thresholds.

## 4. Construct Leakage-Safe Preprocessing

Build preprocessing and model fitting into a single pipeline.

- Standardize quantitative predictors.
- One-hot encode nominal categorical predictors.
- Retain binary predictors when appropriate.
- Treat ordinal predictors according to their actual measurement meaning.
- Handle missing values and previously unseen categories when necessary.

Estimate all preprocessing parameters using only the fitting observations within each cross-validation fold.

Document the original predictor count and any increase in dimensionality caused by encoding.

## 5. Select Appropriate Evaluation Metrics

Choose the primary model selection metric before fitting candidate models.

Possible objectives include:

- Misclassification rate for general classification performance.
- ROC-AUC for discrimination across thresholds.
- Sensitivity when false negatives are particularly costly.
- Precision when false positives are particularly costly.
- F1-score or balanced accuracy when class imbalance is important.

Explain why the selected metric addresses the research question.

For binary classification, explicitly identify the positive class.

Include a simple reference classifier. Do not rely on accuracy alone when the classes are imbalanced.

## 6. Construct Candidate SVM Models

Include a linear SVM as a reference model.

Consider additional kernels according to the characteristics of the prediction problem:

- Polynomial kernels for plausible smooth nonlinear relationships and interactions.
- RBF kernels for more flexible nonlinear decision boundaries.

Explain the reasons for including or excluding each kernel.

Tune C for every kernel. Tune degree for polynomial kernels and gamma for RBF kernels.

Document all fixed kernel settings.

Avoid unnecessarily large hyperparameter grids.

## 7. Adaptive Hyperparameter Tuning

Use common cross-validation folds to compare candidate configurations.

For each configuration, record:

- Mean validation performance.
- Standard deviation across folds.
- Approximate standard error.
- Hyperparameter settings.
- Fitting warnings or failures.

Examine tuning curves or heatmaps to understand how model complexity influences validation performance.

If the best parameter occurs at a search boundary, investigate additional values when computationally reasonable.

Stop refinement when:

- The preferred configuration is adequately surrounded by evaluated alternatives.
- Further changes produce negligible improvement.
- Additional computation is not justified by the research objective.

Document the reason for stopping.

## 8. Model Selection and Complexity

Specify the model selection rule before final test evaluation.

Two acceptable approaches are:

1. Select the configuration with the best mean validation performance.
2. Apply the one-standard-error rule to prefer a simpler configuration with comparable validation performance.

When maximum validation performance is the primary selection rule, the one-standard-error rule may still be used as an additional complexity diagnostic.

Do not switch selection rules after examining test performance.

Discuss the bias-variance tradeoff and whether additional kernel flexibility provides meaningful improvement.

Small differences in cross-validation performance should not automatically be interpreted as statistically significant.

## 9. Final Model Fitting and Evaluation

Refit the selected preprocessing and SVM pipeline using all training observations.

Evaluate the finalized model on the reserved test dataset.

For binary classification, report:

- ROC-AUC.
- Accuracy.
- Misclassification rate.
- Sensitivity.
- Specificity.
- Precision.
- F1-score.
- Confusion matrix.
- Support-vector counts by class.
- Total support-vector count.
- Fitting warnings.

Use decision function scores for ROC-AUC when probability estimates are unavailable.

Do not interpret raw SVM decision scores as probabilities.

For multiclass classification, use appropriate metrics and document the averaging method.

If an alternative classification threshold is required, determine it using training or validation data only.

## 10. Controlled Comparisons

When the research question involves alternative feature sets, apply the same validation strategy and comparable tuning procedures to each feature set.

Quantify the change in predictive performance associated with additional or alternative information.

Distinguish improvement attributable to predictor availability from improvement attributable to model complexity.

Do not interpret predictive improvements as causal effects.

## 11. Visualization and Reporting

Provide concise visual evidence supporting the analytical decisions:

- A table of leading hyperparameter configurations.
- Tuning curves or heatmaps.
- ROC curves when appropriate.
- Confusion matrices.
- Comparative performance tables.

Use consistent colors, informative titles, and clearly labeled axes.

Identify whether reported variability represents standard deviations, standard errors, or confidence intervals.

Do not present approximate cross-validation standard errors as formal confidence intervals.

Place extensive code and secondary results in supplementary materials.

## 12. Interpret the Results

Explain:

- Whether nonlinear kernels improve performance relative to the linear baseline.
- How regularization and kernel parameters influence model complexity.
- Whether differences between configurations are practically meaningful.
- How class imbalance affects evaluation.
- The consequences of false positives and false negatives.
- Potential limitations involving scaling, dimensionality, correlated predictors, and generalizability.

When sensitive demographic predictors are included, discuss potential fairness concerns without assuming that predictive importance establishes fairness or causation.

Connect the findings directly to the original research question.

## 13. Mandatory Verification

Before accepting the analysis, perform and report the following checks:

- Training and testing observations do not overlap.
- All required predictors are included exactly once.
- Outcome-derived and unavailable future information are excluded.
- Identical validation folds are used for controlled comparisons.
- Preprocessing is fitted independently inside each fold.
- Hyperparameters are selected without test data.
- Reported metrics agree with the confusion matrix.
- Support-vector counts do not exceed the training sample size.
- Reported results are generated from executed code.
- Random seeds and software versions are documented.

When reproducing an existing analysis, independently calculate the results before comparing them with reference values.

Investigate discrepancies rather than forcing results to match.

## 14. Completion and Revision

Provide reproducible code, statistical outputs, interpretation, and a verification summary.

Document:

- Which instructions were successfully followed.
- Any deviations from the workflow.
- Why those deviations were necessary.
- Any errors discovered during verification.
- Corrections made to the analysis or skill.

Never fabricate numerical results or claim that unexecuted verification checks have passed.

Distinguish completed analysis from unresolved limitations.