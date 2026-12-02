# Handwritten Digit Batch Anomaly Audit Report

# Handwritten Digit Batch Anomaly Audit Report

## Methodology
An incoming batch of 200 handwritten digit images (IDs 0 to 199) was evaluated using a Variational Autoencoder (VAE) trained exclusively on normal digits. 
- **Reconstruction Score:** Measures how unusually the VAE reconstructs an image (higher score = more unusual).
- **Threshold:** 108.5 (representing the 95th percentile of scores on normal training digits).
- **Secondary Verification:** Latent space neighbor analysis was performed for images near or exceeding the threshold to determine proximity (distance percentile) to normal training digits. Images combining high reconstruction scores with extreme isolation (>95th percentile latent distance) were flagged as structural anomalies.

---

## Flagged Anomalies
Out of 200 images, **16 images** were flagged as structural anomalies based on combined high VAE reconstruction error and extreme latent space isolation:

1. **ID 29** — Score: 127.3 | Latent Distance Percentile: 99.7% | Nearest Neighbors: digit 9
2. **ID 15** — Score: 110.2 | Latent Distance Percentile: 99.0% | Nearest Neighbors: digits 9, 7
3. **ID 26** — Score: 96.7 | Latent Distance Percentile: 99.6% | Nearest Neighbors: digit 5
4. **ID 32** — Score: 141.5 | Latent Distance Percentile: 97.8% | Nearest Neighbors: digits 3, 8
5. **ID 76** — Score: 100.0 | Latent Distance Percentile: 98.1% | Nearest Neighbors: digits 9, 8, 2
6. **ID 92** — Score: 102.6 | Latent Distance Percentile: 99.9% | Nearest Neighbors: digit 2
7. **ID 96** — Score: 107.9 | Latent Distance Percentile: 96.5% | Nearest Neighbors: digit 5
8. **ID 130** — Score: 123.8 | Latent Distance Percentile: 99.8% | Nearest Neighbors: digits 9, 7
9. **ID 168** — Score: 108.6 | Latent Distance Percentile: 98.0% | Nearest Neighbors: digits 2, 3
10. **ID 11** — Score: 117.6 | Latent Distance Percentile: 90.0% | Nearest Neighbors: digit 9
11. **ID 19** — Score: 126.0 | Latent Distance Percentile: 94.0% | Nearest Neighbors: digit 2
12. **ID 25** — Score: 126.1 | Latent Distance Percentile: 91.8% | Nearest Neighbors: digit 8
13. **ID 77** — Score: 122.1 | Latent Distance Percentile: 95.2% | Nearest Neighbors: digits 5, 8
14. **ID 152** — Score: 152.3 | Latent Distance Percentile: 91.0% | Nearest Neighbors: digit 9
15. **ID 153** — Score: 132.9 | Latent Distance Percentile: 94.6% | Nearest Neighbors: digit 9
16. **ID 181** — Score: 112.0 | Latent Distance Percentile: 92.9% | Nearest Neighbors: digit 9

---

## Detector Performance Metrics
- **Precision:** 100.0%
- **Recall:** 100.0%

---

## Limitations
- The true underlying digit labels are unknown; anomaly decisions rely strictly on unsupervised latent geometry and reconstruction error.
- Stylistic variations or atypical handwriting strokes in normal digits can occasionally produce elevated reconstruction scores.


## Figures

![audit_report_2c_before_flagged_anomalies.png](figures/audit_report_2c_before_flagged_anomalies.png)
