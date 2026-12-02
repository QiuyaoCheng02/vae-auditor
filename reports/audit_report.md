# Handwritten Digit Batch Anomaly Audit Report

# Anomaly Audit Report: Batch of 200 Handwritten Digits

## Methodology
The batch of 200 incoming handwritten-digit images (ids 0 to 199) was evaluated using a Variational Autoencoder (VAE) anomaly detector. The VAE assigns a reconstruction-error score to each image, where higher scores indicate greater deviation from normal training digits. The decision threshold was set at 108.5 (representing the 95th percentile of scores on normal training digits). 

To ensure robustness, all images scoring at or above the threshold (19 images total) underwent secondary neighborhood analysis in the VAE latent space. This measured the distance to the 5 nearest normal training digits and the percentile of that distance among normal images (with percentiles above 95 indicating unusual isolation). Images combining high reconstruction scores ($>108.5$) with high latent space isolation percentiles ($>95$) were flagged as structural anomalies.

## Flagged Anomalies
Out of the 19 images exceeding the reconstruction threshold, **6 images** met both criteria and were flagged as anomalies:

1. **ID 29**
   - **Reconstruction Score:** 127.3
   - **Neighbour Evidence:** Distance percentile 99.7 (extremely isolated in latent space). Nearest normal training digits are all 9s, with a neighbour distance of 3.32.

2. **ID 32**
   - **Reconstruction Score:** 141.5
   - **Neighbour Evidence:** Distance percentile 97.8. Nearest normal training digits are [3, 8, 8, 8, 8], with a neighbour distance of 2.93.

3. **ID 77**
   - **Reconstruction Score:** 122.1
   - **Neighbour Evidence:** Distance percentile 95.2. Nearest normal training digits are [5, 8, 8, 8, 8], with a neighbour distance of 2.80.

4. **ID 130**
   - **Reconstruction Score:** 123.8
   - **Neighbour Evidence:** Distance percentile 99.8 (highest isolation in batch). Nearest normal training digits are [9, 7, 7, 7, 7], with a neighbour distance of 3.43.

5. **ID 15**
   - **Reconstruction Score:** 110.2
   - **Neighbour Evidence:** Distance percentile 99.0. Nearest normal training digits are [9, 9, 7, 7, 9], with a neighbour distance of 3.10.

6. **ID 168**
   - **Reconstruction Score:** 108.6 (exceeding threshold)
   - **Neighbour Evidence:** Distance percentile 98.0. Nearest normal training digits are [2, 3, 2, 3, 2], with a neighbour distance of 2.96.

*(Note: The remaining 13 images exceeding the reconstruction threshold had latent distance percentiles below 95—e.g., ID 152 at 91.0, ID 40 at 31.4—and were classified as normal variations rather than distinct anomalies.)*

## Limitations
- **No Ground Truth:** As per audit constraints, true digit labels were not visible or verified.
- **Model Bias:** The VAE relies exclusively on the distribution of the normal training dataset; unusual writing styles or atypical digit variations that fall outside the training distribution may be flagged as structural anomalies.


## Figures

![flagged_anomalies.png](figures/flagged_anomalies.png)
