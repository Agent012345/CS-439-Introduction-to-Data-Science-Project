# Predicting Next-Week Hospital Capacity Strain in New York

CS 439 Introduction to Data Science, Fall 2026
Rohan Shivlani (rms477) and George Thomas (gkt20)

This project predicts next week's acute care occupancy rate at New York hospitals (regression) and whether it will reach 90% or more (classification), using past occupancy, COVID-19 admissions, and flu hospitalizations. It also groups hospitals by their occupancy patterns with k-means clustering.

## Folder structure

```
CS-439-Introduction-to-Data-Science-Project/
├── README.md
├── team_log.md        # dated record of decisions and hand-offs
├── data/
│   ├── raw/           # original downloaded files (included)
│   └── processed/     # files created by the notebooks
├── notebooks/         # run in numbered order
└── figures/           # figures and the notebooks that draw the EDA figures
```

## Requirements

- Python 3 with Jupyter
- pandas, numpy, scikit-learn, matplotlib, seaborn

Install with:

```
pip install pandas numpy scikit-learn matplotlib seaborn
```

Versions used (Rutgers CodeBench JupyterHub):

| Package | Version |
|---|---|
| pandas | 3.0.5 |
| numpy | 2.5.2 |
| scikit-learn | 1.9.0 |
| matplotlib | 3.11.1 |
| seaborn | 0.13.2 |

No API keys or accounts are needed. All data is public.

## Data sources

The raw files are already included in `data/raw/`, so no download is needed. To download them again, save each dataset as CSV in `data/raw/` with the file name shown.

| File name in `data/raw/` | Dataset | Link |
|---|---|---|
| `New York State Statewide Hospital Bed Capacity.csv` | New York State Statewide Hospital Bed Capacity | https://healthdata.gov/State/New-York-State-Statewide-Hospital-Bed-Capacity/cvrn-b3j2/about_data |
| `New York State Statewide Weekly COVID-19 Hospitalizations and Fatalities.csv` | New York State Statewide Weekly COVID-19 Hospitalizations and Fatalities | https://healthdata.gov/State/New-York-State-Statewide-Weekly-COVID-19-Hospitali/ji5e-24mb/about_data |
| `Influenza Hospitalizations Beginning October 2020.csv` | Influenza Hospitalizations: Beginning October 2020 | https://health.data.ny.gov/Health/Influenza-Hospitalizations-Beginning-October-2020/iye6-rifr/about_data |

## Before you run: set the project path

The first cell of every notebook changes to the main project folder:

```python
os.chdir(os.path.expanduser("~/CS-439-Project"))
```

Change `"~/CS-439-Project"` to wherever you put this folder, in each notebook. Alternatively, create a shortcut with that name once in a terminal (Mac/Linux):

```
ln -s /path/to/this/folder ~/CS-439-Project
```

## How to run

Run the notebooks in this order. For each one, choose **Kernel → Restart Kernel and Run All Cells** (running cells out of order or twice can change the cross-validation folds).

| # | Notebook | What it does | Output |
|---|---|---|---|
| 1 | `01_bed_covid-19.ipynb` | Cleans bed capacity data, removes duplicates, averages it into weeks ending Saturday, computes the occupancy rate, and joins weekly COVID-19 admissions by hospital and week | `bed_capacity_and_covid_19_data.csv` |
| 2 | `02_influenza.ipynb` | Cleans the flu data, totals all age groups by county and week, and fixes county names to match the bed data | `merged_influenza_hospitalizations.csv` |
| 3 | `03_merge_features.ipynb` | Joins flu data by county and week, sets off-season flu to 0, and adds lag features and both targets | `merged_hospital_data.csv`, `merged_hospital_data_modeling.csv` |
| 4 | `04_regression.ipynb` | Regression baseline, linear regression, Ridge, and Lasso, tuned on development weeks | Best regression model per feature set |
| 5 | `05_classification.ipynb` | Classification baselines, logistic regression, Gaussian Naive Bayes, and decision tree, tuned on development weeks | Best classifier per feature set |
| 6 | `06_clustering.ipynb` | k-means clustering of hospitals (k = 2 to 8) and a PCA plot | `kmeans_loss_by_k.png`, `hospital_clusters_pca.png` |
| 7 | `07_final_test.ipynb` | Scores the chosen models once on the test weeks | Final results tables, `lasso_predicted_vs_actual.png`, `decision_tree_confusion_matrix.png` |

Notebook 2 needs the output of notebook 1. Notebooks 4–7 need notebook 3. The EDA figures are drawn by the small notebooks in `figures/`, which can be run after notebook 3.

Each notebook takes under a few minutes to run.

## Fixed settings

- Random seed: 42
- High-strain threshold: next week's occupancy of 0.90 or above
- Test set: the last 20% of the data by week (June 20 to August 15, 2026), with no shuffling
- Cross-validation: time-ordered, 5 folds (`TimeSeriesSplit`), on development weeks only
