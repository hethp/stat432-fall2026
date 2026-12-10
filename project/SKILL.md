---
name: svm-classifier
description: Guide an end-to-end binary SVM classification analysis on a user-supplied tabular dataset (data checks, leakage-safe preprocessing, kernel and hyperparameter tuning by cross-validation, threshold choice, one held-out test evaluation, interpretation, and a short report section). Use only when the user explicitly invokes svm-classifier and names the data, the binary response, and the positive class.
disable-model-invocation: true
---

# svm-classifier (v2.1, STAT 432 final project)

Refined from the Homework 9 version, then revised after one trial application
(v2.0 to v2.1: boundary rule, selection rule, compute budget, and leakage fixes). Work in R (`e1071`, `pROC`) or Python
(`scikit-learn`), whichever the user names; default to R. Every number you
write must come from code output you produced in this run.

## 0. Inputs to confirm before starting

Data file(s), the binary response and its **positive class**, the predictors to
use (default: all other columns), the output format (default: a Quarto section
of at most three pages plus a code appendix), and a random seed (default 432).
If any of these is missing, ask rather than guess.

## 1. Data checks (report each result in one line)

Checks 1-3 and 5 may use the full data. Check 4 decides a transformation, so
run it on the training set only (after Section 2).

1. Response is binary; state the positive-class rate. If it is below 30%,
   treat the data as **imbalanced** (see Sections 4-5).
2. Missing values: count per column. Remove or impute; imputation must be
   fitted inside CV folds like any other preprocessing.
3. **Exact duplicate rows** (all predictors and the response): count them, and
   also count rows duplicated on the predictors alone with conflicting labels.
   Drop exact duplicates before splitting (or keep all copies in the same
   fold); otherwise copies in training and validation folds inflate CV
   performance.
4. Predictor types: one-hot encode categorical predictors (drop one level;
   the 0/1 columns are centered and scaled like the others).
   Flag predictors with strong right skew (skewness > 1 and all values > 0) as
   candidates for a log transform.
5. Size: flag n > 20,000 (RBF tuning becomes slow; subsample for tuning only)
   and p > n (prefer the linear kernel).

## 2. Splits (fix these once; never change them after seeing results)

- Hold out a **stratified 20% test set** (stratify by the response, and also by
  any important grouping variable). Do not touch it until Section 6.
- On the training set, create **one** set of 5 stratified folds with the fixed
  seed. Every kernel and every hyperparameter value uses these same folds.

## 3. Preprocessing (inside every fold)

Write a `fit_prep(train)` / `apply_prep(prep, new)` pair: log-transform the
flagged skewed predictors, then center and scale using means and SDs from the
**fitting part of the fold only**. Call the SVM with `scale = FALSE` (R) or put
the scaler in a `Pipeline` (Python) so that the SVM does not rescale again.
Never standardize the full dataset before splitting.

## 4. Candidates and tuning

- **Linear** kernel: C in {2^-5, 2^-3, ..., 2^5}.
- **RBF** kernel: C in {2^-1, 2^1, ..., 2^7} x gamma in {2^-9, 2^-7, ..., 2^-1}.
- Tuning criterion: mean out-of-fold **AUC** if imbalanced, otherwise
  misclassification error. Record the mean and the standard error
  (SD across folds / sqrt(5)) for every candidate.
- Get probabilities with Platt scaling (`probability = TRUE` in e1071;
  `probability=True` or `CalibratedClassifierCV` in scikit-learn). Platt
  scaling uses an internal random split: set the seed immediately before every
  fit so that results are reproducible.
- **Compute budget.** Cache the fold-level results of every candidate to disk
  as it finishes, so that a re-run or a grid extension only fits new
  candidates. Time one candidate first; if the full grid would take more than
  about 20 minutes, coarsen the grid (steps of 2^3) before starting. Record
  solver warnings (e.g., "reaching max number of iterations") per candidate.
