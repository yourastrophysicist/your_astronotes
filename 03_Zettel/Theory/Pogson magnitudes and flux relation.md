---
layout: "default"
title: "Pogson magnitudes and flux relation"
---
Norman Pogson's 1856 definition fixed the magnitude scale to a precise logarithmic relation between flux ratios. answer to obs4.pdf.

Source 2026: [[2026_Radiative_mechanisms_photometry]] (Deck 3 slides 32-40) (Pogson's law, $dm = -1.086\,dF/F$, asymmetric error propagation on slide 34, and 5 problems on slides 36-40), [[2026_Magnitude_flux_problems]] (Questions 1 to 5), [[2026_Detectors_SNR_problems]] (Problem 5).

## Pogson's law

for two sources with fluxes $F_1$ and $F_2$:
$$\boxed{\, m_1 - m_2 = -2.5 \log_{10}\!\left(\frac{F_1}{F_2}\right) \,}$$

equivalently:
$$\frac{F_1}{F_2} = 10^{-(m_1 - m_2)/2.5}$$

interpretation:
- the minus sign means **brighter source = smaller magnitude** (a backward convention from Hipparchus's six-step scale).
- a $\Delta m = 1$ magnitude difference corresponds to a flux ratio of $10^{0.4} \approx 2.512$.
- $\Delta m = 5$ corresponds to $10^{2} = 100$.

historical: Hipparchus ranked stars from $1$ (brightest) to $6$ (faintest naked-eye). Pogson chose $2.512^5 = 100$ as the exact factor between magnitudes $1$ and $6$, giving the modern definition.

## benchmark conversions

| $\Delta m$ | flux ratio |
|---|---|
| 0.01 | 1.0093 ($\sim 1\%$) |
| 0.1 | 1.096 ($\sim 10\%$) |
| 1 | 2.512 |
| 2 | 6.31 |
| 5 | 100 |
| 10 | $10^4$ |
| 20 | $10^8$ |
| 25 | $10^{10}$ |

so each $5$ magnitudes is a factor $100$ in flux. $25$ mag faint = $10^{10}$ times less flux than a $0$-mag standard.

## the small-magnitude approximation

for percent-level photometry I often need to convert a small magnitude residual to a fractional flux change. take the differential of Pogson:
$$dm = -2.5 \cdot \frac{1}{\ln 10}\,\frac{dF}{F} = -1.0857\,\frac{dF}{F}$$

so
$$\boxed{\, dm \approx -1.086\,\frac{dF}{F}\quad\text{or}\quad \frac{dF}{F} \approx -0.921\,dm\,}$$

useful checks:
- $dm = 0.01$ corresponds to $\lvert dF/F\rvert \approx 0.92\%$.
- $dm = 0.001$ (mmag) corresponds to $\sim 0.092\%$ ($\sim 1$ part in 1000).

this is why mmag photometry is the gold standard for transit detection and asteroseismology: $dm = 1$ mmag is a $\sim 1$/$1000$ flux change, comparable to a Jupiter transit across a Sun-like star.

## astrophysical consequences of $\Delta m = 1$ and exact vs linear errors

from [[2026_Magnitude_flux_problems]]:
- **one magnitude deeper** ($m_{\rm lim}: 25 \to 26$): limiting flux drops by $10^{-0.4} \approx 0.3981$ ($2.512\times$ fainter, a $60.19\%$ decrease); Euclidean maximum distance increases by $10^{0.2} \approx 1.585\times$ and volume by $10^{0.6} \approx 3.981\times$; required exposure time at fixed SNR increases by $10^{0.8} \approx 6.31\times$ when sky-limited ($t \propto F^{-2}$) vs $10^{0.4} \approx 2.51\times$ when source-limited ($t \propto F^{-1}$).
- **exact vs linear error propagation** ($\sigma_m = 0.10\text{ mag}$): for fixed distance and mass-to-light ratio $\Upsilon = M_\star/L$, $M_\star \propto F \propto 10^{-0.4m}$ gives linear $\sigma_{M_\star}/M_\star = 0.4\ln(10)\,\sigma_m \approx 9.21\%$ and exact $\sigma(\log_{10} M_\star) = 0.4\,\sigma_m = 0.040\text{ dex}$. transforming $m \pm 0.10\text{ mag}$ exactly yields an asymmetric interval: $+9.65\%$ ($10^{+0.04}$) and $-8.80\%$ ($10^{-0.04}$). for large magnitude errors such as $\sigma_m = \pm 1\text{ mag}$ (Cassata 2026 slide 34), the flux error is strongly asymmetric ($\sigma_F/F = +151.2\% / -60.2\%$, shown on slide as $+150\%/-60\%$), whereas $\sigma_m = \pm 0.05\text{ mag}$ is nearly symmetric ($\approx \pm 5\%$).

## absolute vs apparent magnitude

- **apparent magnitude** $m$: what an observer measures; depends on distance.
- **absolute magnitude** $M$: what would be measured at $d = 10$ pc; intrinsic.
- **distance modulus** $\mu = m - M = 5\log_{10}(d/10\,\text{pc})$. see [[Distance modulus]].

for the Sun: $m_V \approx -26.74$ (very bright apparent), $M_V = +4.83$ (modest absolute). the $\mu = -31.57$ tells you the Sun is **very close**.

## why the strange $-2.5$ factor

historical accident; people used logs and chose a coefficient that made Hipparchus's $1$st through $6$th magnitude scale work out to exactly $100\times$ in flux. there is nothing physically magical about $2.5$; it is just $5/2$. the entire system is a pre-instrument hack from when magnitudes were eyeball estimates.

## see also

- [[Magnitudes and photometric systems]]
- [[Distance modulus]]
- [[Specific intensity flux luminosity]]
- [[Color indices]]
- [[Filter systems and bandpasses]]
- [[Atmospheric extinction]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_rad-045.png](../../assets/images/obs_rad-045.png)
*Norman Pogson 1856: physiological response of human eye and logarithmic magnitude scale.*

![obs_rad-046.png](../../assets/images/obs_rad-046.png)
*Pogson formula: m1 - m2 = -2.5 log10(F1 / F2).*

![obs_rad-047.png](../../assets/images/obs_rad-047.png)
*Step of Delta m = 1 corresponds to flux ratio 10^(0.4) = 2.511886...*

![obs_rad-048.png](../../assets/images/obs_rad-048.png)
*Step of Delta m = 5 corresponds to exact flux ratio of 100:1.*

![obs_rad-049.png](../../assets/images/obs_rad-049.png)
*Obs4 exam question: Small-variation approximation derivation.*

![obs_rad-050.png](../../assets/images/obs_rad-050.png)
*Taylor expansion: dm = -2.5 * (1 / ln 10) * (dF / F) = -1.0857 * (dF / F).*

![obs_rad-051.png](../../assets/images/obs_rad-051.png)
*Application: 1% flux change corresponds to approximately 0.0109 mag change.*

![obs_rad-052.png](../../assets/images/obs_rad-052.png)
*Photometric error propagation using Pogson small-variation formula.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Apparent magnitude|500](https://commons.wikimedia.org/wiki/Special:FilePath/65Cyb-LB3-apmag.jpg?width=600)
*Lead figure of the Wikipedia article Apparent magnitude* ([Commons file page](https://commons.wikimedia.org/wiki/File:65Cyb-LB3-apmag.jpg), Kevin Heider @ LightBuckets, CC BY-SA 3.0, as used on the Wikipedia article [Apparent magnitude](https://en.wikipedia.org/wiki/Apparent_magnitude))

- **Apparent magnitude**. "Apparent magnitude (m) is a measure of the brightness of a star, astronomical object or other celestial objects like artificial satellites. Its value depends on its intrinsic luminosity, its distance, and any extinction of the object's light caused by interstellar dust or atmosphere along the line of sight to the observer." ([Wikipedia](https://en.wikipedia.org/wiki/Apparent_magnitude))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Color indices]]
- [[Distance modulus]]
- [[Filter systems and bandpasses]]
- [[Photometric system conversion and color terms]]
- [[Observational_Astrophysics_MOC]]

