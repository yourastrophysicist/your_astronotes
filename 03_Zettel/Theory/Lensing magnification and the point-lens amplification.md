---
layout: "default"
title: "Lensing magnification and the point-lens amplification"
---
**lensing magnification** $\mu$ is the ratio of image solid angle to source solid angle. since lensing conserves surface brightness, the same ratio is the flux amplification. for a point lens the total amplification of the two images depends only on $x = \beta/\theta_E$:

$$\mu(x) = \frac{x^2+2}{x\sqrt{x^2+4}}$$

## definition

Wikipedia ([Gravitational microlensing](https://en.wikipedia.org/wiki/Gravitational_microlensing)): "Gravitational microlensing is an astronomical phenomenon caused by the gravitational lens effect." the article gives the amplification factor $A(u)$ in terms of the separation $u$ in Einstein radii and notes that it is always larger than 1, tending to 1 at large separation.

the professor's framing (course notes, Section 2.3, p. 2.13): "magnification = image area / source area", $\mu = d\theta^2/d\beta^2 = \frac{\theta}{\beta}\frac{d\theta}{d\beta}$ ([2.17]). lensing "amplifies the total source flux just because of the apparent size magnification" (p. 2.15).

## the formula

$$\mu_\pm = \frac{\theta_\pm}{\beta}\frac{d\theta_\pm}{d\beta}, \qquad \boxed{\,\mu = |\mu_+| + |\mu_-| = \frac{1 + x^2/2}{x\sqrt{1+x^2/4}} = \frac{x^2+2}{x\sqrt{x^2+4}}\,} \qquad [2.46]$$

in a moving geometry (microlensing, [2.58]-[2.60]):

$$x(t) = \sqrt{p^2 + \left(\frac{t-t_0}{t_E}\right)^2}, \qquad S(t) = S_0\,\mu[x(t)]$$

## the derivation

1. **surface brightness is conserved** ([2.18]). $I_\nu/\nu^3$ is invariant; the photon is blueshifted falling into the thin lens and redshifted by the same amount climbing out, so $\nu$ and therefore $I_\nu$ are unchanged (p. 2.14). flux = $I_\nu \times$ solid angle, so flux ratio = area ratio.
2. **area ratio for a symmetric lens.** an annulus $\beta\,d\beta\,d\phi$ in the source plane maps to $\theta\,d\theta\,d\phi$, so $\mu = \frac{\theta\,d\theta}{\beta\,d\beta}$ ([2.17]).
3. **differentiate the image positions** $\theta_\pm = \frac12(\beta \pm \sqrt{\beta^2+4\theta_E^2})$ (sign as corrected in [[Lens equation and Einstein radius]]). with $x = \beta/\theta_E$:

   $$\mu_{1,2} = \frac{1 + 2x^{-2} \pm \sqrt{1+4x^{-2}}}{2\sqrt{1+4x^{-2}}}\cdot(\pm 1)$$

   the second image has negative parity; the notes write its absolute value.
4. **sum**: the square roots cancel, $\mu = \frac{1+2x^{-2}}{\sqrt{1+4x^{-2}}}$, which is [2.46].

checks:
- $x \to \infty$: $\mu \to 1 + 2/x^4 \to 1$. no lens, no gain.
- $x \to 0$: $\mu \to 1/x$. formally infinite on axis (the ring).
- $x = 1$ (source on the Einstein radius): $\mu = 3/\sqrt5 = 1.34$ (my check). this is why the cross-section for "a detectable event" is usually taken as $\pi\theta_E^2$: inside it, $\mu > 1.34$, i.e. a brightening of at least 0.32 mag.
- $\mu_+ - \lvert\mu_-\rvert = 1$ exactly (my check from step 3): the total is always above 1.

## worked numbers

- the first LMC microlensing event (MACHO, Alcock et al. 1993) had $A_{\max} = 6.86$ (notes Fig. 20, p. 2.43). inverting [2.46] gives $p \approx 0.147$ (my check: $\mu(0.147) = 6.86$).
- $p = 0.1$ gives $\mu \approx 10.0$ (my check), consistent with $\mu \approx 1/p$.
- Fig. 19 of the notes shows the family of light curves for $p$ from 0.1 to 1.1.

## the light curve and the degeneracy

$S(t)$ depends on four numbers: $S_0$ (baseline), $t_0$ (peak time), $p$ (from $\mu_{\max}$), $t_E$ (width). only

$$t_E = \frac{\theta_E}{\dot\theta} \propto \frac{\sqrt{M D_D}}{v} \qquad [2.57]$$

carries information on the lens, and it mixes mass, distance and transverse velocity (p. 2.41). typical $t_E \approx 0.2$ yr for $1\,M_\odot$, $D_D = 10$ kpc, $v = 200$ km/s ([2.57]).

signatures that separate lensing from stellar variability (p. 2.41; Enia Lesson 2, slide 48): the curve is **symmetric** about the peak, **achromatic**, and has this **specific shape**.

## figures

![obscos notes s2 p127](../../assets/images/obscos_notes_s2_p127.png)
*Point-lens microlensing geometry: a source crossing the Einstein ring along straight tracks with impact parameters $p$ from 0.1 to 1.1 (in units of $\theta_E$), and the corresponding symmetric light curves in magnitudes versus $t/t_E$ (course notes, Section 2, Fig. 19, p. 2.42).*

## the flux conservation theorem

amplification along some lines of sight is compensated by de-amplification along under-dense ones: the energy crossing a sphere around a source does not depend on whether the matter inside is smooth or clumped, so the FRW distance-redshift relation holds on average (notes p. 2.23). single images can be de-magnified (Enia Lesson 1, slide 54).

## what the professor stresses

- surface brightness conservation as the reason flux scales with area ([2.18], p. 2.14).
- [2.46] is "a very useful formula for gravitational lensing, the basis of many practical calculations" (p. 2.33; footnote to Peacock 1999).
- at high magnification $\sigma(>\mu) \propto \mu^{-2}$ (p. 2.34), see [[Strong lensing probability, cross-section and the cosmological constant]].
- natural magnification raises flux by $\mu$ and linear resolution by $\mu^{1/2}$ (Enia Lesson 2, slide 18).

likely oral questions:
- *why does lensing amplify flux?* conserved surface brightness, larger image area.
- *derive $\mu(x)$ for a point lens.* steps 2-4 above.
- *what can you measure from a microlensing light curve?* $S_0, t_0, p, t_E$; only $t_E$ constrains the lens, and degenerately.

## where it goes wrong

- saying lensing makes the source "brighter per unit area". it does not; only the area grows.
- adding signed magnifications. the parities differ; the observable flux uses $\lvert\mu_-\rvert$.
- reading $\mu = 1/x$ as exact. it is the $x \ll 1$ limit.
- forgetting that a finite source size caps $\mu$ (the formal divergence at $x = 0$ is removed).

## see also

- [[Gravitational lensing - intro]]
- [[Lens equation and Einstein radius]]
- [[Critical curves and caustics]]
- [[Microlensing parallax, the Einstein crossing time and how the lens mass is obtained]]
- [[Microlensing history from Einstein and Eddington to Paczynski 1986 and the dark matter surveys]]
- [[Surface brightness dimming]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.13-2.15 ([2.17], [2.18]), p. 2.23, pp. 2.33-2.34 ([2.46]), pp. 2.40-2.43 ([2.55]-[2.60], Figs. 19, 20).
- A. Enia, Lesson 1, slides 53-55; Lesson 2, slides 18, 47-52.
- Wikipedia, [Gravitational microlensing](https://en.wikipedia.org/wiki/Gravitational_microlensing).
- Paczynski B. 1986, ApJ 304, 1 (pre-arXiv).
- Narayan & Bartelmann, [arXiv:astro-ph/9606001](https://arxiv.org/abs/astro-ph/9606001).
