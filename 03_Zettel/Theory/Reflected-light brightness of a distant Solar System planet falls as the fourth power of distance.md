---
title: "Reflected-light brightness of a distant Solar System planet falls as the fourth power of distance"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - theory
  - solar-system
  - photometry
  - planet-x
  - direct-imaging
---

# Reflected-light brightness of a distant Solar System planet falls as the fourth power of distance
> *Sunlight reaches the planet diluted by $r^2$ and comes back diluted again by $\Delta^2$. At hundreds of AU, where $\Delta \approx r$, doubling the distance costs a factor 16, three magnitudes.*

---

## From the exoplanet contrast to a magnitude
The exoplanet formula of [[Reflected light from a planet, phase angle, geometric and Bond albedo]], $F_p/F_\star = A_g (R_p/a)^2 \Phi(\alpha)$, is the flux ratio seen from far away. Seen from the Earth, inside the system, the observer distance $\Delta$ enters as well.

$$m = m_\odot - 2.5\log_{10}\!\left[\frac{A_g\,R_p^2\,\Phi(\alpha)}{r^2\,\Delta^2}\right], \qquad R_p,\ r,\ \Delta \text{ in AU}$$

with $m_\odot = -26.74$ in V. At opposition $\Phi = 1$ and $\Delta = r - 1$. At $r$ of hundreds of AU, $\alpha < 0.2$ deg always, so the phase never matters.

## The table (my calculation, 10 Nov 2026)
| $R_p$ | $A_g$ | 300 AU | 500 AU | 700 AU |
|---|---|---|---|---|
| 2 $R_\oplus$ | 0.3 | 19.7 | 21.9 | 23.4 |
| 3 $R_\oplus$ | 0.3 | 18.8 | 21.0 | 22.5 |
| 3 $R_\oplus$ | 0.5 | 18.2 | 20.5 | 21.9 |
| 4 $R_\oplus$ | 0.5 | 17.6 | 19.8 | 21.3 |

Check. 3 $R_\oplus$ is $1.28\times10^{-4}$ AU, so $A_g R_p^2 = 6.5\times10^{-9}$ for $A_g = 0.4$. Over $r^2\Delta^2 = 6.2\times10^{10}$ at 500 AU this gives $10^{-19}$, 47.4 mag below the Sun, $V \approx 20.7$. Consistent with the $V \approx 21$ quoted for Planet Nine, see [[Planet Nine hypothesis, clustered extreme trans-Neptunian orbits and the case against]].

## Reading it against SPHEREx
- One SPHEREx exposure reaches about $V \approx 17$, the all-sky co-add about AB 19.5 to 19.9 (forecast). The co-add does not help a moving body unless you shift and stack along its path.
- A cold giant atmosphere absorbs in methane bands in the near infrared, so $A_g$ in the SPHEREx bands is lower than in V.
- Thermal light does not help either. $T_{\rm eq} = 278.6\,{\rm K}/\sqrt{r}$ (from [[Planet equilibrium temperature from the Bond albedo, and the internal heat that lifts giant planets above it]], with $A_B = 0$) is 12.5 K at 500 AU, a Wien peak near 230 $\mu$m. Internal heat could raise it to tens of K, still far from 5 $\mu$m (open point, check Fortney et al. 2016).

Only the top-left corner of the table, a large bright planet at 300 AU, is within reach. That corner is now the favoured one (Siraj et al. 2025 put $a \approx 290$ AU), which is the honest reason to try.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[Equilibrium temperature]]
- [[Magnitudes and photometric systems]]
- [[Direct imaging limits, angular resolution, contrast and the old and young planet regimes]]
- [[Giant planets of the Solar System as reference values for exoplanets]]
- [[Solar System reference masses, radii and units for exoplanet science]]
- [[SPHEREx, an all-sky spectral survey built from linear variable filters]]
