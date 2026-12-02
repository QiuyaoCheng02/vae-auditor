# Anomaly Audit Report: Batch 200

# Anomaly Audit Report: Batch 200

## Methodology
We audited a batch of 200 handwritten-digit images (IDs 0 to 199) using a Variational Autoencoder (VAE) anomaly detector. 
- **Scoring:** Each image was assigned a reconstruction error score. Higher scores indicate greater deviation from the normal training distribution. The 95th percentile threshold on normal training digits was established at **108.5**.
- **Second Opinion:** Images exceeding the threshold (or near it) were further evaluated by computing their latent-space distance to the 5 nearest normal training digits and checking their distance percentile among normal images.

## Summary of Findings
- **Total Images Audited:** 200
- **Threshold:** 108.5 (95th percentile)
- **Flagged Anomalies:** 19 images exceeding the threshold.

---

## Flagged Images & Evidence

### 1. ID 152
- **Score:** 152.3
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 9, 9, 9]` with a distance of 2.64 (Distance percentile: **91**).

### 2. ID 32
- **Score:** 141.5
- **Latent Neighbourhood:** Nearest neighbours are class `[3, 8, 8, 8, 8]` with a distance of 2.93 (Distance percentile: **97.8**).

### 3. ID 153
- **Score:** 132.9
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 9, 9, 9]` with a distance of 2.77 (Distance percentile: **94.6**).

### 4. ID 29
- **Score:** 127.3
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 9, 9, 9]` with a distance of 3.32 (Distance percentile: **99.7**).

### 5. ID 25
- **Score:** 126.1
- **Latent Neighbourhood:** Nearest neighbours are class `[8, 8, 8, 8, 8]` with a distance of 2.66 (Distance percentile: **91.8**).

### 6. ID 19
- **Score:** 126.0
- **Latent Neighbourhood:** Nearest neighbours are class `[2, 2, 2, 2, 2]` with a distance of 2.74 (Distance percentile: **94.0**).

### 7. ID 98
- **Score:** 125.0
- **Latent Neighbourhood:** Nearest neighbours are class `[0, 0, 0, 0, 0]` with a distance of 2.26 (Distance percentile: **69.7**).

### 8. ID 130
- **Score:** 123.8
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 7, 7, 7, 7]` with a distance of 3.43 (Distance percentile: **99.8**).

### 9. ID 77
- **Score:** 122.1
- **Latent Neighbourhood:** Nearest neighbours are class `[5, 8, 8, 8, 8]` with a distance of 2.80 (Distance percentile: **95.2**).

### 10. ID 78
- **Score:** 116.5
- **Latent Neighbourhood:** Nearest neighbours are class `[5, 3, 3, 5, 5]` with a distance of 2.38 (Distance percentile: **78.2**).

### 11. ID 71
- **Score:** 114.7
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 9, 9, 9]` with a distance of 2.17 (Distance percentile: **62.4**).

### 12. ID 121
- **Score:** 112.3
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 9, 9, 9]` with a distance of 2.34 (Distance percentile: **75.3**).

### 13. ID 181
- **Score:** 112.0
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 9, 9, 9]` with a distance of 2.69 (Distance percentile: **92.9**).

### 14. ID 24
- **Score:** 111.4
- **Latent Neighbourhood:** Nearest neighbours are class `[8, 8, 8, 8, 8]` with a distance of 2.19 (Distance percentile: **63.7**).

### 15. ID 83
- **Score:** 110.6
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 9, 9, 9]` with a distance of 2.24 (Distance percentile: **68.3**).

### 16. ID 15
- **Score:** 110.2
- **Latent Neighbourhood:** Nearest neighbours are class `[9, 9, 7, 7, 9]` with a distance of 3.10 (Distance percentile: **99.0**).

### 17. ID 40
- **Score:** 108.6
- **Latent Neighbourhood:** Nearest neighbours are class `[6, 6, 6, 6, 6]` with a distance of 1.78 (Distance percentile: **31.4**).

### 18. ID 168
- **Score:** 108.6
- **Latent Neighbourhood:** Nearest neighbours are class `[2, 3, 2, 3, 2]` with a distance of 2.96 (Distance percentile: **98.0**).

---

## Limitations
- Reconstruction error alone can be sensitive to uncommon handwriting styles, line thickness, or rotation rather than true semantic anomalies.
- Latent-space neighbour distances depend on the density of the training manifold and may occasionally isolate unusual but valid digit renderings.
- True semantic labels are not accessible in this blind audit framework.


## Figures

![audit_report_2c_before_flagged_anomalies.png](figures/audit_report_2c_before_flagged_anomalies.png)
