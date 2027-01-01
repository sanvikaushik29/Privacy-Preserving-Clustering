<p align="center">
  <img src="header-dark.png" width="100%" alt="GitHub Banner">
</p>
# 🏥 Privacy-Preserving Clustering for Healthcare Data

**A comparative study of clustering-based noise addition for healthcare data anonymization**

> How can we learn from patient data while exposing less about the individual patient?

## The problem

Healthcare data can help researchers find patterns, such as groups of patients with similar clinical characteristics. It is also deeply personal. Removing names and ID numbers is often not enough, because a combination of other details can still point to a person.

One answer is to add **noise**: small random changes to the values before the data is shared. But noise added without care can blur the very patterns that made the data useful.

## Our idea

Instead of treating every data point the same way, we let the structure of the clusters guide how noise is added. We study this across three families of clustering:

| Approach | How noise is guided | Notebook |
|---|---|---|
| **DBSCAN** (density-based) | Acts where cluster value ranges overlap, moving values toward their own cluster's median | [View](dbscan%20noise%20addition%20approach.ipynb) |
| **K-Medoids** (partitional) | Scales the noise by how spread out each cluster is | [View](kmedoids%20noise%20addition%20approach.ipynb) |
| **Agglomerative** (hierarchical) | Keeps noisy values within each attribute's observed range | [View](agglomerative%20noise%20addition%20approach.ipynb) |

Each is compared with unguided noise, using measures such as the Adjusted Rand Index (ARI), where a higher score means the clusters agree better with the known classes.

## Why it matters for healthcare

Work in this direction could help with:

- **Research collaboration:** hospitals and researchers sharing data with less exposure of individual values
- **Patient stratification:** finding groups with similar profiles in protected data
- **Trust:** giving patients more confidence that their information is handled carefully
- **Informed choices:** showing how much analytical quality is traded for perturbation

## What we found

- **The method can help.** With Ward clustering on breast cancer data at noise level 1.0, ARI fell from 0.575 to 0.301 with unguided noise, but only to 0.397 with range-limited noise.
- **DBSCAN showed a clear example.** On breast cancer data with Laplace noise at level 0.2, the loss in ARI was 0.023 with our method against 0.205 without it.
- **It does not always win.** Results depend on the algorithm, dataset and noise level. On the Wine data, range-limited noise did worse at higher noise levels.

## Explore the dashboard

Download [`Noise_clustering_dashboard.html`](frontend/Noise_clustering_dashboard.html) and open it in a browser to compare algorithms, datasets and noise levels visually.

## Datasets

Wisconsin Breast Cancer, Pima Indians Diabetes, Heart Disease and Wine. In the K-Medoids experiments, the data labelled "Pima" is a randomly generated stand-in.

## Limitations and future work

This is an academic study on benchmark data. It measures how well clusters survive noise, and does **not** prove that individuals cannot be re-identified. Next steps include formal privacy measures such as differential privacy, attack-based testing and larger clinical datasets.
