---
layout: "default"
title: "Topology of large-scale structure and the genus statistic"
---
the **topology** of the large-scale structure describes how over-dense and under-dense regions connect: isolated clumps in a low-density sea (**meatball**), isolated voids in a high-density background (**Swiss cheese** or bubbles), or two interlocking networks (**sponge**). it is measured with the **genus** of iso-density surfaces as a function of threshold. a Gaussian field has a known, symmetric genus curve, so the genus tests Gaussianity scale by scale.

## definition

Wikipedia: "Intuitively, the genus is the number of "holes" of a surface", and for an orientable surface "It is equal to the number of handles on it" ([Genus (mathematics)](https://en.wikipedia.org/wiki/Genus_(mathematics))).

the professor's framing (notes §1.3.3, p. 1.42 to 1.46, partly from Coles & Lucchin): correlation functions and $P(k)$ do not tell us "how different portions of the Universe, the filled parts and the voids, are connected one to each other". is matter on the walls of cells around voids (cellular), in roughly spherical over-densities surrounded by vacuum, or "more like a sponge, that is under-dense and over-dense regions are inter-twined with no predominance of one over the other"? the deck does not cover this part; it is in the notes only.

## the formula

Gauss-Bonnet for the excursion surface $S_\nu$ at threshold $\nu$ (notes [1.48], [1.49]):

$$4\pi[1 - G(\nu)] = \int_{S_\nu}K\,dS, \qquad g_S(\nu) \equiv \frac{G[\nu] - 1}{V} = -\frac{1}{4\pi V}\int_{S_\nu}K\,dS$$

$K = k_{\max}k_{\min}$ is the Gaussian curvature, the product of the principal curvatures: $K > 0$ on a sphere, $K = 0$ on a cylinder, $K < 0$ on a saddle (hyperboloid).

for a Gaussian random field (notes [1.50]):

$$\boxed{\,g_S(\nu) = A\,(1 - \nu^2)\,e^{-\nu^2/2}\,} \qquad [1.50]$$

with $A$ depending only on the shape of $P(k)$. in two dimensions (sky maps, slices) the Gaussian curve is instead $\propto \nu\,e^{-\nu^2/2}$ (notes p. 1.46).

## the procedure

1. **smooth.** convolve the galaxy distribution with a filter, usually Gaussian, to turn points into a continuous density field.
2. **thresholds.** express density in units of its rms: $\nu$ standard deviations above ($\nu > 0$) or below ($\nu < 0$) the mean.
3. **excursion sets.** for each $\nu$ take the region where the density exceeds the threshold, bounded by the iso-density surface $S_\nu$.
4. **genus.** integrate $K$ over $S_\nu$ ([1.48], [1.49]) and plot $g_S(\nu)$.
5. **compare** with [1.50], shape and amplitude.

## the derivation: reading the curve

1. **one sphere.** Gauss-Bonnet gives $\int K dS = 4\pi$, so $G = 0$, a sphere has no handles. a torus has $\int K dS = 0$, so $G = 1$.
2. **many pieces.** for a surface made of disconnected parts, $\int K dS$ adds $4\pi$ per isolated piece and $-4\pi$ per handle, so $G - 1 = $ handles minus isolated pieces. $g_S < 0$ means isolated regions dominate; $g_S > 0$ means a multiply connected network.
3. **high threshold, $\nu \gg 1$.** only the highest peaks survive as isolated blobs: $g_S < 0$. [1.50] gives $(1 - \nu^2) < 0$.
4. **low threshold, $\nu \ll -1$.** the excursion set is everything except isolated voids, whose surfaces are again spheres: $g_S < 0$.
5. **median, $\nu = 0$.** for a Gaussian field over- and under-dense regions are equivalent and interlocking: a sponge, $g_S > 0$, maximal.
6. **symmetry.** a Gaussian field is symmetric under $\Delta \to -\Delta$, hence $g_S(\nu) = g_S(-\nu)$.

deviations:
- **meatball shift**: an excess of isolated high-density clumps; the curve moves left, negative genus already at moderate positive $\nu$. expected where non-linear collapse has acted.
- **Swiss-cheese (bubble) shift**: an excess of isolated low-density regions in a high-density background; expected in the cosmic explosion scenario of Cowie and Ostriker (supernova-driven bubbles with galaxies on the walls).

![obscos_notes_s1_p077.png](../../assets/images/obscos_notes_s1_p077.png)
*Genus $g_S(\nu)$ against threshold $\nu$ for the Giovanelli and Haynes redshift survey and the CfA survey, with the Gaussian prediction [1.50] as the solid line. top: smoothing $\lambda = 1200$ km/s, Gaussian fit; middle (CfA): $\lambda = 650$ km/s, small meatball shift; bottom: $\lambda = 600$ km/s, stronger deviation (course notes, Section 1, Fig. 24, p. 1.45, from Gott et al. 1989).*

![obscos_notes_s1_p074.png](../../assets/images/obscos_notes_s1_p074.png)
*Excursion sets of a simulated CDM density field at thresholds $\nu = -1.0$, $0.0$, $1.0$, $1.7$: at $\nu = 0$ a sponge of interlocking tubes; at high $\nu$ isolated clumps (course notes, Section 1, Fig. 23, p. 1.42).*

## worked numbers

zeros of [1.50] at $\nu = \pm 1$; maximum at $\nu = 0$ with $g_S = A$; minima at $\nu = \pm\sqrt3$, where $g_S = -2A\,e^{-3/2} \approx -0.45A$ (my check, from $d g_S/d\nu = A\nu(\nu^2 - 3)e^{-\nu^2/2}$).

## where it goes wrong

- the notes write that simply connected regions have "genus $G < 1$" and multiply connected ones "$G > 1$"; with [1.48] a sphere has $G = 0$ and a torus $G = 1$, so the clean statement is about the sign of $G - 1$, i.e. of $g_S$ (my reading).
- over-smoothing: smoothing on scales much larger than the correlation length makes any field Gaussian by the central limit theorem. the method is limited by the sampling density of the survey (a problem for QDOT, notes p. 1.46).
- in 2D the genus cannot distinguish sponge from Swiss cheese; it can only tell whether the median level is dominated by over- or under-dense regions.
- the amplitude $A$ depends on $P(k)$, so the test of Gaussianity is in the **shape** and symmetry of the curve.

## what the professor stresses

- the three topologies: cellular (Swiss cheese, bubbles), meatball, sponge.
- the genus as the number of handles, via the Gaussian curvature (footnote 7: $K = k_{\max}k_{\min}$, sign on hyperboloid, cylinder, sphere).
- the Gaussian curve [1.50] and the result: Gaussian on large scales, meatball shift on small scales, as expected from gravitational instability of Gaussian initial conditions, not from explosions.
- the conclusion of the section: "a very high degree of symmetry proven by the lack of any evidence for deviations from gaussianity on large scales shown by the topological investigations, together with the evidence for the filamentary and meatball structures turning on at progressively smaller and smaller scales" (notes p. 1.49).

likely oral questions:
1. *what is the genus and how is it measured on a galaxy survey?* smooth, threshold, excursion sets, integrate the Gaussian curvature; count handles minus isolated pieces.
2. *what does a Gaussian field predict?* $g \propto (1-\nu^2)e^{-\nu^2/2}$, symmetric, sponge at the median.
3. *what did the CfA and Giovanelli-Haynes data show?* Gaussian at large smoothing, meatball shift at small smoothing (about 600 km/s): gravitational instability, not explosions.

## see also

- [[Large-scale structure of the present-day universe]]
- [[Higher-order correlation functions]]
- [[Counts-in-cells statistics]]
- [[Stationary and isotropic random fields, statistical homogeneity of cosmological fluctuations]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.3.3 p. 1.42 to 1.46 (PDF pages 74 to 78), eqs. [1.48] to [1.50], Figs. 23 and 24, footnotes 7 and 8; §1.4 p. 1.49.
- Wikipedia, [Genus (mathematics)](https://en.wikipedia.org/wiki/Genus_(mathematics)).
- Gott J. R., Dickinson M., Melott A. L. 1986, ApJ 306, 341 (introduces the genus statistic for LSS; not on arXiv).
- Gott J. R. et al. 1989, ApJ 340, 625 (source of Fig. 24; not on arXiv).
- Coles P. & Lucchin F., *Cosmology* (source of the chapter, as stated in the notes).
