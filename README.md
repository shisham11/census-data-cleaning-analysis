# Census Data Cleaning and Analysis

Cleaning and analysing a census of 10,355 residents in 3,629 households to advise a local council on what to build on a vacant plot and where to invest.

**Tools:** Python, pandas, NumPy, SciPy, Matplotlib, Seaborn
**Context:** MSc Artificial Intelligence and Data Science, University of Hull (Fundamentals of Data Science module, 2026)

## Highlights

**Data quality work**
- Found and fixed 36 under-18 residents recorded as married, widowed or divorced, 19 whitespace-only health entries and 2 invalid religion entries.
- Recovered 11 missing surnames from the head of household, and filled 731 missing relationships (727 lodgers, 4 other relatives) using household rules.
- Grouped 477 rare job titles into six occupation categories (employed, school student, retired, university student, unemployed, young child).
- Tested age and household size for outliers with both IQR and z-score methods and capped them with a documented rule.

**Findings**
- 23.5% of residents are under 18, 64.8% working age and 11.7% aged 65+, a dependency ratio of 54.3.
- Mean household size is 2.85 (median 2). A quarter of homes have one person, and 5.2% have six or more.
- Household size falls with the mean age of residents (slope −5.1 years per extra person, R² 0.195, p < 0.001).
- 11.4% of residents are lodgers.

![Age pyramid](images/fig1_age_pyramid.png)
![Household size vs age](images/fig9_hhsize_vs_age_regression.png)

## Project structure

```
census_cleaning_analysis.ipynb   cleaning, outlier checks, analysis and statistical tests
results.json                     every number quoted in the report, written by the notebook
images/                          figures used in the report
requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook census_cleaning_analysis.ipynb
```

The census file (`T2_A24_census3.xlsx`) is a synthetic dataset of a fictional town, supplied by the university, and isn't included here.

## Author

Shisham Bhattarai, MSc AI and Data Science, University of Hull
