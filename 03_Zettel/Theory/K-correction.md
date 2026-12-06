---
layout: "default"
title: "K-correction"
---
at non-zero redshift the photons collected in a fixed observed band were emitted at higher rest-frame frequencies. the **K-correction** converts the observed flux density (or magnitude) into the rest-frame quantity at the same nominal frequency, so that luminosities of sources at different $z$ can be compared.

## definition

Wikipedia ([K correction](https://en.wikipedia.org/wiki/K_correction)): "K correction is a process for converting measurements of astronomical objects into their respective rest frames. The correction acts on that object's observed magnitude." "If one could measure all wavelengths of light from an object, a K correction would not be required".

the professor (notes Section 0, pp. 0.26-0.27; Rodighiero slides, Chapter 0, slides 44-50): the luminosity distance relates **bolometric** flux and luminosity, but "real astronomical measurements are never of this kind": they measure a flux density $S(\nu_0)$ at an observed frequency $\nu_0$, made by photons emitted at $\nu_e = \nu_0(1+z)$.

## the derivation (notes p. 0.26-0.27)

1. **energy in a frequency interval** is conserved between emission and reception, apart from the bolometric factors in $d_L$:
$$S(\nu_0)\,d\nu_0 = \frac{L(\nu_e)\,d\nu_e}{4\pi d_L^2}$$
2. **interval compression**: $d\nu_e = (1+z)\,d\nu_0$, so
$$S(\nu_0) = \frac{L(\nu_e)(1+z)}{4\pi d_L^2}$$
3. **compare with the luminosity at the observed frequency**, through the band response $\Phi(\nu)$ centred on $\nu_0$:
$$S(\nu_0) = \frac{1}{4\pi d_L^2}\,L(\nu_0)\cdot K(z), \qquad S(\nu_0) \equiv \int_{\rm band}\Phi(\nu)\,S(\nu)\,d\nu, \quad L(\nu_0) \equiv \int\Phi(\nu)L(\nu)\,d\nu$$
4. **the K-correction** as a flux ratio:
$$\boxed{\,K(z) \equiv (1+z)\,\frac{\int_{\rm band}\Phi(\nu)\,L[\nu(1+z)]\,d\nu}{\int_{\rm band}\Phi(\nu)\,L(\nu)\,d\nu} \approx (1+z)\frac{L[\nu_0(1+z)]}{L(\nu_0)}\,}$$

**checks.** $K = 1$ at $z = 0$. for $L_\nu \propto \nu^{-1}$ ($\nu L_\nu$ flat) $K = 1$ at all $z$. the notes' $K$ is multiplicative: $K > 1$ means the source is brighter than the naive estimate.

![obscos_notes_s0_p027.png](../../assets/images/obscos_notes_s0_p027.png)
*The K-correction definition (top) and a $z = 1$ galaxy SED: the band observed at the red arrow collects light emitted at shorter rest wavelengths, as the blue arrows show (course notes, Section 0, p. 0.27; Rodighiero slides, Chapter 0, slide 46).*

## in magnitudes

slide 50 writes the magnitude form
$$\boxed{\, m = M + 5\log_{10} D_{L,\rm Mpc} + 25 + K(z) \,}, \qquad K(z) = -2.5\log_{10}\left[(1+z)\frac{\int L_\nu((1+z)\nu)\,\phi(\nu)\,d\nu}{\int L_\nu(\nu)\,\phi(\nu)\,d\nu}\right]$$
so $K_{\rm mag} = -2.5\log_{10}K_{\rm notes}$. the sign flips between the two conventions: a positive magnitude K-correction is a flux ratio below 1. the slide also notes that the term goes back to Wirtz (1918).

## power-law spectra

slide 50: for $L_\nu \propto \nu^{-\alpha}$,
$$S_{\nu_0} = \frac{L_{\nu_0}}{4\pi D_L^2}(1+z)^{1-\alpha}, \qquad K_{\rm mag} = -2.5(1-\alpha)\log_{10}(1+z)$$

in the other common sign convention, $f_\nu \propto \nu^{\alpha}$, the same result reads $K_{\rm mag} = -2.5(1+\alpha)\log_{10}(1+z)$:
- $\alpha = -1$ ($\nu f_\nu$ flat): $K = 0$ at every redshift.
- red spectrum, $\alpha = -2$, at $z = 1$: $K = +0.75$ mag, fainter.
- flat $f_\nu$, $\alpha = 0$, at $z = 1$: $K = -0.75$ mag.

## worked example

V band (550 nm) at $z = 0.5$: the photons were emitted at $550/1.5 = 367$ nm, the near-UV. for a solar-type SED this is on the steep blue side of the peak, so $K_V > 0$.

## what $K(z)$ depends on

- **the SED**: a power law and an emission-line galaxy K-correct very differently; it must come from a template or an SED fit (slide 49: "the significance of the correction depends on the shape of the galaxy SED").
- **the filter**: which part of the SED is sampled, and the bandpass.
- **the redshift**, through $\nu_e = (1+z)\nu_0$.

## sign and behaviour

- optical: usually positive (fainter), large for early types: the band moves blueward of the 4000 Å break and into the UV (slide 51, "optical K-correction, galaxies are fainter").
- near-IR $K$ band: negative at $z \lesssim 2$ for all types, because it samples the rising side of the stellar peak (slide 51, Mannucci et al. curves in J, H, K).
- sub-mm: strongly negative, see [[K-correction in optical vs sub-mm]]. on the Rayleigh-Jeans side of the dust peak, increasing $z$ moves the band toward the peak.

## practical computation

1. template fitting (BC03, Polletta library and similar), integrating the redshifted template through the filter;
2. dedicated codes, e.g. `kcorrect` (Blanton and Roweis 2007);
3. photometric-redshift codes (BPZ, EAZY, LePhare), which fit $z$ and type together.

## what the professor stresses

- the definition (p. 0.27) with the instrumental response $\Phi$, and the $\nu_e = \nu_0(1+z)$ shift (slides 44-45).
- important "for observations of high-redshift sources and peculiar source spectra" (p. 0.27).
- optical positive, IR-mm negative (slides 51-52).

## likely oral questions

- *why is a K-correction needed?* fixed observed band samples a different rest-frame band; plus bandwidth compression.
- *derive $S(\nu_0) = L(\nu_e)(1+z)/(4\pi d_L^2)$.* energy in $d\nu_e$, $d\nu_e = (1+z)d\nu_0$.
- *when is it zero?* for $\nu L_\nu$ = const across the band.

## where it goes wrong

- the bandwidth factor $(1+z)$ is always there, even for a flat $f_\nu$.
- flux-ratio (notes) and magnitude (slides) conventions have opposite signs.
- the K-correction removes redshift effects, not evolution of the source.

## sources

- course notes, Section 0, pp. 0.26-0.28
- Rodighiero slides, Chapter 0, slides 44-52
- Source 2026: [[2026_Distance_ladder]] slides 70-75 (not in Deck 3 [[2026_Radiative_mechanisms_photometry]]; Cassata 2026 covers K-correction in Topic 5, adding slide 70 showing the shift and $2\times$ stretch from $z=0$ to $z=1$, fixing slide 71 to "narrower range of rest-frame wavelengths", noting K-correction does not apply to integrated spectral lines on slide 74, and fixing slide 75 title to "negative K-correction in sub-mm")
- Wikipedia, [K correction](https://en.wikipedia.org/wiki/K_correction)
- Hogg et al. 2002, The K correction, [arXiv:astro-ph/0210394](https://arxiv.org/abs/astro-ph/0210394)
- Blanton and Roweis 2007, [arXiv:astro-ph/0606170](https://arxiv.org/abs/astro-ph/0606170)

![obs26_dist-70.png](../../assets/images/obs26_dist-70.png)
*Spectrum shifted redward (R-band to J-band) and stretched by 2x at z = 1 across fixed photometric bands (Cassata, Observational Astrophysics 2026, slide 70).*

![obs26_dist-75.png](../../assets/images/obs26_dist-75.png)
*Negative K-correction in the sub-millimeter (1100 micron) (Cassata, Observational Astrophysics 2026, slide 75).*

## see also

- [[Distance modulus]]
- [[K-correction in optical vs sub-mm]]
- [[Luminosity distance]]
- [[Surface brightness dimming]]
- [[Distance ladder derivations]]
- [[Photometric redshifts]]
- [[Filter systems and bandpasses]]
- [[Cosmic star formation history]]
- [[Cosmological redshift]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_rad-117.png](../../assets/images/obs_rad-117.png)
*K-correction concept: observing redshifted rest-frame spectrum through fixed bandpass.*

![obs_rad-118.png](../../assets/images/obs_rad-118.png)
*Mathematical definition: m_obs(z) = M_rest + 5 log10(d_L / 10 pc) + K(z).*

![obs_rad-119.png](../../assets/images/obs_rad-119.png)
*Filter bandpass compression factor (1 + z) in frequency.*

![obs_rad-120.png](../../assets/images/obs_rad-120.png)
*K-correction across different galaxy spectral types (E/S0 vs Spiral vs Starburst).*

![obs_rad-121.png](../../assets/images/obs_rad-121.png)
*Color-dependent K-correction curves in SDSS ugriz passbands.*

![obs_rad-122.png](../../assets/images/obs_rad-122.png)
*Negative K-correction in sub-millimeter astronomy: Rayleigh-Jeans to Wien slope matching (1 + z)^4.*

![obs_rad-123.png](../../assets/images/obs_rad-123.png)
*Sub-mm flux density remaining almost constant from z = 1 to z = 8.*

## changes 2026-11-29

- replaced the unchecked $F_\lambda$ formula with the notes' definition (frequency form) and the slide's magnitude form; fixed "Wien tail" to Rayleigh-Jeans side for the sub-mm case; added sign-convention note, figure, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **K correction**. "K correction is a process for converting measurements of astronomical objects into their respective rest frames. The correction acts on that object's observed magnitude (or equivalently, its flux). Because astronomical observations often measure through a single filter or bandpass, observers only measure a fraction of the total spectrum, redshifted into the frame of the observer." ([Wikipedia](https://en.wikipedia.org/wiki/K_correction))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[1Vmax estimator]]
- [[Distance ladder derivations]]
- [[Distance modulus]]
- [[Galaxy counts at different wavelengths]]
- [[Galaxy number counts N(m)]]
- [[Hubble flow distances]]
- [[K-correction in optical vs sub-mm]]
- [[Luminosity distance]]
- [[Redshift distribution of flux-limited samples]]
- [[Surface brightness dimming]]
- [[Observational_Astrophysics_MOC]]
- [[Observational_Cosmology_MOC]]
