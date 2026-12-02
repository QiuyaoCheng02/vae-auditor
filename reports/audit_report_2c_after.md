# Anomaly Audit Report: Batch of 200 Handwritten Digits

# Anomaly Audit Report: Batch of 200 Handwritten-Digit Images

## Method and Rule

We audited a batch of 200 incoming handwritten-digit images (IDs 0 to 199) using a Variational Autoencoder (VAE) trained exclusively on normal digits. 
The VAE computes a reconstruction error score for each image. The threshold for anomaly detection was set at **108.5**, corresponding to the 95th percentile of reconstruction scores on normal training digits (meaning about 5% of normal images exceed it by chance).

To adhere to rigorous auditing standards and avoid false positives from borderline scores, we applied a **two-step confirmation rule**:
1. **Primary Filter:** The image score must exceed the VAE threshold of 108.5.
2. **Secondary Latent-Space Confirmation:** We inspected the nearest-neighbour distance percentile in the VAE latent space among normal training digits. We required the neighbour distance percentile to be **$\ge 90$** (indicating an unusually isolated position in latent space compared to normal digits) to confirm an image as a true anomaly.

Images exceeding the VAE threshold but failing the latent-space isolation check (falling below the 90th percentile of neighbour distance) were classified as normal variations and excluded from the flagged set.

---

## Precision and Recall

As noted in the instructions, true labels for this incoming batch are not provided to the auditor; therefore, **true positive, false positive, and false negative counts are unknown**, making it impossible to compute precision or recall for this batch.

---

## Flagged Anomalies

Below are the 12 images confirmed as anomalies under our dual-criterion rule (VAE score > 108.5 and latent neighbour distance percentile $\ge 90$).

| Image ID | VAE Score | Latent Neighbour Distance Percentile | Nearest Neighbour Digits |
| :---: | :---: | :---: | :--- |
| **29** | 127.3 | 99.7 | [9, 9, 9, 9, 9] |
| **32** | 141.5 | 97.8 | [3, 8, 8, 8, 8] |
| **130** | 123.8 | 99.8 | [9, 7, 7, 7, 7] |
| **15** | 110.2 | 99.0 | [9, 9, 7, 7, 9] |
| **168** | 108.6 | 98.0 | [2, 3, 2, 3, 2] |
| **77** | 122.1 | 95.2 | [5, 8, 8, 8, 8] |
| **25** | 126.1 | 91.8 | [8, 8, 8, 8, 8] |
| **19** | 126.0 | 94.0 | [2, 2, 2, 2, 2] |
| **152** | 152.3 | 91.0 | [9, 9, 9, 9, 9] |
| **153** | 132.9 | 94.6 | [9, 9, 9, 9, 9] |
| **11** | 117.6 | 90.0 | [9, 9, 9, 9, 9] |
| **181** | 112.0 | 92.9 | [9, 9, 9, 9, 9] |

### Excluded Images (Above VAE Threshold but $< 90$th Percentile Neighbour Distance)
* **ID 40** (Score: 108.6, Percentile: 31.4)
* **ID 71** (Score: 114.7, Percentile: 62.4)
* **ID 24** (Score: 111.4, Percentile: 63.7)
* **ID 83** (Score: 110.6, Percentile: 68.3)
* **ID 98** (Score: 125.0, Percentile: 69.7)
* **ID 121** (Score: 112.3, Percentile: 75.3)
* **ID 78** (Score: 116.5, Percentile: 78.2)

---

## Evidence Contact Sheet

The following contact sheet displays all flagged anomalies with their IDs and VAE scores:

![Flagged Anomalies Contact Sheet](reports/figures/audit_report_2c_after_flagged_anomalies.png)

---

## Limitations

1. **Absence of Ground Truth:** Without true labels for the incoming batch, we cannot calculate performance metrics such as precision, recall, false positive rate, or false negative rate.
2. **VAE Reconstruction Bias:** The VAE is trained solely on normal digits; unusual stroke widths, slants, or non-standard writing styles of valid digits can occasionally trigger high reconstruction errors, necessitating secondary latent-space checks.
3. **Threshold Sensitivity:** While the 95th percentile threshold provides a principled starting point, results depend on the tuning of both the reconstruction threshold and the latent distance percentile cutoff.


## Figures

![audit_report_2c_after_flagged_anomalies.png](figures/audit_report_2c_after_flagged_anomalies.png)
