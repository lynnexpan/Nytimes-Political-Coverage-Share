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

The dataset is in the [`data/`](data/) folder: all 2,190,891 articles (January 2000 – May 2025), one row per article, split into 5 files (`nyt_slim_part1.csv.gz` to `nyt_slim_part5.csv.gz`) so each file fits on GitHub. The notebook loads these directly, so no download is needed.

It comes from the Kaggle dataset [NYT Articles: 2.1M+ (2000-Present)](https://www.kaggle.com/datasets/aryansingh0909/nyt-articles-21m-2000-present) (NYT Archive API metadata). The original `nyt-metadata.csv` is 4.6 GB, too large for GitHub, so we keep only the columns the analysis needs: `headline, keywords, pub_date, document_type, news_desk, section_name, type_of_material, _id, subsection_name`.

To rebuild the `data/` files from the original: download the Kaggle dataset, put `nyt-metadata.csv` in this folder, delete the `data/` folder, and run the notebook (the first step takes a few minutes).

## How to run

Install the packages:

```
pip install pandas numpy matplotlib statsmodels prophet
```

Then open `nyt_politics_analysis.ipynb` and run all cells.

The notebook shows plots but does not save any image files. We saved figures manually.
