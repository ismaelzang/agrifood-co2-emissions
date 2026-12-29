# Agri-Food CO2 Emissions

> Exploring and predicting agri-food CO2 emissions per country (1990-2020): exploratory analysis,
> a Delta Lake pipeline on Azure Databricks, a predictive model and an interactive Streamlit app.

## Objective
Understand the patterns and trends in agri-food emissions, identify the factors that drive them,
and turn the findings into a model that can predict emissions for a given country, year and context.

## Architecture
```mermaid
flowchart LR
    A[Kaggle CSV<br/>FAO / IPCC data] --> B[(Delta bronze)]
    B --> C[(Delta silver<br/>cleaned)]
    C --> D[EDA<br/>Plotly / Matplotlib]
    C --> E[Model training<br/>scikit-learn + MLflow]
    E --> F[Streamlit app<br/>predictions]
```

## Tech stack
Azure Databricks, Delta Lake, PySpark, Python (pandas, scikit-learn, Plotly, Matplotlib), MLflow, Streamlit

## Data
Agri-food CO2 emission dataset (FAOSTAT / IPCC), 1990-2020, one row per country and year:
emissions by source (fires, fertilizers, transport, waste...), population, temperature change.
Download the CSV from Kaggle and place it in `data/Agrofood_co2_emission.csv`.

Cleaning decisions:
- the FAO aggregate `China` is removed (it already includes `China, mainland`, Hong Kong, Macao and Taiwan),
- duplicates are dropped, column names are normalised, continents are derived from country names,
- `Average_Temperature_Celsius` is a temperature *change* (anomaly), not an absolute temperature.

## Key findings
<!-- Fill in with your own results after running the analysis, for example: -->
- Global emissions vs. temperature change (1990-2020): ...
- Top emitting countries in 2020: ...
- Per-capita vs. total emissions by continent: ...

![Top 30 countries](reports/figures/top30_countries_2020.png)
![Continents](reports/figures/continents_2020.png)

## Predictive model
Random forest predicting `total_emission` from country, year, temperature change and rural/urban
population. The sector columns are deliberately excluded: they add up to the target and would leak it.
Evaluation is chronological (train before 2016, test from 2016) and compared to a naive baseline
("same value as the last year seen").

| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Random forest | ... | ... | ... |
| Baseline (last value) | ... | ... | ... |

<!-- Paste the numbers printed by `python -m src.train` (also saved in models/metrics.json). -->

## Getting started
```bash
git clone https://github.com/ismaelzang/agrifood-co2-emissions.git
cd agrifood-co2-emissions
pip install -r requirements.txt

python -m src.eda --data data/Agrofood_co2_emission.csv     # figures in reports/figures/
python -m src.train --data data/Agrofood_co2_emission.csv   # model in models/
streamlit run app/streamlit_app.py                          # interactive app
```
On Databricks, run `databricks/01_ingest_to_delta.py` to build the bronze and silver Delta tables.

## Project structure
```
databricks/   notebook: CSV -> Delta bronze/silver
src/          data preparation, EDA, model training
app/          Streamlit interface
reports/      generated figures
```

## Limitations and next steps
- Predictions are made on demand through the app (not a streaming service); a next step is a Databricks
  Model Serving endpoint fed by a scheduled Delta pipeline.
- Tree models cannot extrapolate trends beyond the training range: try gradient boosting on year-over-year changes.

## Author
Ismaël Zang - [LinkedIn](https://www.linkedin.com/in/ismaelzang)
