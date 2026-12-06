---
layout: "default"
title: "Lens equation and Einstein radius"
---
the **lens equation** maps the true (unlensed) angular position $\beta$ of a source onto the observed image positions $\theta$ through the reduced deflection angle, $\beta = \theta - \alpha(\theta)$. the **Einstein radius** $\theta_E$ is the natural angular scale of the lens: the radius of the ring seen when source, lens and observer are aligned.

## definition

Wikipedia ([Einstein ring](https://en.wikipedia.org/wiki/Einstein_ring)): an Einstein ring (Einstein-Chwolson ring) forms when light from a source bends around a massive object and source, lens and observer are perfectly aligned; its angular radius is $\theta_E = \sqrt{\frac{4GM}{c^2}\frac{D_{LS}}{D_L D_S}}$, with the warning that over cosmological distances $D_{LS} \neq D_S - D_L$.

the professor's framing (course notes, Section 2, pp. 2.8-2.13): a thin lens at angular diameter distance $D_D$, source at $D_S$, lens-source distance $D_{DS}$. the lens equation is "the very simple consideration that the reduced angle $\alpha$ plus the angle $\beta$ between lens centre and unperturbed source position should equal the angle $\theta$ of the lensed image" ([2.7]).

## the formula

$$\boxed{\,\beta = \theta - \alpha(\theta), \qquad \alpha = \frac{D_{DS}}{D_S}\,\hat\alpha\,} \qquad [2.7],[2.9]$$

point lens or any circularly symmetric lens with mass $M(\theta)$ inside the image radius:

$$\beta = \theta - \frac{\theta_E^2}{\theta}, \qquad \boxed{\,\theta_E = \left[\frac{4GM}{c^2 D'}\right]^{1/2}, \quad D' \equiv \frac{D_D D_S}{D_{DS}}\,} \qquad [2.13],[2.14]$$

two images:

$$\theta_\pm = \tfrac12\left(\beta \pm \sqrt{\beta^2 + 4\theta_E^2}\right) \qquad [2.15]$$

(the printed notes have a minus sign under the root, see "where it goes wrong").

## the derivation

assumptions (notes p. 2.7): RW geometry everywhere except in a thin lens plane; weak field $\lvert\Phi\rvert \ll c^2$; small angles; lens moving with $v \ll c$. all distances are angular diameter distances.

1. **geometry on the source plane** (Fig. 5). the image direction $\theta$ projects to a length $\theta D_S$; the true source to $\beta D_S$; the bent ray is displaced by $\hat\alpha D_{DS}$. so $\theta D_S = \beta D_S + \hat\alpha D_{DS}$ ([2.8]).
2. **define the reduced deflection**: divide by $D_S$, $\alpha \equiv \hat\alpha\, D_{DS}/D_S$ ([2.9]), giving $\beta = \theta - \alpha$.
3. **insert the deflection of a symmetric lens**: $\hat\alpha = 4GM(<\xi)/(c^2\xi)$ with $\xi = D_D\theta$ (only the mass inside the impact parameter counts, [2.6]). then $\alpha = \frac{D_{DS}}{D_S}\frac{4GM}{c^2 D_D\theta} = \theta_E^2/\theta$.
4. **aligned source**, $\beta = 0$: $\theta^2 = \theta_E^2$ for every azimuth, a ring of radius $\theta_E$.
5. **misaligned source**: multiply by $\theta$, $\theta^2 - \beta\theta - \theta_E^2 = 0$, roots $\theta_\pm$.

checks:
- $\theta_+\theta_- = -\theta_E^2$: one image outside the ring on the source side, one inside on the opposite side (Fig. 6).
- $\beta \to \infty$: $\theta_+ \to \beta$, $\theta_- \to 0$; the counter-image fades into the lens (case (a) of Fig. 6).
- $\theta_+ - \theta_- = \sqrt{\beta^2 + 4\theta_E^2} \geq 2\theta_E$: the image separation is about $2\theta_E$, which is why $\theta_E$ sets the scale.
- $D'$ uses $D_{DS}$, not $D_S - D_D$; in an expanding universe these differ.

## worked numbers

the notes' scaling ([2.33], p. 2.25):
$$\theta_E \simeq 3\times10^{-6}\left(\frac{M}{M_\odot}\right)^{1/2}\left(\frac{D'}{1\,\text{Gpc}}\right)^{-1/2}\ \text{arcsec}$$
my check: $4GM_\odot/c^2 = 5.9$ km, divided by 1 Gpc $= 3.09\times10^{25}$ m and square-rooted gives $1.38\times10^{-11}$ rad $= 2.85\times10^{-6}$ arcsec.

| lens | $M$ | $D'$ | $\theta_E$ |
|---|---|---|---|
| star in the halo (notes [2.55]) | $1\,M_\odot$ | 10 kpc | $0.9\times10^{-3}$ arcsec |
| massive galaxy (my check) | $10^{11}\,M_\odot$ | 2 Gpc | $\approx 0.6$ arcsec |
| rich cluster (my check) | $10^{15}\,M_\odot$ | 2 Gpc | $\approx 60$ arcsec |

$D' = 2$ Gpc corresponds to $D_D \approx D_{DS} \approx 1$ Gpc, $D_S \approx 2$ Gpc, an illustrative choice. so galaxies split quasars by about an arcsecond, clusters make arcs of tens of arcsec (Lynds and Petrosian 1986, Soucail et al. 1987, notes p. 2.25), and stars give milliarcsecond splittings that cannot be resolved, hence microlensing.

## figures

![obscos_notes_s2_p093.png](../../assets/images/obscos_notes_s2_p093.png)
*Thin-lens geometry: source S, lens with impact parameter $\xi$, observer O, total deflection $\hat\alpha$, reduced deflection $\alpha$, with $\theta = \alpha + \beta$ and $\alpha D_S = \hat\alpha D_{DS}$ (course notes, Section 2, Fig. 5, p. 2.8).*

![obscos_notes_s2_p097.png](../../assets/images/obscos_notes_s2_p097.png)
*Images of an extended source by a point lens as the source approaches the lens, from (a) to (d); the dashed circle is the Einstein ring, the two images lie on opposite sides, one inside and one outside it (course notes, Section 2, Fig. 6, p. 2.12).*

## what the professor stresses

- lensing as a test of GR and as a bias-free probe of total (baryonic plus dark) mass (p. 2.1).
- "distances are angular diameter distances" (Fig. 5 caption).
- two reduced distances: $D = D_D D_{DS}/D_S$ for $\Sigma^\ast$ ([2.10]) and $D' = D_D D_S/D_{DS}$ for $\theta_E$ ([2.13]). do not mix them.
- a point lens gives exactly two images; an extended strong lens gives an odd number, typically 3 or 5 (p. 2.20).
- the "nice theorem" of Fig. 6: image sizes of an extended source follow from two straight lines through the lens centre tangent to the source.
- Enia (Lesson 1, slides 37-42): same derivation, written as $\alpha D_{DS} + \beta D_S = \theta D_S$.

likely oral questions:
- *derive the lens equation and the Einstein radius.* geometry on the source plane, $\alpha = \hat\alpha D_{DS}/D_S$, symmetric lens, $\beta=0$ gives a ring.
- *where are the images of a point lens?* $\theta_\pm$ from [2.15]: on opposite sides of the lens, one outside the ring, one inside.
- *why can't we see the two images in microlensing?* $\theta_E \sim 10^{-3}$ arcsec for a solar mass at 10 kpc.
- *which distances enter and why?* angular diameter distances, because the equation converts transverse lengths to angles.

## where it goes wrong

- sign under the root: the notes print $\sqrt{\beta^2 - 4\theta_E^2}$ in [2.15] and later in the magnification section. from $\theta^2 - \beta\theta - \theta_E^2 = 0$ the discriminant is $\beta^2 + 4\theta_E^2$ (my check). with a minus sign there would be no images for $\beta < 2\theta_E$, which is absurd.
- writing $D_{DS} = D_S - D_D$ for cosmological distances.
- confusing the total deflection $\hat\alpha$ (at the lens) with the reduced deflection $\alpha$ (seen by the observer).
- thinking the Einstein radius is a physical size. it is an angle; $\xi_E = D_D\theta_E$ is the physical radius in the lens plane.

## see also

- [[Gravitational lensing - intro]]
- [[Light deflection]]
- [[Lensing magnification and the point-lens amplification]]
- [[Singular isothermal sphere lens]]
- [[Lensing potential, convergence and shear]]
- [[Angular diameter distance]]
- Microlensing parallax, the Einstein crossing time and how the lens mass is obtained
- [[Observational_Cosmology_MOC]]

## sources

- course notes (Franceschini/Rodighiero), Section 2, pp. 2.7-2.13, eqs. [2.6]-[2.15], [2.33], [2.55]; Figs. 5, 6, 6bis.
- A. Enia, Lesson 1 (lensing theory), slides 34-42.
- Wikipedia, [Einstein ring](https://en.wikipedia.org/wiki/Einstein_ring).
- Narayan R., Bartelmann M., *Lectures on Gravitational Lensing*, [arXiv:astro-ph/9606001](https://arxiv.org/abs/astro-ph/9606001) (the formalism the notes follow, footnote 3).
- Bartelmann M., Schneider P. 2001, Phys. Rep. 340, 291, [arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508).
