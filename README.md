# intro-machine-learning

## Introduction to Machine Learning with Python

scikit-learn, regression, CV, ROC-AUC, clustering, image features, regularization, and ensembles.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License** · Narrative & diagrams: **CC BY 4.0**
> - Web Lecture Notes: [https://qradiomics.com/courses/machine-learning/#lecture-notes](https://qradiomics.com/courses/machine-learning/#lecture-notes)
> - *Historical curriculum reference: VSU CSCI 643 (Spring 2021)*


### Module 1 — Supervised Foundations & Validation

| Chapter | What you learn |
|---|---|
| [Python & scikit-learn](Chapter01_Scientific_Python_and_Sklearn.ipynb) | Estimator API & stratified train/test split |
| [Linear Regression](Chapter02_Linear_Regression_and_Modeling.ipynb) | OLS, RMSE, $R^2$, residual checks |
| [CV & Grid Search](Chapter03_Cross_Validation_and_Grid_Search.ipynb) | `StratifiedKFold`, leak-free `Pipeline`, `GridSearchCV` |
| [Evaluation Metrics](Chapter04_Evaluation_Metrics.ipynb) | Confusion matrix, precision/recall/F1, ROC-AUC |

### Module 2 — Unsupervised & Imaging Features

| Chapter | What you learn |
|---|---|
| [Cluster Analysis](Chapter05_Cluster_Analysis.ipynb) | K-Means, elbow inertia, silhouette score |
| [Image Processing for ML](Chapter06_Digital_Image_Processing_for_ML.ipynb) | 2D convolution & Sobel edge magnitude |

### Module 3 — Regularization & Ensembles

| Chapter | What you learn |
|---|---|
| [Regularization: Ridge vs. Lasso](Chapter07_Regularization_Ridge_Lasso.ipynb) | L2 shrinkage vs. L1 sparse feature selection |
| [Trees & Random Forests](Chapter08_Decision_Trees_and_Random_Forests.ipynb) | Stratified 5-fold CV ensemble comparison |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| Module 1: Python & scikit-learn | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter01_Scientific_Python_and_Sklearn.ipynb) |
| Module 1: Linear Regression | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter02_Linear_Regression_and_Modeling.ipynb) |
| Module 1: CV & Grid Search | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter03_Cross_Validation_and_Grid_Search.ipynb) |
| Module 1: Evaluation Metrics | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter04_Evaluation_Metrics.ipynb) |
| Module 2: Cluster Analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter05_Cluster_Analysis.ipynb) |
| Module 2: Image Processing for ML | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter06_Digital_Image_Processing_for_ML.ipynb) |
| Module 3: Regularization: Ridge vs. Lasso | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter07_Regularization_Ridge_Lasso.ipynb) |
| Module 3: Trees & Random Forests | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/intro-machine-learning/blob/main/Chapter08_Decision_Trees_and_Random_Forests.ipynb) |

Local execution:

```bash
git clone https://github.com/choilab-jefferson/intro-machine-learning.git
cd intro-machine-learning
pip install -r requirements.txt
jupyter lab
```
