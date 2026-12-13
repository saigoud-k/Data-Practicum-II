# Data Practicum II

# Vehicle Defect Early-Warning System: Identifying Emerging Safety Signals from NHTSA Complaint Data

## Project Overview

This project analyzes vehicle complaints submitted to the National Highway Traffic Safety Administration (NHTSA) from 2020 through 2024. It explores historical complaint patterns across vehicle groups and components, then compares forecasting approaches to assess whether complaint-count patterns can provide an early-warning signal for further safety review.

The goal is to develop an exploratory, reproducible analysis that helps identify changes in reported complaint activity and provides a starting point for focused validation by vehicle-safety researchers and stakeholders.

**Important:** NHTSA complaints are owner-reported records. They are not, by themselves, confirmed vehicle defects. This project is an exploratory complaint-pattern monitoring prototype, not a confirmed defect detector, recall predictor, or operational safety-alert system.

## Research Question

Can historical NHTSA complaint patterns across selected vehicle groups and components help identify unusual or emerging complaint activity, and how well do simple statistical forecasting models perform when evaluated on a held-out year?

## Objectives

- Examine NHTSA complaint records received from 2020 through 2024.
- Profile the dataset, including record counts, date coverage, missingness, and data-quality considerations.
- Explore complaint patterns across time and selected vehicle and component groupings.
- Build a monthly complaint-count panel for selected vehicle groups.
- Compare a seasonal baseline with Poisson and Negative Binomial regression models.
- Evaluate model performance on 2024 data that was held out from model training.
- Communicate findings, uncertainty, limitations, and appropriate next steps.

## Data Source

The project uses the tab-delimited file:

`COMPLAINTS_RECEIVED_2020-2024.txt`

The parsed dataset contains **418,884 records and 49 columns** and covers complaint dates from **January 1, 2020, through December 31, 2024**.

The original file inspection identified an apparent mismatch between the observed raw row field counts and the 49-column parsed structure. The positional field mapping therefore requires verification against the official NHTSA data dictionary before the analysis is treated as fully validated.

The raw dataset is not included in this repository. Obtain the appropriate NHTSA complaint data and documentation from the official source before reproducing the analysis.

