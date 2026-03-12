## Predicting Central Neuropathic Pain from EEG using Feature Selection

This project is a case study on **predicting Central Neuropathic Pain (CNP)** in people with **Spinal Cord Injury (SCI)** using **electroencephalogram (EEG)** data and feature engineering / feature selection techniques.

The core work is implemented in the Jupyter notebook `fs.ipynb`.

---

## Problem overview

- **Goal**: Devise a **feature engineering and feature selection strategy** which, together with a classifier, optimizes prediction accuracy for whether a subject will develop CNP within 6 months.
- **Task type**: Binary classification (will develop pain vs. will not develop pain).
- **Input data**: Preprocessed resting‑state EEG (eyes closed / eyes open).
- **Output metrics**: 
  - Leave‑one‑subject‑out (LOSO) cross‑validation **accuracy**
  - **Sensitivity** (true positive rate)
  - **Specificity** (true negative rate)

---

## Dataset description

The project assumes three CSV files in the project root:

- `data.csv`  
  - Shape: **180 × 432**
  - 180 rows = 18 subjects × 10 repetitions each  
  - 432 columns = 9 features × 48 electrodes
  - Rows are **subject‑major**: rows 0–9 = subject 0, 10–19 = subject 1, etc.
  - Columns are **feature‑type‑major**:  
    - Columns 0–47: alpha band power, eyes closed (48 electrodes)  
    - Remaining columns: similar for other bands / EO / EO/EC ratios.

- `labels.csv`  
  - Length 180  
  - Binary labels: `0` = subject will **not** develop CNP, `1` = subject **will** develop CNP.

- `feature_names.csv`  
  - Single row with 432 strings describing each feature column in `data.csv`.

All three files are loaded and used inside `fs.ipynb`.

---

## Repository contents

- `fs.ipynb` – Main notebook containing:
  - Data loading (`data.csv`, `labels.csv`, `feature_names.csv`)
  - Basic exploratory analysis and visualizations (e.g., histograms, CDFs, scatter plots)
  - Space for implementing:
    - Feature engineering / aggregation over electrodes or bands
    - Feature selection (filter, wrapper, embedded methods)
    - Classifier training and evaluation with LOSO cross‑validation

- `README.md` – This documentation file.

You can extend the notebook with additional modules or scripts as needed.

---

## Setup and requirements

This project targets Python 3.x and standard scientific Python libraries.

Suggested environment (e.g. via `pip` or `conda`):

- `numpy`
- `pandas`
- `matplotlib`
- `scikit-learn`
- `jupyter` or `jupyterlab`

Example using `pip`:

```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

pip install numpy pandas matplotlib scikit-learn jupyter
```

---

## How to run the notebook

1. **Clone or download** this project folder.
2. Ensure `data.csv`, `labels.csv`, and `feature_names.csv` are present in the same directory as `fs.ipynb`.
3. Create and activate a Python environment and install dependencies (see above).
4. Launch Jupyter:

```bash
jupyter notebook
```

5. Open `fs.ipynb` in the browser and run the cells sequentially.

---

## Suggested methodology

The notebook is intended as a sandbox for experimenting with feature strategies. Typical steps:

- **Exploratory data analysis**
  - Visualize distributions of selected features for each class.
  - Explore correlations across electrodes and frequency bands.

- **Feature engineering**
  - Aggregate features over electrodes (e.g., regional averages).
  - Derive new ratios or differences between conditions (EO/EC, band ratios, etc.).
  - Normalize or standardize features per subject or globally.

- **Feature selection**
  - Filter methods: univariate statistical tests, mutual information, etc.
  - Wrapper methods: recursive feature elimination, stepwise selection.
  - Embedded methods: L1‑regularized models, tree‑based feature importances.

- **Classification**
  - Choose a classifier (e.g., logistic regression, SVM, random forest).
  - Implement **leave‑one‑subject‑out cross‑validation**:
    - At each fold, hold out all 10 samples of one subject as test set.
    - Train on remaining subjects.

- **Evaluation**
  - Compute accuracy, sensitivity, and specificity for each fold.
  - Report **mean ± standard deviation** across all 18 folds.

---

## Reproducibility tips

- Fix random seeds where possible (e.g. `numpy`, `scikit-learn`) to make results repeatable.
- Clearly separate **training** and **test** computations inside each LOSO fold:
  - Fit scalers, feature selectors, and models **only on training data**.
  - Apply fitted transformations and models to the held‑out subject.
- Log or save:
  - Selected feature subsets
  - Per‑fold metrics
  - Final summary tables and plots

---

## License and usage

This project is intended for educational and research use as part of a feature selection / machine learning case study on EEG and neuropathic pain prediction. Adapt and extend it as needed for your coursework or experiments.

