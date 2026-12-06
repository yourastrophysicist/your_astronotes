---
layout: "default"
title: "CMB power spectrum"
---
the **CMB angular power spectrum** $C_\ell$ measures the variance of CMB temperature fluctuations as a function of multipole $\ell$ (angular scale $\theta \approx 180^\circ/\ell$); its acoustic peak positions and heights lock down the six base parameters of $\Lambda$CDM.

## definition

Wikipedia ([Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background)): decomposing the temperature map on the celestial sphere into spherical harmonics yields multipole coefficients $a_{\ell m}$ whose mean squared amplitude $C_\ell$ forms the angular power spectrum.

the professor (course notes, Section 6; Chapter 6-a slides, slides 9-23, 69-79; Chapter 6-b slides, slides 2-28):
$$\frac{\Delta T(\theta, \phi)}{T_0} = \sum_{\ell=0}^{\infty}\sum_{m=-\ell}^{\ell} a_{\ell m}\,Y_{\ell m}(\theta, \phi), \qquad C_\ell = \frac{1}{2\ell + 1}\sum_{m=-\ell}^{\ell} |a_{\ell m}|^2$$
plotted as $\mathcal{D}_\ell \equiv \ell(\ell+1)C_\ell/(2\pi)$ (in $\mu\text{K}^2$) so a scale-invariant Harrison-Zel'dovich spectrum ($n_s = 1$) forms a horizontal Sachs-Wolfe plateau. Because only $2\ell + 1$ modes exist on our single sky, **cosmic variance** sets an irreducible uncertainty $\Delta C_\ell/C_\ell = \sqrt{2/(2\ell + 1)}$.

## sound horizon and first acoustic peak

before decoupling, photons and baryons form a tightly coupled fluid with sound speed $c_s(z) = c/\sqrt{3(1+R)}$, where $R = 3\bar\rho_b/(4\bar\rho_\gamma)$. The comoving **sound horizon at last scattering** ($z_\ast \approx 1090$) is
$$r_s(z_*) = \int_{z_*}^\infty \frac{c_s(z)}{H(z)}\,dz \approx 144.4 \pm 0.3\,\text{Mpc}$$
projected onto the sky today via the transverse comoving distance $d_M(z_\ast)$ (or proper size $r_s/(1+z_\ast)$ over $d_A(z_\ast)$):
$$\theta_* = \frac{r_s(z_*)}{d_M(z_*)} \approx 0.01041\,\text{rad} \approx 0.60^\circ \quad (100\theta_* = 1.0409 \text{ in Planck 2018})$$
the acoustic spacing is $\ell_A = \pi/\theta_\ast \approx 302$, and phase-shifting by the gravitational potential puts the **first peak** at $\ell_1 \approx 220$ (first maximum compression), the **second peak** at $\ell_2 \approx 540$ (first rarefaction), and the **third peak** at $\ell_3 \approx 800$ (second compression).

