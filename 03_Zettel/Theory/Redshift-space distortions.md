---
layout: "default"
title: "Redshift-space distortions"
---
**redshift-space distortions** (RSD) are the anisotropies in the clustering of galaxies that appear when distances are taken from redshifts. peculiar velocities add to the Hubble flow along the line of sight only, so structures are elongated on small scales (fingers of God) and flattened on large scales (Kaiser effect). angular positions are unaffected.

## definition

Wikipedia: "Redshift-space distortions are an effect in observational cosmology" in which the galaxy distribution looks squashed when plotted against redshift instead of distance, because peculiar velocities add a Doppler shift to the cosmological redshift ([Redshift-space distortions](https://en.wikipedia.org/wiki/Redshift-space_distortions)). the Kaiser effect is the case "in which the distortion is caused by the coherent motions of galaxies as they fall inwards towards the cluster center" and it "usually leads not to an elongation, but an apparent flattening". the Fingers of God effect is where "the galaxy distribution is elongated in redshift space", "caused by a Doppler shift associated with the random peculiar velocities of galaxies".

the professor's framing (notes §1.1.5, p. 1.15 to 1.19; slides 22 to 32): "The correlation function in real space is expected to be isotropic... When the object redshifts are used to derive the distances, the correlation function is distorted along the line-of-sight direction. This redshift-space distortion arises from two facts, operating respectively on small and large scales."

## the formula

the observed redshift combines expansion and line-of-sight peculiar velocity (slide 25, credits J. Kuruvilla):

$$1 + z_{\rm obs} \approx (1 + z_{\rm cos})\left(1 + \frac{v_\parallel}{c}\right)$$

so the redshift-space position is $\vec s = \vec r + \dfrac{v_\parallel}{aH}\hat{\vec r}$ (displacement along the line of sight only).

pair separations (notes [1.13], [1.13b], slides 23 and 24), for two galaxies at comoving distances $d_{c1}$, $d_{c2}$ and angle $\theta$:

$$\pi = |d_{c2} - d_{c1}|, \qquad r_p = (d_{c1} + d_{c2})\tan(\theta/2) \approx \frac{d_{c1} + d_{c2}}{2}\,\theta, \qquad s = (r_p^2 + \pi^2)^{1/2}$$

and approximately $s \simeq [2d_{c1}d_{c2}(1 - \cos\theta)]^{1/2}$ when $d_{c1} \approx d_{c2}$. the symbol $s$ reminds that this is the separation inferred from redshifts, not the true $r$. $r_p$ is a true transverse distance; only $\pi$ is distorted. one therefore measures $\xi(r_p, \pi)$ with the usual pair-count estimators.

## the derivation: a spherical shell in redshift space

the notes follow Mo, van den Bosch & White (p. 1.18 to 1.19, Fig. 9). take a spherical over-density with mean contrast $\bar\delta(< r)$ seen from far away, and follow one mass shell:

1. **large radius, linear regime.** $\bar\delta \ll 1$: the shell still expands but is decelerated. its infall velocity is smaller than the Hubble velocity across it. the near side is pushed away from us, the far side towards us: the shell appears **squashed** along the line of sight. this is the Kaiser flattening.
2. **turnaround.** the shell has $\bar\delta \sim 1$ (linear extrapolation) and is just turning around: the peculiar infall exactly cancels the Hubble expansion across its radius. in redshift space it **collapses to a line** perpendicular to the line of sight.
3. **collapsing shell.** infall exceeds the Hubble velocity but is less than twice it: still flattened, but **inverted**, the near side at larger redshift than the far side.
4. **virialised core.** orbital velocities are much larger than the Hubble velocity across the structure and randomised: the structure is **elongated** along the line of sight, a finger of God pointing at the observer.

check: on the $\xi(r_p,\pi)$ map the contours are stretched along $\pi$ at small $r_p$ and squashed at large separation, exactly the two regimes.

linear theory makes step 1 quantitative (Kaiser 1987, not derived in the notes): for linear bias $b$ and growth rate $f \simeq \Omega_m^{0.6}$, a plane wave at angle $\mu = \cos\theta$ to the line of sight is amplified as

$$P_s(k,\mu) = (1 + \beta\mu^2)^2\,P_r(k), \qquad \beta = \frac{f}{b} \simeq \frac{\Omega_m^{0.6}}{b}$$

the velocity field comes from the continuity equation, which is why RSD "eventually" tell us about the dark-matter distribution (notes p. 1.19 and 1.48).

![obscos_deck_ch1_s30.png](../../assets/images/obscos_deck_ch1_s30.png)
*The 2dFGRS two-dimensional correlation function $\xi(r_p,\pi)$ (Fig. 8 of the notes, from Peacock et al.), hotter colours for higher $\xi$: elongation along $\pi$ at small $r_p$ (fingers of God) and flattening of the outer contours (Kaiser) (Rodighiero slides, Chapter 1, slide 30).*

![obscos_deck_ch1_s31.png](../../assets/images/obscos_deck_ch1_s31.png)
*Real space against redshift space for a spherical shell: linear regime (flattened ellipse), turnaround (a line), collapsing (elongated). Fig. 9 of the course notes (Rodighiero slides, Chapter 1, slide 31).*

## worked numbers

2dFGRS (Peacock et al. 2001): from more than 141 000 redshifts, $\beta = \Omega_m^{0.6}/b = 0.43 \pm 0.07$. with $b \approx 1$ this gives $\Omega_m \approx 0.43^{1/0.6} \approx 0.24$ (my check), the low-density result the notes quote from the power spectrum ($\Omega_m \simeq 0.25$ to 0.30, p. 1.31).

2dFGRS (Hawkins et al. 2003): the redshift-space length $s_0 = 6.82 \pm 0.28\,h^{-1}$ Mpc is larger than the real-space $r_0 = 5.05 \pm 0.26\,h^{-1}$ Mpc, because on large scales the Kaiser boost dominates.

## where it goes wrong

- saying that fingers of God are real elongated structures. they are clusters seen through their velocity dispersion of several hundred km/s.
- saying that RSD affect positions on the sky. only the radial coordinate changes; $r_p$ is undistorted, which is why the projected $w_p(r_p) = \int\xi(r_p,\pi)\,d\pi$ recovers the real-space $\xi(r)$.
- mixing up the signs: large scales flatten (coherent infall), small scales elongate (random virial motions).
- forgetting that $\beta$ measures $\Omega_m^{0.6}/b$, not $\Omega_m$ alone. bias is degenerate with it.

## what the professor stresses

- the two effects and their scales, "Effects of redshift distortions are different on different scales" (slide 32).
- the geometry of $r_p$ and $\pi$ ([1.13], slides 23 and 24).
- the simulated real-space and redshift-space boxes (slides 27 to 29) and the 2dFGRS $\xi(r_p,\pi)$ (slide 30).
- the shell picture, including the extreme case at turnaround (Fig. 9).
- RSD as a source of information on peculiar velocities and dark matter, taken up again in Section 4.

likely oral questions:
1. *why is $\xi(r_p,\pi)$ not isotropic?* peculiar velocities shift $\pi$ but not $r_p$: fingers of God at small scales, Kaiser flattening at large scales.
2. *describe how a collapsing shell appears in redshift space.* squashed when expanding, a line at turnaround, inverted then elongated as it collapses and virialises.
3. *what do RSD measure?* the growth rate through $\beta = f/b \simeq \Omega_m^{0.6}/b$.

## see also

- [[Large-scale structure of the present-day universe]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Clustering strength of different populations and galaxy bias]]
- [[Spherical collapse]]
- [[Radial comoving distance]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.1.5 p. 1.15 to 1.19 (PDF pages 47 to 51), eqs. [1.13], [1.13b], Figs. 8 and 9; §1.4 p. 1.48.
- Rodighiero slides, Chapter 1, slides 22 to 32 (slides 25 to 29 credited to J. Kuruvilla).
- Wikipedia, [Redshift-space distortions](https://en.wikipedia.org/wiki/Redshift-space_distortions).
- Kaiser N. 1987, MNRAS 227, 1 (pre-arXiv).
- Davis M. & Peebles P. J. E. 1983, ApJ 267, 465 (cited in the notes for [1.13]).
- Peacock J. A. et al. 2001, Nature 410, 169, "A measurement of the cosmological mass density from clustering in the 2dF Galaxy Redshift Survey", [arXiv:astro-ph/0103143](https://arxiv.org/abs/astro-ph/0103143).
- Hawkins E. et al. 2003, MNRAS 346, 78, [arXiv:astro-ph/0212375](https://arxiv.org/abs/astro-ph/0212375).
- Mo H., van den Bosch F., White S., *Galaxy Formation and Evolution* (2010), cited in the notes for the shell picture.
