# Exoplanet Clustering

## Project Overview

This project investigates whether unsupervised machine learning can identify meaningful populations of exoplanets based on their physical, orbital, and stellar characteristics.

The project compares K-means and hierarchical clustering, evaluates different hyperparameters, and investigates the robustness of the resulting clusters.

## Data Source

The dataset was obtained from the NASA Exoplanet Archive on November 30, 2026.

https://exoplanetarchive.ipac.caltech.edu/

The original dataset contains 40,428 records and 92 variables, representing 6,473 unique exoplanets.

The selected features were:

- Planetary radius
- Planetary mass
- Orbital period
- Host star effective temperature

## Methodology

- Removed duplicate planetary records using the default flag.
- Investigated missing values and discovery method bias.
- Applied logarithmic transformation and standardization.
- Evaluated K-means with K ranging from 2 to 10.
- Evaluated hierarchical clustering using Ward, average, and complete linkage.
- Compared models with and without planetary mass.
- Evaluated 108 clustering configurations.
- Tested robustness through random initialization, subsampling, and outlier removal.
- Used PCA and cluster profiles to visualize and interpret results.

## Final Model

The selected model is K-means with K = 4, using planetary radius, orbital period, and host star temperature on 1,467 exoplanets.

| Evaluation Metric | Result |
|---|---:|
| Silhouette Score | 0.4349 |
| Davies-Bouldin Index | 0.9441 |
| Agreement with Ward Linkage (ARI) | 0.7885 |
| Mean Random Seed Stability (ARI) | 0.9997 |
| Mean Subsampling Stability (ARI) | 0.9777 |
| Outlier Removal Stability (ARI) | 0.9327 |

## Key Findings

The selected model identified four planetary populations:

1. Smaller planets orbiting cooler stars.
2. Larger planets with longer orbital periods.
3. Large, short-period planets resembling hot Jupiter candidates.
4. Smaller planets orbiting relatively warmer stars.

Planetary radius and mass exhibited a strong positive correlation of 0.87 after logarithmic transformation.

Removing planetary mass preserved much of the original four-cluster structure, achieving an ARI of 0.8104 between the models with and without mass.

Removing mass also increased the number of available complete observations from 1,467 to 4,682. However, the expanded dataset exhibited weaker cluster separation and greater sensitivity to subsampling.

Average and complete hierarchical linkage achieved high silhouette scores but produced extremely imbalanced clusters, demonstrating the limitations of relying on a single evaluation metric.

## Limitations

- Missing astronomical measurements.
- Discovery method bias toward transit-discovered planets.
- Overlapping cluster boundaries.
- Limited generalizability to the broader exoplanet population.
- Statistical clusters do not necessarily represent established astronomical classifications.

## Repository Contents

| File | Description |
|---|---|
| DataPrep_EDA.ipynb | Initial data preparation and exploratory analysis |
| Modeling.ipynb | Preliminary clustering experiments |
| Final_Report.ipynb | Complete final analysis, results, and conclusions |
| PS_2026.11.30_07.09.06.csv | Original NASA dataset |
| exoplanets_sample.csv | Small sample of the original data |
| README.md | Project documentation |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Running the Project

Install the required dependencies:

    pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Open Final_Report.ipynb in Jupyter Notebook or JupyterLab.

Ensure the original CSV dataset is located in the same directory as the notebook, then run all cells from top to bottom.

The final report is standalone and does not require running the previous notebooks.