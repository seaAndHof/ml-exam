# Income Classification — Adult (Census Income)

Machine Learning mini-project (PBSW, SEA, Spring 2026).

Binary classification: predict whether a person earns more than \$50K per year,
comparing two model architectures (Random Forest and Histogram-Based Gradient
Boosting) with cross-validated fine-tuning.

## Contents

- `solution.ipynb` — the full solution: data loading, preparation, baseline
  models, fine-tuning with grid search, and comparison.

## Requirements

- Python 3.10+
- `scikit-learn`, `pandas`, `jupyter`

Install them with:

```
pip install scikit-learn pandas jupyter
```

## How to run

```
jupyter notebook solution.ipynb
```

Then run all cells (*Kernel → Restart & Run All*). The Adult dataset is downloaded
automatically from OpenML — no manual download is needed. The notebook runs in
about one minute on a normal laptop.
