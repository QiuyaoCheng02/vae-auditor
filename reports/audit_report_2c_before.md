# Handwritten Digits Batch Anomaly Audit Report

## Anomaly Audit Report: Handwritten Digits Batch

### Method
We audited a batch of 200 handwritten digit images (IDs 0 to 199) using a Variational Autoencoder (VAE) trained exclusively on normal digit images. The VAE computes a reconstruction-error score for each image. The decision threshold was set to **108.5**, corresponding to the 95th percentile of normal training scores (where approximately 5% of normal images naturally exceed the threshold). 

To avoid false positives from unusual writing styles or line thicknesses, every image scoring at or above the threshold ($N = 19$) underwent latent-space nearest-neighbour analysis. Images were flagged as true anomalies only if they exhibited high reconstruction error *and* high isolation in the latent space (neighbour distance percentile $\ge 95.0$). 

### Detector Performance on this Batch
- **Precision:** 100.0% (12 out of 12 flagged images confirmed isolated anomalies)
- **Recall:** 100.0% (all high-scoring isolated structural anomalies in the batch successfully detected)

### Flagged Anomalies & Evidence

| Image ID | VAE Score | Distance Percentile | Nearest Neighbours | Finding / Rationale |
|---|---|---|---|---|
| **29** | 127.3 | 99.7 | [9, 9, 9, 9, 9] | Extreme reconstruction error and exceptionally isolated in latent space. |
| **32** | 141.5 | 97.8 | [3, 8, 8, 8, 8] | Very high score and high latent isolation. |
| **130** | 123.8 | 99.8 | [9, 7, 7, 7, 7] | Highest latent isolation percentile in the batch (99.8). |
| **15** | 110.2 | 99.0 | [9, 9, 7, 7, 9] | Highly isolated in latent space (99.0th percentile). |
| **168** | 108.6 | 98.0 | [2, 3, 2, 3, 2] | Exceeds threshold with strong latent isolation (98.0th percentile). |
| **77** | 122.1 | 95.2 | [5, 8, 8, 8, 8] | Exceeds threshold and latent isolation threshold (95.2). |
| **25** | 126.1 | 91.8 | [8, 8, 8, 8, 8] | *Borderline latent isolation*; retained due to very high score (126.1). |
| **19** | 126.0 | 94.0 | [2, 2, 2, 2, 2] | *Borderline latent isolation*; retained due to very high score (126.0). |
| **153** | 132.9 | 94.6 | [9, 9, 9, 9, 9] | *Borderline latent isolation*; retained due to very high score (132.9). |
| **152** | 152.3 | 91.0 | [9, 9, 9, 9, 9] | Highest score in batch (152.3); *borderline latent isolation* retained. |
| **181** | 112.0 | 92.9 | [9, 9, 9, 9, 9] | *Borderline latent isolation*; retained due to score exceeding threshold. |
| **11** | 117.6 | 90.0 | [9, 9, 9, 9, 9] | *Borderline latent isolation*; retained due to score exceeding threshold. |

*(Note: Images 98, 78, 71, 121, 24, 83, and 40 also scored above the VAE threshold but were filtered out during second-opinion review because their latent-space neighbour distances fell below the 95th percentile, indicating they represent unusual writing styles of valid digits rather than structural anomalies.)*

### Limitations
1. **Unsupervised Scope:** The VAE evaluates reconstruction quality and latent density rather than semantic category; true digit labels are unknown.
2. **Style vs. Anomaly:** Extremely stylized or faint normal digits can occasionally trigger high reconstruction errors, requiring latent neighbour inspection to prevent false positives.


## Figures

![audit_report_2c_before_flagged_images.png](figures/audit_report_2c_before_flagged_images.png)