![obscos_deck_ch6b_s27.png](../../assets/images/obscos_deck_ch6b_s27.png)
*Dependence of the first acoustic peak multipole $\ell_1$ on geometry and $d_A(z_\ast)$ across three cosmological models: (a) flat $\Lambda$CDM ($\Omega_m=0.3, \Omega_\Lambda=0.7 \implies \ell \approx 227$), (b) Einstein-de Sitter ($\Omega_m=1, \Omega_\Lambda=0 \implies \ell \approx 100$ in the slide's estimate), and (c) open ($\Omega_m=0.3, \Omega_\Lambda=0 \implies \ell \approx 500$). Note slide label slip: "Einstein-de Sitter" is printed beside row (c) instead of row (b) (Chapter 6-b slides, slide 27).*

## parameter sensitivities (Chapter 6-b, slides 26-28)

- **spatial curvature $\Omega_k$ (first peak position $\ell_1 \approx 220$):** in a closed universe ($k > 0$) geodesics converge, making $\theta_\ast$ larger and shifting all peaks to *lower* $\ell$; in an open universe ($k < 0$) peaks shift to *higher* $\ell$. Planck constrains $\lvert\Omega_k\rvert < 0.005$.
- **baryon density $\Omega_b h^2$ (odd vs even peak ratio $\ell_1/\ell_2$):** baryons add inertia to the fluid without pressure, deepening potential compressions (odd peaks 1, 3) relative to rarefactions (even peak 2). Planck gives $\Omega_b h^2 = 0.02237 \pm 0.00015$, matching BBN.
- **cold dark matter density $\Omega_c h^2$ (third peak height and radiation driving):** higher $\Omega_c h^2$ moves matter-radiation equality earlier, shortening potential decay in the radiation era and lowering the overall boost of the first peaks relative to the Sachs-Wolfe plateau while raising the third peak relative to the second.
- **spectral tilt $n_s$ and amplitude $A_s$:** set the overall slope ($n_s = 0.9649 \pm 0.0042$) and height ($A_s e^{-2\tau}$).
- **reionisation optical depth $\tau$:** damps all high-$\ell$ peaks by $e^{-2\tau}$, broken from $A_s$ by the low-$\ell$ EE polarisation bump.

![planck_TT_spectrum.png](../../assets/images/planck_TT_spectrum.png)
*Planck 2018 CMB temperature angular power spectrum $\mathcal{D}_\ell^{TT}$ against multipole $\ell \in [2, 2500]$, showing the Sachs-Wolfe plateau, acoustic peaks at $\ell \approx 220, 540, 800$, and Silk damping tail (Planck 2018 VI, arXiv:1807.06209).*

![planck_TE_spectrum.png](../../assets/images/planck_TE_spectrum.png)
*Planck 2018 temperature-E-mode cross-correlation spectrum $\mathcal{D}_\ell^{TE}$, confirming adiabatic acoustic oscillations out of phase with velocity perturbations (Planck 2018 VI, arXiv:1807.06209).*

## what the professor stresses

- how each parameter moves the peaks: $\Omega_k$ shifts $\ell_1$ horizontally, $\Omega_b h^2$ changes the odd/even peak ratio, $\Omega_m h^2$ sets equality and peak 3, and $\tau$ damps small scales (Chapter 6-b, slides 25-28).
- the connection between CMB acoustic peaks and late-time [[Matter power spectrum and BAO]] (same comoving sound horizon $r_s \approx 147$ Mpc, Chapter 6-b, slides 16-19).
- cosmic variance limits low-$\ell$ precision regardless of instrument sensitivity.

## likely oral questions

- *how do the CMB peaks tell us the universe is flat?* the sound horizon $r_s(z_\ast)$ is a known physical ruler; its observed angle $\theta_\ast = r_s/d_M(z_\ast)$ fixes $\ell_1 \approx 220$. Open geometry shrinks $\theta_\ast$ (higher $\ell_1$), closed geometry enlarges it (lower $\ell_1$).
- *how do baryons change the relative heights of peaks 1 and 2?* baryons add mass (inertia) without pressure, pulling the zero-point of the harmonic oscillator deeper into potential wells; this enhances odd compression peaks (1, 3) and suppresses even rarefaction peaks (2).

## where it goes wrong

- on Chapter 6-b slide 27, the label "Einstein-de Sitter" is accidentally placed next to row (c) ($\Omega_m=0.3, \Omega_\Lambda=0$, which is open) instead of row (b) ($\Omega_m=1, \Omega_\Lambda=0$).
- forgetting that plots show $\mathcal{D}_\ell = \ell(\ell+1)C_\ell/(2\pi)$, not raw $C_\ell$.

## sources

- course notes, Section 6
- Chapter 6-a slides (`O.C. Chapter 6 - a SHORT.pdf`), slides 9-23, 69-79; Chapter 6-b slides (`_O.C. Chapter 6 - b SHORT.pdf`), slides 2-28
- Wikipedia, [Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background)
- Planck Collaboration 2018 VI, A&A 641, A6, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)
- Hu & Dodelson 2002, ARA&A 40, 171, [arXiv:astro-ph/0110414](https://arxiv.org/abs/astro-ph/0110414)

## changes 2026-11-29

- enriched from Section 6 notes and Chapter 6-a/6-b slides, embedded slide 27 (`obscos_deck_ch6b_s27.png`) and flagged its EdS/open row label slip, added sound horizon derivation, Wikipedia definition, verified Planck 2018 and Hu & Dodelson 2002 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[CMB - discovery and blackbody spectrum]]
- [[CMB anisotropies]]
- [[Polarization E and B modes]]
- [[Angular diameter distance]]
- [[Matter power spectrum and BAO]]
- [[ΛCDM current parameters]]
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

- [[Angular diameter distance]]
- [[CMB - discovery and blackbody spectrum]]
- [[CMB anisotropies]]
- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Cosmological inflation]]
- [[Curvature-dynamics relation]]
- [[Lensing as a cosmological probe]]
- [[Polarization E and B modes]]
- [[Surveys to remember]]
- [[ΛCDM current parameters]]
- [[Observational_Cosmology_MOC]]
