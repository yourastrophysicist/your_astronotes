---
layout: "default"
title: "Cosmic dawn and high-redshift galaxies with JWST"
---
the **James Webb Space Telescope (JWST)** pushed extragalactic spectroscopy past $z = 10$ into Cosmic Dawn ($< 400$ Myr after the Big Bang), discovering an unexpected abundance of UV-bright galaxies out to $z = 14.32$ and a pervasive population of compact Little Red Dots.

## definition

Wikipedia ([James Webb Space Telescope](https://en.wikipedia.org/wiki/James_Webb_Space_Telescope)): JWST is a 6.5-meter infrared space telescope designed to observe the high-redshift universe from $0.6$ to $28\,\mu$m (NIRCam, NIRSpec, MIRI), detecting rest-frame UV and optical emission redshifted into the near- and mid-infrared.

the professor (Pablo Perez-Gonzalez, Lecture 3 `lecture3_highz.pdf`, slides 40-107): extending earlier HST + Spitzer high-$z$ surveys (e.g. $z = 6.7$ galaxies, slide 40; IRAC $3.6\,\mu$m rest-frame optical photometry, slide 65; high-$z$ morphology, slide 85), JWST directly measures rest-frame UV/optical spectra and stellar masses during the first $300-500$ Myr.

## key JWST discoveries

- **spectroscopically confirmed $z > 12$ galaxies:** JADES-GS-z14-0 at $z = 14.32$ ($\sim 290$ Myr after the Big Bang, $M_{\rm UV} \approx -20.8$, Carniani et al. 2024), JADES-GS-z14-1 ($z = 13.90$), and GLASS-z12 ($z = 12.11$).
- **the $z > 10$ UV-bright overabundance:** UV luminosity functions at $z = 10-14$ sit above pre-JWST extrapolations assuming constant star-formation efficiency. Leading physical explanations (not requiring breaking $\Lambda$CDM):
  1. **bursty / stochastic star formation:** UV-bright bursts temporarily scatter lower-mass halos above flux limits (Eddington bias).
  2. **higher star-formation efficiency or lower dust attenuation** in compact, low-metallicity early halos.
  3. **top-heavy IMF:** higher $L_{\rm UV}/M_\ast$ per unit stellar mass formed.
- **Little Red Dots (LRDs):** compact, V-shaped SED sources at $z \sim 4-9$ (blue rest-UV, steep red rest-optical) often showing broad Balmer lines (FWHM $> 2000$ km/s), debated between dust-reddened early AGN with overmassive black holes ($M_{\rm BH}/M_\ast \sim 1\%-10\%$) and ultra-compact dusty starbursts.

![obscos_lec3_p40.png](../../assets/images/obscos_lec3_p40.png)
*Pre-JWST HST + Spitzer detection of a $z = 6.7$ galaxy illustrating the necessity of infrared sensitivity for rest-frame optical measurements at high $z$ (Perez-Gonzalez slides, Lecture 3, slide 40).*

![obscos_lec3_p65.png](../../assets/images/obscos_lec3_p65.png)
*Multi-wavelength high-redshift photometry including Spitzer/IRAC $3.6\,\mu$m, the precursor to JWST NIRCam/MIRI SED fitting (Perez-Gonzalez slides, Lecture 3, slide 65).*

![obscos_lec3_p85.png](../../assets/images/obscos_lec3_p85.png)
*Morphological evolution of high-redshift galaxies (van Dokkum 1999, Conselice 2003 and collaborators) (Perez-Gonzalez slides, Lecture 3, slide 85).*

## what the professor stresses

- why rest-frame optical coverage ($> 2\,\mu$m at $z > 4$) is essential to measure stellar masses via the $4000\,\text{Å}$ / Balmer break rather than just young UV stars (Lecture 3, slides 40, 65).
- why $z > 10$ UV overabundance does *not* automatically break $\Lambda$CDM: converting UV light to halo mass depends strongly on burstiness, dust, and IMF.

## likely oral questions

- *why could Hubble not easily confirm galaxies at $z = 14$?* Hubble's red limit is $\sim 1.6\,\mu$m (WFC3/IR F160W), whereas at $z = 14$ the Ly$\alpha$ break sits at $1216 \times 15 \approx 1.82\,\mu$m (my check), so $z > 12$ galaxies are completely invisible to HST and require JWST NIRCam ($0.6-5\,\mu$m).
- *what are the three main astrophysical explanations for the excess of UV-bright galaxies at $z > 10$?* stochastic/bursty star formation, low dust attenuation / higher SF efficiency, and a top-heavy IMF.

## where it goes wrong

- quoting photometric-redshift $z > 15$ candidates as confirmed before NIRSpec spectroscopy (dusty $z \sim 4-5$ starbursts with strong emission lines can mimic $z > 14$ dropouts).
- claiming JWST "broke the Big Bang": stellar-mass estimates at $z > 10$ carry up to $0.5-1$ dex systematic uncertainty from IMF and nebular-line contamination.

## sources

- Pablo Perez-Gonzalez slides, Lecture 3 (`lecture3_highz.pdf`), slides 40-107
- Wikipedia, [James Webb Space Telescope](https://en.wikipedia.org/wiki/James_Webb_Space_Telescope)
- Carniani et al. 2024, Nature 633, 318, [arXiv:2405.18485](https://arxiv.org/abs/2405.18485)
- Barkana & Loeb 2001, Phys. Rep. 349, 125, [arXiv:astro-ph/0010468](https://arxiv.org/abs/astro-ph/0010468)

## changes 2026-11-29

- fixed mis-captioned Lecture 3 slides (`obscos_lec3_p40/65/85`) to match their real slide content, added Wikipedia definition, verified Carniani et al. 2024 (JADES-GS-z14-0) and Barkana & Loeb 2001 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Observational_Cosmology_MOC]]
- [[Pablo_05_Galaxies_at_cosmological_distances]]
- [[High-redshift galaxy selection and Lyman break technique]]
- [[AGN taxonomy unified model and feedback]]
- [[Cosmic star formation history]]
- [[Reionization]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![James Webb Space Telescope|500](https://commons.wikimedia.org/wiki/Special:FilePath/JWST_spacecraft_model_3.png?width=600)
*Lead figure of the Wikipedia article James Webb Space Telescope* ([Commons file page](https://commons.wikimedia.org/wiki/File:JWST_spacecraft_model_3.png), NASA, Public domain, as used on the Wikipedia article [James Webb Space Telescope](https://en.wikipedia.org/wiki/James_Webb_Space_Telescope))

- **James Webb Space Telescope**. "The James Webb Space Telescope (JWST) is a space telescope designed to conduct infrared astronomy. It is the largest telescope in space, and is equipped with high-resolution and high-sensitivity instruments, allowing it to view objects too old, distant, or faint for the Hubble Space Telescope." ([Wikipedia](https://en.wikipedia.org/wiki/James_Webb_Space_Telescope))
- **Observing the first galaxies**. "I endeavour to provide a thorough overview of our current knowledge of high-redshift galaxies and their evolution during the first billion years of cosmic time, corresponding to redshifts z > 5." ([arXiv:1205.1543](https://arxiv.org/abs/1205.1543))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[High-redshift galaxy selection and Lyman break technique]]
- [[Observational_Cosmology_MOC]]
