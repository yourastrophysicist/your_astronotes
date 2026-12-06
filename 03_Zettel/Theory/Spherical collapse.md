---
layout: "default"
title: "Spherical collapse"
---
the **spherical top-hat collapse model** tracks the exact nonlinear evolution of a uniform spherical overdensity in an expanding background, linking linear perturbation theory to virialised dark-matter halos through $\delta_c \approx 1.686$ and $\Delta_{\rm vir} \approx 178$.

## definition

Wikipedia ([Structure formation](https://en.wikipedia.org/wiki/Structure_formation)): in the spherical collapse model, an isolated spherically symmetric overdensity decouples from the Hubble expansion, reaches a maximum turnaround radius, and collapses to form a virialised dark-matter halo.

the professor (course notes, Section 8, pp. 8.1-8.32; Cassata slides, Topic 3 `Origin and evolution of the cosmological structures.pdf`, slides 22-54): by Birkhoff's theorem, a uniform overdense sphere of mass $M$ in a flat Einstein-de Sitter ($\Omega_m = 1$) universe evolves identically to a closed ($k > 0$) Friedmann universe.

## the derivation: $\delta_c = 1.686$ and $\Delta_{\rm vir} = 178$

assumptions: pressureless spherical top-hat perturbation in an EdS ($\Omega_m = 1$) background, no shell crossing before turnaround, energy conservation during virialisation ($2K + U = 0$).

1. **cycloid parametric solution** of $\ddot R = -GM/R^2$:
   $$R(\theta) = A(1 - \cos\theta), \qquad t(\theta) = B(\theta - \sin\theta), \qquad A^3 = GMB^2$$
   turnaround ($\dot R = 0$) occurs at $\theta = \pi$ ($R_{\rm turn} = 2A$, $t_{\rm turn} = \pi B$); formal collapse ($R \to 0$) occurs at $\theta = 2\pi$ ($t_{\rm coll} = 2\pi B = 2 t_{\rm turn}$).
2. **true nonlinear density ratio** $\rho/\bar\rho$ using $\rho = 3M/(4\pi R^3)$ and $\bar\rho = (6\pi G t^2)^{-1}$:
   $$1 + \delta_{\rm nl} = \frac{9}{2}\frac{(\theta - \sin\theta)^2}{(1 - \cos\theta)^3}$$
   at turnaround ($\theta = \pi$): $1 + \delta_{\rm turn} = 9\pi^2/16 \approx 5.55$ (my check).
3. **linear extrapolation** ($\theta \ll 1$): expanding $1 - \cos\theta \approx \frac{\theta^2}{2}(1 - \frac{\theta^2}{12})$ and $\theta - \sin\theta \approx \frac{\theta^3}{6}(1 - \frac{\theta^2}{20})$ gives $\delta_{\rm lin}(\theta) \approx \frac{3}{20}\theta^2 = \frac{3}{20}(6t/B)^{2/3} \propto t^{2/3} \propto a$.
4. **linear thresholds:** evaluating $\delta_{\rm lin}$ at turnaround ($t = \pi B$) and formal collapse ($t = 2\pi B$):
   $$\delta_{\rm lin,turn} = \frac{3}{20}(6\pi)^{2/3} \approx 1.062, \qquad \boxed{\delta_c = \frac{3}{20}(12\pi)^{2/3} \approx 1.686}$$
5. **virialisation:** at turnaround $K = 0$, so $E = U_{\rm turn} = -\frac{3}{5}GM^2/R_{\rm turn}$. After virialisation ($2K + U = 0$), $E = \frac{1}{2}U_{\rm vir} = -\frac{3}{10}GM^2/R_{\rm vir}$, so energy conservation requires $R_{\rm vir} = R_{\rm turn}/2$. Thus $\rho_{\rm vir} = 8\rho_{\rm turn}$ while $\bar\rho(t_{\rm coll}) = \bar\rho(t_{\rm turn})/4$ (since $t_{\rm coll} = 2t_{\rm turn}$ and $\bar\rho \propto t^{-2}$), giving
   $$\boxed{\Delta_{\rm vir} = \frac{\rho_{\rm vir}}{\bar\rho(t_{\rm coll})} = 8 \times 4 \times \frac{9\pi^2}{16} = 18\pi^2 \approx 177.7 \approx 178}$$

checks: $\delta_c \approx 1.686$ varies by less than $1\%$ across $\Lambda$CDM. In flat $\Lambda$CDM today ($\Omega_m = 0.315$), $\Delta_{\rm vir} \approx 103$ relative to $\rho_c$ ($\approx 330$ relative to $\bar\rho_m$, Bryan & Norman 1998, my check), motivating the standard $M_{200}$ halo convention.

## HDM vs CDM and hierarchical structure formation (Topic 3, slides 22-35)

in cold dark matter (CDM), free-streaming damping is negligible, so small scales collapse first and merge bottom-up into galaxies and clusters (**hierarchical merging**). In hot dark matter (HDM, e.g. massive neutrinos), relativistic free-streaming erases all small-scale power below supercluster scales, forcing top-down fragmentation, which is ruled out by the abundance of galaxies and quasars at $z > 6$.

![obscos_deck_ch8_s23.png](../../assets/images/obscos_deck_ch8_s23.png)
*Comparison of HDM, WDM, and CDM simulations at high $z$ and today alongside the transfer function $T(k)$: HDM suppresses all small-scale structure exponentially, inconsistent with observed $z > 6$ galaxies and QSOs (Cassata slides, Topic 3, slide 23).*

![obscos_deck_ch8_s32.png](../../assets/images/obscos_deck_ch8_s32.png)
*Evolution of the matter power spectrum $P(k)$ ($n = 1$ at large scales, $n = -3$ at small scales, turnover at $k_{\rm eq}$) and hierarchical bottom-up merging in CDM (Cassata slides, Topic 3, slide 32).*

## what the professor stresses

- the exact meaning of $\delta_c \approx 1.686$: it is the *linearly extrapolated* overdensity at the time true nonlinear collapse finishes, not the physical density ($\Delta_{\rm vir} \approx 178$).
- why HDM is ruled out and why CDM produces hierarchical bottom-up assembly (Topic 3, slides 22-23, 32).
- how $\delta_c$ feeds directly into the [[Press-Schechter formalism]].

## likely oral questions

- *why does $R_{\rm vir} = R_{\rm turn}/2$?* at turnaround kinetic energy is zero ($E = U_{\rm turn} \propto -1/R_{\rm turn}$); at virial equilibrium $2K + U = 0$ so $E = U_{\rm vir}/2 \propto -1/(2R_{\rm vir})$; conserving $E$ forces $R_{\rm vir} = R_{\rm turn}/2$.
- *how do you get the factor $178$ from $5.55$?* shrinking $R$ by $2$ raises the halo density by $2^3 = 8$, while $t_{\rm coll} = 2t_{\rm turn}$ lowers the EdS background density ($\propto t^{-2}$) by $4$; $8 \times 4 \times 5.55 = 177.7$.

## where it goes wrong

- confusing $\delta_c = 1.686$ (linear extrapolation) with the physical density at turnaround ($5.55$) or virialisation ($178$).

## sources

- course notes, Section 8, pp. 8.1-8.32
- Cassata slides, `Origin and evolution of the cosmological structures.pdf`, slides 22-54
- Wikipedia, [Structure formation](https://en.wikipedia.org/wiki/Structure_formation)
- Gunn & Gott 1972, ApJ 176, 1; Bryan & Norman 1998, ApJ 495, 80, [arXiv:astro-ph/9710107](https://arxiv.org/abs/astro-ph/9710107)

## changes 2026-11-29

- enriched from Section 8 notes and Cassata Topic 3 slides, added step-by-step cycloid derivation of $\delta_c$ and $\Delta_{\rm vir}$, embedded slides 23 and 32 (`obscos_deck_ch8_s23.png`, `obscos_deck_ch8_s32.png`), Wikipedia definition, verified Bryan & Norman 1998 arXiv ID, what the professor stresses, and oral questions.

## see also

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Growth factor D(z)]]
- [[Press-Schechter formalism]]
- [[Matter power spectrum and BAO]]
- [[N-body simulations]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Spherical collapse model**. "The spherical collapse model describes the evolution of nearly homogeneous matter in the early Universe into collapsed virialized structures - dark matter halos. This model assumes that halos are spherical and dominated by gravity which leads to an analytical solution for several of the halos' properties such as density and radius over time." ([Wikipedia](https://en.wikipedia.org/wiki/Spherical_collapse_model))
- **The Excursion Set Theory of Halo Mass Functions, Halo Clustering, and Halo Growth**. "I review the excursion set theory (EST) of dark matter halo formation and clustering. I recount the Press-Schechter argument for the mass function of bound objects and review the derivation of the Press-Schechter mass function in EST. The EST formalism is powerful and can be applied to numerous problems. I review the EST of halo bias and the properties of void regions." ([arXiv:astro-ph/0611454](https://arxiv.org/abs/astro-ph/0611454))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Growth factor D(z)]]
- [[Jeans analysis in expanding universe]]
- [[Linear evolution of perturbations in expanding universe]]
- [[Linear vs nonlinear regime]]
- [[N-body simulations]]
- [[Perturbations in an expanding universe]]
- [[Press-Schechter formalism]]
- [[Press-Schechter halo mass function]]
- [[Protocluster detection techniques]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Cosmology_MOC]]
