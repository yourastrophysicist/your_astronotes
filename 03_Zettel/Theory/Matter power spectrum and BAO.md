---
layout: "default"
title: "Matter power spectrum and BAO"
---
at the zeroth-order picture the universe is homogeneous,
	but at first order it is *almost* homogeneous,
		and the small density fluctuations are what eventually grow into galaxies and clusters.

we measure the variance of these fluctuations as a function of scale through the **matter power spectrum** $P_m(k)$:
$$P_m(k) \sim \langle   \vert\delta_m(\vec k)\vert ^2 \rangle, \qquad \delta_m \equiv \frac{\rho_m - \bar\rho_m}{\bar\rho_m}$$

a scale $\lambda$ corresponds to a wavenumber $k \sim 1/\lambda$. small $k$ = large scales; large $k$ = small scales.

---

## state of the art today

a single curve, stitched together from many surveys, covering five orders of magnitude in $k$:

![intro-27.png](../../assets/images/intro-27.png)

| dataset | $k$ range probed |
|---|---|
| Planck TT (CMB temperature) | $k \sim 10^{-4}$–$10^{-3}\,h\,\text{Mpc}^{-1}$ |
| Planck EE, $\phi\phi$ (polarization, lensing) | $\sim 10^{-3}$–$10^{-2}$ |
| DES Y1 cosmic shear | $\sim 10^{-2}$–$10^{-1}$ |
| SDSS DR7 LRG | $\sim 10^{-2}$–$10^{-1}$ |
| BOSS DR9 Ly-α forest | $\sim 10^{-1}$–$10^0$ |

all of these independent measurements lie on a single curve, beautifully consistent with $\Lambda$CDM predictions.

---

## the turnover at the equality scale

the most striking feature is the **turnover** of $P_m(k)$ at $k \sim 0.02\,h\,\text{Mpc}^{-1}$:

> *this turn-around of the amplitude depends on the so-called epoch of equality of radiation with matter, i.e. when the contribution of non-relativistic matter is equal to that of radiation, therefore it is sensitive to the amount of matter.*

physically: modes that entered the horizon during the radiation-dominated era did *not* grow (the Meszaros effect — radiation pressure prevents matter perturbations from growing inside the horizon while photons dominate). modes that entered after equality grew freely. the boundary between the two regimes is the horizon size at equality, which directly fixes the position of the turnover.

so the position of the turnover is one of our handles on $\Omega_m h^2$.

---

## baryon acoustic oscillations

zoom in on the scale $k \sim 0.05\text{–}0.2\,h\,\text{Mpc}^{-1}$ and the smooth power-law has small wiggles superimposed on it: the **baryon acoustic oscillations** (BAO).

![intro-28.png](../../assets/images/intro-28.png)

physical origin: before recombination, baryons and photons were tightly coupled in a single relativistic plasma. small perturbations propagated as **acoustic waves** with sound speed $c_s \sim c/\sqrt 3$. at recombination, the photons free-stream away and the baryons are left at the radius reached by the sound wave at that moment, the **sound horizon** $r_s \sim 150$ Mpc comoving. this leaves a characteristic wiggle pattern in the baryon distribution, which gravitationally couples to dark matter and thus shows up in the matter (galaxy) distribution today.

the **amplitude** of the wiggles is set by the ratio $\Omega_b/\Omega_m$:

- *if all the matter were baryons* (dashed line in the figure), the entire $P_m(k)$ would oscillate strongly — no smooth power-law
- *with mostly dark matter*, the wiggles are small relative to the smooth dark-matter power-law (solid line)

the data show small wiggles. this is **dark matter being detected through the absence of pure-baryon oscillations**.

---

## BAO measured directly in galaxy surveys

the right panel of the figure shows BAO measured directly:

- top: SDSS-II LRGs (luminous red galaxies)
- bottom: BOSS CMASS

the y-axis is $\log_{10}[P(k)/P(k)_{\rm smooth}]$ — the data divided by a smooth fitting function. the wiggles are unambiguous.

the BAO wavelength is a **standard ruler**: $r_s \sim 150$ Mpc at the epoch of recombination, calibrated from the CMB (which sees the same physics imprinted as acoustic peaks). measuring the angular size of $r_s$ at different redshifts gives the angular-diameter distance $d_A(z)$, and so direct constraints on $\Omega_m, \Omega_\Lambda, H_0$.

