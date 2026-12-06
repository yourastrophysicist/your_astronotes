---
layout: "default"
title: "Light deflection"
---
**light deflection by gravity**: a photon passing near a massive body is bent by an angle $\Delta\phi \approx 4GM/(c^2 b)$, with $b$ the impact parameter. **double the Newtonian particle-prediction**, the famous Eddington 1919 confirmation of GR.

## the formula

at large impact parameter:
$$\boxed{\, \Delta\phi = \frac{4GM}{c^2 b} \,}$$

derivation: the orbit equation for null geodesics:
$$\frac{d^2 u}{d\phi^2} + u = 3GM u^2$$
($u = 1/r$). solving perturbatively for an asymptotically straight photon coming from $\phi = -\pi/2$ to $+\pi/2$ in the absence of the Sun, the GR correction gives $\Delta\phi = 4GM/(c^2 b)$ at first order.

## the factor of 2

two contributions:
- **gravitational time dilation** ($g_{tt}$): photons take longer to cross near the Sun, so they "spend more time" being pulled. contribution $2GM/(c^2 b)$.
- **spatial curvature** ($g_{rr}$): photon's spatial path curves. contribution $2GM/(c^2 b)$.

total $4GM/(c^2 b)$, twice what a Newtonian "photon as Galilean particle" would give.

historically: Einstein's 1911 paper used only $g_{tt}$ and got $2GM/(c^2 b)$. the 1915 full GR theory predicted $4GM/(c^2 b)$. the 1919 Eddington eclipse expedition measured $1.60'' \pm 0.31''$ at Príncipe (Enia, Lesson 1, slide 7), distinguishing GR from the half-prediction.

## in the Observational Cosmology course

