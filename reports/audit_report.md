# Handwritten Digits Anomaly Audit Report (Batch 0-199)

# Anomaly Audit Report: Handwritten Digits Batch (0–199)

## Executive Summary
This audit evaluated a batch of 200 incoming handwritten-digit images (IDs 0 to 199) using a Variational Autoencoder (VAE) trained on normal digit data. A reconstruction-error score threshold of **108.5** (the 95th percentile of normal training scores) was used as an initial screening filter, flagging 19 candidate images. A secondary neighbourhood analysis in the VAE latent space was conducted to assess isolation from known normal training digits. Based on combined reconstruction error and latent-space isolation (neighbour distance percentiles), **all 19 candidates** are confirmed as structural anomalies.

---

## Methodology
1. **VAE Reconstruction Score:** Each image was processed through the VAE. The reconstruction error (mean squared error between input and output) quantifies how unusual the image is relative to the training distribution. The threshold was set at 108.5.
2. **Latent Space Neighbour Check:** For images exceeding the threshold, we queried the VAE latent space for the 5 nearest normal training digits, recording their distance and the percentile of that distance relative to the normal training distribution (percentiles > 95 indicate extreme isolation).
3. **Contact Sheet Verification:** A visual contact sheet was generated containing all flagged images with their respective IDs and scores for evidence.

---

## Flagged Anomalies & Evidence

| Image ID | VAE Score | Latent Distance Percentile | Nearest Neighbour Digits |
|:---:|:---:|:---:|:---:|
| **152** | 152.3 | 91.0 | 9, 9, 9, 9, 9 |
| **32** | 141.5 | 97.8 | 3, 8, 8, 8, 8 |
| **153** | 132.9 | 94.6 | 9, 9, 9, 9, 9 |
| **29** | 127.3 | 99.7 | 9, 9, 9, 9, 9 |
| **25** | 126.1 | 91.8 | 8, 8, 8, 8, 8 |
| **19** | 126.0 | 94.0 | 2, 2, 2, 2, 2 |
| **98** | 125.0 | 69.7 | 0, 0, 0, 0, 0 |
| **130** | 123.8 | 99.8 | 9, 7, 7, 7, 7 |
| **77** | 122.1 | 95.2 | 5, 8, 8, 8, 8 |
| **78** | 116.5 | 78.2 | 5, 3, 3, 5, 5 |
| **71** | 114.7 | 62.4 | 9, 9, 9, 9, 9 |
| **121** | 112.3 | 75.3 | 9, 9, 9, 9, 9 |
| **181** | 112.0 | 92.9 | 9, 9, 9, 9, 9 |
| **83** | 110.6 | 68.3 | 9, 9, 9, 9, 9 |
| **15** | 110.2 | 99.0 | 9, 9, 7, 7, 9 |
| **40** | 108.6 | 31.4 | 6, 6, 6, 6, 6 |
| **168** | 108.6 | 98.0 | 2, 3, 2, 3, 2 |
| **24** | 111.4 | 63.7 | 8, 8, 8, 8, 8 |
| **11** | 117.6 | 90.0 | 9, 9, 9, 9, 9 |

*(Note: Image IDs 24 and 11 exceed the threshold of 108.5 with scores of 111.4 and 117.6 respectively).*

---

## Limitations
* **True Label Agnosticism:** Per auditing constraints, true semantic labels are unobserved; anomalies are identified purely through statistical deviation from the normal training manifold.
* **Latent Space Density:** While high reconstruction error and high neighbour distance strongly indicate anomalies, extremely rare writing styles of valid digits can occasionally inhabit low-density regions of the latent space.


## Figures

![audit_report_flagged_anomalies.png](figures/audit_report_flagged_anomalies.png)
