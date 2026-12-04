# Exoplanet Clustering

## Project Overview

This project explores the use of unsupervised machine learning to identify meaningful groups of exoplanets based on their physical and orbital characteristics. Our goal is to investigate whether clustering algorithms can reveal distinct planetary populations without predefined classifications.

## Dataset

The dataset was obtained from the NASA Exoplanet Archive's Planetary Systems table on November 30, 2026.

- Source: https://exoplanetarchive.ipac.caltech.edu/
- Original dataset: 40,428 records and 92 columns
- Unique exoplanets: 6,473
- Cleaned dataset: 1,467 exoplanets

The four features selected for clustering are:

- Planetary radius (`pl_rade`)
- Planetary mass (`pl_bmasse`)
- Orbital period (`pl_orbper`)
- Host star effective temperature (`st_teff`)

## Project Files

- `DataPrep_EDA.ipynb` — Data cleaning, exploratory data analysis, feature selection, and preprocessing.
- `Modeling.ipynb` — Preliminary K-means clustering, model evaluation, PCA visualization, and cluster profiling.
- `PS_2026.11.30_07.09.06.csv` — Original exoplanet dataset.
- `exoplanets_sample.csv` — A reproducible random sample of 500 records from the original dataset, provided for submission purposes.

## Methods

1. Select one default record per exoplanet.
2. Remove observations with missing feature values.
3. Apply logarithmic transformations to reduce skewness.
4. Standardize the transformed features.
5. Apply K-means clustering using different values of K.
6. Evaluate clustering results using inertia and silhouette scores.
7. Visualize clusters using PCA.
8. Examine cluster characteristics using median feature values and a heatmap.

## Preliminary Results

K-means clustering was evaluated using K values ranging from 2 to 10. The K = 2 model achieved the highest silhouette score of 0.4315, while the K = 4 model achieved a comparable score of 0.4225.

K = 4 was selected as the preferred preliminary model because it revealed more detailed distinctions between planetary populations:

- Longer-period giant planets.
- Smaller planets around relatively warmer stars.
- Large, short-period planets with characteristics consistent with hot Jupiters.
- Smaller planets around cooler stars.

The first two principal components explained approximately 78.95% of the variance in the preprocessed dataset.

These results are preliminary and do not represent definitive astronomical classifications.

## Limitations

- Significant data loss because of missing feature values.
- Selection bias toward planets discovered through the transit method.
- Potential influence of extreme observations.
- Overlap between some clusters.

## Future Work

- Compare K-means with hierarchical clustering.
- Evaluate cluster stability.
- Investigate the influence of extreme values.
- Further examine the astronomical significance of the identified populations.
- Complete the final report and presentation.

## Technologies and Libraries

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Running the Project

Install the required Python libraries:

`pip install pandas numpy matplotlib seaborn scikit-learn jupyterlab`

Ensure that the original dataset is located in the same directory as the notebooks.

Open JupyterLab and run `DataPrep_EDA.ipynb` and `Modeling.ipynb`. Both notebooks can be executed independently.