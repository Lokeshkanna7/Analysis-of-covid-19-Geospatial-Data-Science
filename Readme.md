# COVID-19 — Geospatial Data Science

**Python · Exploratory analytics · Geographic visualization**

An exploratory project examining the geographic and temporal distribution of reported COVID-19 infections. Its existing documentation identifies country/region, geographic coordinates and observation dates as core inputs.

## Reading a spike

If a country reports cumulative totals of 100, 130 and 125, the two changes are +30 and −5. The negative value can signal a correction. Keep it visible when investigating the largest daily change.

```bash
python -m pip install jupyterlab pandas numpy matplotlib seaborn shapely "geopandas<1"
jupyter lab "code/analysis of covid19 .ipynb"
```

## Documented analytical workflow

```mermaid
flowchart TD
 A[COVID-19 datasets] --> B[Country region and date records]
 B --> C[Exploratory analysis notebook]
 C --> D[Country comparisons]
 C --> E[Geographic visualization]
 D --> F[Descriptive interpretation]
 E --> F
```

## Repository contents

- [Analysis notebook](code/analysis%20of%20covid19%20.ipynb)
- [Datasets](datasets)

The original documentation reports visual comparisons for India, France, the United Kingdom and Canada.

## Reproduction

Set the notebook input path to `../datasets/covid19_Confirmed_dataset.csv` when running from code/. The pandas steps aggregate by country and compute first differences. GeoPandas draws point geometries on a world map. Exact package versions and source provenance must be checked before rerunning.

## Limitations

Reported infections are affected by testing coverage, reporting practices and population differences. Descriptive geographic patterns do not establish causal or epidemiological conclusions. The diagram summarizes the documented study workflow; notebook execution and exact transformations were not independently verified.

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
