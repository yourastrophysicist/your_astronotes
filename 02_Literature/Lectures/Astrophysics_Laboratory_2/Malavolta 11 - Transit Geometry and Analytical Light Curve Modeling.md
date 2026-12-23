---
layout: "default"
title: "Malavolta 11 - Transit Geometry and Analytical Light Curve Modeling"
---
# Malavolta 11 — Transit Geometry and Analytical Light Curve Modeling


*Astrophysics Laboratory 2, Prof. Luca Malavolta*  
*Index: [[Astrophysics_Laboratory_2_MOC]]*

> **Source check (2026-10-27).** Course material: the notebook analysis01_transit_model.pdf (image-only; pages 1 to 4 checked by eye). The batman parameters (t0 2459500.53574, P 3.3366510632883 d, rp 0.0764, a 13.94, inc 88.9, e 0, w 90, from ExoFOP; circular orbit following Eastman et al. 2013; quadratic law, see Morello et al. 2017) match the notebook, and the limb-darkening placeholder was corrected to its [0.1, 0.3]. The `ldtk` block, the exposure-smearing call and the formulas are background. They were not found in the pages checked.

---

## Orbital Geometry and Parameter Vector


A planetary transit across a spherical stellar disk is described by the parameter vector:

$$\boldsymbol{\theta} = \{ T_0, P, r_p, a_R, i, e, \omega, u_1, u_2 \}$$

where:
- $T_0$: reference epoch of inferior conjunction ($BJD_{\text{TDB}}$).
- $P$: orbital period in days.
- $r_p = R_p / R_\star$: scaled planetary radius.
- $a_R = a / R_\star$: scaled semi-major axis.
- $i$: orbital inclination angle (degrees).
- $e$: orbital eccentricity ($e=0$ for circular orbits).
- $\omega$: argument of periastron (typically set to $90^\circ$ when $e=0$).
- $u_1, u_2$: limb darkening coefficients.

### Impact Parameter $b$


The projected sky-plane distance between the center of the planet and the center of the star at mid-transit, in units of stellar radii $R_\star$:

$$b = \frac{a}{R_\star} \cos i \left( \frac{1 - e^2}{1 + e \sin \omega} \right)$$

For circular orbits ($e=0$):

$$b = \frac{a}{R_\star} \cos i$$

- Central transit: $b = 0 \implies i = 90^\circ$.
- Grazing transit: $1 - r_p < b < 1 + r_p$.
- No transit occurs if: $b > 1 + r_p$.

---

## Transit Observables and Timescales


1. **Geometric Transit Depth $\delta$**:

   $$\delta = \left( \frac{R_p}{R_\star} \right)^2 = r_p^2$$

2. **Total Transit Duration $T_{14}$ (First to Fourth Contact)**:

   $$T_{14} = \frac{P}{\pi} \arcsin\left( \frac{R_\star}{a} \frac{\sqrt{(1 + r_p)^2 - b^2}}{\sin i} \right) \approx \frac{P}{\pi} \frac{R_\star}{a} \sqrt{(1 + r_p)^2 - b^2}$$

3. **Ingress and Egress Duration $T_{12} = T_{34}$ (First to Second Contact)**:

   $$T_{12} \approx \frac{P}{\pi} \frac{R_\star}{a} \frac{r_p}{\sqrt{1 - b^2}}$$

   (Winn 2010, for $r_p \ll 1$ and $b$ not close to 1; corrected on 2026-10-27, the factor 2 was wrong).

---

## Stellar Limb Darkening


A star is not a uniformly illuminating disk; optical depth effects cause the center to appear brighter than the edge (limb).

### Quadratic Limb Darkening Law


The stellar surface brightness profile is described as a function of $\mu = \cos \theta$ (where $\theta$ is the angle between the surface normal and the line of sight):

$$\frac{I(\mu)}{I(1)} = 1 - u_1 (1 - \mu) - u_2 (1 - \mu)^2$$

