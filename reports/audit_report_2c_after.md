# VAE Anomaly Audit Report: Batch of 200 Images

# Anomaly Audit Report: VAE Batch Inspection

## Methodology
We audited a batch of 200 handwritten-digit images (IDs 0 to 199) using a Variational Autoencoder (VAE) trained exclusively on normal digits. 

1. **Reconstruction Scoring:** Each image was passed through the VAE to compute its reconstruction error score. Higher scores indicate unusual input patterns or degradation relative to the training distribution. The anomaly threshold was set at **108.5** (the 95th percentile of reconstruction scores on normal training digits).
2. **Latent Space Neighbour Analysis:** For images scoring above or near the threshold, we extracted the distance to the 5 nearest normal training digits in the latent space and computed the percentile of that distance among normal images. Images with isolation percentiles exceeding 95 were scrutinized for structural anomalies.
3. **Contact Sheet Evidence:** A visual contact sheet of all flagged candidates was compiled for inspection.

---

## Flagged Anomalous Images

We flagged 19 images whose reconstruction error exceeded the 108.5 threshold. Below is the detailed breakdown of their scores and neighbour evidence:

* **ID 152**: Score = 152.3 | Latent Neighbour Distance Percentile = 91.0 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 2.64)
* **ID 32**: Score = 141.5 | Latent Neighbour Distance Percentile = 97.8 | Nearest Neighbours: [3, 8, 8, 8, 8] (dist: 2.93)
* **ID 153**: Score = 132.9 | Latent Neighbour Distance Percentile = 94.6 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 2.77)
* **ID 29**: Score = 127.3 | Latent Neighbour Distance Percentile = 99.7 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 3.32)
* **ID 25**: Score = 126.1 | Latent Neighbour Distance Percentile = 91.8 | Nearest Neighbours: [8, 8, 8, 8, 8] (dist: 2.66)
* **ID 19**: Score = 126.0 | Latent Neighbour Distance Percentile = 94.0 | Nearest Neighbours: [2, 2, 2, 2, 2] (dist: 2.74)
* **ID 98**: Score = 125.0 | Latent Neighbour Distance Percentile = 69.7 | Nearest Neighbours: [0, 0, 0, 0, 0] (dist: 2.26)
* **ID 130**: Score = 123.8 | Latent Neighbour Distance Percentile = 99.8 | Nearest Neighbours: [9, 7, 7, 7, 7] (dist: 3.43)
* **ID 77**: Score = 122.1 | Latent Neighbour Distance Percentile = 95.2 | Nearest Neighbours: [5, 8, 8, 8, 8] (dist: 2.80)
* **ID 11**: Score = 117.6 | Latent Neighbour Distance Percentile = 90.0 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 2.61)
* **ID 78**: Score = 116.5 | Latent Neighbour Distance Percentile = 78.2 | Nearest Neighbours: [5, 3, 3, 5, 5] (dist: 2.38)
* **ID 71**: Score = 114.7 | Latent Neighbour Distance Percentile = 62.4 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 2.17)
* **ID 121**: Score = 112.3 | Latent Neighbour Distance Percentile = 75.3 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 2.34)
* **ID 181**: Score = 112.0 | Latent Neighbour Distance Percentile = 92.9 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 2.69)
* **ID 24**: Score = 111.4 | Latent Neighbour Distance Percentile = 63.7 | Nearest Neighbours: [8, 8, 8, 8, 8] (dist: 2.19)
* **ID 83**: Score = 110.6 | Latent Neighbour Distance Percentile = 68.3 | Nearest Neighbours: [9, 9, 9, 9, 9] (dist: 2.24)
* **ID 15**: Score = 110.2 | Latent Neighbour Distance Percentile = 99.0 | Nearest Neighbours: [9, 9, 7, 7, 9] (dist: 3.10)
* **ID 40**: Score = 108.6 | Latent Neighbour Distance Percentile = 31.4 | Nearest Neighbours: [6, 6, 6, 6, 6] (dist: 1.78)
* **ID 168**: Score = 108.6 | Latent Neighbour Distance Percentile = 98.0 | Nearest Neighbours: [2, 3, 2, 3, 2] (dist: 2.96)

---

## Limitations and Metrics
* **Precision and Recall:** True labels for this batch of incoming images are unavailable. Therefore, precision and recall cannot be computed here.
* **VAE Constraints:** The VAE relies solely on reconstruction fidelity and latent space density. Unusual stroke patterns that happen to fall within the learned manifold can occasionally evade detection, while highly stylized normal digits may trigger false positives.


## Figures

![audit_report_2c_after_flagged_images.png](figures/audit_report_2c_after_flagged_images.png)
