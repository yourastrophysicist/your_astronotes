---
layout: "default"
title: "Stellar Limb Darkening Laws"
---
# Stellar Limb Darkening Laws

Limb darkening describes the decrease in observed stellar specific intensity from the disk center toward the limb, caused by the temperature gradient in the stellar atmosphere.

## Physical Mechanism
Optical depth along a ray inclined at angle $\theta$ to the surface normal is:

$$\tau_\lambda = \int \kappa_\lambda \rho \, \frac{dz}{\cos \theta} = \frac{\tau_{\text{vertical}}}{\mu}, \quad \mu = \cos \theta$$

An observer looking at the center ($\mu = 1$) sees into deeper, hotter atmospheric layers ($T_1$). Looking toward the limb ($\mu \to 0$), the line of sight samples higher, cooler layers ($T_0 < T_1$), producing lower specific intensity $I_\lambda(\mu) < I_\lambda(1)$.

### As explained in the lab (2026-11-30)
- It is a geometric effect of our point of view, not a real darkening of the edge. The star is spherically symmetric, and from any direction the centre of the disk looks brighter than the limb.
- Along any line of sight we see down to optical depth about one, the same column length $L$ at the centre (point A) and at the limb (point B) on slide p. 4. At the centre the line of sight is perpendicular to the photosphere and reaches deep layers. Toward the limb it becomes more and more oblique and stays in the upper photosphere.
- The photosphere has a temperature gradient, hotter inside. The slide gives 4500 K to 8000 K for the Sun. The lecturer said more than 8000 K in the inner layers next to the convective zone and 3000 or 2000 K in the outer part (*verify*, the slide's 4500 K is the safer number). $T_{\rm eff} = 5777$ K is the reference value for the whole photosphere, which is only a few hundred km thick.
- Cooler layers emit less blackbody intensity per unit area, so the limb looks darker.
- For other stars the disk is not resolved, and limb darkening shows only through the rounded bottom of the transit. Its strength depends on the band, see [[Limb darkening depends on wavelength, strong in the blue and weak in the infrared, so TASTE and TESS transits of the same planet differ]].

## Analytical Parameterizations

### 1. Linear Law (Schwarzschild 1906)

$$\frac{I(\mu)}{I(1)} = 1 - u (1 - \mu)$$

### 2. Quadratic Law (Kopal 1950)
The standard choice for optical transit modeling:

$$\frac{I(\mu)}{I(1)} = 1 - u_1 (1 - \mu) - u_2 (1 - \mu)^2$$

Physical requirements for monotonically decreasing, positive intensity:

$$u_1 + u_2 < 1, \quad u_1 > 0, \quad u_1 + 2 u_2 > 0$$

### 3. Square-Root Law (Diaz-Cordoves & Gimenez 1992)
Optimal for cool stars in the infrared:

$$\frac{I(\mu)}{I(1)} = 1 - v_1 (1 - \mu) - v_2 (1 - \sqrt{\mu})$$

### 4. Non-Linear 4-Parameter Law (Claret 2000)

$$\frac{I(\mu)}{I(1)} = 1 - \sum_{k=1}^4 c_k (1 - \mu^{k/2})$$

## Related Notes
- [[Limb Darkening Computation with ldtk]]
- [[Malavolta 11 - Transit Geometry and Analytical Light Curve Modeling]]



## Vault Connections

- **Prof source**: Light curve modelling.pdf, pp. 4 to 5

## Linked References

- [[Limb Darkening Computation with ldtk]]
- [[Transit Modeling with batman]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Mandel-Agol analytical transit light curve model]]
- [[Transit Depth and Ingress-Egress Timescales]]
- [[Astrophysics_Laboratory_2_MOC]]


