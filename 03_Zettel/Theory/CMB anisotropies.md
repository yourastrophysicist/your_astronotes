---
layout: "default"
title: "CMB anisotropies"
---
**CMB anisotropies** are the tiny ($\Delta T/T \sim 10^{-5}$) directional temperature fluctuations around the $2.7255$ K mean, encoding the primordial density perturbations at the surface of last scattering ($z_\ast \approx 1090$).

## definition

Wikipedia ([Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background)): CMB anisotropies are small variations in temperature across the sky divided into primary anisotropies (imprinted at the surface of last scattering) and secondary anisotropies (acquired as photons travel through intervening matter).

the professor (course notes, Section 6; Chapter 6-a slides, slides 4-6, 25, 37-46; Chapter 6-b slides, slides 7-25): after subtracting the kinematic dipole ($\Delta T/T \sim 10^{-3}$, Solar System motion $v \approx 369$ km/s), temperature fluctuations separate cleanly by angular scale ($\theta \approx 180^\circ/\ell$).

## physical mechanisms by angular scale

| angular scale | multipole $\ell$ | dominant physics |
|---|---|---|
| $180^\circ$ | $\ell = 1$ | kinematic dipole from our motion relative to the CMB rest frame |
| $> 2^\circ$ | $2 \le \ell \lesssim 30$ | **Sachs-Wolfe (SW) effect**: $\Delta T/T = \frac{1}{3}\Phi/c^2$ (gravitational redshift minus intrinsic adiabatic shift on super-horizon scales), plus late-time **integrated Sachs-Wolfe (ISW)** from decaying potentials in the $\Lambda$ era |
| $0.2^\circ - 2^\circ$ | $100 \lesssim \ell \lesssim 1000$ | **acoustic oscillations** (adiabatic compression/rarefaction of the photon-baryon fluid plus out-of-phase **Doppler** velocity term, Chapter 6-b slides 8-15) |
| $< 6'$ | $\ell \gtrsim 1500-2000$ | **Silk damping** (photon diffusion during finite recombination) and **last-scattering thickness cancellation** ($\Delta z \approx 120$) |
| $< 5'$ | $\ell > 2000$ | **secondary anisotropies**: thermal and kinetic Sunyaev-Zel'dovich (SZ) effect, gravitational lensing, CIB, radio sources |

## thickness of the last-scattering surface (Chapter 6-a, slides 38-40)

recombination is not instantaneous; the visibility function has width $\Delta z \approx 120$ around $z_\ast \approx 1090$. That corresponds to a comoving thickness $\Delta r \approx 10\,(\Omega_m h^2)^{-1/2}\,\text{Mpc} \approx 23$ Mpc (proper thickness $\Delta x \approx 23$ kpc), enclosing a rich-cluster mass $M \approx 8\times 10^{14}\,M_\odot$ and subtending $\vartheta = \Delta x / d_A \approx 6'$ ($\ell \approx 2000$). Perturbations smaller than $6'$ are washed out by averaging along the line of sight and by **Silk diffusion damping** (random walk of photons with mean free path $\lambda_{\rm mfp} = (n_e \sigma_T)^{-1}$, Chapter 6-b slides 21-24).

![obscos_deck_ch6a_s38.png](../../assets/images/obscos_deck_ch6a_s38.png)
*Thickness of the last-scattering surface ($\Delta z = 120$, comoving $\Delta r = 23$ Mpc, enclosed mass $\approx 8\times 10^{14}\,M_\odot$, angular scale $\vartheta \simeq 6'$ or $\ell \approx 2000$) (Chapter 6-a slides, slide 38).*

## secondary anisotropies

- **late-time ISW effect:** as $\Lambda$ accelerates expansion at $z \lesssim 1$, gravitational potentials decay; photons falling into a potential well gain more energy than they lose climbing out, boosting low-$\ell$ power.
- **Sunyaev-Zel'dovich (SZ) effect:** inverse-Compton upscattering of CMB photons off hot electrons ($T_e \sim 10^7-10^8$ K) in galaxy clusters produces a redshift-independent decrement below $217$ GHz and increment above $217$ GHz (thermal SZ), plus a Doppler shift from cluster motion (kinetic SZ).
- **reionisation optical depth $\tau$:** Thomson scattering off free electrons at $z \lesssim 10$ damps small-scale primary anisotropies by $e^{-2\tau}$ ($\tau = 0.054 \pm 0.007$, Planck 2018) while creating a large-angle E-mode bump.
- **gravitational lensing:** intervening large-scale structure deflects CMB rays by $\sim 2'-3'$, smoothing acoustic peaks and generating lensing B-modes.

## what the professor stresses

- primary vs secondary anisotropies (Chapter 6-a, slide 25).
- the physical derivation of the $6'$ ($\ell \approx 2000$) cutoff from the finite thickness $\Delta z \approx 120$ of last scattering (slides 38-40) and Silk damping from photon diffusion (Chapter 6-b, slides 21-24).
- the Sachs-Wolfe factor $\Delta T/T = \frac{1}{3}\Phi/c^2$ on super-horizon scales ($2 < \ell < 30$, slides 41-44).
- why the Doppler velocity term is $\pi/2$ out of phase with density compressions and fills in the acoustic troughs without erasing the peaks (Chapter 6-b, slides 11-15).

## likely oral questions

- *why are there no primary anisotropies at $\ell > 2000$?* two effects: statistical cancellation across the finite thickness of the last-scattering surface ($\Delta z \approx 120$, $\vartheta \approx 6'$), and Silk damping as photons diffuse out of small perturbations before decoupling completes.
- *why is the Sachs-Wolfe effect $\Delta T/T = +\frac{1}{3}\Phi/c^2$ and not $+\Phi/c^2$?* an overdensity has negative potential ($\Phi < 0$), which gravitationally redshifts outgoing photons ($\Delta T/T = +\Phi/c^2$), while the adiabatic compression inside the well starts hotter ($\Delta T/T = -\frac{2}{3}\Phi/c^2$); the sum is $+\frac{1}{3}\Phi/c^2$ (net cold spot for an overdensity!).

## where it goes wrong

- confusing the sign of the Sachs-Wolfe effect: on super-horizon scales, overdensities ($\Phi < 0$) appear *colder* because gravitational redshift ($\Phi/c^2$) outweighs intrinsic compression ($-\frac{2}{3}\Phi/c^2$).
- forgetting that the dipole ($\Delta T/T \sim 10^{-3}$) is kinematic and must be subtracted before analysing primary anisotropies ($\sim 10^{-5}$).

## sources

- course notes, Section 6, pp. 6.13-6.110
- Chapter 6-a slides (`O.C. Chapter 6 - a SHORT.pdf`), slides 4-46; Chapter 6-b slides (`_O.C. Chapter 6 - b SHORT.pdf`), slides 7-25
- Wikipedia, [Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background)
- Sachs & Wolfe 1967, ApJ 147, 73; Silk 1968, ApJ 151, 459; Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## changes 2026-11-29

- enriched from Section 6 notes and Chapter 6-a/6-b slides, embedded slide 38 (`obscos_deck_ch6a_s38.png`), added last-scattering thickness derivation, Silk damping, secondary anisotropies, Wikipedia definition, what the professor stresses, and oral questions.

## see also

- [[CMB - discovery and blackbody spectrum]]
- [[CMB power spectrum]]
- [[Polarization E and B modes]]
- [[Recombination]]
- [[Decoupling]]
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

- [[CMB - discovery and blackbody spectrum]]
- [[CMB power spectrum]]
- [[Polarization E and B modes]]
- [[Recombination]]
- [[Observational_Cosmology_MOC]]