Wikipedia ([Eddington experiment](https://en.wikipedia.org/wiki/Eddington_experiment)): "The Eddington experiment was an observational test of general relativity, organised by the British astronomers" Dyson and Eddington, at the 29 May 1919 eclipse; the predicted deflection at the solar limb is about 1.75 arcsec, twice the Newtonian value.

the course (notes Section 2, pp. 2.2-2.8) derives the angle in three steps.

1. **Newtonian (Soldner) estimate** ([2.0]). photon at speed $c$, closest approach $b$ at $t = 0$, $r^2 = c^2t^2 + b^2$. the acceleration orthogonal to the path is $a_\perp = GMb/(c^2t^2+b^2)^{3/2}$. integrate over time with $x = ct/b$:
$$v_\perp = \int a_\perp dt = \frac{GM}{cb}\int_{-\infty}^{+\infty}\frac{dx}{(1+x^2)^{3/2}} = \frac{2GM}{cb}, \qquad \alpha_{\rm newton} = \frac{v_\perp}{c} = \frac{2GM}{bc^2}$$
0.87 arcsec for a ray grazing the Sun. the notes stress the inconsistency (light has no mass) and call it "a remarkable intuition by Newton and Soldner".
2. **weak-field Schwarzschild metric** ([2.1]): $ds^2 = \left(1 - \frac{2GM}{bc^2}\right)c^2dt^2 - \left(1 + \frac{2GM}{bc^2}\right)(dx^2+dy^2+dz^2)$ (the notes write $\lvert\Phi\rvert = GM/b$). setting $ds^2 = 0$ and expanding gives a coordinate speed $c' \simeq c\,(1 - 2GM/(bc^2))$, i.e. a refractive index $n = 1 + 2\lvert\Phi\rvert/c^2$ (footnote 2). time and space parts contribute equally, hence the factor 2: $\hat\alpha = 4GM/(bc^2)$ ([2.2]).
3. **general weak-field formula** ([2.3]-[2.5]): Fermat's principle with that index gives
$$\hat\alpha = \frac{2}{c^2}\int\nabla_\perp\Phi\,dl$$
the deflection is perpendicular to the path and towards the mass (Enia, Lesson 1, slide 31). for a point mass $\Phi = -GM/\sqrt{b^2+z^2}$, $\nabla_\perp\Phi = GMb/(b^2+z^2)^{3/2}$, and the integral returns $4GM/(c^2b)$ ([2.5]). in the thin-screen (Born) approximation this is summed over mass elements, $\hat\alpha(\xi) = \frac{4G}{c^2}\int d^2\xi'\,\Sigma(\xi')\frac{\xi-\xi'}{ \mid \xi-\xi'\vert^2}$ ([2.6]), and for a symmetric lens only $M(<\xi)$ counts.

checks: nothing depends on photon energy, so lensing is achromatic (p. 2.6, Enia slide 32); the weak-field condition $\lvert\Phi\rvert/c^2 \ll 1$ holds almost everywhere ($\sim 10^{-4}$ in clusters, Enia slide 30), except near black holes.

![obscos_enia_l1_s33.png](../../assets/images/obscos_enia_l1_s33.png)
*General relativistic deflection in the course: the line integral $\hat\alpha = \frac{2}{c^2}\int\nabla\Phi\,d\lambda$, the thin-screen (Born) approximation, the point-mass result $4GM/(c^2\xi)$, twice the Newtonian value, and $1.75''$ at the solar limb (A. Enia, Lesson 1, slide 33).*

what the professor stresses:
- the factor 2 comes from the spatial part of the metric, which a Newtonian particle argument cannot see (p. 2.4).
- the 1919 uncertainty (about 0.3 arcsec) was large but enough to reject the Newtonian value (p. 2.2).
- Einstein (1936) thought lensing by stars unobservable; Zwicky (1937) argued galaxies would split images enough to be seen (p. 2.4).

likely oral questions:
- *derive the Newtonian deflection and explain the factor 2.* step 1, then the refractive index of step 2.
- *how big is the deflection by the Sun, a galaxy, a cluster?* $1.75''$; for lenses see [[Lens equation and Einstein radius]].

sources: course notes Section 2, pp. 2.1-2.8, eqs. [2.0]-[2.6]; A. Enia, Lesson 1, slides 5-9, 20-36; Wikipedia [Eddington experiment](https://en.wikipedia.org/wiki/Eddington_experiment); Dyson F. W., Eddington A. S., Davidson C. 1920, Phil. Trans. R. Soc. A 220, 291 (pre-arXiv).

## Eddington 1919

May 29, 1919: a total solar eclipse let astronomers photograph the star field near the Sun. Eddington led expeditions to Príncipe (Africa) and Sobral (Brazil). measured stellar positions during eclipse vs same stars at night six months later (when the Sun was elsewhere).

results:
- Sobral: $1.98'' \pm 0.16''$ (not checked against the 1920 paper).
- Príncipe: $1.60'' \pm 0.31''$ (Enia, Lesson 1, slide 7; this note previously gave $\pm 0.40''$ here and $\pm 0.30''$ above).

GR prediction at the solar limb: $1.75''$. consistent with GR, factor of 2 off from Newton.

the result was announced at the Royal Society in November 1919. **GR became famous overnight**. Einstein became a global celebrity.

## modern verifications

precision now reaches $\sim 10^{-5}$:
- **VLBI** measurements of quasar positions during solar transits: confirm GR to $\sim 1$ part in $10^4$.
- **Gaia** mission: spacecraft positional data confirm light deflection across the sky to $\sim 10^{-5}$.
- **gravitational lensing** of distant galaxies + quasars: directly observable, used as a cosmological tool.

## as a tool: gravitational lensing

extending the deflection to extended sources:
- **strong lensing**: rings, multiple images of background quasars by foreground galaxies.
- **weak lensing**: shape distortions of background galaxies, used to map dark matter.
- **micro-lensing**: temporary brightening of background stars by foreground compact objects (planets, dark matter MACHOs).

each is a direct application of $\Delta\phi = 4GM/(c^2 b)$, integrated over a real mass distribution. modern cosmology relies on this.

## see also

- [[Photon trajectories and impact parameter]]
- [[Schwarzschild metric]]
- [[Schwarzschild effective potential]]
- [[Photon sphere]]
- [[Perihelion precession]]
- [[Effective potential approach]]
- [[Lensing as a cosmological probe]]
- [[Gravitational lensing - intro]]
- [[Lens equation and Einstein radius]]
- [[Lensing time delays and H0]]
- [[General_Relativity_MOC]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- added the Observational Cosmology course derivation ([2.0]-[2.6]) with figure; made the Príncipe value consistent with the course slide ($1.60'' \pm 0.31''$; the note had two different errors).
- [[Ch 6 - Black Holes]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Gravitational lens|500](https://commons.wikimedia.org/wiki/Special:FilePath/A_Horseshoe_Einstein_Ring_from_Hubble.JPG?width=600)
*Lead figure of the Wikipedia article Gravitational lens* ([Commons file page](https://commons.wikimedia.org/wiki/File:A_Horseshoe_Einstein_Ring_from_Hubble.JPG), Lensshoe_hubble.jpg: ESA/Hubble & NASA derivative work: Bulwersator (talk), Public domain, as used on the Wikipedia article [Gravitational lens](https://en.wikipedia.org/wiki/Gravitational_lens))

- **Gravitational lens**. "A gravitational lens is matter, such as a cluster of galaxies or a point particle, in sufficient quantity and density to bend light noticeably from a distant source as it travels toward an observer. The amount of gravitational lensing is described by Albert Einstein's general theory of relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Gravitational_lens))
- **Strong Lensing by Galaxies**. "Strong lensing is a powerful tool to address three major astrophysical issues: understanding the spatial distribution of mass at kpc and sub-kpc scale, where baryons and dark matter interact to shape galaxies as we see them; determining the overall geometry, content, and kinematics of the universe; studying distant galaxies, black holes, and active nuclei that are too small or too faint to be resolved or detected with current instrumentation." ([arXiv:1003.5567](https://arxiv.org/abs/1003.5567))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Gravitational lensing - intro]]
- [[Lensing as a cosmological probe]]
- [[Perihelion precession]]
- [[Photon trajectories and impact parameter]]
- [[Schwarzschild metric]]
- [[Strong vs weak lensing]]
- [[General_Relativity_MOC]]

