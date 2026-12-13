<div align="center">

# Exploratory Data Analysis: Global Terrorism Database

**A Python notebook that explores decades of terrorism incident data: when, where, how and against whom.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[What it covers](#what-it-covers) · [Method](#method) · [Run it](#run-it)

</div>

## What it covers

The notebook works through the Global Terrorism Database (`globalterrorismdb_0718dist.csv`) and answers descriptive questions with charts:

| Question | Chart |
|---|---|
| How many incidents happened each year? | Count plot by year |
| How many people were killed and wounded each year? | Bar charts of killed and wounded per year |
| Which regions were affected, and how did that change over time? | Area plot of incidents by region and year |
| Which countries saw the most incidents? | Bar charts of the top 10 countries |
| Who or what was targeted? | Count plot by target type |
| What methods of attack were used? | Count plot by attack type |
| Which numeric fields move together? | Correlation heatmap |

## Method

1. **Load:** read the CSV (`ISO-8859-1` encoding) and look at its columns and summary statistics.
2. **Rename and select:** give the cryptic column names readable ones (`iyear` to `Year`, `country_txt` to `Country`, and so on) and keep 18 relevant columns, including location, attack type, target, weapon and casualty counts.
3. **Clean:** count missing values per column and treat missing `Killed` and `Wounded` counts as 0.
4. **Derive:** add a `Casualty` column (`Killed` plus `Wounded`).
5. **Visualise:** the charts listed above, drawn with seaborn and Matplotlib.

## Run it

The dataset is not stored in this repo. The Global Terrorism Database is maintained by START at the University of Maryland, and its terms of use apply. Download it from them and keep the file name `globalterrorismdb_0718dist.csv`.

```bash
git clone https://github.com/MacharlaNagamanojreddy/Exploratory-Data-Analysis.git
cd Exploratory-Data-Analysis
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook "project 1.ipynb"
```

In the notebook, change the `pd.read_csv(...)` path in the first data cell to where you saved the file. It currently points at a folder on the author's machine.

## Files

| File | Purpose |
|---|---|
| [`project 1.ipynb`](<project 1.ipynb>) | Loading, cleaning and all visualisations |

## Ideas for next steps

- Plot incidents on a map using the `latitude` and `longitude` columns.
- Break the yearly trend down by region or attack type.
- Rank the most active groups, and add confidence notes where the group is unknown.

## Author

**Macharla Naga Manoj Reddy** · [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)
