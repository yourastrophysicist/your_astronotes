---
layout: "default"
title: "K-correction in optical vs sub-mm"
---
the [[K-correction]] behaves in opposite ways in the optical and in the sub-mm. in the optical it makes high-$z$ galaxies fainter. in the sub-mm it makes them brighter, so much that a dusty galaxy keeps nearly the same 850 $\mu$m flux from $z \approx 1$ to $z \approx 8$-$10$. this is what makes the sub-mm a unique window on the high-$z$ universe.

## definition

Wikipedia ([K correction](https://en.wikipedia.org/wiki/K_correction)): K correction is "a process for converting measurements of astronomical objects into their respective rest frames"; observers "only measure a fraction of the total spectrum, redshifted into the frame of the observer". the sign depends on which side of the SED the band samples.

the professor (Rodighiero slides, Chapter 0, slides 51-52; notes Section 0, pp. 0.27-0.28): "K-correction for galaxies in optical usually positive", "optical K-correction, galaxies are fainter"; "at longer wavelengths K-correction becomes NEGATIVE", "SED is climbing the dust emission hump", "1 mm observation at $z \approx 10$ is 100 $\mu$m emission", "galaxies brighter". the notes add that the K-correction "in the optical is quite large" and adds to [[Surface brightness dimming]] (p. 0.28).

## the general rule

from the notes' definition, for a band at $\nu_0$:
$$K(z) \approx (1+z)\frac{L[\nu_0(1+z)]}{L(\nu_0)}$$
for a local power law $L_\nu \propto \nu^{\gamma}$ ($\gamma$ = slope of $L_\nu$ in frequency):
$$K(z) = (1+z)^{1+\gamma}, \qquad K_{\rm mag} = -2.5(1+\gamma)\log_{10}(1+z)$$
- $\gamma < -1$ (spectrum falling toward higher $\nu$, i.e. the blue side of a peak in $\nu L_\nu$): positive $K_{\rm mag}$, fainter.
- $\gamma > -1$ (rising toward higher $\nu$): negative $K_{\rm mag}$, brighter.

## optical: positive

a typical galaxy SED in $\nu L_\nu$ peaks in the near-IR and falls into the UV, with the 4000 Å break. a fixed optical band at higher $z$ samples bluer and fainter rest-frame light: $K_{\rm mag} > 0$, large for early types.

- V band at $z = 1$ samples rest 275 nm (rest-frame near-UV).
- V band at $z = 5$ samples rest 92 nm, at the Lyman limit (91.2 nm) and blueward of Ly$\alpha$; the IGM absorbs nearly everything there (my check). galaxies drop out of optical bands, the basis of the Lyman-break technique.
- the near-IR K band is the exception among the classic bands: it samples the rising side of the stellar peak and has $K_{\rm mag} < 0$ out to $z \approx 2$ (slide 51, Mannucci et al. curves).

![obscos_deck_ch0_s51.png](../../assets/images/obscos_deck_ch0_s51.png)
*K-corrections in the J, H and K bands for E to Sc templates up to $z = 2$ (Mannucci et al.): positive and growing in J, near zero in H, negative (about $-0.7$ mag) in K; with the table of photometric bands (Rodighiero slides, Chapter 0, slide 51).*

## sub-mm: negative

the far-IR SED of a star-forming galaxy is thermal dust emission peaking near 100 $\mu$m rest frame. at 850 $\mu$m and $z \approx 0$-$5$ the band sits on the **Rayleigh-Jeans side**, where $L_\nu \propto \nu^{2+\beta}$ ($\beta \approx 1.5$-2 for the dust emissivity). so $\gamma = 2+\beta \approx 3.5$-4 and
$$K(z) = (1+z)^{3+\beta}$$
which grows fast enough to cancel the $1/d_L^2$ dimming over a wide range. once $\nu_0(1+z)$ passes the dust peak the band moves to the Wien side and the flux finally drops.

pure Rayleigh-Jeans blackbody, $\gamma = 2$: $K_{\rm mag} = -7.5\log_{10}(1+z) = -5.8$ mag at $z = 5$ (my check); with $\beta > 0$ even more negative.

![obscos_deck_ch0_s52.png](../../assets/images/obscos_deck_ch0_s52.png)
*Flux against redshift for a $10^{12}\,L_\odot$ star-forming galaxy from 25 $\mu$m to 1 mm: the 850 $\mu$m and 1 mm curves stay flat out to $z \approx 10$; right, the observed-frame SED at $z = 0, 1, 5, 10$ against the 850 $\mu$m band (Rodighiero slides, Chapter 0, slide 52).*

![obs_dist-74.png](../../assets/images/obs_dist-74.png)
*Right panel: observed flux density against redshift for a $5\times10^{12}\,L_\odot$, 38 K dusty galaxy ($\Omega_0 = 0.3$, $\Omega_\Lambda = 0.7$, $h = 0.65$) at wavelengths from 24 $\mu$m to 2.1 mm; the long-wavelength curves stay flat or rise for $1 \lesssim z \lesssim 8$ while optical and 1.4 GHz fall steeply (distance lecture slides, slide 74, credited to C. Casey; the left panel is a frame of an animation).*

## the consequence

- sub-mm and mm surveys select dusty star-forming galaxies almost independently of $z$ between $\sim 1$ and $\sim 8$: the selection function is nearly flat in redshift.
- optical surveys of the same galaxies lose them to dust and to positive K-corrections.
- the dust-obscured part of the cosmic star formation history was found this way (see [[Cosmic star formation history]]).

## what the professor stresses

- optical: positive, galaxies fainter (slide 51).
- IR-mm: negative, "constant brightness out to $z \sim 10$", "sub-mm GOOD for high-$z$ Universe" (slide 52).
- both add to the $(1+z)^{-4}$ surface-brightness penalty (notes p. 0.28).

## likely oral questions

- *why is the sub-mm K-correction negative?* the band climbs the Rayleigh-Jeans side of the dust hump as $z$ increases; $K = (1+z)^{3+\beta}$ beats $d_L^{-2}$.
- *until which redshift?* until the rest-frame wavelength reaches the dust peak, $\lambda_0/(1+z) \approx 100\,\mu$m, i.e. $z \approx 8$ at 850 $\mu$m and $z \approx 10$ at 1 mm.
- *why are optical K-corrections positive?* the band moves into the rest-frame UV, blueward of the 4000 Å break and the stellar peak.

## where it goes wrong

- the negative sub-mm K-correction holds only on the Rayleigh-Jeans side of the dust peak.
- it depends on dust temperature and $\beta$, unknown for most high-$z$ galaxies; at very high $z$ the CMB heats the dust and also lowers the contrast against the background.
- it compensates the flux dimming, not the surface-brightness dimming.

## sources

- Rodighiero slides, Chapter 0, slides 47-52; distance lecture slides, slide 74
- course notes, Section 0, pp. 0.26-0.28
- Wikipedia, [K correction](https://en.wikipedia.org/wiki/K_correction)
- Blain et al. 2002, Submillimeter galaxies, [arXiv:astro-ph/0202228](https://arxiv.org/abs/astro-ph/0202228)
- Hogg et al. 2002, [arXiv:astro-ph/0210394](https://arxiv.org/abs/astro-ph/0210394)

## see also

- [[K-correction]]
- [[Luminosity distance]]
- [[Angular diameter distance]]
- [[Surface brightness dimming]]
- [[IR SFR tracer]]
- [[Cosmic star formation history]]
- [[LIRGs ULIRGs HyLIRGs]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- removed the self-computed figure `negative_k_correction_submm.png` (owner rule: figures only from course slides, Commons or papers) and replaced it with slides 51-52 and distance slide 74; fixed "V band at $z = 5$ samples Ly$\alpha$" (it samples 92 nm, near the Lyman limit); fixed $K = -5.7$ to $-5.8$ mag; replaced the misleading "flux rises as $(1+z)$" argument with the power-law K-factor; removed unsourced survey counts and the "$\sim 50\%$ obscured" figure.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **K correction**. "K correction is a process for converting measurements of astronomical objects into their respective rest frames. The correction acts on that object's observed magnitude (or equivalently, its flux). Because astronomical observations often measure through a single filter or bandpass, observers only measure a fraction of the total spectrum, redshifted into the frame of the observer." ([Wikipedia](https://en.wikipedia.org/wiki/K_correction))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Distance ladder derivations]]
- [[Galaxy counts at different wavelengths]]
- [[K-correction]]
- [[Surface brightness dimming]]
- [[Observational_Cosmology_MOC]]
