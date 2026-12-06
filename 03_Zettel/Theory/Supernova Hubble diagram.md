---
layout: "default"
title: "Supernova Hubble diagram"
---
the **SN Ia Hubble diagram** plots the apparent peak magnitude (or distance modulus) of Type Ia supernovae against redshift. at $z \sim 0.5$ the supernovae are fainter than any decelerating model allows: the evidence for accelerated expansion and a positive $\Lambda$ (Riess et al. 1998; Perlmutter et al. 1999).

## definition

Wikipedia ([Accelerating expansion of the universe](https://en.wikipedia.org/wiki/Accelerating_expansion_of_the_universe)): "The accelerated expansion of the universe was discovered in 1998 by two independent projects, the Supernova Cosmology Project and the High-Z Supernova Search Team, which used distant type Ia supernovae to measure the acceleration." "Confirmatory evidence has been found in baryon acoustic oscillations, and in analyses of the clustering of galaxies."

the professor (notes Section 0, pp. 0.28-0.29; Rodighiero slides, Chapter 0, slides 53-54) puts it under "The need for the $\Lambda$ term and the evidence for a present time accelerated expansion". SNe Ia "are sources for which we know the absolute magnitude", "the best standard candles for cosmology", "whose Hubble diagram showed very faint magnitudes for their given redshift".

## the plot

- **x**: $z$ (or $\log z$).
- **y**: effective peak magnitude $m_B$, or $\mu = m - M = 5\log_{10}(d_L/10\,\text{pc})$.

each SN gives one point: its peak magnitude, standardized with the light-curve width (stretch) and colour, and an absolute magnitude $M \approx -19.3$ calibrated on nearby hosts.

flat $\Lambda$CDM:
$$d_L(z) = (1+z)\frac{c}{H_0}\int_0^z \frac{dz'}{\sqrt{\Omega_m(1+z')^3 + \Omega_\Lambda}}$$
$H_0$ only shifts the curve vertically (degenerate with $M$); the **shape** measures $\Omega_m$, $\Omega_\Lambda$, or $q_0$ at low $z$ (see [[Luminosity distance]]).

## the discovery

![obscos_notes_s0_p028.png](../../assets/images/obscos_notes_s0_p028.png)
*Effective $m_B$ against $z$ for the Calan/Tololo low-$z$ SNe (yellow) and the Supernova Cosmology Project high-$z$ SNe (red), with curves for flat models $(\Omega_M, \Omega_\Lambda) = (0,1), (0.5,0.5), (1,0), (1.5,-0.5)$ and $\Lambda = 0$ models (course notes, Section 0, p. 0.28; Rodighiero slides, Chapter 0, slide 53; the layout matches Perlmutter et al. 1999, Fig. 1a).*

- **High-Z Supernova Search Team** (Riess et al. 1998): 16 high-$z$ and 34 nearby SNe Ia. the high-$z$ SNe are "10% to 15% farther than expected" for $\Omega_m = 0.2$ without $\Lambda$; $\Omega_\Lambda > 0$ at $3.0\sigma$-$4.0\sigma$ with only $\Omega_m > 0$ assumed, and at $7\sigma$-$9\sigma$ with a flat prior.
- **Supernova Cosmology Project** (Perlmutter et al. 1999): 42 SNe at $0.18 < z < 0.83$ plus Calan/Tololo below $z = 0.1$. $0.8\,\Omega_M - 0.6\,\Omega_\Lambda \approx -0.2 \pm 0.1$; flat: $\Omega_M = 0.28^{+0.09}_{-0.08}$; $P(\Lambda > 0) = 99\%$.

the notes' reading: explaining such faint fluxes without $\Lambda$ "would require negative mass density $\rho$ (!)", i.e. an accelerating instead of decelerating expansion; even the empty Milne model ($\Omega = 0$) is "inconsistent with the observed fainter magnitudes between $z = 0$ and $z = 1$" (p. 0.29).

Nobel Prize 2011: Perlmutter, Schmidt, Riess.

## the residual diagram and earlier deceleration