---

## why this matters

three independent windows on the same physics:
1. **CMB acoustic peaks** at $z = 1100$ — sound horizon imprinted on the photon last-scattering surface
2. **BAO in galaxies** at $z \sim 0.5\text{–}0.7$ — sound horizon imprinted on the baryon distribution
3. **BAO in Ly-α forest** at $z \sim 2$–$3$ — sound horizon imprinted in IGM hydrogen absorbers

all three pin down the same $r_s \approx 150$ Mpc, but at different epochs, so they trace the expansion history. consistency at all redshifts validates ΛCDM.

---

## the not-so-smooth universe

once you allow these perturbations to grow gravitationally over 13.8 Gyr, the universe goes from $\Delta T/T \sim 10^{-5}$ at recombination to the cosmic web today. the Springel / Max Planck IllustrisTNG simulations show this beautifully:

![intro-26.png](../../assets/images/intro-26.png)

→ video: [Volker Springel cosmological simulation](https://www.youtube.com/watch?v=FBkYIqtYb0I)

galaxies sit on the nodes of a vast filamentary network, with voids in between. the cosmic web is the late-time outcome of structure growth, seeded by the same primordial perturbations that left the BAO wiggles in the matter power spectrum.

---

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Cosmic_inventory_overview]]
- [[Linear evolution of perturbations in expanding universe]]
- [[Growth factor D(z)]]
- [[Press-Schechter halo mass function]]
- [[Large-scale structure of the present-day universe]]
- [[Power spectrum and correlation function as a Fourier pair]]
- [[Mass fluctuation spectrum and the Harrison-Zeldovich spectrum]]
- [[Observational_Cosmology_MOC]]
- [[Baumann_reference]] — chapters 4 and 5 are the rigorous treatment

---

## Observational Cosmology: what the professor adds

### definition

