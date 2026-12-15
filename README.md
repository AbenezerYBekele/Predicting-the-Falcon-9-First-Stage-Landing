# Predicting the Falcon 9 First-Stage Landing

Can we predict, before launch, whether a SpaceX Falcon 9 first stage will land successfully? SpaceX prices launches at about $62M against $165M+ for competitors, largely because it reuses the first stage, so the landing outcome is a good proxy for the cost of a launch.

This is my capstone for the **IBM Data Science Professional Certificate**. The data comes from the course: 90 Falcon 9 launches from 2010 to 2020, collected from the SpaceX REST API and Wikipedia launch tables.

**Stack:** Python · pandas · NumPy · Matplotlib · Seaborn · Folium · scikit-learn

## Notebooks

Read them in this order:

| # | Notebook | What it covers | Open |
|---|---|---|---|
| 1 | [`Falcon9_Landing.ipynb`](Falcon9_Landing.ipynb) | EDA and feature engineering: success by flight number, payload, launch site, orbit and year; one-hot encoding into an 83-column feature matrix | [Colab](https://colab.research.google.com/github/AbenezerYBekele/Predicting-the-Falcon-9-First-Stage-Landing/blob/main/Falcon9_Landing.ipynb) |
| 2 | [`spacex_launch_site_analysis.ipynb`](spacex_launch_site_analysis.ipynb) | Interactive Folium maps: launch sites, outcomes per launch, and distances to coastline, railway, highway and city (haversine) | [Colab](https://colab.research.google.com/github/AbenezerYBekele/Predicting-the-Falcon-9-First-Stage-Landing/blob/main/spacex_launch_site_analysis.ipynb) |
| 3 | [`falcon9_landing_prediction.ipynb`](falcon9_landing_prediction.ipynb) | Logistic Regression, SVM, Decision Tree and KNN, each tuned with 10-fold `GridSearchCV`, then compared on a held-out test set | [Colab](https://colab.research.google.com/github/AbenezerYBekele/Predicting-the-Falcon-9-First-Stage-Landing/blob/main/falcon9_landing_prediction.ipynb) |

GitHub doesn't render Folium maps, so open notebook 2 in Colab to see them.

## Findings

- **Experience matters.** Landing success went from 0% (2010–2013) to 90% in 2019, and in LEO it rises with flight number.
- **Orbit matters on its own.** GTO, a high-energy orbit, lands only about 52% of the time; SSO, GEO, HEO and ES-L1 landed every time in this data.
- **Launch site mostly reflects payload limits.** VAFB SLC-4E never launched more than ~9,600 kg; the Florida pads went up to 15,600 kg.
- **Every launch site is close to a coastline**, so failed ascents come down over water.
- **The models:** all four beat the ~67% baseline of always predicting "landed". With only 18 test launches, one prediction moves accuracy by about 5.6 points, and in the saved run all four score the same on the test set (0.83). Cross-validation separates them by a few points at most. I report that as a tie rather than pick a winner the data can't support.

## Run it

Use the Colab links above. To run locally:

```bash
pip install pandas numpy matplotlib seaborn folium scikit-learn
jupyter notebook
```

The notebooks download their CSVs from the IBM course's public storage when they run.
