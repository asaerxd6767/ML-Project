# Machine Learning Practical Labs

A collaborative university coursework repository for the **Machine Learning** practical track. The project covers the full introductory machine learning workflow — data cleaning, exploratory analysis, feature engineering, and model building — across both **regression** and **classification** problems.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data-150458?logo=pandas&logoColor=white)
![Labs](https://img.shields.io/badge/labs-01%20%E2%80%93%2007-success)
![License](https://img.shields.io/badge/use-coursework-lightgrey)

---

## Overview

This repository is maintained by a six-member team as part of the Machine Learning practical course. Each lab applies the concepts covered in the lectures — learning paradigms, preprocessing, feature scaling, and supervised learning — to real-world datasets.

The work is split into two parallel tracks:

- **`section/`** — the notebooks delivered in the section (Labs 01–07), kept with their original lecture datasets: Titanic, King County housing, insurance, Iris, Car Evaluation, Adult Income, and Breast Cancer.
- **`team_project/`** — the team's own solutions for each lab, with a shared dataset store:
  - `team_project/data_regression/` — Breast Cancer Wisconsin data used by the regression notebooks.
  - `team_project/data_classification/` — Breast Cancer Wisconsin and Crop Recommendation data used by the classification notebooks.

Labs 01–03 focus on regression; Labs 04–07 move into classification, model tuning, and comparison.

> **Progression at a glance** — the labs build on each other, from raw data cleaning through regression to classification, model tuning, and support vector machines.

```mermaid
flowchart LR
    A["Lab 01<br/>Data Preprocessing<br/><i>Titanic</i>"] --> B["Lab 02<br/>Simple Linear Regression<br/><i>King County Housing</i>"]
    B --> C["Lab 03<br/>Multiple &amp; Polynomial<br/>Regression<br/><i>Housing / Insurance</i>"]
    C --> D["Lab 04<br/>Logistic Regression<br/><i>Iris / Breast Cancer / Crop</i>"]
    D --> E["Lab 05<br/>Decision Trees<br/><i>Car Evaluation / Breast Cancer / Crop</i>"]
    E --> F["Lab 06<br/>Naive Bayes &amp; KNN<br/><i>Adult / Breast Cancer / Crop</i>"]
    F --> G["Lab 07<br/>Support Vector Machines<br/><i>Breast Cancer / Crop</i>"]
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

```
ML-Project/
├── section/                                       # Section / lecture material
│   ├── Lab01/
│   │   ├── Lab 1.ipynb                            # Preprocessing (Titanic)
│   │   └── Titanic.csv
│   ├── Lab02/
│   │   ├── lab2-HOUSEPRICE_LinearRegression.ipynb # Simple linear regression (King County)
│   │   └── kc_house_data.csv
│   ├── Lab03/
│   │   ├── HOUSEPRICE_multiple_Regeression.ipynb  # Multiple linear regression (King County)
│   │   ├── Polynomial_Regression2.ipynb           # Polynomial regression (Insurance)
│   │   ├── insurance.csv
│   │   └── kc_house_data.csv
│   ├── Lab04/
│   │   └── Lab4-logistic_regression_clean -27.ipynb   # Logistic regression (Iris)
│   ├── Lab05/
│   │   ├── decision_tree_classifier_tutorial.ipynb    # Decision trees (Car Evaluation)
│   │   └── car_evaluation.csv
│   ├── Lab06/
│   │   ├── naive_bayes_.ipynb                     # Naive Bayes (Adult Income)
│   │   ├── knn_.ipynb                             # KNN (Adult Income)
│   │   └── adult.csv
│   └── Lab07/
│       └── Support Vector Machine.ipynb           # SVM (Breast Cancer)
│
├── team_project/                                  # Team deliverables
│   ├── data_regression/
│   │   └── data.csv                               # Breast Cancer Wisconsin (shared)
│   ├── data_classification/
│   │   ├── data.csv                               # Breast Cancer Wisconsin (shared)
│   │   └── Crop_recommendation.csv                # Crop Recommendation (shared)
│   │
│   ├── Lab02/
│   │   └── breast_cancer_linear_regression/
│   │       └── linear_regression.ipynb
│   ├── Lab03/
│   │   ├── multiple_linear_regression/
│   │   │   └── multi_features.ipynb
│   │   └── polynomial_regression/
│   │       └── Polynomial.ipynb
│   ├── Lab04/
│   │   ├── breast_cancer_logistic_regression/
│   │   │   └── Logistic Regression.ipynb
│   │   └── crop_recommend_logistic_regression/
│   │       └── Crop_recommendation Logistic Regression.ipynb
│   ├── Lab05/
│   │   ├── breast_cancer_decision_tree/
│   │   │   ├── data.csv
│   │   │   └── decision_tree.ipynb
│   │   └── crop_recommend_desicion_tree/
│   │       └── Decision_Tree_Crop.ipynb
│   ├── Lab06/
│   │   ├── breast_cancer_naive-KNN/
│   │   │   └── Naive_Bayes_KNN.ipynb
│   │   └── crop_recommend_naive-KNN/
│   │       └── Naive_Bayes_KNN_Crop.ipynb
│   └── Lab07/
│       ├── breast_cancer_svm/
│       │   └── SVM.ipynb
│       └── crop_recommend_svm/
│           └── SVM_Crop.ipynb
│
├── requirements.txt
└── README.md
```

## Shared Datasets

Team notebooks reference the shared datasets with relative paths, so a single copy serves every lab.

| Dataset | Path | Shape | Used by |
|---|---|---:|---|
| Breast Cancer Wisconsin (WDBC) | `team_project/data_regression/data.csv` | 569 × 33 | Lab 02–03 regression notebooks |
| Breast Cancer Wisconsin (WDBC) | `team_project/data_classification/data.csv` | 569 × 33 | Lab 04, 06, 07 classification notebooks |
| Crop Recommendation | `team_project/data_classification/Crop_recommendation.csv` | 2,200 × 8 | Lab 04–07 crop classification notebooks |
| Breast Cancer Wisconsin (local copy) | `team_project/Lab05/breast_cancer_decision_tree/data.csv` | 569 × 33 | Lab 05 decision-tree notebook |

Section datasets live next to their notebooks: `Titanic.csv`, `kc_house_data.csv`, `insurance.csv`, `car_evaluation.csv`, and `adult.csv`.

## Labs

### Lab 01 — Data Preprocessing (Titanic)

- **Section (`section/Lab01/Lab 1.ipynb`)** — perform preprocessing on the Titanic dataset: median imputation for `Age`, mode imputation for `Embarked`, drop `Cabin`, one-hot encode `Embarked` and `Sex`, drop unused identifier columns, then split into train/test sets and scale the features.

Team work in the restructured project starts at Lab 02.

### Lab 02 — Simple Linear Regression

- **Section (`section/Lab02/lab2-HOUSEPRICE_LinearRegression.ipynb`)** — predict King County house prices from `sqft_living` using a single-feature `LinearRegression`, with EDA and regression plots.
- **Team (`team_project/Lab02/breast_cancer_linear_regression/linear_regression.ipynb`)** — simple linear regression on Breast Cancer Wisconsin using `radius_mean` to predict `area_mean`, including EDA, a 60/40 split, and MAE/MSE/RMSE/R² evaluation.

| Result | Value |
|---|---:|
| Train R² | 0.9737 |
| Test R² | 0.9767 |
| MAE | 33.77 |
| RMSE | 49.57 |

### Lab 03 — Multiple & Polynomial Regression

**Section**

- `section/Lab03/HOUSEPRICE_multiple_Regeression.ipynb` — multiple linear regression on King County housing (`price` target).
- `section/Lab03/Polynomial_Regression2.ipynb` — degree-3 polynomial regression on medical insurance charges (`charges` target), with scaling and a 75/25 split.

**Team** — both notebooks use Breast Cancer Wisconsin and predict `area_mean`:

| Folder / Notebook | Approach | Features |
|---|---|---|
| `Lab03/multiple_linear_regression/multi_features.ipynb` | Multiple linear regression | `radius_mean`, `texture_mean`, `perimeter_mean` → `area_mean` |
| `Lab03/polynomial_regression/Polynomial.ipynb` | Polynomial regression (degree 3) | `radius_mean`, `texture_mean`, `perimeter_mean`, `smoothness_mean` → `area_mean` |

| Model | Train R² | Test R² | MAE |
|---|---:|---:|---:|
| Multiple linear regression | 0.9743 | 0.9773 | — |
| Polynomial regression (deg. 3) | 0.9985 | 0.9980 | 7.91 |

> **Leakage trap:** `area_mean` is almost a deterministic function of `radius_mean` and `perimeter_mean`, so the very high R² values mostly reflect that geometric relationship rather than a hard predictive problem. The notebooks call this out explicitly.

### Lab 04 — Logistic Regression

**Section (`section/Lab04/Lab4-logistic_regression_clean -27.ipynb`)** — a compact binary-classification walkthrough on the built-in Iris dataset: decide whether a flower is *virginica* from petal width, inspect the sigmoid curve, and evaluate the model.

**Team**

| Folder / Notebook | Dataset | Task | Test accuracy |
|---|---|---|---:|
| `Lab04/breast_cancer_logistic_regression/Logistic Regression.ipynb` | Breast Cancer Wisconsin | `radius_mean` → `diagnosis` (M = 0, B = 1) | 0.8601 |
| `Lab04/crop_recommend_logistic_regression/Crop_recommendation Logistic Regression.ipynb` | Crop Recommendation | Multi-class crop prediction (Sara Ahmed's work) | 0.9691 |

The breast-cancer notebook uses a stratified 75/25 split and reports a confusion matrix, classification report, decision boundary, and sigmoid plot. The crop notebook reports macro F1 = 0.9688 across 22 crop classes.

### Lab 05 — Decision Trees

**Section (`section/Lab05/decision_tree_classifier_tutorial.ipynb`)** — the Car Evaluation tutorial: ordinal encoding, Gini/entropy baselines, `GridSearchCV`, decision-tree visualisation, and comparison with logistic regression and random forests.

**Team**

| Folder / Notebook | Dataset | Approach | Test accuracy |
|---|---|---|---:|
| `Lab05/breast_cancer_decision_tree/decision_tree.ipynb` | Breast Cancer Wisconsin | Tuned decision tree, logistic regression, random forest | DT 0.9386 · LogReg 0.9825 · RF 0.9649 |
| `Lab05/crop_recommend_desicion_tree/Decision_Tree_Crop.ipynb` | Crop Recommendation | Depth tuning by 5-fold CV (`max_depth=12`) | 0.9773 |

**Breast-cancer tuning details**

| Model | Best parameters | CV accuracy | Train | Test |
|---|---|---:|---:|---:|
| Decision tree | `entropy`, `max_depth=6`, `min_samples_split=2`, `min_samples_leaf=1` | 0.9473 | 0.9956 | 0.9386 |
| Logistic regression | `C=0.1`, `penalty=l2`, `solver=liblinear` | 0.9758 | 0.9824 | **0.9825** |
| Random forest | `entropy`, `max_depth=8`, `n_estimators=100` | 0.9626 | 1.0000 | 0.9649 |

The crop notebook selects `max_depth=12` by cross-validation (mean CV accuracy 0.9801) and reaches 0.9773 on the held-out test set.

### Lab 06 — Naive Bayes and K-Nearest Neighbors

**Section**

- `section/Lab06/naive_bayes_.ipynb` — predict Adult Income (`>50K` vs `<=50K`) with Gaussian Naive Bayes.
- `section/Lab06/knn_.ipynb` — the same problem with KNN, including a search for the best `k`.

**Team** — each notebook compares a scaled Gaussian NB pipeline against a scaled KNN pipeline tuned with `GridSearchCV` over odd `k` values, then compares them on a held-out test set.

| Dataset | Model | Selected k | CV accuracy | Test accuracy |
|---|---|---:|---:|---:|
| Breast Cancer | Gaussian NB | — | 0.9319 | 0.9400 |
| Breast Cancer | KNN | 9 | 0.9695 | 0.9700 |
| Crop Recommendation | Gaussian NB | — | 0.9945 | **0.9945** |
| Crop Recommendation | KNN | 3 | 0.9739 | 0.9782 |

### Lab 07 — Support Vector Machines

**Section (`section/Lab07/Support Vector Machine.ipynb`)** — an RBF-kernel SVM pipeline on Breast Cancer with SMOTE, `StandardScaler`, PCA (2 components), and a decision-boundary plot.

**Team**

| Folder / Notebook | Dataset | Pipeline | Test accuracy |
|---|---|---|---:|
| `Lab07/breast_cancer_svm/SVM.ipynb` | Breast Cancer Wisconsin | SMOTE → scaling → PCA(2) → `SVC(kernel="rbf", C=1)` | 0.9825 |
| `Lab07/crop_recommend_svm/SVM_Crop.ipynb` | Crop Recommendation | SMOTE → scaling → `SVC(kernel="rbf", C=1)` | 0.9841 |

Both notebooks also project the data onto two PCA components to visualise the decision boundary.

## Results at a Glance

### Regression (team)

| Model | Lab | Dataset | Train R² | Test R² |
|---|---|---|---:|---:|
| Simple linear regression | 02 | Breast Cancer (569) | 0.9737 | 0.9767 |
| Multiple linear regression | 03 | Breast Cancer (569) | 0.9743 | 0.9773 |
| Polynomial regression (deg. 3) | 03 | Breast Cancer (569) | 0.9985 | 0.9980 |

### Classification (team)

| Model | Lab | Dataset | Test accuracy | Macro F1 |
|---|---|---|---:|---:|
| Logistic regression (single feature) | 04 | Breast Cancer (569) | 0.8601 | 0.85 |
| Logistic regression (multi-class) | 04 | Crop Recommendation (2,200) | 0.9691 | 0.9688 |
| Decision tree (tuned) | 05 | Breast Cancer (569) | 0.9386 | 0.9330 |
| Logistic regression (tuned) | 05 | Breast Cancer (569) | **0.9825** | — |
| Random forest (tuned) | 05 | Breast Cancer (569) | 0.9649 | — |
| Decision tree (tuned) | 05 | Crop Recommendation (2,200) | 0.9773 | 0.98 |
| Gaussian Naive Bayes | 06 | Breast Cancer (569) | 0.9400 | 0.93 |
| KNN (`k=9`) | 06 | Breast Cancer (569) | 0.9700 | 0.96 |
| Gaussian Naive Bayes | 06 | Crop Recommendation (2,200) | **0.9945** | 0.9945 |
| KNN (`k=3`) | 06 | Crop Recommendation (2,200) | 0.9782 | 0.9781 |
| SVM (RBF) | 07 | Breast Cancer (569) | 0.9825 | 0.98 |
| SVM (RBF) | 07 | Crop Recommendation (2,200) | 0.9841 | 0.9840 |

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| pandas / NumPy | Data manipulation and numerics |
| Matplotlib / seaborn | Visualization and EDA |
| scikit-learn | Preprocessing, splitting, models, and grid search |
| category_encoders | Ordinal encoding of categorical features |
| imbalanced-learn | SMOTE oversampling and pipelines |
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

Then open any notebook under `section/` or `team_project/` and run all cells.

> **Run notebooks from their own folder.** Team notebooks reference the shared datasets with relative paths such as `../../data_regression/data.csv` or `../../data_classification/Crop_recommendation.csv`. Launching Jupyter from the repository root and opening a notebook in place keeps those paths valid.

## Reproducibility Notes

- All `team_project/` notebooks have been executed end-to-end with the pinned environment; every dataset path resolves and no notebook depends on a machine-specific absolute path.
- `team_project/data_classification/` holds only the shared CSVs. Sara Ahmed's crop logistic-regression notebook lives in `team_project/Lab04/crop_recommend_logistic_regression/` and reads the shared CSV via a relative path.
- `team_project/Lab05/breast_cancer_decision_tree/` keeps its own `data.csv` copy because the notebook loads a local `DATA_PATH`; the other team notebooks use the shared datasets.
- `section/Lab07/Support Vector Machine.ipynb` still reads `breast-cancer.csv` from an absolute Windows path (`c:\Users\RoWaD\...`). Update that line to a local path before running it.
- `section/Lab05/decision_tree_classifier_tutorial.ipynb` contains Google Colab mount/`cd` cells and in-notebook `!pip install` calls. Skip those cells locally (or guard them) and rely on `requirements.txt`.
- Rendering the tree diagrams requires the Graphviz **system** executable (`dot`) in addition to the Python package.

## Evaluation

Models are assessed with standard metrics appropriate to each task:

**Regression (Labs 02–03)**

- **MAE** — mean absolute error
- **MSE / RMSE** — mean squared error and its square root
- **R² score** — proportion of variance explained, reported for train and test sets

**Classification (Labs 04–07)**

- **Accuracy** — proportion of correct predictions
- **Confusion matrix** — breakdown of true/false positives and negatives
- **Precision / Recall / F1** — per-class performance, plus macro and weighted averages
- **ROC / AUC** — one-vs-rest discrimination for multi-class problems

---

## Collaborators

This project was designed, implemented, and reviewed by a team of six contributors. The contributions below reflect shared ownership across the different lab workstreams rather than individual ranking.

| Member | GitHub | Focus |
|---|---|---|
| **Asser Mohammed** | [@asaerxd6767](https://github.com/asaerxd6767) | Repository setup, Lab 02 house-price notebooks, Lab 03 modeling, version control |
| **Habiba Mahmoud** | [@habibamahmoud13](https://github.com/habibamahmoud13) | Dataset sourcing and preprocessing |
| **Mostafa Aiman** | [@mostafaelwazzany](https://github.com/mostafaelwazzany) | Exploratory data analysis and visualization |
| **Sara Ahmed** | [@Sarsoour](https://github.com/Sarsoour) | Lab 03 modeling and preprocessing, Lab 04 crop logistic regression |
| **Akaber Ahmed** | [@ahmedakaber](https://github.com/ahmedakaber6-coder) | Data cleaning and documentation |
| **Steven Mounir** | [@stevenmounir](https://github.com/stevenmounir) | Model evaluation and reporting |

---

### Commit History

The project's commit history is summarized below by contributor, linked GitHub profile, and total number of commits recorded in the repository.

| Contributor | GitHub Profile | Number of Commits |
|---|---|---:|
| <img src="https://github.com/mostafaelwazzany.png" width="80" alt="Mostafa Aiman's GitHub avatar" /> | [@mostafaelwazzany](https://github.com/mostafaelwazzany) | ![Mostafa's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Amostafaelwazzany&query=%24.total_count&label=commits) |
| <img src="https://github.com/habibamahmoud13.png" width="80" alt="Habiba Mahmoud's GitHub avatar" /> | [@habibamahmoud13](https://github.com/habibamahmoud13) | ![Habiba's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Ahabibamahmoud13&query=%24.total_count&label=commits) |
| <img src="https://github.com/asaerxd6767.png" width="80" alt="Asser Mohammed's GitHub avatar" /> | [@asaerxd6767](https://github.com/asaerxd6767) | ![Asser's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Aasaerxd6767&query=%24.total_count&label=commits) |
| <img src="https://github.com/Sarsoour.png" width="80" alt="Sara Ahmed's GitHub avatar" /> | [@Sarsoour](https://github.com/Sarsoour) | ![Sara's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253ASarsoour&query=%24.total_count&label=commits) |
| <img src="https://github.com/ahmedakaber6-coder.png" width="80" alt="Akaber Ahmed's GitHub avatar" /> | [@ahmedakaber6-coder](https://github.com/ahmedakaber6-coder) | ![Akaber's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Aahmedakaber6-coder&query=%24.total_count&label=commits) |
| <img src="https://github.com/stevenmounir.png" width="80" alt="Steven Mounir's GitHub avatar" /> | [@stevenmounir](https://github.com/stevenmounir) | ![Steven's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Astevenmounir&query=%24.total_count&label=commits) |

*Coursework repository for the Machine Learning practical track.*
