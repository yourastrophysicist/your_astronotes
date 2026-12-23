---
title: "Roche lobe filling of a hot Jupiter, the Eggleton formula and WASP-12 b"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - roche-lobe
  - mass-loss
  - wasp-12
---

# Roche lobe filling of a hot Jupiter, the Eggleton formula and WASP-12 b

> *The Roche lobe is the region where gas still belongs to the planet. WASP-12 b fills 83% of its lobe in radius, so its upper atmosphere is loosely bound.*

---

## Eggleton formula
The radius of the sphere with the same volume as the lobe, for the mass ratio $q = M_p/M_\star$ (Eggleton 1983),
$$\frac{R_L}{a} = \frac{0.49\,q^{2/3}}{0.6\,q^{2/3}+\ln\left(1+q^{1/3}\right)} .$$
It holds to about 1% for every $q$. For small $q$ it approaches $0.49\,q^{1/3}$, close to the Hill radius $a(q/3)^{1/3} = 0.69\,a\,q^{1/3}$ but smaller, because the Hill radius is the distance to the L1 point and the lobe is not a sphere.

## WASP-12 b
$q = 9.78\times10^{-4}$ gives $R_L/a = 0.0480$. The transit gives the planet radius in the same unit,
$$\frac{R_p}{a} = \frac{k}{a/R_\star} = \frac{0.11826}{2.962} = 0.0399, \qquad \frac{R_p}{R_L} = 0.831\pm0.015 .$$
The stellar radius cancels. Only the mass ratio comes from outside the light curve, and it enters almost as a cube root.

## Two limits of the number
- The transit sees the cross-section across the line of sight. A distorted planet is longest along the line to the star, which we do not see in transit, so the true filling is higher.
- The optical radius is not the top of the atmosphere. Near-ultraviolet transits show gas beyond the lobe with an early ingress (Fossati et al. 2010, Haswell et al. 2012).

## Mass loss and the decay
Turner et al. (2021) quote a mass-loss timescale of about 300 Myr against 3 Myr for the orbital decay, so escaping gas does not set the evolution of the orbit. Leonardi et al. (2024) quote a filling of about 84% from the literature, consistent with ours.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Turner_2021_Decaying_Orbit_WASP-12b_TESS]]
- **Paper**: [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay]]
- [[Tidal orbital decay, the constant phase lag model and the modified stellar quality factor Q prime]]
- [[Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
