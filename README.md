# Machine Learning Practical Labs

Coursework for the **Machine Learning** practical track: preprocessing, regression, classification, model tuning, and evaluation across Labs 01–07.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white)
![Labs](https://img.shields.io/badge/labs-01%20%E2%80%93%2007-success)

## Structure

```
ML-Project/
├── section/                    # Section notebooks, Labs 01–07 (+ their CSVs)
├── team_project/               # Team notebooks
│   ├── data_regression/        # Shared Breast Cancer data (regression)
│   ├── data_classification/    # Shared Breast Cancer + Crop data (classification)
│   └── Lab02 … Lab07/          # One folder per lab / notebook
├── requirements.txt
└── README.md
```

- **`section/`** — notebooks delivered in the section, with their lecture datasets.
- **`team_project/`** — the team's solutions, sharing the datasets in `data_regression/` and `data_classification/`.

## Model Goals — Dataset · Features · Target

| Lab | Track | Dataset | Model goal | Features | Target |
|---|---|---|---|---|---|
| 01 | Section | Titanic | Prepare data for survival prediction | `Pclass`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`, `Sex` | `Survived` |
| 02 | Section | King County housing | Predict house price from living area | `sqft_living` | `price` |
| 02 | Team | Breast Cancer | Predict tumor area from radius | `radius_mean` | `area_mean` |
| 03 | Section | King County housing | Predict house price from property attributes | all columns except `price` and `date` | `price` |
| 03 | Section | Insurance | Predict medical charges | `age`, `sex`, `bmi`, `children`, `smoker`, `region` | `charges` |
| 03 | Team | Breast Cancer | Predict area from three size features | `radius_mean`, `texture_mean`, `perimeter_mean` | `area_mean` |
| 03 | Team | Breast Cancer | Predict area with degree-3 polynomial features | `radius_mean`, `texture_mean`, `perimeter_mean`, `smoothness_mean` | `area_mean` |
| 04 | Section | Iris | Classify *virginica* vs not | petal width | species (binary) |
| 04 | Team | Breast Cancer | Classify malignant vs benign | `radius_mean` | `diagnosis` |
| 04 | Team | Crop Recommendation | Classify crop type (with a rice-vs-others demo) | `N`, `P`, `K`, `temperature`, `humidity`, `ph`, `rainfall` | `label` |
| 05 | Section | Car Evaluation | Classify car acceptability | `buying`, `maint`, `doors`, `persons`, `lug_boot`, `safety` | `class` |
| 05 | Team | Breast Cancer | Classify malignant vs benign | 30 cell-nucleus measurements | `diagnosis` |
| 05 | Team | Crop Recommendation | Classify crop type | 7 soil/climate features | `label` |
| 06 | Section | Adult Income | Classify income `>50K` vs `<=50K` (Naive Bayes) | 14 demographic/employment attributes | `income` |
| 06 | Section | Adult Income | Classify income `>50K` vs `<=50K` (KNN) | 11 attributes | `income` |
| 06 | Team | Breast Cancer | Classify malignant vs benign (Naive Bayes & KNN) | 30 measurements | `diagnosis` |
| 06 | Team | Crop Recommendation | Classify crop type (Naive Bayes & KNN) | 7 soil/climate features | `label` |
| 07 | Section | Breast Cancer | Classify malignant vs benign (SVM) | all columns except `diagnosis` (includes `id`) | `diagnosis` |
| 07 | Team | Breast Cancer | Classify malignant vs benign (SVM) | 30 measurements | `diagnosis` |
| 07 | Team | Crop Recommendation | Classify crop type (SVM) | 7 soil/climate features | `label` |

## Labs

- **Lab 01** — Data preprocessing on Titanic: imputation, encoding, split, scaling.
- **Lab 02** — Simple linear regression on King County housing (section) and Breast Cancer (team).
- **Lab 03** — Multiple and polynomial regression on housing/insurance (section) and Breast Cancer (team).
- **Lab 04** — Logistic regression on Iris (section), Breast Cancer and Crop Recommendation (team).
- **Lab 05** — Decision trees on Car Evaluation (section), Breast Cancer and Crop Recommendation (team), with tuning.
- **Lab 06** — Naive Bayes and KNN on Adult Income (section), Breast Cancer and Crop Recommendation (team).
- **Lab 07** — SVM on Breast Cancer (section and team) and Crop Recommendation (team).

## Shared Datasets

| Dataset | Path | Shape |
|---|---|---:|
| Breast Cancer Wisconsin | `team_project/data_regression/data.csv` | 569 × 33 |
| Breast Cancer Wisconsin | `team_project/data_classification/data.csv` | 569 × 33 |
| Crop Recommendation | `team_project/data_classification/Crop_recommendation.csv` | 2,200 × 8 |

Section datasets sit next to their notebooks (`Titanic.csv`, `kc_house_data.csv`, `insurance.csv`, `car_evaluation.csv`, `adult.csv`).

## Tech Stack

Python · pandas/NumPy · Matplotlib/seaborn · scikit-learn · category_encoders · imbalanced-learn · Graphviz · Jupyter. Pinned in [`requirements.txt`](requirements.txt).

## Getting Started

```bash
git clone https://github.com/asaerxd6767/ML-Project.git
cd ML-Project
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Run notebooks from their own folder: team notebooks use relative paths such as `../../data_classification/Crop_recommendation.csv`.

## Notes

- All `team_project/` notebooks were executed end-to-end with the pinned environment.
- `section/Lab07/Support Vector Machine.ipynb` uses an absolute Windows path to `breast-cancer.csv`; update it before running.
- `section/Lab05/decision_tree_classifier_tutorial.ipynb` contains Colab mount/`!pip` cells; skip them locally. Tree plots need the Graphviz `dot` executable.

## Evaluation

Regression: MAE, MSE/RMSE, R². Classification: accuracy, confusion matrix, precision/recall/F1, ROC/AUC.

## Collaborators

| Member | GitHub | Focus |
|---|---|---|
| **Asser Mohammed** | [@asaerxd6767](https://github.com/asaerxd6767) | Repository setup, Labs 02–03, version control |
| **Habiba Mahmoud** | [@habibamahmoud13](https://github.com/habibamahmoud13) | Dataset sourcing and preprocessing |
| **Mostafa Aiman** | [@mostafaelwazzany](https://github.com/mostafaelwazzany) | EDA and visualization |
| **Sara Ahmed** | [@Sarsoour](https://github.com/Sarsoour) | Lab 03 modeling, Lab 04 crop logistic regression |
| **Akaber Ahmed** | [@ahmedakaber6-coder](https://github.com/ahmedakaber6-coder) | Data cleaning and documentation |
| **Steven Mounir** | [@stevenmounir](https://github.com/stevenmounir) | Model evaluation and reporting |

## Commit History

| Contributor | GitHub Profile | Commits |
|---|---|---:|
| <img src="https://github.com/mostafaelwazzany.png" width="60" alt="Mostafa Aiman" /> | [@mostafaelwazzany](https://github.com/mostafaelwazzany) | ![Mostafa's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Amostafaelwazzany&query=%24.total_count&label=commits) |
| <img src="https://github.com/habibamahmoud13.png" width="60" alt="Habiba Mahmoud" /> | [@habibamahmoud13](https://github.com/habibamahmoud13) | ![Habiba's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Ahabibamahmoud13&query=%24.total_count&label=commits) |
| <img src="https://github.com/asaerxd6767.png" width="60" alt="Asser Mohammed" /> | [@asaerxd6767](https://github.com/asaerxd6767) | ![Asser's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Aasaerxd6767&query=%24.total_count&label=commits) |
| <img src="https://github.com/Sarsoour.png" width="60" alt="Sara Ahmed" /> | [@Sarsoour](https://github.com/Sarsoour) | ![Sara's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253ASarsoour&query=%24.total_count&label=commits) |
| <img src="https://github.com/ahmedakaber6-coder.png" width="60" alt="Akaber Ahmed" /> | [@ahmedakaber6-coder](https://github.com/ahmedakaber6-coder) | ![Akaber's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Aahmedakaber6-coder&query=%24.total_count&label=commits) |
| <img src="https://github.com/stevenmounir.png" width="60" alt="Steven Mounir" /> | [@stevenmounir](https://github.com/stevenmounir) | ![Steven's commits](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fcommits%3Fq%3Drepo%253Aasaerxd6767%252FML-Project%2Bauthor%253Astevenmounir&query=%24.total_count&label=commits) |

*Coursework repository for the Machine Learning practical track.*
