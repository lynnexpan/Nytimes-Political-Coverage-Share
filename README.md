# Are We Becoming More Political? NYT Coverage, 2000–2023

This project measures the share of New York Times articles that are about politics each month, from January 2000 to April 2023. It forecasts what that share would have been after June 2015 (when Donald Trump announced his campaign) if nothing had changed, using SARIMAX and Prophet models, and compares the forecast with what actually happened.

All of the code is in one Jupyter notebook: `nyt_politics_analysis_v4.ipynb`.

## Files

| File | What it is |
|---|---|
| `nyt_politics_analysis_v4.ipynb` | the analysis notebook |
| `nyt-metadata.csv` | raw NYT Archive API metadata (about 2.2 million articles, 4.6 GB); not included because of its size |
| `nyt_slim.csv.gz` | smaller cleaned copy of the raw file (about 150 MB), created by the notebook |

## Requirements

- Python 3
- Jupyter (Notebook or JupyterLab)
- These packages:

```
pip install numpy pandas matplotlib statsmodels prophet jupyter
```

## How to run

1. Put the notebook and the data in the same folder. Use either:
   - `nyt_slim.csv.gz` (fastest), or
   - `nyt-metadata.csv`, the raw file. The notebook creates `nyt_slim.csv.gz` from it the first time it runs, which takes several minutes.
2. Open the notebook in Jupyter from that folder.
3. Choose **Kernel → Restart & Run All**.

If `nyt_slim.csv.gz` is already in the folder, the notebook skips the preprocessing step and does not need the raw file. To rebuild it from the raw file, delete `nyt_slim.csv.gz` before running.

After preprocessing, the rest of the notebook takes a few minutes to run, mostly to fit the models.

## Notes

- Prophet's results can differ slightly between Prophet versions, so its holdout scores and forecasts may not match the saved outputs exactly. Everything else, including the SARIMAX results, should match.
- The notebook prints progress tables and shows all plots inline. It does not write any files except `nyt_slim.csv.gz`.
