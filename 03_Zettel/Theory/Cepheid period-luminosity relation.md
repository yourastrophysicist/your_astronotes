---
layout: "default"
title: "Cepheid period-luminosity relation"
---
classical Cepheids obey a tight relation between pulsation period and absolute luminosity, the **Leavitt law**, discovered by Henrietta Swan Leavitt in 1908. it is the foundation of the extragalactic distance scale.

## the relation

$$\boxed{\, M_V = a + b\,\log_{10} P(\text{days}) \,}$$

with modern HST + Gaia + LMC EB calibrations: $b \approx -2.78$, $a \approx -1.35$. so a $10$-day Cepheid has $M_V \approx -4.1$, and a $30$-day has $M_V \approx -5.5$.

the Wesenheit magnitude (extinction-corrected):
$$W = m_X - R(m_Y - m_Z)$$
with R chosen to make the index dust-insensitive (e.g. for HST $W = m_F555W - 2.45(m_F555W - m_F814W)$). Wesenheit relations have intrinsic scatter $\sim 0.1$ mag, much tighter than V-band PL.

## physical origin

stellar pulsation period scales with the dynamical (free-fall) timescale:
$$P \propto \rho^{-1/2}$$

since $L \propto R^2 T^4$ and $M \propto \rho R^3$, $P$ depends on $L, T_{\rm eff}, M$. pulsating Cepheids occupy a narrow **instability strip** in the HR diagram (a near-vertical band at $T_{\rm eff} \approx 6000$ K spanning a range of luminosities). along the strip, $L$ correlates tightly with period.

so the Leavitt law is a projection of the PL plane through the instability strip. the small intrinsic scatter ($\sim 0.05$ mag in NIR Wesenheit) reflects the strip's narrow width.

## the calibration ladder

three sources of zero-point:
1. **Galactic Cepheids** with Gaia DR3 parallaxes (Riess et al. 2018, 2022). $\sim 100$ Cepheids with $1\%$ parallax precision.
2. **LMC Cepheids**: $\sim 800$ classical Cepheids with NIR photometry, geometric LMC distance from eclipsing binaries (Pietrzyński 2019, $\mu_{\rm LMC} = 18.477 \pm 0.026$, $1\%$ precision).
3. **water masers** in NGC 4258, an external galaxy with a directly-determined distance.

each calibration is independent. all three agree at $\lesssim 0.05$ mag.

## metallicity dependence

Cepheid luminosity is mildly metallicity-dependent (more metal-poor = brighter at given $P$ in some studies). the slope is debated:
$$\Delta\mu \sim \gamma \cdot \Delta[Fe/H], \quad \gamma \sim 0$$ to $-0.3$ mag/dex.

minor systematic in the $H_0$ debate.

## range and use

with HST (V, I) and Wesenheit: $\sim 30-40$ Mpc (Cassata slide 20; slide 34 worked estimate: for $m_V = 27$ and $M_V = -5$, $27 - (-5) + 5 = 5\log_{10} d \implies \log_{10} d = 7.4 \implies d \approx 25$ Mpc). for Pop II Cepheids ($P = 1-20$ d, $M_V \approx -0.5$ to $-2.5$), $m_V = 27$ with $M_V = -2$ gives $m - M = 29 \implies d \approx 6$ Mpc (slide 34). JWST (NIR Wesenheit) pushes further with reduced dust uncertainty.

historical note (slide 35): in 1925 Hubble measured Cepheids in Andromeda (M31) and obtained $d \approx 285$ kpc (vs the modern 780 kpc) because of a wrong calibration of the period-luminosity relation and photographic magnitudes.

Cepheids in SN Ia hosts are the bridge between the Galactic ladder and the Hubble flow:

```mermaid
flowchart TD
    A["Galactic parallaxes (Gaia) and LMC, NGC 4258 anchors"] --> B["calibrate the Cepheid period-luminosity relation"]
    B --> C["Cepheids in nearby SN Ia hosts (HST)"]
    C --> D["SN Ia in the Hubble flow, cz = H₀ d"]
```

this is the path to $H_0$ via the SH0ES program (Riess et al.), giving $H_0 = 73.04 \pm 1.04$ km/s/Mpc (Cassata slide 56 rounds the tension to $73$ vs $67.5$ km/s/Mpc).

