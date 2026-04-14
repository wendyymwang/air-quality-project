# Beijing Air Quality and EV Market Analysis

This repository is a portfolio-ready data analytics project that combines Python, SQL, exploratory data analysis, and statistical modeling to study environmental and market trends in China. The work focuses on Beijing air quality patterns and connects them with electric vehicle sales and weather conditions through notebook-based analysis.

## Project Highlights

- Built end-to-end data workflows in Jupyter notebooks using `pandas`, `NumPy`, `requests`, and `sqlite3`
- Queried API-based air quality data and combined it with local CSV datasets
- Performed exploratory data analysis with `matplotlib` and `seaborn`
- Wrote SQL queries using joins, aggregations, views, window functions, and subqueries
- Applied regression modeling with `scikit-learn` and `statsmodels`
- Structured findings into reproducible notebook deliverables suitable for GitHub presentation

## Tech Skills Demonstrated

- Python for data cleaning, transformation, and analysis
- SQL for relational querying, joins, ranking, and trend analysis
- Data wrangling with `pandas`
- API consumption with `requests`
- Data visualization with `matplotlib` and `seaborn`
- Exploratory data analysis and summary statistics
- Linear regression and model interpretation
- Jupyter Notebook workflows
- GitHub-ready project organization and documentation

## Project Questions

1. How does PM2.5 concentration change over time in Beijing?
2. What seasonal or monthly patterns appear in air pollution data?
3. How do weather conditions relate to PM2.5 levels?
4. How has electric vehicle adoption changed over time in China?
5. Can SQL-based analysis help connect EV sales trends with air quality measures?

## Repository Structure

```text
.
├── data/
│   └── README.md
├── notebooks/
│   ├── beijing-air-quality-analysis.ipynb
│   └── sql-ev-and-air-quality-analysis.ipynb
├── requirements.txt
└── README.md
```

## Notebooks

- [beijing-air-quality-analysis.ipynb](/Users/wendy_w/Documents/New project/notebooks/beijing-air-quality-analysis.ipynb) explores Beijing air pollution trends, visualizes PM2.5 behavior, and uses regression to study environmental relationships.
- [sql-ev-and-air-quality-analysis.ipynb](/Users/wendy_w/Documents/New project/notebooks/sql-ev-and-air-quality-analysis.ipynb) demonstrates SQL-centered analysis by loading cleaned datasets into SQLite and answering business-style questions with structured queries.

## How To Run

1. Create and activate a Python environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Place the required CSV files in [data/README.md](/Users/wendy_w/Documents/New project/data/README.md).
4. Open the notebooks in Jupyter Lab or Jupyter Notebook and run the cells in order.

## Notes

- The notebook versions in `notebooks/` are cleaned and renamed for portfolio presentation.
- Partner attribution was removed from the published notebook copy so the repository presents as an individual portfolio project.
- A few source datasets are not included in the repository; placeholders and expected filenames are documented in the `data/` folder.
