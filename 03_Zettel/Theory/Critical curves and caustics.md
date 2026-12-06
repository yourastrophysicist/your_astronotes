---
layout: "default"
title: "Critical curves and caustics"
---
**critical curves** are the lines in the image plane where the lens map is singular, $\det A = 0$, so the magnification formally diverges. their images in the source plane are the **caustics**. a source near a caustic produces strongly magnified, merging images: giant arcs, Einstein crosses, rings.

## definition

Wikipedia ([Caustic (optics)](https://en.wikipedia.org/wiki/Caustic_(optics))): "In optics, a caustic or caustic network is the envelope of light rays" reflected or refracted by a curved surface, or the projection of that envelope onto another surface. in lensing the "curved surface" is the lens potential.

the professor's framing (course notes p. 2.22): when an extended strong lens maps one source pixel to several image points, "the mapping between source and image plane may become singular ... whenever the Jacobian matrix $A_{ij}$ ... gets null values of the determinant, det(A)=0". Enia (Lesson 1, slide 56): "lines of (highest) magnification in the IP are called critics, in the SP caustics".

## the formula

$$\det A(\theta) = (1-\kappa)^2 - \gamma^2 = (1-\kappa-\gamma)(1-\kappa+\gamma) = 0$$

- **tangential critical curve**: $1 - \kappa - \gamma = 0$. images stretched tangentially (arcs).
- **radial critical curve**: $1 - \kappa + \gamma = 0$. images stretched radially (exists only if the central profile is shallower than isothermal).
- **caustic** $= \{\beta(\theta) : \theta \in \text{critical curve}\}$.

near a fold caustic the magnification falls as $\mu \propto d^{-1/2}$ with $d$ the source distance from the caustic (standard result, Narayan and Bartelmann; not in the course notes), so the formal divergence integrates to a finite flux.

## the derivation

1. from [2.26], $\mu = 1/\det A$. where $\det A = 0$, $\mu \to \infty$ (notes [2.33]).
2. $A$ depends on $\theta$, so $\det A = 0$ defines curves in the image plane (critical curves).
3. map each critical point through $\beta = \theta - \alpha(\theta)$: the curves in the source plane are caustics. along them the image axis ratio $a/b \to \infty$ (p. 2.22).
4. **image counting**: crossing a caustic from outside to inside creates (or destroys) a pair of images with opposite parity. a non-singular lens gives one image far from the lens, so the total is always odd: 1, 3, 5 (odd-number theorem, p. 2.20).

checks:
- axially symmetric lens: the tangential critical curve is the Einstein ring and the tangential caustic degenerates to the point $\beta = 0$. this is why a perfectly aligned point source becomes a ring.
- elliptical lens: the point caustic unfolds into a diamond (astroid) with four cusps. a source inside the diamond gives four outer images plus a faint central one: the Einstein cross (Q2237+0305, Enia Lesson 1, slide 12).
- singular isothermal lens: no radial critical curve (the central image is suppressed), so 2 or 4 visible images (my check).

## catastrophes and image shapes

- **fold**: source just inside a smooth caustic segment. two bright images merge on the critical curve (Fig. 8bis top; position (9) in Fig. 8).
- **cusp**: source near a cusp. three images merge into one long arc, the giant arcs of clusters (Fig. 8bis bottom; positions (6), (7)).
- near caustics magnifications reach "a factor of a hundred in some cases" (p. 2.23); clusters up to $\mu \sim 1000$ (Enia Lesson 2, slide 14).

## figures

![obscos_notes_s2_p107.png](../../assets/images/obscos_notes_s2_p107.png)
*Lens plane (critical curves, coloured images) and source plane (diamond caustic plus outer caustic, coloured sources) for an elliptical lens: fold catastrophes (top) and cusp catastrophes (bottom); depending on source position one, three or five images appear (course notes, Section 2, Fig. 8bis, p. 2.22).*

![obscos_enia_l1_s56.png](../../assets/images/obscos_enia_l1_s56.png)
*Maps of the two eigenvalues of the Jacobian, $\lambda_t = 1-\kappa-\gamma$ and $\lambda_r = 1-\kappa+\gamma$, and of $\det A$ for a simulated lens; below, the zero lines: "critics" in the image plane (tangential and radial) and the corresponding "caustics" in the source plane (A. Enia, Lesson 1, slide 56).*

## what the professor stresses

- caustics need an **extended** lens; a point lens has only the degenerate point caustic and always two images (pp. 2.20-2.22).
- magnification is "formally infinite at a caustic" but finite in practice (p. 2.23).
- the Kneib (1993) sequence, Fig. 8 (p. 2.21): the shape of the images as the source moves across inner and outer caustics.
- real example: SDP.9 ($z_s = 1.577$, $z_l = 0.6129$) seen with HST and ALMA, reconstructed in the source plane the slide lists two components with $\mu = 8.32 \pm 0.49$ ($r_{\rm eff} = 1.91$ kpc) and $\mu = 18.73 \pm 4.43$ ($r_{\rm eff} = 0.38$ kpc), the compact one more magnified (Enia Lesson 1, slide 58, Massardi et al. 2018): different components sit at different distances from the caustic, so they are magnified differently (differential magnification).

likely oral questions:
- *what is a caustic?* the source-plane image of the curve where $\det A = 0$.
- *why odd numbers of images?* caustic crossings add images in pairs to the single image at large distance.
- *how does an Einstein cross form?* an elliptical lens with the source inside the diamond caustic.
- *why does magnification not really diverge?* finite source size; and the fold scaling $\mu \propto d^{-1/2}$ is integrable.

## where it goes wrong

- swapping the names. critical curves live in the image plane (what we see), caustics in the source plane.
- claiming the observed number of images is even. the odd extra image is usually demagnified at the lens centre and hidden by the lens galaxy.
- assuming all parts of an extended source share one $\mu$. differential magnification biases colours and line ratios of lensed galaxies.

## see also

- [[Gravitational lensing - intro]]
- [[Lensing potential, convergence and shear]]
- [[Lensing magnification and the point-lens amplification]]
- [[Strong vs weak lensing]]
- [[Gravitational telescopes and IRAS F10214+4724]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.20-2.23, eqs. [2.26], [2.33]; Figs. 8, 8bis (from Kneib 1993 and Fort and Mellier 1994).
- A. Enia, Lesson 1, slides 12, 55-58; Lesson 2, slide 14.
- Wikipedia, [Caustic (optics)](https://en.wikipedia.org/wiki/Caustic_(optics)); [Strong gravitational lensing](https://en.wikipedia.org/wiki/Strong_gravitational_lensing).
- Narayan R., Bartelmann M., [arXiv:astro-ph/9606001](https://arxiv.org/abs/astro-ph/9606001).
