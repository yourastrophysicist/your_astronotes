---
layout: "default"
title: "Surface brightness dimming"
---
the bolometric **surface brightness** of a resolved source drops as $(1+z)^{-4}$. the same galaxy at $z = 1$ looks **16 times fainter per square arcsecond** than at $z = 0$, i.e. 3 mag/arcsec$^2$.

## definition

Wikipedia ([Tolman surface brightness test](https://en.wikipedia.org/wiki/Tolman_surface_brightness_test)): "Tolman's test compares the surface brightness of galaxies as a function of their redshift. Such a comparison was first proposed in 1930 by Richard C. Tolman as a test of whether the universe is expanding or static." it "is independent of dark energy, dark matter and Hubble constant parameters".

the professor (notes Section 0, p. 0.28; Rodighiero slides, Chapter 0, slide 43): "the surface brightness $\sigma$ of a remote source (units of erg/cm$^2$/Hz/deg$^2$) is $\sigma \propto d_A^2/d_L^2 \propto (1+z)^{-4}$, a very strong penalty for observation of remote sources. This adds to the K-correction, that in the optical is quite large."

## the formula

$$\boxed{\, \sigma_{\rm obs} = \frac{\sigma_{\rm rest}}{(1 + z)^4} \,}, \qquad \mu_{\rm obs} = \mu_{\rm int} + 10\log_{10}(1+z)$$

with $\sigma$ the bolometric flux per unit solid angle, $\mu$ in mag/arcsec$^2$.

## the derivation

$\sigma = S/\Omega$ with:
- flux $S = L/(4\pi d_L^2)$ ([[Luminosity distance]]);
- solid angle of an object of proper area $A$: $\Omega = A/d_A^2$ ([[Angular diameter distance]]).

$$\sigma_{\rm obs} = \frac{L}{4\pi d_L^2}\cdot\frac{d_A^2}{A} = \frac{L}{4\pi A}\cdot\frac{1}{(1+z)^4} = \frac{\sigma_{\rm int}}{(1+z)^4}$$
using $d_L = (1+z)^2 d_A$ (0.28). the distance itself cancels: only $z$ remains.

![obs_dist-75.png](../../assets/images/obs_dist-75.png)
*In a static universe flux and solid angle both fall as $1/d^2$, so surface brightness is constant; in an expanding one $F \propto L/D_L^2$ and $\Omega \propto A/D_A^2$ give $SB_{\rm obs} = SB_{\rm int}/(1+z)^4$ (distance lecture slides, slide 75).*

## the four factors of $(1+z)$

- **flux**: energy per photon $(1+z)^{-1}$ and arrival rate $(1+z)^{-1}$, beyond the static $1/d_M^2$.
- **solid angle**: an object at emission was closer by $1+z$ than its comoving distance ($d_A = d_M/(1+z)$), so it covers $(1+z)^2$ more solid angle than a static estimate with $d_M$.

flux is lowered by $(1+z)^2$ and spread over $(1+z)^2$ more sky: $(1+z)^{-4}$.

## per unit frequency

for a surface brightness per unit frequency, $I_\nu/\nu^3$ is conserved along a ray, so
$$I_{\nu_0} = \frac{I_{\nu_e}}{(1+z)^3}, \qquad \nu_e = (1+z)\nu_0$$
the fourth power is recovered once the bandwidth factor is included (or by integrating over frequency). so the notes' "erg/cm$^2$/Hz/deg$^2$ ... $\propto (1+z)^{-4}$" holds exactly for bolometric quantities; per Hz it is $(1+z)^{-3}$ times the K-correction-like ratio $I(\nu_e)/I(\nu_0)$.

## the numbers

| $z$ | $(1+z)^{-4}$ | $\Delta\mu$ (mag/arcsec$^2$) |
|---|---|---|
| 1 | 1/16 | 3.0 |
| 2 | 1/81 | 4.8 |
| 3 | 1/256 | 6.0 |
| 5 | 1/1296 | 7.8 |
| 6 | 1/2401 | 8.5 |
| 10 | 1/14641 | 10.4 |

$\Delta\mu = 10\log_{10}(1+z)$ (my check; the rows at $z = 1, 2, 5, 10$ are on distance lecture slides, slide 76).

## how high-$z$ galaxies are still seen

distance lecture slides, slide 76:
- high-$z$ galaxies are compact ($R_e \lesssim 1$ kpc, $r_e < 0.1''$), so the light is concentrated;
- they are young and UV-bright, and optical/NIR observations sample the rest-frame UV;
- total fluxes come from integrating the profile, so detecting the core is enough;
- long exposures reach about 30 mag.

the outskirts of galaxies at high $z$ vanish first, which biases sizes and morphologies.

## a cosmological test

in a static Euclidean space surface brightness is distance-independent. a tired-light (non-expanding) redshift would give $(1+z)^{-1}$, not $(1+z)^{-4}$. so the Tolman test checks expansion directly, independently of $H_0$, $\Omega_m$, $\Omega_\Lambda$. in practice it is hard because galaxies evolve in luminosity over the same look-back times.

## the K-correction interplay

at sub-mm wavelengths the negative K-correction compensates the distance dimming of total flux, not the $(1+z)^{-4}$ of surface brightness, which is geometry. see [[K-correction in optical vs sub-mm]].

## what the professor stresses

- $\sigma \propto d_A^2/d_L^2 \propto (1+z)^{-4}$, "a very strong penalty" (p. 0.28, slide 43).
- it adds to the optical K-correction, which is large (p. 0.28).

## likely oral questions

- *derive the $(1+z)^{-4}$.* $\sigma = S/\Omega$ with $d_L = (1+z)^2d_A$.
- *does it depend on cosmology?* no, only on $z$ (given photon conservation and metric expansion).
- *how can we see galaxies at $z = 10$?* compact, UV-bright, deep exposures.

## where it goes wrong

- per-Hz surface brightness goes as $(1+z)^{-3}$ before K-correction; $(1+z)^{-4}$ is bolometric.
- the angular size of an object is not small at high $z$ ($d_A$ turns over), so the problem is not size but brightness.
- point sources do not suffer it: their flux goes as $1/d_L^2$.

## sources

- course notes, Section 0, p. 0.28
- Rodighiero slides, Chapter 0, slide 43; distance lecture slides, slides 75-76 (2025)
- Source 2026: [[2026_Distance_ladder]] (Deck 5 slides 76-77)
- Wikipedia, [Tolman surface brightness test](https://en.wikipedia.org/wiki/Tolman_surface_brightness_test)
- Hogg 1999, [arXiv:astro-ph/9905116](https://arxiv.org/abs/astro-ph/9905116)

## see also

- [[Luminosity distance]]
- [[Angular diameter distance]]
- [[Radial comoving distance]]
- [[K-correction]]
- [[K-correction in optical vs sub-mm]]
- [[Hubble flow distances]]
- [[Photometric redshifts]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- rewrote the garbled "four factors" list (only three items, wrong attribution); added the per-Hz $(1+z)^{-3}$ caveat to the notes' units, Tolman test definition, slides 75-76, sources; removed the unsourced KiDS/HSC claim and the claim that "only point sources can be detected".


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Tolman surface brightness test|500](https://commons.wikimedia.org/wiki/Special:FilePath/Tolman_surface_brightness_test.png?width=600)
*Lead figure of the Wikipedia article Tolman surface brightness test* ([Commons file page](https://commons.wikimedia.org/wiki/File:Tolman_surface_brightness_test.png), Stigmatella aurantiaca, CC BY-SA 4.0, as used on the Wikipedia article [Tolman surface brightness test](https://en.wikipedia.org/wiki/Tolman_surface_brightness_test))

- **Tolman surface brightness test**. "The Tolman surface brightness test is one out of six cosmological tests that were conceived in the 1930s to check the viability of and compare new cosmological models. Tolman's test compares the surface brightness of galaxies as a function of their redshift (measured as z). Such a comparison was first proposed in 1930 by Richard C. Tolman as a test of whether the universe is expanding or static." ([Wikipedia](https://en.wikipedia.org/wiki/Tolman_surface_brightness_test))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Angular diameter distance]]
- [[Cosmological distances]]
- [[Cosmology calculator - how to use H0 Omega_m Omega_Lambda to get dL dA t_lookback]]
- [[K-correction in optical vs sub-mm]]
- [[Luminosity distance]]
- [[Specific intensity flux luminosity]]
- [[Observational_Cosmology_MOC]]