![obscos_notes_s0_p029.png](../../assets/images/obscos_notes_s0_p029.png)
*Hubble residuals $\Delta(m-M)$ relative to the empty ($\Omega = 0$) model: ground-discovered and HST-discovered SNe (top), binned (bottom), against $\Omega_M = 0.27$, $\Omega_\Lambda = 0.73$ (dashed), $\Omega_M = 1$ (lower solid), and grey-dust and evolution alternatives (course notes, Section 0, p. 0.29; Rodighiero slides, Chapter 0, slide 54; the figure matches Riess et al. 2004).*

relative to the coasting (Milne) line, the residuals rise to about $+0.2$ mag at $z \approx 0.5$ (acceleration now) and turn back down at $z \gtrsim 1$ (deceleration earlier). Riess et al. 2004 used HST SNe at $z > 1.25$ to show this turnover, place the deceleration-acceleration transition at $z = 0.46 \pm 0.13$ in a simple model, and exclude "a simple model of evolution or dust as an alternative to dark energy": grey dust or luminosity evolution would keep the residuals rising.

## the modern Hubble diagram

![suzuki_hubble_fig4.png](../../assets/images/suzuki_hubble_fig4.png)
*Suzuki et al. (2012), Union2.1 compilation: distance modulus against redshift for 580 SNe Ia out to $z \approx 1.4$, colour-coded by source survey, with the best-fit flat $\Lambda$CDM curve (Suzuki et al. 2012, arXiv:1105.3470, Fig. 4).*

![suzuki_hubble_fig5.png](../../assets/images/suzuki_hubble_fig5.png)
*Suzuki et al. (2012): 68.3, 95.4 and 99.7% confidence contours in the $(\Omega_m, \Omega_\Lambda)$ plane from SNe (blue), BAO (green) and CMB (orange), and their combination, statistical errors only; "No Big Bang" region and the flat line marked (Suzuki et al. 2012, arXiv:1105.3470, Fig. 5).*

![suzuki_hubble_fig6.png](../../assets/images/suzuki_hubble_fig6.png)
*The same $(\Omega_m, \Omega_\Lambda)$ contours with systematic errors included: the SN contours widen, the combined constraint stays near $\Omega_m \approx 0.3$, $\Omega_\Lambda \approx 0.7$ (Suzuki et al. 2012, arXiv:1105.3470, Fig. 6).*

the figures show the point of combining probes: SNe constrain roughly $\Omega_\Lambda - \Omega_m$ (acceleration), the CMB constrains $\Omega_m + \Omega_\Lambda$ (geometry), BAO mostly $\Omega_m$; the three cross near the flat line.

numbers:
- Union2.1 (Suzuki et al. 2012), $\Lambda$CDM: $\Omega_\Lambda = 0.724^{+0.015}_{-0.016}$ with systematics; flat $w$CDM: $w = -0.985^{+0.071}_{-0.077}$.
- Pantheon+ (Scolnic et al. 2022; Brout et al. 2022): 1701 light curves of 1550 SNe, $0.001 < z < 2.26$. flat $\Lambda$CDM, SNe alone: $\Omega_M = 0.334 \pm 0.018$. flat $w_0$CDM with CMB and BAO: $w_0 = -0.978^{+0.024}_{-0.031}$.
- with the SH0ES Cepheid calibration: $H_0 = 73.04 \pm 1.04$ km/s/Mpc (Riess et al. 2022), in tension with the CMB value 67.4.

## the calibration ladder

SN Ia absolute magnitudes are calibrated by: parallaxes of Milky Way Cepheids; Cepheids in nearby SN Ia host galaxies; then SN Ia in the Hubble flow. the TRGB route (Freedman et al. 2019) gives $H_0 = 69.8 \pm 0.8\,(\text{stat}) \pm 1.7\,(\text{sys})$, between the two.

## what the curve teaches

- low $z$: linear, slope $H_0$.
- $0.1 \lesssim z \lesssim 1$: the curvature measures $q_0 < 0$, acceleration.
- $z \gtrsim 1$: the turnover of the residuals shows the earlier deceleration (matter era), as $\Lambda$CDM predicts.
- DESI BAO combined with SNe hints at evolving dark energy ($w_0 > -1$, $w_a < 0$) at $2.5\sigma$-$3.9\sigma$ depending on the SN sample ([[DESI_2024_BAO_Cosmological_Constraints]]).

## what the professor stresses

- SNe Ia as the best standard candles (p. 0.28).
- too faint for their redshift: without $\Lambda$ one would need negative density (p. 0.29).
- the Milne line as the reference (p. 0.29).

