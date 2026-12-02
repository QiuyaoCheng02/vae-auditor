# VAE Anomaly Detection Audit Report: Batch of 200 Images

# VAE Anomaly Detection Audit Report: Batch of 200 Images

## Method and Rule
We audited a batch of 200 handwritten-digit images (IDs 0 to 199) using a Variational Autoencoder (VAE) trained exclusively on normal digits. 
- **Score Threshold:** The VAE reconstruction error threshold was set at **108.5** (the 95th percentile of scores on normal training digits, meaning roughly 5% of normal images exceed it by chance).
- **Secondary Evidence (Latent Space Distance):** For all 19 images scoring at or above the threshold, we consulted a second opinion tool (`check_neighbours`), which measures the distance in latent space to the 5 nearest normal training digits and computes the percentile of that distance among normal images.
- **Decision Rule:** An image was flagged as a confirmed anomaly if its VAE reconstruction error exceeded the threshold **and** its latent-space nearest-neighbor distance percentile was **$\ge 90.0$**, indicating unusual isolation from known normal training digits. Images failing this secondary check (e.g., high reconstruction error but close proximity to normal digits) were excluded.

## Summary of Findings
- **Total Images Audited:** 200
- **Images Above Threshold:** 19
- **Images Confirmed and Flagged:** 12
- **Images Rejected (False Positives by Threshold Alone):** 7

### Detector Precision and Recall
Because the true underlying labels of this incoming batch are not provided to the auditor, **precision and recall cannot be computed here**.

---

## Flagged Anomalies

| Image ID | VAE Score | Neighbor Distance Percentile | 5 Nearest Neighbor Digits |
|:---:|:---:|:---:|:---:|
| **29** | 127.3 | 99.7 | [9, 9, 9, 9, 9] |
| **32** | 141.5 | 97.8 | [3, 8, 8, 8, 8] |
| **130** | 123.8 | 99.8 | [9, 7, 7, 7, 7] |
| **15** | 110.2 | 99.0 | [9, 9, 7, 7, 9] |
| **168** | 108.6 | 98.0 | [2, 3, 2, 3, 2] |
| **77** | 122.1 | 95.2 | [5, 8, 8, 8, 8] |
| **25** | 126.1 | 91.8 | [8, 8, 8, 8, 8] |
| **19** | 126.0 | 94.0 | [2, 2, 2, 2, 2] |
| **181** | 112.0 | 92.9 | [9, 9, 9, 9, 9] |
| **153** | 132.9 | 94.6 | [9, 9, 9, 9, 9] |
| **152** | 152.3 | 91.0 | [9, 9, 9, 9, 9] |
| **11** | 117.6 | 90.0 | [9, 9, 9, 9, 9] |

*(Note: Images 98, 78, 71, 121, 24, 83, and 40 also exceeded the initial VAE score threshold but were rejected because their latent-space neighbor distance percentiles fell below 90.0).*

---

## Evidence Contact Sheet
![Flagged Anomalies](figures/audit_report_2c_after_flagged_anomalies.png)

---

## Limitations
1. **No Ground Truth:** Without access to true labels, performance metrics such as precision, recall, and false discovery rate cannot be calculated.
2. **Latent Space Density:** Unusual handwriting styles that fall into sparsely populated regions of the latent space may be flagged as anomalies even if they represent valid digits. Conversely, highly distorted digits that happen to map near normal clusters can escape detection.


## Figures

![audit_report_2c_after_flagged_anomalies.png](figures/audit_report_2c_after_flagged_anomalies.png)
