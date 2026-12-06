---
layout: "default"
title: "High-redshift galaxy selection and Lyman break technique"
---
the **Lyman-break (dropout) technique** selects high-redshift ($z \gtrsim 3$) star-forming galaxies from broadband imaging by exploiting the sharp flux drop shortward of the redshifted $912\,\text{Å}$ Lyman limit and $1216\,\text{Å}$ Lyman-$\alpha$ break.

## definition

Wikipedia ([Lyman-break galaxy](https://en.wikipedia.org/wiki/Lyman-break_galaxy)): Lyman-break galaxies are star-forming galaxies at high redshift selected using the differing appearance of the galaxy in several imaging filters due to the position of the Lyman limit.

the professor (Pablo Perez-Gonzalez, Lecture 3 `lecture3_highz.pdf`, slides 1-45; course notes Section 10): photoelectric absorption by neutral hydrogen in stellar atmospheres and the ISM extinguishes flux below rest-frame $912\,\text{Å}$, while neutral H I in the intervening IGM (the Ly$\alpha$ forest) suppresses flux between $912\,\text{Å}$ and $1216\,\text{Å}$. At redshift $z$, the galaxy vanishes ("drops out") in filters bluer than $912(1+z)\,\text{Å}$ (or $1216(1+z)\,\text{Å}$ at $z \gtrsim 5$) while remaining bright in redder continuum filters.

## colour-colour dropout selection (Steidel et al. 1996)

observing through three adjacent filters isolates a narrow redshift window and separates true dropouts from red low-$z$ interlopers:
- **$U$-dropouts ($z \sim 3$):** undetected in $U_n$, flat UV continuum in $G - \mathcal{R}$: $(U_n - G) > 1.0 + (G - \mathcal{R})$.
- **$B$-dropouts ($z \sim 4$)**, **$V$-dropouts ($z \sim 5$)**, **$i$-dropouts ($z \sim 6$)**, **$z$-dropouts ($z \sim 7$)**, and **JWST NIRCam F150W/F200W dropouts ($z \sim 10-16$)**.

complementary high-$z$ selections covered in Pablo Lecture 3:
- **Distant Red Galaxies (DRGs, $J - K > 2.3$):** one-colour selection targeting the $4000\,\text{Å}$ Balmer break at $z > 2$ (Brammer et al. 2007).
- **Lyman-$\alpha$ emitters (LAEs):** narrow-band excess at $1216(1+z)\,\text{Å}$, selecting low-mass, dust-poor starbursts.
- **Sub-millimetre galaxies (SMGs):** dust-obscured starbursts ($L_{\rm IR} > 10^{12}\,L_\odot$) selected at $850\,\mu$m / $1.1$ mm via the negative $K$-correction.

![obscos_lec3_p22.png](../../assets/images/obscos_lec3_p22.png)
*One-colour high-redshift selection at $z > 1$ for Distant Red Galaxies (DRGs, Brammer et al. 2007), complementing Lyman-break dropouts (Perez-Gonzalez slides, Lecture 3, slide 22).*

## what the professor stresses

- why three filters (colour-colour box) are needed instead of two: a single red colour cannot distinguish a sharp $z = 3$ Lyman break from a dusty $z \sim 0.5$ galaxy with a $4000\,\text{Å}$ break or a cool Galactic M/L/T dwarf star.
- the shift from the $912\,\text{Å}$ Lyman limit (at $z \sim 3$) to the $1216\,\text{Å}$ Ly$\alpha$ forest break (at $z \gtrsim 5$) as IGM opacity increases.
- that LBGs miss dusty star-forming galaxies (SMGs) and passive red galaxies (DRGs), requiring multi-wavelength surveys.

## likely oral questions

- *why does a $z = 6$ galaxy drop out in the $i$-band?* at $z = 6$, the Ly$\alpha$ break shifts to $1216 \times 7 \approx 8512\,\text{Å}$, redward of the $i$-band ($\sim 7500\,\text{Å}$), so IGM absorption extinguishes the $i$-band flux while the $z$-band ($\sim 9000\,\text{Å}$) detects the UV continuum (my check).
- *what are the main contaminants in a Lyman-break sample?* dusty low-$z$ galaxies whose $4000\,\text{Å}$ break mimics a high-$z$ Lyman break, and cool Galactic brown dwarfs.

## where it goes wrong

- forgetting that at $z \gtrsim 5$ the observed break is at $1216(1+z)\,\text{Å}$ (IGM Ly$\alpha$ trough), not $912(1+z)\,\text{Å}$.

## sources

- Pablo Perez-Gonzalez slides, Lecture 3 (`lecture3_highz.pdf`), slides 1-45
- Wikipedia, [Lyman-break galaxy](https://en.wikipedia.org/wiki/Lyman-break_galaxy)
- Steidel et al. 1996, ApJL 462, L17, [arXiv:astro-ph/9602024](https://arxiv.org/abs/astro-ph/9602024)
- Giavalisco 2002, ARA&A 40, 579, [arXiv:astro-ph/0202431](https://arxiv.org/abs/astro-ph/0202431)

## changes 2026-11-29

- enriched from Pablo Lecture 3 slides, embedded slide 22 (`obscos_lec3_p22.png`) with accurate caption, added Wikipedia definition, verified Steidel 1996 and Giavalisco 2002 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Cosmic dawn and high-redshift galaxies with JWST]]
- [[Photometric redshifts]]
- [[Cosmic star formation history]]
- [[Protocluster detection techniques]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Lyman-break galaxy|500](https://commons.wikimedia.org/wiki/Special:FilePath/UNCOVER-z13_galaxy.png?width=600)
*The UNCOVER-z13 galaxy, the second-furthest galaxy ever observed. It has a redshift of 13.079 and is of the Lyman-Break type* ([Commons file page](https://commons.wikimedia.org/wiki/File:UNCOVER-z13_galaxy.png), NASA/JWST Project, Public domain, as used on the Wikipedia article [Lyman-break galaxy](https://en.wikipedia.org/wiki/Lyman-break_galaxy))

- **Lyman-break galaxy**. "Lyman-break galaxies are star-forming galaxies at high redshift that are selected using the differing appearance of the galaxy in several imaging filters due to the position of the Lyman limit." ([Wikipedia](https://en.wikipedia.org/wiki/Lyman-break_galaxy))
- **Observing the first galaxies**. "I endeavour to provide a thorough overview of our current knowledge of high-redshift galaxies and their evolution during the first billion years of cosmic time, corresponding to redshifts z > 5." ([arXiv:1205.1543](https://arxiv.org/abs/1205.1543))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cosmic dawn and high-redshift galaxies with JWST]]
- [[Observational_Cosmology_MOC]]
