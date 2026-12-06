---
layout: "default"
title: "Gravitational telescopes and IRAS F10214+4724"
---
a **gravitational telescope** is a massive foreground lens (a cluster core or a massive elliptical) used on purpose to magnify a faint background source. flux grows by $\mu$, linear resolution by about $\mu^{1/2}$. IRAS F10214+4724 at $z = 2.28$ is the course's cautionary example: its apparent luminosity of a few $10^{14}\,L_\odot$ turned out to be boosted by $\mu \approx 100$.

## definition

Wikipedia ([Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens)): a gravitational lens is matter, such as a cluster of galaxies, that bends light from a distant source on its way to the observer. Wikipedia ([Galaxy cluster](https://en.wikipedia.org/wiki/Galaxy_cluster)): "Galaxy clusters are also used for their strong gravitational potential as gravitational lenses".

the professor's framing (course notes, Section 2.5.2, pp. 2.29-2.31): "matter concentrations in the universe, like in particular the cores of galaxy clusters and the massive elliptical galaxies (that are the densest stellar systems known) can operate as gravitational telescopes in amplifying the fluxes and sizes of faint distant background objects". Zwicky had already proposed in 1937 that lensing could reveal sources too faint to be seen on their own (p. 2.4).

## the formula

$$F_{\rm obs} = \mu\,F_{\rm int}, \qquad L_{\rm int} = \frac{L_{\rm app}}{\mu}, \qquad \text{SFR}_{\rm int} = \frac{\text{SFR}_{\rm app}}{\mu}$$

$$\text{resolution gain} \approx \mu^{1/2}\ \ \text{(isotropic magnification)}$$

(Enia Lesson 2, slide 18; along a tangential arc the stretch is one-dimensional, about $\mu$ in one direction.)

## the case of IRAS F10214+4724

1. **discovery** (1991, Nature, Rowan-Robinson et al.; notes p. 2.30): a 60 $\mu$m IRAS Faint Source Catalogue object at 200 mJy, at $z = 2.28$, while IRAS galaxies typically have $z \approx 0.1$.
2. **apparent properties**: $L \sim$ a few $10^{14}\,L_\odot$, no clear AGN, so a star formation rate of "several thousand $M_\odot$/yr, never found in any other galaxy".
3. **HST imaging** resolved an arc around a foreground elliptical at $z \sim 1$; an isothermal lens model gives $\mu \approx 100$ (Fig. 14).
4. **corrected**: SFR of "several hundreds $M_\odot$/yr", a high-$z$ analogue of the local ULIRG Arp 220 (a hidden AGN cannot be excluded but seems unlikely).
5. **legacy**: the object announced the population of dust-obscured star-forming galaxies at high $z$ that ISO, Spitzer, Herschel and ALMA later confirmed (p. 2.31).

checks:
- the correction is huge because flux-limited surveys at the bright end are dominated by lensed objects (magnification bias): the intrinsic number counts of luminous sources fall steeply, so a rare $\mu \sim 100$ event can outnumber genuinely luminous ones.
- the same logic for Herschel: strongly lensed dusty star-forming galaxies dominate the bright 500 $\mu$m counts (Negrello et al. 2017 in Enia Lesson 1, slide 18; Amvrosiadis et al. in slide 19).

## figures

![obscos_notes_s2_p115.png](../../assets/images/obscos_notes_s2_p115.png)
*HST Planetary Camera images of IRAS F10214+4724 at $z = 2.28$: wide field, zoom, and an isothermal lens model (panels e, f); component 2 is the elliptical lensing galaxy at $z \sim 1$, components 3 and 4 are field galaxies (course notes, Section 2, Fig. 14, p. 2.30).*

## other course examples

- MACS J1206.2-0847 and PSZ1 G311.65-18.48 (HST): cluster magnifications up to $\mu \sim 1000$; MUSE [OII] at 7593 Å gives $z_s = 1.0369$ for an arc (Enia Lesson 2, slides 14-15).
- source-plane reconstruction of a spiral at $z = 1.0334$ behind Abell 2667 (Cao et al. 2015, slide 16).
- ALMA images of SDP.81 ($z = 3.042$) and SDP.11 ($z = 1.789$) resolving sub-kpc structure (slides 24-25).
- in the sub-mm the lens (an old elliptical) emits almost nothing, so only the background source is seen (Enia Lesson 1, slide 59: "why?").

## what the professor stresses

- the IRAS F10214+4724 story: an apparently extreme object explained by lensing, then the start of the dusty star formation paradigm (pp. 2.30-2.31).
- lens and source must be modelled together; "proper lens modelling and source reconstruction is needed to reconstruct the original source morphology, and fully exploit the lens magnification" (Enia Lesson 2, slide 24).
- parametric (Sérsic source) versus semi-parametric (pixelised source) reconstruction (slides 22-23).

likely oral questions:
- *what was special about IRAS F10214+4724?* $z = 2.28$, apparently $10^{14}\,L_\odot$ and thousands of $M_\odot$/yr; lensed by $\mu \approx 100$.
- *what does a gravitational telescope give you?* flux $\times\mu$, resolution $\times\mu^{1/2}$.
- *why are lensed sources over-represented at bright fluxes?* magnification bias with steep counts.

## where it goes wrong

- quoting intrinsic luminosity, SFR or size without dividing by $\mu$.
- assuming one $\mu$ for the whole source. compact regions near the caustic are magnified more (differential magnification), which biases colours, line ratios and dust temperatures.
- forgetting that lensing does not raise surface brightness. a gravitational telescope collects more photons by enlarging the image, not by making it brighter per unit area.

## see also

- [[Gravitational lensing - intro]]
- [[Lensing magnification and the point-lens amplification]]
- [[Critical curves and caustics]]
- [[Strong lensing probability, cross-section and the cosmological constant]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.4, 2.29-2.31, Fig. 14.
- A. Enia, Lesson 1, slides 16-19, 58-59; Lesson 2, slides 14-25.
- Wikipedia, [Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens); [Galaxy cluster](https://en.wikipedia.org/wiki/Galaxy_cluster). (no Wikipedia article on IRAS F10214+4724 was found.)
- Rowan-Robinson M. et al. 1991, Nature 351, 719 (the 1991 Nature discovery paper the notes refer to; pre-arXiv, reference not checked against ADS).