### Synthetic Limb Darkening with `ldtk`


Limb darkening coefficients depend on the stellar atmospheric parameters ($T_{\text{eff}}, \log g, [\text{Fe}/\text{H}]$) and the photometric filter transmission function. The Python Limb Darkening Toolkit (`ldtk`; Parviainen & Aigrain 2015) evaluates synthetic coefficients using PHOENIX model atmospheres (Husser et al. 2013):

```python
from ldtk import SVOFilter, LDPSetCreator
import numpy as np

# Load transmission profiles from SVO Filter Profile Service
sloan_r = SVOFilter('SLOAN/SDSS.r')
tess_filter = SVOFilter('TESS')

# Create profile creator for host star
sc = LDPSetCreator(
    teff=(3652, 100),    # Teff in K with 1-sigma uncertainty
    logg=(4.80, 0.10),   # log g (cgs)
    z=(0.20, 0.10),      # Metallicity [Fe/H]
    filters=[sloan_r, tess_filter]
)

ps = sc.create_profiles(nsamples=2000)
ps.resample_linear_z(100)
qm, qe = ps.coeffs_qd(do_mc=True, n_mc_samples=10000)
```

---

## Analytical Modeling with `batman`


The `batman` package (Kreidberg 2015) computes analytical transit light curves following Mandel & Agol (2002):

```python
import batman
import numpy as np

params = batman.TransitParams()
params.t0 = 2459500.53574          # Mid-transit epoch (BJD_TDB)
params.per = 3.33665               # Orbital period (days)
params.rp = 0.0764                 # Planet radius (in stellar radii)
params.a = 13.94                   # Semi-major axis (in stellar radii)
params.inc = 88.9                  # Inclination (degrees)
params.ecc = 0.0                   # Eccentricity
params.w = 90.0                    # Argument of periastron (degrees)
params.u = [0.1, 0.3]              # Quadratic LD coefficients [u1, u2], placeholder values from the batman example (the notebook says they are incorrect)
params.limb_dark = "quadratic"

# Initialize model on time stamps
m = batman.TransitModel(params, time_array)
flux_model = m.light_curve(params)
```

### Exposure Time Smearing (Kipping 2010)


Finite exposure integration causes transit light curves to flatten near ingress and egress. In `batman`, exposure smearing is numerically integrated using Gaussian quadrature:
```python
m = batman.TransitModel(params, time_array, supersample_factor=7, exp_time=120.0/86400.0)
```

---

## Related Notes


- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Transit Depth and Ingress-Egress Timescales]]
- [[Stellar Limb Darkening Laws]]
- [[Exposure Time Smearing in Transit Photometry]]
- [[Transit Modeling with batman]]
- [[Limb Darkening Computation with ldtk]]

## Laboratory Visuals & Mandel-Agol Transit Modeling


![lab2 transit model p01](../../../assets/images/lab2_transit_model_p01.png)
*Transit model notebook, page 1. Installing batman and loading the TASTE and TESS light curves. Source: analysis01_transit_model.pdf, p. 1.*

![lab2 transit model p02](../../../assets/images/lab2_transit_model_p02.png)
*Transit model notebook, page 2. The batman example parameters and the model light curve they give. Source: analysis01_transit_model.pdf, p. 2.*

![lab2 transit model p03](../../../assets/images/lab2_transit_model_p03.png)
*Transit model notebook, page 3. Parameters from ExoFOP, circular orbit, quadratic limb darkening, and the model compared with the TASTE data. Source: analysis01_transit_model.pdf, p. 3.*

## Linked References


- [[Barycentric Julian Date and Time System Conversions]]
- [[Limb Darkening Computation with ldtk]]
- [[Transit Modeling with batman]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Exposure Time Smearing in Transit Photometry]]
- [[Stellar Limb Darkening Laws]]
- [[Transit Depth and Ingress-Egress Timescales]]
- [[Astrophysics_Laboratory_2_MOC]]
