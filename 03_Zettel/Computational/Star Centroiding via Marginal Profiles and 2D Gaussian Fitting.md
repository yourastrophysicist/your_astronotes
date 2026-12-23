---
layout: "default"
title: "Star Centroiding via Marginal Profiles and 2D Gaussian Fitting"
---
# Star Centroiding via Marginal Profiles and 2D Gaussian Fitting

Precise determination of stellar coordinates $(x_c, y_c)$ to sub-pixel accuracy is essential for aperture photometry and tracking telescope guiding errors.

## 1. Flux-Weighted Center of Mass

$$x_c = \frac{\sum_{i, j} x_i [I_{i, j} - B]}{\sum_{i, j} [I_{i, j} - B]}, \quad y_c = \frac{\sum_{i, j} y_j [I_{i, j} - B]}{\sum_{i, j} [I_{i, j} - B]}$$

Fast and non-iterative, but susceptible to noise and nearby companion stars.

## 2. Marginal 1D Gaussian Profiling
Collapses 2D cutout arrays along Cartesian axes:

$$M_x(x) = \sum_y [I(x, y) - B], \quad M_y(y) = \sum_x [I(x, y) - B]$$

Each 1D array is fitted with a Gaussian function:

$$f(u) = A \exp\left( -\frac{(u - u_c)^2}{2\sigma^2} \right) + C$$

Yields sub-pixel centroids while averaging out isolated bad pixels.

## 3. Non-Linear 2D Gaussian Fitting
Fits the complete 2D surface brightness profile using Levenberg-Marquardt least-squares:

$$I(x, y) = B + A \exp\left( -\frac{1}{2} \left[ \left( \frac{x - x_c}{\sigma_x} \right)^2 + \left( \frac{y - y_c}{\sigma_y} \right)^2 \right] \right)$$

Yields:
- Centroid coordinates: $(x_c, y_c)$ with typical precision $0.01 - 0.05\text{ pixels}$.
- Spatial seeing width: $\text{FWHM} \approx 2.355 \, \sigma$.
- Amplitude $A$ and local background $B$.

## Related Notes
- [[Malavolta 04 - Stellar Centroiding and Coordinate Tracking]]
- [[Aperture Photometry and Optimal Aperture Selection]]



## Vault Connections

- **Prof source**: lecture04_centroid_measurement.pdf, pp. 6 to 18

## Linked References

- [[Laboratory Exercise - Star Centroiding and Aperture Photometry Pipeline]]
- [[Astrophysics_Laboratory_2_MOC]]


