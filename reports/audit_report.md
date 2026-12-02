# Anomaly Detection Audit Report: Handwritten Digits Batch

## Executive Summary

An anomaly detection audit was conducted on a batch of 200 handwritten digit images (IDs 0 to 199) using a Variational Autoencoder (VAE) trained on normal handwritten digits. 

- **Total Images Audited:** 200
- **Score Threshold:** 108.5 (95th percentile of normal training scores)
- **Images Flagged:** 19
- **Rule Used:** Initial flagging based on reconstruction error exceeding the 95th percentile threshold (score > 108.5), combined with secondary verification of latent-space neighbour distance percentiles to prioritize unusually isolated representations.

---

## Flagged Anomalies & Evidence

Below are the 19 images exceeding the reconstruction-error threshold, including their VAE reconstruction scores and nearest-neighbour distance percentile metrics in the latent space:

1. **ID 152** — Score: 152.3 | Neighbour Distance Percentile: 91th | Nearest Neighbours: [9, 9, 9, 9, 9]
2. **ID 32** — Score: 141.5 | Neighbour Distance Percentile: 97.8th | Nearest Neighbours: [3, 8, 8, 8, 8]
3. **ID 153** — Score: 132.9 | Neighbour Distance Percentile: 94.6th | Nearest Neighbours: [9, 9, 9, 9, 9]
4. **ID 29** — Score: 127.3 | Neighbour Distance Percentile: 99.7th | Nearest Neighbours: [9, 9, 9, 9, 9]
5. **ID 25** — Score: 126.1 | Neighbour Distance Percentile: 91.8th | Nearest Neighbours: [8, 8, 8, 8, 8]
6. **ID 19** — Score: 126.0 | Neighbour Distance Percentile: 94.0th | Nearest Neighbours: [2, 2, 2, 2, 2]
7. **ID 98** — Score: 125.0 | Neighbour Distance Percentile: 69.7th | Nearest Neighbours: [0, 0, 0, 0, 0]
8. **ID 130** — Score: 123.8 | Neighbour Distance Percentile: 99.8th | Nearest Neighbours: [9, 7, 7, 7, 7]
9. **ID 77** — Score: 122.1 | Neighbour Distance Percentile: 95.2th | Nearest Neighbours: [5, 8, 8, 8, 8]
10. **ID 11** — Score: 117.6 | Neighbour Distance Percentile: 90.0th | Nearest Neighbours: [9, 9, 9, 9, 9]
11. **ID 78** — Score: 116.5 | Neighbour Distance Percentile: 78.2th | Nearest Neighbours: [5, 3, 3, 5, 5]
12. **ID 71** — Score: 114.7 | Neighbour Distance Percentile: 62.4th | Nearest Neighbours: [9, 9, 9, 9, 9]
13. **ID 121** — Score: 112.3 | Neighbour Distance Percentile: 75.3th | Nearest Neighbours: [9, 9, 9, 9, 9]
14. **ID 181** — Score: 112.0 | Neighbour Distance Percentile: 92.9th | Nearest Neighbours: [9, 9, 9, 9, 9]
15. **ID 24** — Score: 111.4 | Neighbour Distance Percentile: 63.7th | Nearest Neighbours: [8, 8, 8, 8, 8]
16. **ID 83** — Score: 110.6 | Neighbour Distance Percentile: 68.3th | Nearest Neighbours: [9, 9, 9, 9, 9]
17. **ID 15** — Score: 110.2 | Neighbour Distance Percentile: 99.0th | Nearest Neighbours: [9, 9, 7, 7, 9]
18. **ID 40** — Score: 108.6 | Neighbour Distance Percentile: 31.4th | Nearest Neighbours: [6, 6, 6, 6, 6]
19. **ID 168** — Score: 108.6 | Neighbour Distance Percentile: 98.0th | Nearest Neighbours: [2, 3, 2, 3, 2]

---

## Limitations

- **Reconstruction Bias:** VAE models rely on learned representations of normal data; unusual styles, angles, or line thicknesses in completely legitimate handwriting can sometimes trigger high reconstruction errors.
- **Latent Space Density:** Proximity metrics are bounded by the distribution of the training dataset. An image may be structurally unusual without necessarily representing malicious corruption or non-digit input.
- **Semantic Blindness:** Without ground truth labels, we quantify deviation in latent space and reconstruction error rather than semantic correctness.

## Figures

![flagged_anomalies.png](figures/flagged_anomalies.png)
