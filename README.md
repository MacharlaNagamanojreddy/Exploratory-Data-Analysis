<div align="center">

# Exploratory Data Analysis: Global Terrorism Database

**A Python notebook that explores nearly five decades of terrorism incident data: when, where, how and against whom.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[Dataset](#dataset) · [What it covers](#what-it-covers) · [Figures](#figures) · [Method](#method) · [Run it](#run-it) · [Limitations](#known-limitations)

</div>

The notebook loads the Global Terrorism Database, gives its columns readable names, cleans the casualty counts and answers descriptive questions with charts.

![Number of attacks by region, per year, 1970 to 2017](docs/figures/03-attacks-by-region-over-time.png)

**Stack:** Python · pandas · NumPy · seaborn · Matplotlib · Jupyter

## Dataset

| | |
|---|---|
| File | `globalterrorismdb_0718dist.csv` |
| Incidents | **181,691** |
| Columns kept | 18 of the original columns, renamed |
| Period shown in the charts | 1970 to 2017 |

The data is not stored in this repo. The Global Terrorism Database is maintained by START at the University of Maryland, and its terms of use apply. See [Run it](#run-it).

## What it covers

| Question | Chart |
|---|---|
| How many incidents happened each year? | Count plot by year |
| How many people were killed and wounded each year? | Bar charts of killed and wounded per year |
| Which regions were affected, and how did that change over time? | Area plot of incidents by region and year |
| Which countries saw the most incidents? | Bar chart of the top 10 countries |
| Who or what was targeted? | Count plot by target type |
| What methods of attack were used? | Count plot by attack type |
| Which numeric fields move together? | Correlation heatmap |

## Figures

| Incidents per year | People killed and wounded per year |
|---|---|
| ![Attacks per year](docs/figures/01-attacks-per-year.png) | ![Killed and wounded per year](docs/figures/02-killed-wounded-per-year.png) |

| Top 10 countries | Target types |
|---|---|
| ![Top 10 countries](docs/figures/04-top-10-countries.png) | ![Target types](docs/figures/05-target-types.png) |

| Methods of attack | Correlation heatmap |
|---|---|
| ![Attack methods](docs/figures/06-attack-methods.png) | ![Correlation heatmap](docs/figures/07-correlation-heatmap.png) |

## Method

```mermaid
flowchart LR
    A["Load CSV<br/>(ISO-8859-1)"] --> B["Rename and select<br/>18 columns"] --> C["Clean<br/>missing Killed and<br/>Wounded set to 0"]
    C --> D["Derive<br/>Casualty = Killed + Wounded"] --> E["Visualise<br/>seaborn and Matplotlib"]
```

1. **Load:** read the CSV (`ISO-8859-1` encoding) and look at its columns and summary statistics.
2. **Rename and select:** give the cryptic column names readable ones (`iyear` to `Year`, `country_txt` to `Country`, and so on) and keep 18 columns, including location, attack type, target, weapon and casualty counts.
3. **Clean:** count missing values per column and treat missing `Killed` and `Wounded` counts as 0.
4. **Derive:** add a `Casualty` column (`Killed` plus `Wounded`).
5. **Visualise:** the charts listed above.

## Run it

```bash
git clone https://github.com/MacharlaNagamanojreddy/Exploratory-Data-Analysis.git
cd Exploratory-Data-Analysis
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook "project 1.ipynb"
```

Download the dataset from START and keep the file name `globalterrorismdb_0718dist.csv`. In the notebook, change the `pd.read_csv(...)` path in the first data cell to where you saved it. It currently points at a folder on the author's machine.

## Project structure

```text
Exploratory-Data-Analysis/
├── project 1.ipynb      # Loading, cleaning and all visualisations
└── docs/figures/        # Charts exported from the notebook
```

## Known limitations

- **Missing values are filled with 0.** More than 10,000 incidents have no `Killed` count, and treating them as 0 understates deaths wherever the number is simply unknown.
- **Descriptive only.** The notebook shows counts and trends and makes no causal claims.
- **Counts across eras need care.** How incidents were recorded changed over time, so a rise in a chart is not automatically a rise in events.

## Author

**Macharla Naga Manoj Reddy** · [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Macharla Naga Manoj Reddy.
