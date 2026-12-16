# Are We Becoming More Political? NYT Coverage, 2000–2023

DSCC 275 final project. Did the share of New York Times coverage devoted to politics change after Donald Trump entered politics (campaign announced June 2015)?

## Approach

1. Flag each article as political from its NYT subject and organization tags (12 core politics tags).
2. Build a monthly series: political articles as a share of tagged news articles, January 2000 – April 2023.
3. Fit SARIMAX models on January 2000 – May 2015, pick the best on two holdout periods, and forecast June 2015 onward as a "no-change" counterfactual.
4. Repeat with Prophet and compare SARIMAX, Prophet and a naive forecast (RMSE, MAE, MSE).
5. Refit on all data and forecast to December 2028.

All steps and results are in [`nyt_politics_analysis.ipynb`](nyt_politics_analysis.ipynb).

## Data

The raw data is too large for GitHub, so download it yourself:

1. Download the Kaggle dataset [NYT Articles: 2.1M+ (2000-Present)](https://www.kaggle.com/datasets/aryansingh0909/nyt-articles-21m-2000-present) (NYT Archive API metadata, about 2.2M articles).
2. Unzip it and put `nyt-metadata.csv` (4.6 GB) in this folder, next to the notebook.

The first run reads the columns it needs and saves a smaller file, `nyt_slim.csv.gz`. This takes a few minutes. Later runs load the small file directly.

## How to run

Install the packages:

```
pip install pandas numpy matplotlib statsmodels prophet
```

Then open `nyt_politics_analysis.ipynb` and run all cells.

The notebook shows plots but does not save any image files. We saved figures manually.
