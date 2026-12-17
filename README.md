# Predicting Battery State of Health from Impedance Spectra

## Project Overview

This project investigates whether the state of health (SOH)
of lithium-ion battery cells can be predicted using
electrochemical impedance spectroscopy (EIS) and machine
learning regression models.

The project combines electrochemical domain knowledge with
data preparation, exploratory data analysis, statistical
modeling and machine learning.

It was developed as part of the StackFuel Data Analytics
Portfolio Project.

## Research Question

Can capacity-based battery state of health be estimated from
electrochemical impedance spectra, potentially reducing the
need for time-consuming capacity measurements?

The following questions are investigated:

- How strongly are impedance features associated with battery SOH?
- Does the complete impedance spectrum improve prediction accuracy
  compared with individual frequencies?
- How does multicollinearity affect linear regression models?
- Can regularization improve model generalization?

## Dataset

The project uses a publicly available battery aging dataset
provided by the Karlsruhe Institute of Technology (KIT).

**Dataset:** Comprehensive battery aging dataset: capacity
and impedance fade measurements of a lithium-ion NMC/C-SiO cell

- Authors: Matthias Luh and Thomas Blank
- Version: 2 - Result Data
- [Dataset](https://doi.org/10.35097/1969)
- [Scientific publication](https://doi.org/10.1038/s41597-024-03831-x)
- Dataset license: CC BY 4.0

### Experimental Conditions

| Parameter | Selection |
|---|---|
| Battery chemistry | Lithium-ion NMC/C-SiO |
| Measurement method | Electrochemical Impedance Spectroscopy |
| Temperature | Room temperature |
| State of charge (SOC) | 50% nominal |
| Frequencies per spectrum | 28 |
| Impedance features | 56 |
| Target variable | Capacity-based SOH |

### Prepared Dataset

After data quality assessment, filtering and matching EIS
measurements with EOC records, the resulting dataset contains:

| Parameter | Count |
|---|---:|
| Individual battery cells | 228 |
| Complete impedance spectra | 3,255 |
| Frequency-specific measurement rows | 91,140 |
| Training spectra | 2,558 |
| Test spectra | 697 |
| Training cells | 182 |
| Test cells | 46 |

A cell-based train-test split ensures that no battery cell
is shared between the training and test datasets.

## Project Workflow

1. Data loading and inspection
2. Exploratory data analysis
3. Data quality assessment and filtering
4. Matching EIS and EOC measurements
5. Feature preparation
6. Cell-based train-test splitting
7. Statistical modeling
8. Machine learning regression
9. Model evaluation
10. Hyperparameter optimization

## Repository Structure

| Notebook | Description |
|---|---|
| [01 - KIT EIS Data Preparation](01_kit_eis_preparation.ipynb) | Data loading, quality assessment and selection of complete impedance spectra |
| [02 - KIT EIS and EOC Matching](02_kit_eis_eoc_matching.ipynb) | Assignment of capacity-based SOH values to impedance spectra and electrochemical visualization |
| [03 - KIT SOH Prediction](03_kit_soh_prediction.ipynb) | Feature preparation, regression modeling, evaluation and hyperparameter optimization |

## Machine Learning Methods

The following methods are applied:

- Simple Linear Regression
- Multiple Linear Regression
- Ordinary Least Squares (OLS)
- Scikit-learn Linear Regression
- Ridge Regression (L2 regularization)
- StandardScaler
- GroupShuffleSplit
- GroupKFold Cross-Validation
- Machine Learning Pipelines
- Validation Curves
- Random Forest Regression
- GridSearchCV with grouped cross-validation

## Model Performance

The following results were obtained on 697 impedance spectra
from 46 previously unseen battery cells.

| Model | Features | Test R² | MAE | RMSE |
|---|---:|---:|---:|---:|
| Simple Linear Regression - 100 Hz | 1 | 0.704 | 8.08 | 10.13 |
| Multiple Linear Regression - 100 Hz | 2 | 0.726 | 7.70 | 9.74 |
| Multiple Linear Regression - Full Spectrum | 56 | 0.905 | 4.60 | 5.73 |
| Scikit-learn Linear Regression | 56 | 0.905 | 4.60 | 5.73 |
| Ridge Regression - Alpha 1.0 | 56 | 0.898 | 4.62 | 5.95 |
| Ridge Regression - Selected Alpha (1e-8) | 56 | 0.905 | 4.60 | 5.73 |
| Random Forest Regression | 56 | 0.976 | 2.18 | 2.91 |

MAE and RMSE are expressed in SOH percentage points.

### Key Findings

- The complete impedance spectrum substantially improves
  SOH prediction accuracy compared with individual
  impedance components.

- The multiple linear regression model achieves a test
  R² of approximately 0.905.

- The mean absolute prediction error decreases by
  approximately 43% compared with the initial model.

- Statsmodels and Scikit-learn produce numerically
  equivalent ordinary least squares predictions.

- Potential multicollinearity among impedance features
  motivates the investigation of regularized regression models.

- On 46 held-out KIT battery cells, the Random Forest reduced
  the test MAE from 4.60 to 2.18 SOH percentage points compared
  with full-spectrum linear regression.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Visual Studio Code
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- uv
- Git and GitHub

## Reproducibility

### Environment Setup

Python 3.13 or later and the package manager uv are required.

Clone the repository and install the project dependencies:

```bash
git clone https://github.com/rebeccazwartepoorte/stackfuel-portfolio-projekt.git
cd stackfuel-portfolio-projekt
uv sync
```

Select the project's virtual environment as the Jupyter
kernel in Visual Studio Code.

### Data Setup

Download the KIT dataset from the original data source
and maintain the following directory structure:

```text
data/
└── raw/
    └── 10.35097-1969/
        └── data/
            └── dataset/
                ├── cell_eisv2/
                └── cell_eocv2/
```

Run the three notebooks in numerical order.

Processed datasets are generated by the preparation notebooks.

Raw and processed datasets are excluded from version control
through the .gitignore file.

## Limitations and Future Work

The models were trained and evaluated using KIT impedance
spectra measured at room temperature and a nominal state
of charge (SOC) of 50%.

Future work will assess whether the models can be validated
on an independent battery dataset and how prediction
performance changes under different measurement conditions.

## Project Status

The KIT analysis is complete. It covers EIS data preparation,
matching spectra with capacity-based SOH, and model evaluation
on held-out KIT battery cells.

## Author

**Rebecca Zwartepoorte**

Diploma in Chemistry | Data Analytics | Materials Informatics

Combining scientific domain knowledge with data analysis,
statistical modeling and machine learning.