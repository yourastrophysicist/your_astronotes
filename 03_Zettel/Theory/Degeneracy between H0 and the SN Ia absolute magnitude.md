---
title: "Degeneracy between H0 and the SN Ia absolute magnitude"
type: zettel
created: 2026-11-25
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
  - cosmology
---

# Degeneracy between H0 and the SN Ia absolute magnitude

> *Supernovae alone measure the shape of the Hubble diagram, not its height. $H_0$ and the absolute magnitude $M$ both shift the curve vertically, so only their combination $\mathcal M$ is constrained.*

---

## Derivation

Every FLRW luminosity distance has the form $d_L = H_0^{-1}\,D(z; \Omega_m, \Omega_\Lambda)$ with $D$ independent of $H_0$ (with $c = 1$). For example, open geometry,

$$d_L = \frac{1+z}{H_0\sqrt{\Omega_k}}\sinh\left(\sqrt{\Omega_k}\,H_0\chi\right),$$

and $H_0\chi = \int_0^z dz'/E(z')$ does not contain $H_0$. At low $z$, $\chi \simeq z/H_0$.

From $m - M = 5\log_{10}(d_L/1\,\mathrm{Mpc}) + 25$, multiply and divide by $H_0$:

$$5\log_{10}\left(\frac{H_0}{c}d_L\right) = m - \mathcal M, \qquad \mathcal M = M + 5\log_{10}\left[\frac{c}{H_0 \times 1\,\mathrm{Mpc}}\right] + 25.$$

The left side depends only on $z$ and the cosmological parameters. $M$ and $H_0$ appear only in $\mathcal M$.

With $H_0 = 70$ km/s/Mpc, $c/(H_0\,\mathrm{Mpc}) \approx 4283$, so $\mathcal M \approx M + 43.2$, about $23.8$ for $M \approx -19.3$.

## Consequences

- A change $\delta M$ is exactly compensated by $\delta\log_{10}H_0 = \delta M/5$. The posterior is a perfect ridge, so in a SN-only fit one marginalises $\mathcal M$ and fits only the shape, which carries $\Omega_m$, $\Omega_\Lambda$ (or $w$).
- To get $H_0$ one needs an external calibration of $M$: Cepheids (or the tip of the red giant branch) in SN host galaxies, the distance ladder. The disagreement between this ladder $H_0$ and the CMB-inferred one is the Hubble tension. Its systematics live in the calibration, not in the SN shape fit.
- Same structure as any degeneracy along a direction in parameter space ([[Parameter degeneracy and well-measured linear combinations]]): the data constrain one combination well and the orthogonal one not at all.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-11-25 Astro-Statistics and Cosmology, Prof. Liguori (board derivation), 2026-11-23
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 166 to 167
- [[Supernova Hubble diagram]]
- [[Distance modulus]]
- [[Bayesian hierarchical modeling for Type Ia supernovae]]
