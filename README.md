# Machine Learning Practical Labs

A collaborative university coursework repository for the **Machine Learning** practical track. The project covers the full introductory machine learning workflow — data cleaning, exploratory analysis, feature engineering, and model building — across both **regression** and **classification** problems.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data-150458?logo=pandas&logoColor=white)
![Labs](https://img.shields.io/badge/labs-1%20%E2%80%93%205-success)
![License](https://img.shields.io/badge/use-coursework-lightgrey)

---

## Overview

This repository is maintained by a six-member team as part of the Machine Learning practical course. Each lab applies the concepts covered in the lectures — learning paradigms, preprocessing, feature scaling, and supervised learning — to real-world datasets.

The work is organized by lab, with each notebook documenting its own problem statement, dataset, methodology, and evaluation. Labs 01–03 focus on regression; Labs 04–05 move into classification.

> **Progression at a glance** — the labs build on each other, from raw data cleaning through regression to classification and model tuning. Section notebooks follow the lecture datasets; team notebooks in Labs 01–03 use the Breast Cancer Wisconsin dataset (`data.csv`) to practice the same techniques.

```mermaid
flowchart LR
    A["Lab 01<br/>Data Preprocessing<br/><i>Titanic / Breast Cancer</i>"] --> B["Lab 02<br/>Simple Linear Regression<br/><i>Housing / Breast Cancer</i>"]
    B --> C["Lab 03<br/>Multiple &amp; Polynomial<br/>Regression<br/><i>Housing / Breast Cancer</i>"]
    C --> D["Lab 04<br/>Logistic Regression<br/><i>Breast Cancer</i>"]
    D --> E["Lab 05<br/>Decision Trees &amp; Ensembles<br/><i>Car Evaluation</i>"]
```

## Course Information

| | |
|---|---|
| **Course** | Machine Learning |
| **Instructor** | Dr. Marwa Mamdouh |
| **Program** | Third Year — First Semester |
| **Credit Hours** | 3 |
| **Type** | University practical (labs) |

## Repository Structure

Team work is organized so each notebook lives in its own folder with the dataset it uses.

```
ML-Project/
├── Lab01/
│   ├── Lab 1.ipynb                              # Section: data preprocessing (Titanic)
│   ├── Titanic.csv
│   └── team/
│       └── preprocessing/
│           ├── preprocessing.ipynb              # Team: preprocessing (Breast Cancer Wisconsin)
│           └── data.csv
├── Lab02/
│   ├── lab2-HOUSEPRICE_LinearRegression.ipynb   # Section: linear regression (King County)
│   ├── kc_house_data.csv
│   └── team/
│       ├── USA_Housing/
│       │   ├── USA_Housing_LinearRegression.ipynb   # Team: linear regression (USA Housing)
│       │   └── USA_Housing.csv
│       ├── breast_cancer_preprocessing/
│       │   ├── pre_processing.ipynb             # Team: preprocessing & EDA (Breast Cancer Wisconsin)
│       │   └── data.csv
│       └── breast_cancer_linear_regression/
│           ├── linear_regression.ipynb          # Team: simple linear regression (Breast Cancer Wisconsin)
│           └── data.csv
├── Lab03/
│   ├── HOUSEPRICE_multiple_Regeression.ipynb    # Section: multiple linear regression (King County)
│   ├── Polynomial_Regression2.ipynb             # Section: polynomial regression (Insurance)
│   ├── kc_house_data.csv
│   ├── insurance.csv
│   └── team/
│       ├── multiple_linear_regression/
│       │   ├── multi_features.ipynb             # Team: multiple linear regression (Breast Cancer Wisconsin)
│       │   └── data.csv
│       └── polynomial_regression/
│           ├── Polynomial.ipynb                 # Team: polynomial regression (Breast Cancer Wisconsin)
│           └── data.csv
├── Lab04/
│   ├── Logistic Regression.ipynb                # Binary classification (Breast Cancer Wisconsin)
│   └── data.csv
├── Lab05/
│   ├── decision_tree_classifier_tutorial.ipynb  # Decision trees, ensembles, and tuning
│   └── car_evaluation.csv
├── requirements.txt
└── README.md
```

## Labs

### Lab 01 — Data Preprocessing

- **Section notebook (`Lab 1.ipynb`)** — preprocessing on the Titanic dataset (as covered in the section): median/mode imputation, dropping `Cabin`, one-hot encoding, train/test split, and scaling.
- **Team notebook (`team/preprocessing.ipynb`)** — the same preprocessing workflow applied to `data.csv` (Breast Cancer Wisconsin, 569 rows × 33 columns). **Task:** clean unused columns (`id`, `Unnamed: 32`), check missing/duplicate values, encode `diagnosis` (`M → 0`, `B → 1`), split into train/test sets, and scale features with `StandardScaler`.

### Lab 02 — Simple Linear Regression

- **Section notebook (`lab2-HOUSEPRICE_LinearRegression.ipynb`)** — simple linear regression on King County house sales (section material).

**Team notebooks (`team/`):**

| Folder / Notebook | Dataset | Task |
|---|---|---|
| `USA_Housing/USA_Housing_LinearRegression.ipynb` | `USA_Housing.csv` | Simple linear regression (original team work, kept as-is) |
| `breast_cancer_preprocessing/pre_processing.ipynb` | `data.csv` (Breast Cancer Wisconsin) | Preprocessing and EDA (inspection, cleaning, encoding, distributions, scatter plots) |
| `breast_cancer_linear_regression/linear_regression.ipynb` | `data.csv` (Breast Cancer Wisconsin) | Simple linear regression (`radius_mean → area_mean`) with EDA, split, model, MAE/MSE/RMSE, R² |

The team notebooks follow the same lab workflow taught in section: load/inspect, clean, EDA, train/test split, `LinearRegression`, and evaluation (MAE/MSE/RMSE/R²).

### Lab 03 — Multiple & Polynomial Regression

- **Section notebooks** — the lecture material: `HOUSEPRICE_multiple_Regeression.ipynb` (King County multiple regression) and `Polynomial_Regression2.ipynb` (insurance polynomial regression).

**Team notebooks (`team/`, using `data.csv` — Breast Cancer Wisconsin):**

| Folder / Notebook | Approach | Features / Target |
|---|---|---|
| `multiple_linear_regression/multi_features.ipynb` | Multiple linear regression | `radius_mean`, `texture_mean`, `perimeter_mean` → `area_mean` |
| `polynomial_regression/Polynomial.ipynb` | Polynomial regression (degree 3) | `radius_mean`, `texture_mean`, `perimeter_mean`, `smoothness_mean` → `area_mean` |

- **Multiple regression:** load/select features, train/test split, fit `LinearRegression`, inspect coefficients, compare actual vs. predicted, evaluate with MSE/R².
- **Polynomial regression:** select features, train/test split, scale with `StandardScaler`, expand with `PolynomialFeatures`, fit `LinearRegression`, evaluate with MAE and R².

> **Why `area_mean` as a regression target?** The session taught regression (predicting a continuous value). Using `area_mean` keeps the task as regression while practicing on the same breast cancer dataset used in Lab 04.

### Lab 04 — Logistic Regression (Breast Cancer Diagnosis)

An introduction to **binary classification** using the Breast Cancer Wisconsin dataset (`data.csv`, 569 rows × 33 columns).

- Target: `diagnosis`, mapped `M → 0` (malignant) and `B → 1` (benign)
- Feature: `radius_mean` (single predictor) — the notebook also inspects nulls and duplicates during EDA
- Stratified 75/25 split (`random_state=42`): 426 training and 143 test samples
- Fits `LogisticRegression`, inspects the learned decision boundary, and evaluates with accuracy, confusion matrix, and classification report
- Visualizes the sigmoid probability curve with the 0.5 threshold and boundary line
- Demonstrates inference on a new measurement (`radius_mean = 14.5` → benign, probability 0.550)

| Result | Value |
|---|---|
| Weight (w) / bias (b) | −1.029 / 15.125 |
| Decision boundary (`radius_mean`) | 14.70 |
| Test accuracy | 0.8601 |
| Confusion matrix | `[[42, 11], [9, 81]]` |
| F1 (malignant / benign) | 0.81 / 0.89 |

> **Note:** The `diagnosis` mapping (0 = malignant, 1 = benign) means `predict_proba[:, 1]` is the probability of *benign*. The plot legend in the notebook currently labels this curve as `P(malignant | x)`; adjust the label if you present the figure.

### Lab 05 — Decision Trees & Ensemble Methods (Car Evaluation)

The most extensive lab: an end-to-end classification study on the Car Evaluation dataset (`car_evaluation.csv`, 1,728 rows × 7 columns), adapted from a Kaggle tutorial.

**Dataset and preparation**

- Features: `buying`, `maint`, `doors`, `persons`, `lug_boot`, `safety`; target: `class`
- Target distribution is imbalanced: `unacc` 1,210, `acc` 384, `good` 69, `vgood` 65; no missing values
- 80/20 split (`random_state=42`): 1,382 training and 346 test rows
- Ordinal encoding with `category_encoders.OrdinalEncoder`
- SMOTE oversampling explored to balance the training classes (975 samples per class)

**Modeling and tuning**

- Two baseline `DecisionTreeClassifier` models (`gini` and `entropy`, both `max_depth=3`) with tree visualizations via Graphviz
- `GridSearchCV` over 126 decision-tree configurations (5-fold CV)
- Additional tuned baselines: `LogisticRegression` (24 configurations) and `RandomForestClassifier` (216 configurations)
- Confusion matrices, classification reports, and a multi-class ROC/AUC plot for model comparison

| Model | Best parameters (tuned models) | CV accuracy | Test accuracy |
|---|---|---:|---:|
| Decision tree — Gini (`max_depth=3`) | — | — | 0.8179 |
| Decision tree — Entropy (`max_depth=3`) | — | — | 0.8179 |
| Decision tree — tuned | `entropy`, `max_depth=8`, `min_samples_split=10` | 0.9262 | **0.9422** |
| Logistic regression — tuned | `C=1`, `penalty=l2`, `solver=saga` | 0.7721 | 0.7543 |
| Random forest — tuned | `entropy`, `max_depth=20`, `n_estimators=200` | 0.9667 | **0.9682** |

The tuned decision tree trains at 0.9327 vs. 0.9422 on test data, so it shows no sign of overfitting. The tuned random forest reaches 0.9682 on test but 1.0 on train, indicating it memorizes the training set.

> **Note:** SMOTE-resampled arrays are computed but the reported models are fitted on the original training split. Re-running the comparison with `X_train_resampled` / `y_train_resampled` would make the balancing step effective.

### Lab 06 — Naive Bayes and K-Nearest Neighbors

[Open the Lab 06 notebook](Lab06/Naive%20Bayes%20and%20KNN.ipynb) and run all cells. It reads `Lab04/data.csv`, compares Gaussian Naive Bayes and scaled KNN on a shared test split, and uses five-fold cross-validation on the training split to select the number of neighbors.

## Models & Metrics

### Regression (team, Breast Cancer Wisconsin)

| Model | Lab | Dataset (rows) | Target / Notes |
|---|---|---|---|
| Simple Linear Regression | 02 (team) | Breast Cancer (569) | `radius_mean` → `area_mean` (R² ≈ 0.977 test) |
| Multiple Linear Regression | 03 (team) | Breast Cancer (569) | 3 features → `area_mean` (R² ≈ 0.977 test) |
| Polynomial Regression (deg. 3) | 03 (team) | Breast Cancer (569) | 4 features → `area_mean` (R² ≈ 0.998 test) |

### Classification

| Model | Lab | Dataset (rows) | Test accuracy | Macro F1 |
|---|---|---|---|---|
| Logistic Regression (single feature) | 04 | Breast Cancer (569) | 0.8601 | 0.85 |
| Decision Tree — tuned | 05 | Car Evaluation (1,728) | 0.9422 | 0.7791 |
| Random Forest — tuned | 05 | Car Evaluation (1,728) | 0.9682 | 0.9024 |
| Logistic Regression — tuned | 05 | Car Evaluation (1,728) | 0.7543 | — |

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| pandas / NumPy | Data manipulation and numerics |
| Matplotlib / seaborn | Visualization and EDA |
| scikit-learn | Preprocessing, splitting, models, and grid search |
| category_encoders | Ordinal encoding of categorical features |
| imbalanced-learn | SMOTE oversampling for imbalanced classes |
| Graphviz | Rendering decision-tree diagrams |
| Jupyter Notebook | Experimentation and reporting |

Dependencies are pinned in [`requirements.txt`](requirements.txt).

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/asaerxd6767/ML-Project.git
cd ML-Project

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook
```

Then open any notebook under `Lab01/` through `Lab05/`. Datasets are stored alongside their notebooks, so run cells from the notebook's own directory (or update the file paths) to load the CSVs.

> **Reproducibility notes**
> - `Lab04/Logistic Regression.ipynb` reads its CSV from a machine-specific absolute path (`C:\Users\LOQ\Downloads\archive (3)\data.csv`). Change it to `pd.read_csv("data.csv")` to use the repository copy.
- Team notebooks in Labs 01–03 use the same `data.csv` (Breast Cancer Wisconsin) as Lab 04. Each team notebook includes a short dataset/task definition at the top and keeps the technique taught in that lab. Section notebooks are kept as delivered in the lecture/section.
> - `Lab05/decision_tree_classifier_tutorial.ipynb` contains Google Colab mount/`cd` cells and in-notebook `!pip install` calls. Skip those cells locally (or guard them) and rely on `requirements.txt`.
> - Rendering the tree diagrams in Lab 05 requires the Graphviz **system** executable (`dot`) in addition to the Python package.

## Evaluation

Models are assessed with standard metrics appropriate to each task:

**Regression (Labs 02–03)**

- **MAE** — mean absolute error
- **MSE / RMSE** — mean squared error and its square root
- **R² score** — proportion of variance explained, reported for train and test sets

**Classification (Labs 04–05)**

- **Accuracy** — proportion of correct predictions
- **Confusion matrix** — breakdown of true/false positives and negatives
- **Precision / Recall / F1** — per-class performance, plus macro and weighted averages
- **ROC / AUC** — multi-class discrimination, plotted with a one-vs-rest strategy

---

## Collaborators

This project was designed, implemented, and reviewed by a team of six contributors. The contributions below reflect shared ownership across the different lab workstreams rather than individual ranking.

| Member | GitHub | Focus |
|---|---|---|
| **Asser Mohammed** | [@asaerxd6767](https://github.com/asaerxd6767) | Repository setup, Lab 02 house-price notebooks, Lab 03 modeling, version control |
| **Habiba Mahmoud** | [@habibamahmoud13](https://github.com/habibamahmoud13) | Dataset sourcing and preprocessing |
| **Mostafa Aiman** | [@mostafaelwazzany](https://github.com/mostafaelwazzany) | Exploratory data analysis and visualization |
| **Sara Ahmed** | [@Sarsoour](https://github.com/Sarsoour) | Lab 03 modeling and preprocessing |
| **Akaber Ahmed** | [@ahmedakaber](https://github.com/ahmedakaber6-coder) | Data cleaning and documentation |
| **Steven Mounir** | — | Model evaluation and reporting |


---

### Commit History

The project’s commit history is summarized below by contributor, linked GitHub profile, and total number of commits recorded in the repository.

| Contributor | GitHub Profile | Number of Commits |
|---|---|---:|
| <img src="https://github.com/mostafaelwazzany.png" width="80" alt="Mostafa Aiman's GitHub avatar" /> | [@mostafaelwazzany](https://github.com/mostafaelwazzany) | ![Mostafa's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Amostafaelwazzany&query=%24.total_count&label=commits) |
| <img src="https://github.com/habibamahmoud13.png" width="80" alt="Habiba Mahmoud's GitHub avatar" /> | [@habibamahmoud13](https://github.com/habibamahmoud13) | ![Habiba's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Ahabibamahmoud13&query=%24.total_count&label=commits) |
| <img src="https://github.com/asaerxd6767.png" width="80" alt="Asser Mohammed's GitHub avatar" /> | [@asaerxd6767](https://github.com/asaerxd6767) | ![Asser's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Aasaerxd6767&query=%24.total_count&label=commits) |
| <img src="https://github.com/Sarsoour.png" width="80" alt="Sara Ahmed's GitHub avatar" /> | [@Sarsoour](https://github.com/Sarsoour) | ![Sara's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253ASarsoour&query=%24.total_count&label=commits) |
| <img src="https://github.com/ahmedakaber6-coder.png" width="80" alt="Akaber ahmed's GitHub avatar" /> | [@ahmedakaber6-coder](https://github.com/ahmedakaber6-coder) | ![Mostafa's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253ahmedakaber6-coder&query=%24.total_count&label=commits) |
| **Steven Mounir** | — | No linked GitHub profile to attribute commits |

*Coursework repository for the Machine Learning practical track.*