**Data source:** [National Highway Traffic Safety Administration (NHTSA)](https://www.nhtsa.gov/)

Consult the official source for data access, field definitions, updates, and applicable data-use conditions.

## Methodology

### 1. Data Preparation and Quality Review

The analysis loads the tab-delimited complaint file, reviews its structure, checks date coverage and missingness, and prepares fields for exploratory analysis and modeling.

The parsed working dataset contains 418,884 records and 49 columns. Because the initial raw-file inspection indicated a possible field-count mismatch, positional field definitions should be checked against the official NHTSA data dictionary before relying on individual field interpretations.

### 2. Exploratory Data Analysis

The project examines complaint activity over the 2020–2024 period and explores patterns across selected vehicle groups, model years, and components.

Annual complaint counts in the parsed dataset were:

| Year | Complaint records |
|---|---:|
| 2020 | 83,356 |
| 2021 | 69,128 |
| 2022 | 76,628 |
| 2023 | 91,757 |
| 2024 | 98,015 |

These are counts of submitted complaint records. They should not be interpreted as defect rates or as evidence of changes in the underlying risk of vehicle failure.

### 3. Modeling Design

The modeling analysis focuses on **30 selected vehicle groups**, defined using vehicle and component groupings.

- **Training period:** January 2020–December 2023
- **Holdout period:** January–December 2024
- **Training panel:** 1,440 vehicle-group/month rows
- **Holdout panel:** 360 vehicle-group/month rows

Three approaches were compared:

- **Seasonal baseline:** Uses the average complaint count for the same vehicle group and calendar month across the training years.
- **Poisson Regression:** Models monthly complaint counts using vehicle-group, month, and year terms.
- **Negative Binomial Regression:** Provides an alternative count-regression model that allows for overdispersion.

The 2024 holdout period was not used to fit the models. Performance was assessed using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and total absolute error.

## Model Results

| Metric | Seasonal Baseline | Poisson Regression | Negative Binomial |
|---|---:|---:|---:|
| MAE | 6.754 | 8.222 | 8.418 |
| RMSE | 11.342 | 10.789 | 11.317 |
| Total absolute error | 2,431.5 | 2,960.1 | 3,030.4 |

The seasonal baseline achieved the lowest MAE and total absolute error. Poisson Regression achieved the lowest RMSE. The seasonal baseline also had a lower monthly MAE in 11 of the 12 holdout months; Poisson Regression performed better in February.

A 95% cluster-bootstrap interval for the seasonal baseline's total absolute error was **1,625.2–3,457.3**, conditional on the 30 selected vehicle groups.

Overall, the results do not show that one model is best on every metric. The seasonal baseline is the strongest choice on the primary MAE and total-error measures in this evaluation, while Poisson Regression has a modest advantage on RMSE.

## Key Findings

### Complaint Activity Over Time

The parsed dataset contains 418,884 complaint records across the five-year period. Annual counts increased from 69,128 in 2021 to 98,015 in 2024. These changes describe submitted complaint volume and may reflect reporting behavior, vehicle populations, data coverage, or other factors in addition to underlying vehicle problems.

### Holdout Evaluation

On the 2024 holdout data, the seasonal baseline produced an MAE of 6.754, compared with 8.222 for Poisson Regression and 8.418 for Negative Binomial Regression.

The seasonal baseline had the lowest MAE and total absolute error, while Poisson Regression had the lowest RMSE. This difference illustrates why model performance should be evaluated with more than one metric.

### Interpretation

The analysis suggests that a simple seasonal pattern can be a useful benchmark for monitoring monthly complaint counts in the selected vehicle groups. It does not establish that the model can identify confirmed defects or predict recalls.

## Limitations

- NHTSA complaint records are owner-reported and are not confirmed defect findings.
- The analysis does not link complaints to investigation outcomes, confirmed defects, or recall determinations.
- Vehicle population and exposure denominators, such as registrations, vehicles in operation, or miles traveled, are not included. Therefore, the analysis cannot estimate exposure-adjusted defect or complaint risk.
- The initial raw-file inspection indicated a possible mismatch between observed row field counts and the parsed 49-column structure. Field definitions and positional mappings require verification against the official NHTSA data dictionary.
- The modeling analysis uses 30 selected vehicle groups; results may not generalize to all makes, models, model years, or components.
- The 2024 holdout evaluation covers one year and a selected set of groups.
- Forecasting complaint counts is not the same as detecting a confirmed safety defect or predicting a recall.
- Model results depend on the data preparation, group-selection rules, feature definitions, and evaluation design.

## Recommendations and Future Work

The current results support further validation, not immediate deployment or automated safety alerts.

Before operational use, future work should:

1. Verify the raw-file structure and every positional field mapping against the official NHTSA data dictionary.
2. Add vehicle-population or exposure denominators to support more meaningful comparisons across vehicle groups.
3. Link complaint records with NHTSA investigations, defect findings, and recall outcomes where suitable data are available.
4. Expand the analysis to additional vehicle groups, components, and holdout years.
5. Test whether the observed signals remain useful under alternative group-selection and forecasting approaches.
6. Establish a documented human-review process before any complaint-pattern signal is used to prioritize safety investigations.

## Repository Structure

The repository is organized around the analysis notebook and supporting documentation:

```text
vehicle-defect-early-warning-system/
├── README.md
├── requirements.txt
├── vehicle_defect_early_warning.ipynb
└── DATA_README.md
```

The raw NHTSA data file is not included. Place the required source file where the notebook expects it, or update the notebook's data path before running the analysis. Do not commit restricted or unnecessarily large raw data files to the repository.

## How to Run the Project

### Prerequisites

- Python 3.10 or a compatible Python version.
- Jupyter Notebook.
- The NHTSA complaint dataset used in this analysis.

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/vehicle-defect-early-warning-system.git
cd vehicle-defect-early-warning-system
```

Create and activate a virtual environment if desired:

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Obtain the NHTSA complaint data and review `DATA_README.md` for the expected filename and placement. The notebook expects:

`COMPLAINTS_RECEIVED_2020-2024.txt`

If the file is stored in a different location, update the data-path setting in the notebook.

Launch Jupyter:

```bash
jupyter notebook
```

Open `vehicle_defect_early_warning.ipynb` and run the cells in order.

For a reproducible run, confirm the data path, inspect the data-quality checks, and execute the notebook from the beginning in an environment with the required dataset.

## Conclusion

This project demonstrates an exploratory approach to analyzing NHTSA vehicle complaint patterns and comparing monthly complaint-count forecasting methods. In the 2024 holdout evaluation, the seasonal baseline achieved the lowest MAE and total absolute error, while Poisson Regression achieved the lowest RMSE.

The findings provide a starting point for further research into complaint-pattern monitoring. However, complaints are not confirmed defects, and the absence of vehicle-exposure denominators and linked investigation outcomes prevents the analysis from establishing actual defect risk. Data-structure verification, exposure adjustment, outcome linkage, and broader validation are necessary before any operational use.

## Author

**Sai Goud Koyyala**

MSDS Data Practicum II

Project: Vehicle Defect Early-Warning System
