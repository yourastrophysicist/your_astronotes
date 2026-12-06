---
layout: "default"
title: "Variable stars as standard candles"
---
certain pulsating variable stars have intrinsic luminosities that are predictable from their pulsation properties (period, light-curve shape). they are the **primary standard candles** that bridge the gap from parallax-known nearby stars out to galaxies tens of Mpc away.

## the three main families

### Cepheid variables

classical Cepheids are massive ($M \gtrsim 5\,M_\odot$) yellow supergiants, pulsating in radial mode with periods $1$ to $50$ days. they obey the **Leavitt period-luminosity relation**:
$$M_V = a + b\,\log_{10}P(\text{days})$$

calibration (HST + Gaia + Wesenheit relations): $b \approx -2.78$, $a \approx -1.35$ in V; brighter and tighter in the near-IR (Wesenheit indices). intrinsic dispersion: $\sim 0.1$ mag in NIR Wesenheit, $\sim 0.3$ mag in V.

range: $\sim 30$ Mpc with HST; pushes to $\sim 100$ Mpc with JWST.

calibrators: Galactic Cepheids with Gaia parallaxes; SMC and LMC Cepheids with eclipsing-binary geometric distances. see [[Cepheid period-luminosity relation]].

### RR Lyrae

old, low-mass ($\sim 0.5$ to $0.7\,M_\odot$) horizontal-branch pulsators with periods $\sim 0.2$ to $1$ day (Cassata slide 20). nearly fixed absolute magnitude:
$$M_V \approx +0.6 \text{ to } +0.8$$
with a metallicity dependence calibrated with Gaia DR2 (Muraveva et al. 2018, Cassata slide 19):
$$M_V = (0.34 \pm 0.03)[\text{Fe/H}] + (1.17 \pm 0.04)$$
(older globular cluster calibration cited on slide 21: $M_V = 0.15[\text{m/H}] + 0.84$, Harris 1976; Racine & Harris 1989; Caputo 2000 gave $0.21[\text{Fe/H}] + 0.95$). intrinsic scatter $\sim 0.1$ mag.

![obs26_dist-19.png](../../assets/images/obs26_dist-19.png)
*Luminosity-metallicity relation for RR Lyrae from Gaia DR2 (Muraveva et al. 2018) (Cassata, Observational Astrophysics 2026, slide 19).*

range: reliable out to $\sim 100$ kpc, useful for resolved Galactic halo, globular clusters, and nearby dwarfs (LMC, SMC, Sgr dwarf). Shapley used globular cluster RR Lyrae to locate the Galactic Center $\sim 8$ kpc from the Sun (slides 21-22).

found in old populations (globular clusters, halo). complementary to Cepheids, which trace young populations. RR Lyrae give independent distances to globular clusters and halo, where Cepheids are absent.

### Mira variables

late-type AGB stars with very long periods ($100$ to $500$ days on slide 20; $\sim 200$ to $1000$ days on slide 18), typical absolute magnitude $-2$ to $-7$, red, pulsating with large amplitudes and irregular light curves. obey a period-luminosity relation in the NIR (where they are bright and dust is low):
$$M_K \approx -4.0\,\log_{10} P + 1.0$$
(approximate). large scatter in the PL relation.

range: few Mpc to tens of Mpc in NIR (slide 20). used as alternatives to Cepheids in dust-heavy regions and old populations.

### other pulsating variables (Cassata slide 20)

- **Type II Cepheids**: $M \approx -1$ to $-4$, $P \approx 1-50$ d, reach a few Mpc; found in old populations (globular clusters, halos), fainter and more scatter than classical Cepheids.
- **$\delta$ Scuti / SX Phoenicis**: $M \approx +2$ to $+4$, periods of hours, kpc scale only; abundant in the Galaxy, too faint for extragalactic use.

Source 2026: [[2026_Distance_ladder]] (Deck 5 slides 18-22)

## the calibration ladder

each family is calibrated against parallax in two steps:
1. **Galactic** examples with Gaia DR3 parallaxes anchor the absolute relation.
2. **LMC/SMC** examples (with their own geometric eclipsing-binary distances of $1\%$ precision; Pietrzyński et al. 2019) provide a high-statistics zero-point.

then the relation is applied to extragalactic targets where individual variable stars can be detected and measured.

## why pulsating stars

stars pulsate when there is a positive **κ-mechanism** in their envelopes: regions of partial ionisation where opacity rises with compression, trapping radiation and driving pulsation. the period $P$ depends on the dynamical timescale, which in turn depends on the mean density:
$$P \propto \rho^{-1/2}$$

since $\rho \propto M/R^3$ and $L \propto R^2 T^4$, the period correlates with luminosity at fixed effective temperature. this is the physical origin of the Leavitt PL relation.

## checks against each other

modern best practice: cross-check Cepheid + TRGB + Mira distances to the same galaxy. agreement at $\lesssim 0.05$ mag confirms systematic stability; disagreement signals a problem (dust, metallicity, blending). the ongoing $H_0$ tension is partly about whether Cepheid distances are systematically high vs TRGB.

## see also

- [[Cepheid period-luminosity relation]]
- [[Distance ladder derivations]]
- [[TRGB tip of the red giant branch]]
- [[Cepheids and supernovae]]
- [[Type Ia supernovae as standard candles]]
- [[Annual stellar parallax]]
- [[Color-magnitude diagrams of clusters]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_dist-19.png](../../assets/images/obs_dist-19.png)
*RR Lyrae variable stars: horizontal branch stars with P < 1 day, constant M_V ~ +0.6 mag.*

![obs_dist-20.png](../../assets/images/obs_dist-20.png)
*RR Lyrae as distance indicators for globular clusters and Galactic halo.*

![obs_dist-21.png](../../assets/images/obs_dist-21.png)
*Mira long-period variables (LPVs) on the Asymptotic Giant Branch.*

![obs_dist-22.png](../../assets/images/obs_dist-22.png)
*Eclipsing binary stars: geometric distance determination via radial velocity and light curves.*

![obs_dist-23.png](../../assets/images/obs_dist-23.png)
*Detached eclipsing binaries as distance anchors to the LMC and M31.*

![obs_dist-24.png](../../assets/images/obs_dist-24.png)
*HST Key Project on Extragalactic Distance Scale (Freedman et al. 2001).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Variable star|500](https://commons.wikimedia.org/wiki/Special:FilePath/Eso2003c.jpg?width=600)
*Lead figure of the Wikipedia article Variable star* ([Commons file page](https://commons.wikimedia.org/wiki/File:Eso2003c.jpg), ESO/M. Montargès et al., CC BY 4.0, as used on the Wikipedia article [Variable star](https://en.wikipedia.org/wiki/Variable_star))

- **Variable star**. "A variable star is a star whose brightness as seen from Earth (its apparent magnitude) changes systematically with time. This variation may be caused by a change in emitted light or by something partly blocking the light, so variable stars are classified as either: Intrinsic variables, whose inherent luminosity changes; for example, because the star swells and shrinks." ([Wikipedia](https://en.wikipedia.org/wiki/Variable_star))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cepheid period-luminosity relation]]
- [[Color-magnitude diagrams of clusters]]
- [[TRGB tip of the red giant branch]]
- [[Observational_Astrophysics_MOC]]