Source 2026: [[2026_Distance_ladder]] (Deck 5 slides 15-17), 20, 34-35

## the Cepheid Hubble tension

the $\sim 5\sigma$ disagreement with the Planck-derived $H_0 = 67.4 \pm 0.5$ km/s/Mpc is one of the major open problems in cosmology. is the local Cepheid ladder systematically high (dust corrections, blending in distant Cepheids, metallicity term)? or is there new physics in the early universe?

JWST + TRGB cross-checks are testing the local-ladder hypothesis. early JWST results (Riess 2024) confirm the SH0ES Cepheid distances at $\sim 1\%$, leaning toward new physics.

## worked example

a Cepheid in a distant galaxy has $P = 30$ d and $\langle V\rangle = 25.0$. with $M_V = -2.43\,(\log_{10}P - 1) - 4.05$:

$$M_V = -2.43 \times 0.477 - 4.05 = -5.21$$

$\mu = 25.0 + 5.21 = 30.21$, so $d = 10^{(30.21 + 5)/5} = 11$ Mpc, before correcting for dust.

## where it goes wrong

- Type II Cepheids and RR Lyrae follow different relations. mixing them gave Hubble a distance scale wrong by a factor of two.
- in the optical the relation depends on dust and metallicity. Wesenheit magnitudes or the infrared reduce both.
- crowding by unresolved stars makes distant Cepheids look brighter, and the distance too short.

## see also

- [[Variable stars as standard candles]]
- [[Distance ladder derivations]]
- [[Type Ia supernovae as standard candles]]
- [[TRGB tip of the red giant branch]]
- [[Hubble flow distances]]
- [[Hubble's law and cosmological redshift]]
- [[Cepheids and supernovae]]
- [[Annual stellar parallax]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_dist-13.png](../../assets/images/obs_dist-13.png)
*Henrietta Leavitt 1912 discovery: Period-Luminosity (P-L) relation in SMC Cepheids.*

![obs_dist-14.png](../../assets/images/obs_dist-14.png)
*Classical (Type I) Cepheids vs Type II (W Virginis) Cepheids.*

![obs_dist-15.png](../../assets/images/obs_dist-15.png)
*Pulsation mechanism: Eddington kappa-mechanism in the He II partial ionization zone.*

![obs_dist-16.png](../../assets/images/obs_dist-16.png)
*The Instability Strip in the HR diagram: temperature bounds of Cepheid pulsation.*

![obs_dist-17.png](../../assets/images/obs_dist-17.png)
*Empirical Leavitt law: M_V = -2.76 log10(P / days) - 1.40.*

![obs_dist-18.png](../../assets/images/obs_dist-18.png)
*Wesenheit index W = V - R_V * (B - V): extinction-free Period-Luminosity relation.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Cepheid variable|500](https://commons.wikimedia.org/wiki/Special:FilePath/Heic1323a_-1243686232.jpg?width=600)
*Lead figure of the Wikipedia article Cepheid variable* ([Commons file page](https://commons.wikimedia.org/wiki/File:Heic1323a_-1243686232.jpg), NASA, ESA, and the Hubble Heritage Team (STScI/AURA)-Hubble/Europe Collaboration; Acknowledgment: H. Bond (STScI and Pen, Public domain, as used on the Wikipedia article [Cepheid variable](https://en.wikipedia.org/wiki/Cepheid_variable))

- **Cepheid variable**. "A Cepheid variable () is a type of variable star that pulsates radially, varying in both diameter and temperature. It changes in brightness, with a well-defined stable period (typically 1–100 days) and amplitude. Cepheids are important cosmic benchmarks for scaling galactic and extragalactic distances; a strong direct relationship exists between a Cepheid variable's luminosity and its pulsation period." ([Wikipedia](https://en.wikipedia.org/wiki/Cepheid_variable))
- **The Hubble Constant**. "Considerable progress has been made in determining the Hubble constant over the past two decades." ([arXiv:1004.1856](https://arxiv.org/abs/1004.1856))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AU calibration parallax and parsec]]
- [[Distance ladder derivations]]
- [[Hubble flow distances]]
- [[Hubble law]]
- [[Supernova Hubble diagram]]
- [[Surface brightness fluctuations]]
- [[TRGB tip of the red giant branch]]
- [[Variable stars as standard candles]]
- [[Observational_Astrophysics_MOC]]