- **Boundary check (on the best-mean candidate of each kernel).** If its C or
  gamma is the smallest or largest value in the grid, extend the grid by two
  steps in that direction and re-run the new candidates. Stop after **at most
  two extensions**, or earlier if the edge candidate is within one SE of the
  best interior candidate: then the CV surface is flat in that direction and
  further extension only chases noise. State in the report what happened.
- **Selection.** Among candidates that are interior to the final grid and fit
  without solver warnings, choose the best mean CV score. If the best linear
  candidate is within one SE of it, choose the linear kernel instead (simpler
  and interpretable). Do not order RBF candidates by gamma or C for a
  one-SE rule: on a flat surface that rule always selects the smallest gamma
  on the grid, where fits are near-linear, slow, and numerically unstable.
  Report how many candidates are within one SE of the best; if it is more
  than a quarter of the grid, say that the CV surface is flat and the
  exact choice matters little.

## 5. Classification threshold

For imbalanced data, the default threshold of 0.5 usually misses most
positives. Pool the out-of-fold probabilities of the selected model on the
training set and choose the threshold that maximizes Youden's J
(sensitivity + specificity - 1). Use this threshold unchanged on the test set.
Never choose the threshold with test data.

## 6. Final fit and single test evaluation

Refit the selected configuration on the whole training set (preprocessing
re-estimated on the whole training set), predict the test set once, and
report AUC, sensitivity, specificity, balanced accuracy, precision, and
accuracy at the CV-chosen threshold.

**Baselines (always report next to the SVM):**
(a) the majority-class rule (accuracy only; leave other cells blank), and
(b) a logistic regression on the single predictor with the largest absolute
Pearson correlation with the 0/1 response in the training set, using the same
folds for its out-of-fold predictions and the same Youden rule for its
threshold. If the SVM beats (b) by less
than 0.02 AUC, say plainly that the extra predictors add little.

## 7. Interpretation

- Do not report linear-kernel weights for an RBF model. For any kernel, use
  **permutation importance on the test set**: the drop in test AUC when one
  raw predictor is shuffled before preprocessing (a categorical predictor is
  shuffled as one column; average 10 shuffles, fixed seed). Show the top 8.
- Check the importance ranking against the correlation matrix. When the
  selected model is near-linear with large C, strongly correlated predictors
  can receive large offsetting weights, so one of them (e.g., the one that is
  nearly a function of the others) can get inflated importance. Say so, and
  compare with each predictor's marginal correlation with the response.
- If the selected gamma is small, note that the RBF boundary is close to
  linear, and compare it with the best linear-kernel CV score.
- Describe associations, not causes; mention correlated predictors that share
  importance.

## 8. Report artifacts

- **Table 1** (tuning): kernel, selected C, gamma, CV score (mean +/- SE),
  and the best score of the other kernel.
- **Figure 1** (tuning): CV score against log2(C), one line per gamma (RBF)
  plus the linear kernel, with +/-1 SE bars.
- **Table 2** (test): SVM and both baselines, all metrics from Section 6.
- **Figure 2**: test ROC curves for the SVM and baseline (b), each with its
  own CV-chosen threshold marked.
- **Figure 3**: permutation importance bar chart.
- Text: data checks (one paragraph), design (one paragraph), results and
  interpretation (two paragraphs), limitations (2-3 bullets).
- Suppress code in the report section; put the full code in an appendix.

## 9. Self-check before finishing

Confirm and list: (1) the test set was used only in Sections 6-7 (Section 1
checks on the full data do not count, except the skew check, which must use
training data); (2) all preprocessing was fitted inside folds; (3) the
selected hyperparameters are interior to the final grid, or the boundary
check stopped because the surface was flat (state which); (4) every number in the text matches code output (re-read
each one against the printed output); (5) the threshold came from out-of-fold
training predictions. Report any item that fails instead of hiding it.
