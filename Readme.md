# COVID-19 — Geospatial Data Science

**Python · Exploratory analytics · Geographic visualization**

An exploratory project examining the geographic and temporal distribution of reported COVID-19 infections. Its existing documentation identifies country/region, geographic coordinates and observation dates as core inputs.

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

Open the notebook in Jupyter, review its imports and data paths, and use the supplied datasets where licensing permits. Exact package versions and source provenance must be checked before rerunning.

## Limitations

Reported infections are affected by testing coverage, reporting practices and population differences. Descriptive geographic patterns do not establish causal or epidemiological conclusions. The diagram summarizes the documented study workflow; notebook execution and exact transformations were not independently verified.

Author: [Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7)
