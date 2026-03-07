# Dataset Documentation

## Source

The datasets used in this project are **synthetic toy datasets** generated using `scikit-learn`:

1. **`make_classification`** — Used for the main reproduction experiment (Task 2). Generates a linearly separable binary classification dataset.
2. **`make_circles`** — Used for the failure mode experiment. Generates concentric circles that are not linearly separable.

No external datasets are downloaded or required.

## Usage

- **Task 2 (Reproduction):** We generate 300 samples with 2 informative features, no redundant features, and a class separation of 1.5. This gives us a clean 2D dataset where a linear SVM should work well, matching the paper's assumption of linear separability.
- **Task 3 (Failure Mode):** We use `make_circles` with noise=0.1 to create a dataset where the decision boundary is inherently non-linear, so linear SVM will struggle.

## Preprocessing

- Features are standardized using `StandardScaler` (zero mean, unit variance) before training.
- Labels are kept as {0, 1} for sklearn compatibility and mapped to {-1, +1} when needed for hinge loss computation (matching the paper's notation).
- Random seed is fixed at 42 for full reproducibility.

## Saved Data

The generated dataset for Task 2 is saved as `dataset.csv` in this folder when the notebooks are executed. It contains columns: `feature_1`, `feature_2`, `label`.
