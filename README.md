# Convex Optimization 

This project contains two CVXPY implementations:

1. **Soft-margin linear SVM (primal QP):** solve the primal problem in CVXPY, verify feasibility, compare weights/bias/predictions with `sklearn.svm.SVC(kernel="linear")`, and examine the effect of `C`.
2. **Markowitz mean–variance portfolio:** solve a long-only, fully invested minimum-variance problem subject to a target return, then examine the risk–return trade-off.

## Files

- `Convex_Optimization_Tasks_2_3.ipynb` — complete explanations, formulations, implementations, checks, tables, and figures.
- `requirements.txt` — Python dependencies.

## Run

```bash
python -m venv .venv
# Activate the environment:
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebook and choose **Kernel → Restart Kernel and Run All Cells**.

## Reproducibility and scope

- The SVM uses the Wisconsin Diagnostic Breast Cancer dataset bundled with scikit-learn, a fixed train/test split, and a scaler fitted on training data only.
- Two SVM features are used so the separating line and margins can be visualised directly in 2D. The mathematical model itself supports any feature dimension.
- The portfolio inputs are clearly labelled synthetic monthly expected returns and covariance values. They illustrate the optimisation method and are not market estimates or investment recommendations.



