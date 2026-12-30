# Privacy-Preserving Clustering using Noise Addition

A comparative study of how noise added for data anonymization affects clustering quality, using K-Medoids, DBSCAN and Agglomerative Hierarchical clustering, with an interactive dashboard.

## Repository structure

| Path | Contents |
|---|---|
| `finalDBSCAN_1.ipynb` | DBSCAN experiments (Breast Cancer, Pima Diabetes, Heart Disease) |
| `kmedoids__1_.ipynb` | K-Medoids experiments (Breast Cancer, synthetic stand-in for Pima, Wine) |
| `2send.ipynb` | Agglomerative experiments (Breast Cancer, Pima Diabetes, Wine) |
| `frontend/Noise_clustering_dashboard.html` | Interactive dashboard of the results |

## Method

1. Standardise the data and cluster it (baseline).
2. Add noise and cluster again (unconstrained noise).
3. Add constrained noise and cluster again. The constraint differs by algorithm:
   - **DBSCAN:** noise where cluster value ranges overlap, pushing values toward the cluster median.
   - **K-Medoids:** noise level scaled by each cluster's spread.
   - **Agglomerative:** noisy values clipped to each attribute's dataset-wide min and max.
4. Compare clustering quality, mainly using the Adjusted Rand Index (ARI).

The constrained methods do not reduce ARI loss in every case. The experiments measure clustering utility and do not provide a formal privacy guarantee.

## Running the dashboard

Open `frontend/Noise_clustering_dashboard.html` in a browser.

## Running the notebooks

DBSCAN and Agglomerative:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

They download some datasets, so an internet connection is needed.

K-Medoids needs `scikit-learn-extra` with older library versions. Use a separate Python 3.11 environment:

```bash
pip install numpy==1.26.4 pandas==2.2.2 scikit-learn==1.4.2 scikit-learn-extra==0.3.0 matplotlib ucimlrepo jupyter
```

## Note on data

`kmedoids__1_.ipynb` has `USE_REAL_PIMA = False`, so its "Pima" results come from randomly generated data, not patient records. Set it to `True` to use the real dataset.

## Team

Rose Bhardwaj, Sanjusha Setti Bellala, Sanvi Kaushik

Guide: Dr. Shashidhar V, Department of CSE, RV Institute of Technology and Management, Bengaluru
