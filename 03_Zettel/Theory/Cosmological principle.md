---
layout: "default"
title: "Cosmological principle"
---
the **cosmological principle** is the assumption that the universe, on sufficiently large scales, is **homogeneous and isotropic**.

- **homogeneous**: independent of position. every point looks the same.
- **isotropic**: independent of direction. every direction looks the same.

isotropy around every point implies homogeneity. so the principle is really one statement.

## definition

Wikipedia ([Cosmological principle](https://en.wikipedia.org/wiki/Cosmological_principle)): "the cosmological principle is the notion that the spatial distribution of matter in the universe is uniformly isotropic and homogeneous when viewed on a large enough scale".

the professor's wording (notes Section 0, p. 0.7; Rodighiero slides, Chapter 0, slide 7): the Universe appears homogeneous and isotropic, and "it looks to share the same properties to any fundamental observer at a given cosmic time". the notes put the scale at "few hundreds Mpc": highly structured below a few tens of Mpc, almost perfectly homogeneous above.

in the course it is the **first ingredient** of the formal description. the second is the [[Hubble law]]. together they give the Robertson-Walker metric (eq. 0.1 in the notes), see [[FLRW metric]].

![obscos_notes_s0_p007.png](../../assets/images/obscos_notes_s0_p007.png)
*The inflating balloon: the global size of the Universe is proportional to a scale factor R(t) that depends only on time, the same everywhere (course notes, Section 0, p. 0.7; same picture on Rodighiero slides, Chapter 0, slide 8).*

---

## what "large scales" means

![intro-02.png](../../assets/images/intro-02.png)

![intro-03.png](../../assets/images/intro-03.png)

the typical scales:
- separation of stars in our galaxy: parsecs (1 pc $\approx 3.086 \times 10^{13}$ km)
- separation of bright galaxies: $\sim 1$ Mpc
- the cosmological regime: $l \gtrsim 1$ Mpc

at scales above $\sim 100$ Mpc, the galaxy distribution looks statistically homogeneous and isotropic. that is the regime in which the cosmological principle holds. the professor's notes say "few hundreds Mpc" for "almost perfect homogeneity" (p. 0.7).

below that scale the universe is *clumpy*, with galaxies, clusters, walls, voids and the cosmic web (see [[Matter power spectrum and BAO]]). Section 1 of the course (large-scale structure) is the quantitative test of where the clumpiness fades.

---

## why we adopt it

three reasons, in increasing order of weight:

1. **cosmographic surveys**: redshift surveys (2dFGRS, SDSS) show the galaxy distribution is statistically isotropic on large scales. small-scale clumpiness averages out at $> 100$ Mpc.

![intro-04.png](../../assets/images/intro-04.png)

2. **CMB anisotropies are tiny**: $\Delta T/\bar T \sim 10^{-5}$. the universe at $z = 1100$ was extraordinarily smooth. modern temperature and polarization maps (Planck 2018) show this directly:

![intro-12.png](../../assets/images/intro-12.png)

3. **theoretical simplicity**: the Copernican principle generalized. there is no privileged observer or direction in the universe.

> *despite what your mom might have told you, we shouldn't assume that we are the centre of the universe.* - Baumann

---

## the comoving observer

within an isotropic and homogeneous universe, there is a privileged class of observers: those who see the universe as isotropic *around them*. these are the **fundamental observers** of the professor's notes ("comoving with the Hubble flow", p. 0.9). they are not unique. every point of space supports one.

a comoving observer follows the **Hubble flow**, with no peculiar velocity superimposed. the Local Group moves at $\sim 600$ km/s with respect to the CMB, and the Sun at $\sim 370$ km/s. this shows up as the **CMB dipole**. once we subtract it, the rest-frame CMB is isotropic to $\Delta T/T \sim 10^{-5}$.

so the CMB itself is the operational realization of the comoving frame.

---

## consequences

- the universe can be foliated into spatial slices $\Sigma_t$ at fixed cosmic time, each homogeneous and isotropic
- this restricts the metric to a unique form: the **Robertson-Walker metric** (see [[FLRW metric]] and [[Robertson-Walker metric]]). the notes stress that this metric "involves only the symmetry properties of space and nothing else, in particular it does not require the precise law of gravitation" (p. 0.8)
- only one function of time, the scale factor $a(t)$, plus one constant $k$, encode the whole geometry
- combined with the Einstein equations, the dynamics of $a(t)$ is the Friedmann equation (see [[GR Friedmann with Lambda]])

so the cosmological principle reduces cosmology to *one ODE for one function of time*.

---

## what the professor stresses

- it is stated for **fundamental observers at a given cosmic time** (notes p. 0.7, slide 7), not for any observer at any time.
- it is what makes the description of the Universe "based on what we observe in our past light-cone" possible (p. 0.7).
- the metric follows from symmetry alone, gravity comes later with the Friedmann equations (p. 0.8).

## likely oral questions

- *state the cosmological principle and the evidence for it.* homogeneity and isotropy on scales above a few hundred Mpc; evidence from galaxy surveys (Section 1) and the $10^{-5}$ isotropy of the CMB after removing the dipole.
- *why is isotropy around us not enough to prove homogeneity?* isotropy around every point implies homogeneity, but we observe from one point only. we add the Copernican assumption that we are not special.
- *what does it buy you?* the RW metric, with all the geometry in $a(t)$ and $k$.

## where it goes wrong

- homogeneity cannot be tested from one point by isotropy alone. it needs the Copernican assumption that we are not special.
- the principle holds on scales above about 100 Mpc. below that the universe is clumpy.
- isotropy is relative to the CMB frame. we move at 370 km/s in it.
- we only see our past light cone, so homogeneity "at a given cosmic time" is inferred, not directly seen.

## sources

- course notes (Franceschini/Rodighiero), Section 0, pp. 0.7-0.8
- Rodighiero slides, Chapter 0, slides 7-9
- Wikipedia, [Cosmological principle](https://en.wikipedia.org/wiki/Cosmological_principle)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Cosmic_inventory_overview]]
- [[FLRW metric]]
- [[Robertson-Walker metric]]
- [[Hubble law]]
- [[GR Friedmann with Lambda]]
- [[Cosmic_inventory_photons]] - the CMB as the realization of the comoving frame

## changes 2026-11-29

- removed Planck from the list of redshift surveys (it is a CMB mission); added professor framing, notes figure, sources; fixed two plain-text links into wikilinks.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Cosmological principle**. "In modern physical cosmology, the cosmological principle is the notion that the spatial distribution of matter in the universe is uniformly isotropic and homogeneous when viewed on a large enough scale, since the forces are expected to act equally throughout the universe on a large scale, and should, therefore, produce no observable inequalities in the large-scale structuring over the course of evolution of the matter field that was initially laid down by the Big Bang." ([Wikipedia](https://en.wikipedia.org/wiki/Cosmological_principle))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[FLRW metric]]
- [[Newtonian derivation of Friedmann]]
- [[Robertson-Walker metric]]
- [[Sectional and Gaussian curvature]]
- [[Spatial curvature parameter k]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[General_Relativity_MOC]]
- [[Observational_Cosmology_MOC]]
