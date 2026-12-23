---
layout: "default"
title: "Strong lensing probability, cross-section and the cosmological constant"
---
the **strong lensing probability** (lensing optical depth $\tau$) is the fraction of sky covered by the Einstein rings of all lenses between us and a source at $z_s$. it grows with the volume out to $z_s$, so at fixed lens population it is larger in a $\Lambda$-dominated universe. counting lensed quasars and radio sources in complete samples therefore constrains $\Omega_\Lambda$.

## definition

Wikipedia ([Strong gravitational lensing](https://en.wikipedia.org/wiki/Strong_gravitational_lensing)): "Strong gravitational lensing is a gravitational lensing effect that is strong enough to produce multiple images", arcs or rings. the lensing statistics question is how often that happens.

the professor's framing (course notes, Section 2.5.3, pp. 2.31-2.36): "the probability to obtain a strong lensing event along an arbitrary line-of-sight ... is given by an integral of the number density of lenses times the strong lensing cross-section", also "the fraction of sky covered by the Einstein rings of the lenses".

## the formula

$$P(z) = \tau(z) = \int_0^z n(z')\,\sigma(z')\,dr_{\rm prop}(z') \qquad [2.41]$$

point-lens cross-section (Einstein ring):

$$\sigma = \pi(D_D\theta_E)^2 = \frac{4\pi GM}{c^2}\frac{D_D D_{DS}}{D_S} \qquad [2.42]$$

with amplification above $\mu$:

$$\sigma(>\mu) = \frac{8\pi GMD}{c^2}\,\frac{\mu - \sqrt{\mu^2-1}}{\sqrt{\mu^2-1}} \;\xrightarrow{\mu\gg1}\; \frac{\pi(D_D\theta_E)^2}{\mu^2} \qquad [2.47]$$

isothermal sphere (Peacock 1999, notes [2.48]): $\sigma(>\mu) \propto \sigma_v^4\,D^2\,4\pi/\mu^2$ for $\mu > 2$. in all cases $P(>\mu) \propto \mu^{-2}$ at high $\mu$.

## the derivation

1. **cross-section**: a source within $\theta_E$ of a point lens is "strongly lensed" ($\mu > 1.34$). area in the lens plane $\pi(D_D\theta_E)^2$, which with [2.14] is [2.42].
2. **where lenses work best**: $\sigma \propto D = D_D D_{DS}/D_S \approx D_D(1 - D_D/D_S)$ (Euclidean approximation) vanishes at $D_D \to 0$ and $D_D \to D_S$ and peaks for $D_D \approx D_{DS}$: the lens is most effective halfway (p. 2.32). in practice lenses at $z \approx 0.3$-1 and sources at $z \gtrsim 1$-2.
3. **population**: point lenses of mass $M$ with constant comoving density $n_0$, $n(z) = n_0(1+z)^3$, contributing $\Omega_D$; then $n\sigma \propto n M \propto \rho_D$ and the mass cancels: $\tau$ depends only on how much mass is in lenses.
4. **integrate** with $dr_{\rm prop} = c\,dz/[H_0(1+z)\sqrt{1+\Omega z}]$ (Einstein-de Sitter-like, $\Lambda = 0$):

   $$\tau(z) \simeq \frac{3\Omega_D}{2}\int_0^{z_s}\frac{d_D d_{DS}}{d_S}\frac{1+z}{\sqrt{1+\Omega z}}\,dz, \qquad d \equiv H_0D/c \qquad [2.44]$$

5. **number**: for $\Omega = 1$, $z_s = 3$, $d_Dd_{DS}/d_S \sim 1$: $\tau(z_s=3) \approx 0.5\,\Omega_D$ ([2.45]).
6. **amplification-dependent cross-section**: invert [2.46] for $x = \beta/\theta_E$: $\beta^2(\mu) = 2\theta_E^2(\mu - \sqrt{\mu^2-1})/\sqrt{\mu^2-1}$, so $\sigma(>\mu) = \pi D_D^2\beta^2(\mu)$, which is [2.47].

checks:
- $\mu = 3/\sqrt5$ ($x = 1$) in step 6 gives $\beta^2 = \theta_E^2$ (my check), consistent with step 1.
- $\mu \gg 1$: $\mu - \sqrt{\mu^2-1} \approx 1/(2\mu)$, so $\sigma \propto \mu^{-2}$.

## why $\Lambda$ matters

at fixed $z_s$, a larger $\Omega_\Lambda$ (flat models) means a larger proper distance and volume out to $z_s$, hence more lenses along the line of sight and larger $D$ factors. Fig. 15 shows that going from $\Omega_\Lambda = 0.1$ to 0.9 raises the lensing probability "by almost a factor 10" (p. 2.35). the classic theory papers are by Fukugita, Futamase, Kasai and Turner (around 1990-1992; I have not checked the exact references), and the Peacock textbook figure reproduced in the notes summarises them.

## worked numbers

- visible galaxy cores: $\Omega_D \approx 10^{-1}\Omega_{\rm gal} \approx 10^{-3}$ (with $\Omega_{\rm gal} \approx 0.01$), so $\tau \approx 5\times10^{-4}$: roughly one high-$z$ quasar in $10^3$-$10^4$ is strongly lensed (p. 2.32). Zwicky (1937) had estimated "of order of one per cent for a source at reasonably large redshift" (p. 2.4); the lower course estimate counts only the visible galaxy cores as lenses.
- CLASS (Cosmic Lens All-Sky Survey, VLA + VLBA + MERLIN): a statistical sample of 8958 flat-spectrum radio sources, 13 lensed, a point-source lensing rate of 1 in $690 \pm 190$ (Browne et al. 2003; Mitchell et al. 2005 quoted in the notes). for flat models this gives

  $$\Omega_\Lambda = 0.69^{+0.31}_{-0.24} \quad (68\%) \qquad [2.50]$$

## figures

![obscos notes s2 p120](../../assets/images/obscos_notes_s2_p120.png)
*Lensing optical depth versus source redshift: lower curves for the observed galaxy population, solid for $\Lambda = 0$ with various $\Omega$, broken for flat $\Lambda$-dominated models with $\Omega = 0.3$ and 0.1; the upper curve is an inhomogeneous universe with all dark matter in point lenses (course notes, Section 2, Fig. 15, p. 2.35, from Peacock).*

![obscos enia l2 s36](../../assets/images/obscos_enia_l2_s36.png)
*CLASS summary: lensed to unlensed rate of one per $690 \pm 190$ radio sources, consistent with $\Omega_\Lambda + \Omega_m = 1$ and $\Omega_\Lambda = 0.69^{+0.31}_{-0.24}$, next to the optical depth curves (A. Enia, Lesson 2, slide 36).*

## what the professor stresses

- the optical depth interpretation: fraction of sky covered by Einstein rings (p. 2.31; Enia Lesson 2, slide 30).
- lens efficiency peaks halfway between source and observer (p. 2.32).
- $P(>\mu) \propto \mu^{-2}$ for every lens model (p. 2.34).
- the increased lensing probability for $\Lambda$-dominated models "is potentially an important signature of vacuum energy" (p. 2.35).
- the CLASS analysis needed galaxy luminosity functions (2dF) and the evolution of the radio source population (p. 2.36). these are the systematics.

likely oral questions:
- *how does lensing constrain $\Lambda$?* more volume to $z_s$ in $\Lambda$ models, more lenses, higher lensed fraction; CLASS gives $\Omega_\Lambda \approx 0.7$.
- *why does $\tau$ depend on $\Omega_D$ and not on the lens mass?* $\sigma \propto M$ and $n \propto 1/M$ at fixed density.
- *where should a lens be to be most effective?* halfway, $D_D \approx D_{DS}$.

## where it goes wrong

- magnification bias: a flux-limited survey over-represents lensed sources, because lensing pushes faint sources above the limit. ignoring it underestimates $\tau$.
- the result is degenerate with the lens population (number density and $\sigma_v$ of ellipticals and their evolution). this is why lensing statistics gave wide errors on $\Omega_\Lambda$ compared with supernovae and the CMB.
- using $D_{DS} = D_S - D_D$ beyond the Euclidean sketch of step 2.

## see also

- [[Gravitational lensing - intro]]
- [[Lens equation and Einstein radius]]
- [[Lensing magnification and the point-lens amplification]]
- [[Singular isothermal sphere lens]]
- [[Lensing as a cosmological probe]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.31-2.36, eqs. [2.41]-[2.50], Fig. 15.
- A. Enia, Lesson 2, slides 30-36.
- Wikipedia, [Strong gravitational lensing](https://en.wikipedia.org/wiki/Strong_gravitational_lensing).
- Browne I. W. A. et al. 2003, MNRAS 341, 13, *The Cosmic Lens All-Sky Survey II*, [arXiv:astro-ph/0211069](https://arxiv.org/abs/astro-ph/0211069) (13 lenses in 8958 sources, rate 1:690 ± 190).
- Peacock J. A. 1999, *Cosmological Physics*, CUP (source of [2.46]-[2.48] and Fig. 15 in the notes).
