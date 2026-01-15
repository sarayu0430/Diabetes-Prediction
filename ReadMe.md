# Diabetes Prediction

This repository contains a Jupyter notebook that trains and evaluates a binary classifier for predicting diabetes using the included `diabetes.csv` dataset.

**Contents**

- `diabetes.csv` — tabular dataset used by the notebook.
- `model.ipynb` — Jupyter notebook with data exploration, preprocessing, model training, and evaluation.

**Requirements**

- Python 3.8 or newer
- Recommended packages: `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyter`

If you'd like a reproducible environment, create a `requirements.txt` and install with `pip install -r requirements.txt`.

**Quick setup (Windows)**

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

2. Install dependencies (example):

```powershell
pip install pandas scikit-learn matplotlib seaborn jupyter
```

3. Start Jupyter and open the notebook:

```powershell
jupyter notebook model.ipynb
```

On macOS/Linux, replace the activation step with `source .venv/bin/activate`.

**Usage**

- Open `model.ipynb` and run the cells sequentially. The notebook contains EDA, preprocessing, model training, evaluation, and example inference steps.
- The notebook is self-contained and annotated so you can reproduce the experiments interactively.

