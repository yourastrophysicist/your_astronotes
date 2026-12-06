---
layout: "default"
title: "CMB - discovery and blackbody spectrum"
---
the **cosmic microwave background (CMB)** is the thermal relic radiation released at photon decoupling ($z_\ast \approx 1090$), observed today as a near-perfect blackbody at $T_0 = 2.7255 \pm 0.0006$ K across the entire sky.

## definition

Wikipedia ([Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background)): the cosmic microwave background is microwave radiation that fills all space in the observable universe, a remnant providing an important source of data on the primordial universe.

the professor (course notes, Section 6, pp. 6.1-6.12; Rodighiero/Cassata slides, Chapter 6-a, slides 1-3): measured by COBE/FIRAS over $0.5-2.5$ mm, deviations from an ideal Planck blackbody
$$I_\nu = \frac{2h\nu^3}{c^2}\left[\exp\!\left(\frac{h\nu}{k_B T_r}\right) - 1\right]^{-1}$$
are less than $0.03\%$ of peak intensity (50 ppm rms), with brightness temperature $T_B = c^2 I(\nu)/(2 k_B \nu^2)$ in the Rayleigh-Jeans limit.

![obscos_deck_ch6a_s03.png](../../assets/images/obscos_deck_ch6a_s03.png)
*COBE satellite (FIRAS spectrometer at $0.5-2$ mm and DMR antennas at $3-9$ mm) together with the Planck blackbody formula eq. (1.0) and Rayleigh-Jeans brightness temperature eq. (1.1) (Chapter 6-a slides, slide 3).*

## the discovery and key missions

- **1948:** Gamow, Alpher, and Herman predict a relic thermal background from the hot early universe.
- **1965:** Penzias and Wilson (Bell Labs) measure an isotropic $3.5 \pm 1.0$ K excess noise at $4.08$ GHz ($7.35$ cm); Dicke, Peebles, Roll, and Wilkinson (Princeton) interpret it as the cosmic blackbody (Nobel Prize 1978).
- **COBE (1989-1993):** FIRAS locks down the blackbody spectrum ($T_0 = 2.7255 \pm 0.0006$ K, Fixsen 2009); DMR detects the first primary anisotropies at $\Delta T/T \sim 10^{-5}$ on $\sim 7^\circ$ scales (Nobel Prize 2006).
- **WMAP (2001-2010)** and **Planck (2009-2013):** full-sky maps to $0.3^\circ$ and $5'$ resolution across 9 frequency channels ($30-857$ GHz) to separate Galactic foregrounds from the CMB.

## photon density and spectral distortions

from [[Cosmic_inventory_photons_derivation]] at $T_0 = 2.7255$ K:
- number density $n_\gamma = (2\zeta(3)/\pi^2)(k_B T_0/\hbar c)^3 \approx 410.7$ cm$^{-3}$ (my check).
- energy density $\rho_\gamma = (\pi^2/15)(k_B T_0)^4/(\hbar c)^3 \approx 4.17\times 10^{-13}$ erg cm$^{-3}$, giving $\Omega_\gamma h^2 = 2.47\times 10^{-5}$ (my check).
- Wien frequency peak: $\nu_{\max} = 58.79\,\text{GHz/K} \times 2.7255\,\text{K} \approx 160.2$ GHz ($\lambda \approx 1.87$ mm, my check).

small departures from a blackbody (**spectral distortions**) are tightly bounded by FIRAS ($\lvert\mu\rvert < 9\times 10^{-5}$, $\lvert y\rvert < 1.5\times 10^{-5}$): $\mu$-distortions trace energy injection at $5\times 10^4 \lesssim z \lesssim 2\times 10^6$ (chemical potential), while $y$-distortions trace late-time inverse-Compton scattering (thermal Sunyaev-Zel'dovich effect and reionisation).

## what the professor stresses

- the atmosphere is opaque in the mm/sub-mm peak ($0.5-2.5$ mm), which is why space missions (COBE, WMAP, Planck) were needed to map the peak (Chapter 6-a, slide 3).
- preserving a blackbody shape under expansion requires Liouville's theorem and $T(z) = T_0(1+z)$ (see [[Brief thermal history]]).
- separating the CMB from Galactic synchrotron, free-free, and dust foregrounds requires multi-frequency coverage (9 channels on Planck, slide 8).

## likely oral questions

- *why does cosmic expansion preserve the blackbody shape of the CMB?* each photon redshifts as $\nu \propto a^{-1}$ while phase-space occupation $f(\nu)$ is conserved along free-streaming geodesics, so $h\nu/(k_B T)$ stays invariant if $T \propto a^{-1}$.
- *what are the FIRAS limits on spectral distortions and what do $\mu$ and $y$ measure?* $\lvert\mu\rvert < 9\times 10^{-5}$ (early energy release before $z \sim 5\times 10^4$ when double Compton scattering freezes out) and $\lvert y\rvert < 1.5\times 10^{-5}$ (late Compton scattering in hot gas / SZ effect).

## where it goes wrong

- quoting the Wien peak in wavelength ($1.06$ mm for $B_\lambda$) instead of frequency ($1.87$ mm / $160$ GHz for $B_\nu$).

## sources

- course notes, Section 6, pp. 6.1-6.12
- Chapter 6-a slides (`O.C. Chapter 6 - a SHORT.pdf`), slides 1-8
- Wikipedia, [Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background)
- Fixsen 2009, ApJ 707, 916, [arXiv:0911.1955](https://arxiv.org/abs/0911.1955)
- Mather et al. 1994, ApJ 420, 439; Penzias & Wilson 1965, ApJ 142, 419

## changes 2026-11-29

- enriched from Section 6 notes and Chapter 6-a slides, embedded slide 3 (`obscos_deck_ch6a_s03.png`), added Wikipedia definition, verified Fixsen 2009 arXiv ID, what the professor stresses, and oral questions.

## see also

- [[Cosmic_inventory_photons]]
- [[Cosmic_inventory_photons_derivation]]
- [[CMB anisotropies]]
- [[CMB power spectrum]]
- [[Polarization E and B modes]]
- [[Brief thermal history]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Cosmic microwave background|500](https://commons.wikimedia.org/wiki/Special:FilePath/Cosmic_Microwave_Background_%28CMB%29.jpeg?width=600)
*This map of the Cosmic Microwave Background radiation, imprinted on the sky when the universe was 370,000 years old, shows tiny temperature fluctuations that correspond to regions of slightly different densities* ([Commons file page](https://commons.wikimedia.org/wiki/File:Cosmic_Microwave_Background_%28CMB%29.jpeg), ESA and the Planck Collaboration, CC BY 4.0, as used on the Wikipedia article [Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background))

- **Cosmic microwave background**. "The cosmic microwave background (CMB, CMBR), or relic radiation, is microwave radiation that fills all space in the observable universe. With a standard optical telescope, the background space between stars and galaxies is almost completely dark. However, a sufficiently sensitive radio telescope detects a faint background glow that is almost uniform and is not associated with any star, galaxy, or other object." ([Wikipedia](https://en.wikipedia.org/wiki/Cosmic_microwave_background))
- **Cosmic Microwave Background Anisotropies**. "Cosmic microwave background (CMB) temperature anisotropies have and will continue to revolutionize our understanding of cosmology." ([arXiv:astro-ph/0110414](https://arxiv.org/abs/astro-ph/0110414))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