## likely oral questions

- *why do faint SNe imply acceleration?* larger $d_L$ at fixed $z$ means more distance travelled for the same expansion, i.e. a faster expansion recently; $q_0 < 0$.
- *how do you exclude dust or evolution?* the $z > 1$ turnover; grey dust would grow monotonically. colour information limits ordinary dust.
- *what does the SN Hubble diagram not fix?* $H_0$ without the ladder, and curvature (needs CMB).

## where it goes wrong

- $H_0$ and $M$ are degenerate: SNe alone measure the shape, not $H_0$.
- the low-$z$ anchor sample matters as much as the high-$z$ one.
- a magnitude residual plot depends on the reference model; here it is the empty universe.

## sources

- course notes, Section 0, pp. 0.28-0.29
- Rodighiero slides, Chapter 0, slides 53-54
- Wikipedia, [Accelerating expansion of the universe](https://en.wikipedia.org/wiki/Accelerating_expansion_of_the_universe)
- Riess et al. 1998, [arXiv:astro-ph/9805201](https://arxiv.org/abs/astro-ph/9805201)
- Perlmutter et al. 1999, [arXiv:astro-ph/9812133](https://arxiv.org/abs/astro-ph/9812133)
- Riess et al. 2004, [arXiv:astro-ph/0402512](https://arxiv.org/abs/astro-ph/0402512)
- Suzuki et al. 2012, [arXiv:1105.3470](https://arxiv.org/abs/1105.3470)
- Scolnic et al. 2022, [arXiv:2112.03863](https://arxiv.org/abs/2112.03863); Brout et al. 2022, [arXiv:2202.04077](https://arxiv.org/abs/2202.04077)
- Riess et al. 2022, [arXiv:2112.04510](https://arxiv.org/abs/2112.04510)
- Freedman et al. 2019, [arXiv:1907.05922](https://arxiv.org/abs/1907.05922)
- DESI Collaboration 2024 VI, [arXiv:2404.03002](https://arxiv.org/abs/2404.03002)

## see also

- [[Type Ia supernovae as standard candles]]
- [[Luminosity distance]]
- [[Deceleration parameter]]
- [[Distance modulus]]
- [[Hubble flow distances]]
- [[Distance ladder derivations]]
- [[Cepheid period-luminosity relation]]
- [[TRGB tip of the red giant branch]]
- [[Cosmic_inventory_dark_energy]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- fixed the captions of `suzuki_hubble_fig5.png` and `suzuki_hubble_fig6.png`: both are $(\Omega_m, \Omega_\Lambda)$ contour plots (Fig. 5 statistical only, Fig. 6 with systematics), not a magnitude-residual plot; corrected sample sizes of the 1998-99 papers (16 + 34 and 42 + Calan/Tololo, not "$\sim 50$ each at $z \sim 0.5$"); replaced the unsourced modern parameter list with Union2.1 and Pantheon+ abstract values; rewrote the confused "$z \gtrsim 1$ brighter than constant $\Lambda$" sentence; added the notes' figures (pp. 0.28-0.29).


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Type Ia supernova**. "A Type Ia supernova (read: "type one-A") is a supernova that occurs in binary systems (two stars orbiting one another) in which one of the stars is a white dwarf. The other star can be anything from a giant star to an even smaller white dwarf. Physically, carbon–oxygen white dwarfs with a low rate of rotation are limited to below 1.44 solar masses (M☉)." ([Wikipedia](https://en.wikipedia.org/wiki/Type_Ia_supernova))
- **Observational clues to the progenitors of Type-Ia supernovae**. "Type-Ia supernovae (SNe Ia) are important distance indicators, element factories, cosmic-ray accelerators, kinetic-energy sources in galaxy evolution, and endpoints of stellar binary evolution. It has long been clear that a SN Ia must be the runaway thermonuclear explosion of a degenerate carbon-oxygen stellar core, most likely a white dwarf (WD)." ([arXiv:1312.0628](https://arxiv.org/abs/1312.0628))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Deceleration parameter]]
- [[Distance ladder derivations]]
- [[LambdaCDM current parameters]]
- [[Luminosity distance]]
- [[Surveys to remember]]
- [[Various models of the universe]]
- [[ΛCDM current parameters]]
- [[Observational_Cosmology_MOC]]