Wikipedia: "The matter power spectrum describes the density contrast of the universe" and is the Fourier transform of the matter correlation function; it places the turnover at $k_{eq} \approx 2 \times 10^{-2}\,h$ Mpc$^{-1}$ ([Matter power spectrum](https://en.wikipedia.org/wiki/Matter_power_spectrum)).

course notes §1.2.3 (p. 1.28 to 1.33): measuring $P(k)$ means building the density field from a flux-limited redshift survey, smoothing it (Gaussian kernel), taking the FFT and binning in $k$. the derivation of $P(k)$ from $\xi(r)$ is in [[Power spectrum and correlation function as a Fourier pair]].

### the two-power-law fit

the local data (2dFGRS and others, notes Figs. 16 to 18) follow (notes [1.40], slide 55)

$$\Delta^2(k) = \frac{P(k)k^3}{2\pi^2} \propto \frac{(k/k_1)^{1.8}}{1 + (k/k_2)^{-2.2}}, \qquad k_1 \simeq 0.2,\ k_2 \simeq 0.03\,h\,\text{Mpc}^{-1}$$

with a change of slope at $k \simeq 0.07\,h$ Mpc$^{-1}$ (about 20 Mpc): $P \propto k^{-1.2}$ on small scales, $P \propto k^{1}$ on large scales ([[Mass fluctuation spectrum and the Harrison-Zeldovich spectrum]]). in $P(k)$ itself the maximum lies "on a scale of $300\,h^{-1}$ Mpc" (notes Fig. 19); $2\pi/300 \approx 0.021\,h$ Mpc$^{-1}$ (my check), the same as the Wikipedia $k_{eq}$.

CDM fits to the large-scale shape give $\Omega_m \simeq 0.25$ to $0.30$ with $H_0 = 70$ km s$^{-1}$ Mpc$^{-1}$, "a first indication in favour of a universal matter density definitely lower than the critical density" (notes p. 1.31). the normalisation in the same figure is $\sigma_8 \sim 1$, refined to $\sigma_8 \simeq 0.78$ [1.45b].

![obscos_deck_ch1_s55.png](../../assets/images/obscos_deck_ch1_s55.png)
*Left (notes Fig. 17): averaged local $\Delta^2(k)$ against CDM models with $\Gamma = 0.25$ for $\Omega = 0.3$, $\sigma_8 = 1$ and $\Omega = 1$, $\sigma_8 = 0.6$; arrows mark $k_1$ and $k_2$. Right (notes Fig. 18): 2dFGRS power spectrum (black points) against CDM models with and without baryons for $\Omega_m h$ from 0.1 to 0.3. Bottom: the two-power-law fitting form [1.40] (Rodighiero slides, Chapter 1, slide 55).*

### what the professor stresses

- $P(k)$ is preferred over $\xi(r)$ on large scales because linear modes evolve independently (notes p. 1.27).
- the two slopes $n = -1.2$ and $n = 1$, and the qualitative "many methods, one $\Lambda$CDM curve" plot by M. Tegmark (notes Fig. 15, p. 1.29; slide 53).
- the low $\Omega_m$ from the shape of $P(k)$.

likely oral questions:
1. *what sets the turnover of $P(k)$?* the horizon size at matter-radiation equality; its position constrains $\Omega_m h$.
2. *what does the 2dFGRS $P(k)$ say about $\Omega_m$?* about 0.25 to 0.30, below critical.
3. *what are the BAO wiggles and why are they small?* sound waves in the photon-baryon plasma frozen at recombination; small because baryons are a minor part of the matter.

### sources

- course notes, Section 1, §1.2.3 p. 1.28 to 1.33 (PDF pages 60 to 65), eqs. [1.40], [1.41], Figs. 15 to 19.
- Rodighiero slides, Chapter 1, slides 53 to 58.
- Wikipedia, [Matter power spectrum](https://en.wikipedia.org/wiki/Matter_power_spectrum).
- Tegmark M. et al. 2004, ApJ 606, 702, "The 3D power spectrum of galaxies from the SDSS", [arXiv:astro-ph/0310725](https://arxiv.org/abs/astro-ph/0310725).
- Eisenstein D. J. et al. 2005, ApJ 633, 560, "Detection of the Baryon Acoustic Peak in the Large-Scale Correlation Function of SDSS Luminous Red Galaxies", [arXiv:astro-ph/0501171](https://arxiv.org/abs/astro-ph/0501171).
- Peacock J. A. & Dodds S. J. 1994, MNRAS 267, 1020, [arXiv:astro-ph/9311057](https://arxiv.org/abs/astro-ph/9311057).

## changes 2026-11-29

- removed the section "Observational Cosmology Data Panels & Visual Evidence": its six images did not match their captions. `obscos_lec1a_p02/p10/p20/p30/p40.png` are slides of `lecture1A_statprop.pdf` showing the lecture goals, galaxy number counts, redshift-survey selection biases, luminosity-function integrals and the stellar-to-halo mass ratio (not $\xi$/$P(k)$, BAO, RSD, bias or cosmic shear), and `tegmark_power_spectrum.png` is not the Tegmark et al. 2004 SDSS $P(k)$. the BAO peak value "$105\,h^{-1}$ Mpc" in one caption had no source. replaced with the professor's material above.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Baryon acoustic oscillations**. "In cosmology, baryon acoustic oscillations (BAO) are fluctuations in the density of the visible baryonic matter (normal matter) of the universe, caused by acoustic density waves in the primordial plasma of the early universe. In the same way that supernovae provide a "standard candle" for astronomical observations, BAO matter clustering provides a "standard ruler" for length scale in cosmology." ([Wikipedia](https://en.wikipedia.org/wiki/Baryon_acoustic_oscillations))
- **Observational Probes of Cosmic Acceleration**. "The accelerating expansion of the universe is the most surprising cosmological discovery in many decades, implying that the universe is dominated by some form of "dark energy" with exotic physical properties, or that Einstein's theory of gravity breaks down on cosmological scales." ([arXiv:1201.2434](https://arxiv.org/abs/1201.2434))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Angular diameter distance]]
- [[Brief thermal history]]
- [[CMB power spectrum]]
- [[Cosmic_inventory_dark_matter]]
- [[Cosmic_inventory_overview]]
- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Cosmological principle]]
- [[Galaxy clusters and overview of evolution]]
- [[Growth factor D(z)]]
- [[Hot vs cold dark matter]]
- [[Jeans analysis in expanding universe]]
- [[Lambda CDM current parameters]]
- [[Linear evolution of perturbations in expanding universe]]
- [[Linear vs nonlinear regime]]
- [[Matter radiation equality]]
- [[N-body simulations]]
- [[Perturbations in an expanding universe]]
- [[Press-Schechter halo mass function]]
- [[Saha equation and recombination]]
- [[Spherical collapse]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Cosmology_MOC]]

