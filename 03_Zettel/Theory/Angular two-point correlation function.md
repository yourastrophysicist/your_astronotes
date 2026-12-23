---
layout: "default"
title: "Angular two-point correlation function"
---
the **angular two-point correlation function** $w(\theta)$ is the excess probability, over a random distribution, of finding two sources separated by an angle $\theta$ on the sky. it needs only sky positions, no distances, which is why it was the first quantitative LSS statistic.

## definition

Wikipedia gives only the general idea: "In astronomy, a correlation function describes the distribution of objects (often stars or galaxies) in the universe." ([Correlation function (astronomy)](https://en.wikipedia.org/wiki/Correlation_function_(astronomy))).

the professor's definition (notes [1.3], p. 1.6; slide 9): the joint probability of a source in the solid-angle element $d\Omega_1$ and another in $d\Omega_2$ at angular separation $\theta_{12}$ is

$$\boxed{\,\delta^2 P = n_\Omega^2\,[1 + w(\theta_{12})]\,d\Omega_1\,d\Omega_2\,} \qquad [1.3]$$

with $n_\Omega$ the mean surface density of sources per unit solid angle. $w = 0$ for a random distribution, $w > 0$ for clustering, $w < 0$ for anti-clustering. it is the projection of the spatial $\xi(r)$ ([[Spatial two-point correlation function and Landy-Szalay estimator]]) along the line of sight.

## the estimators

procedure (notes §1.1.2, p. 1.8): take a flux-limited sample of $N$ galaxies, compute all $N(N-1)/2$ angular separations, bin them, and compare with a random catalogue drawn over the same area. with $n_{DD}$, $n_{RR}$, $n_{DR}$ the normalised pair counts in the bin $\theta$:

$$w(\theta) = \frac{n_{DD}}{n_{RR}} - 1 \qquad [1.5]$$

$$w(\theta) = \frac{n_{DD}}{n_{DR}} - 1 \qquad \text{(more robust at the survey border)}$$

$$w(\theta) = \frac{n_{DD} - 2n_{DR} + n_{RR}}{n_{RR}} \qquad [1.5b]$$

slide 12 names them: Peebles & Hauser 1974 ($DD/RR - 1$), Hewett 1982, Davis & Peebles 1983 ($DD/DR - 1$), Hamilton 1993 ($DD\cdot RR/DR^2 - 1$), Landy & Szalay 1993 ($[DD - 2DR + RR]/RR$, "the most commonly used", minimal variance and no bias in the limit of vanishing $w$). the normalisations (slide 11) are $\widehat{DD} = DD/[n_d(n_d-1)/2]$, $\widehat{RR} = RR/[n_r(n_r-1)/2]$, $\widehat{DR} = DR/(n_d n_r)$. for large samples they all agree (notes p. 1.9).

## the observed power law

APM galaxies (Maddox et al. 1990), notes [1.6], p. 1.9:

$$\boxed{\,w(\theta) \simeq A\,\theta^{-\delta}, \qquad \theta_{\min} \le \theta \le \theta_{\max}, \quad \delta \simeq 0.7\text{ to }0.8\,} \qquad [1.6]$$

above $\theta_{\max}$ it steepens and must eventually go negative (the integral constraint, see the spatial note). the amplitude $A$ depends on the depth of the sample. the [[Limber equation]] links the slopes: $\delta = \gamma - 1$, so $\delta \simeq 0.8$ means $\gamma \simeq 1.8$.

![obscos deck ch1 s13](../../assets/images/obscos_deck_ch1_s13.png)
*Top: the 3-point estimator $\zeta = n_{DDD}/n_{RRR} - \xi_{12} - \xi_{13} - \xi_{23} - 1$. Bottom: APM angular correlation function (Maddox et al. 1990). (a) 0.5 mag slices, same shape at different amplitudes; (b) all slices rescaled to the Lick depth, collapsing onto one curve with slope $\propto \theta^{-0.8}$ and a steeper $\propto \theta^{-3}$ tail (Rodighiero slides, Chapter 1, slide 13; course notes Fig. 4, p. 1.9).*

## the derivation of the depth scaling [1.7]

assumptions: Euclidean space (low $z$), statistically homogeneous clustering, same comoving density at all distances.

1. **same scale, different angle.** a fixed physical scale $l$ seen at distance $d$ subtends $\theta$; at the reference depth $d_0$ it subtends $\theta' = \theta\,d/d_0$.
2. **count excess pairs.** the excess number of pairs scales with the volume of the sample, $\propto d^3$, and with the solid-angle element of the pair, $\theta^2$:

   $$d^3\,w(\theta,d)\,d\theta^2 = d_0^3\,w_L(\theta',d_0)\,d\theta'^2$$

3. **substitute** $d\theta'^2 = (d/d_0)^2 d\theta^2$:

   $$w(\theta,d) = \left(\frac{d}{d_0}\right)^2 w_L\!\left(\theta\frac{d}{d_0},d_0\right)\left(\frac{d_0}{d}\right)^3$$

4. **collect:**

   $$\boxed{\,w(\theta,d) = \frac{d_0}{d}\,w_L\!\left(\theta\,\frac{d}{d_0},\,d_0\right)\,} \qquad [1.7]$$

check: deeper samples have lower amplitude ($\propto 1/d$) and the curve shifts to smaller angles ($\propto 1/d$). for a power law $w_L = A_0\theta^{-\delta}$, $A(d) = A_0 (d_0/d)^{1+\delta}$ (my check). [1.7] also follows from the [[Limber equation]].

![obscos deck ch1 s14](../../assets/images/obscos_deck_ch1_s14.png)
*The scaling relation [1.7] and the professor's hand sketch: the same length $l$ appears under $\theta$ at $d$ and under $\theta' = \theta d/d_0$ at $d_0$ (Rodighiero slides, Chapter 1, slide 14; course notes p. 1.10).*

## worked numbers

with $\delta = 0.8$, doubling the depth lowers $A$ by $2^{1.8} \approx 3.5$ (my check). this is why the 0.5 mag slices in panel (a) are stacked vertically: fainter slices are deeper and less correlated in projection.

## where it goes wrong

- reading a low $w(\theta)$ as weak clustering. projection dilutes the signal: more unrelated foreground and background pairs at the same angle. compare samples only after rescaling with [1.7] or Limber.
- using [1.5] on a survey with a complicated mask. the edges bias $DD/RR$; the $DR$ term in [1.5b] compensates.
- forgetting the integral constraint: on a finite field $w$ is forced to integrate to zero, so the measured $w$ is biased low at large $\theta$.
- applying [1.7] at high $z$: it assumes Euclidean geometry and no evolution. beyond $z \sim 0.2$ to 0.4 use the cosmological Limber form [1.12].

## what the professor stresses

- the definition [1.3] in parallel with [1.1], and the sign meaning of $w$ (slide 9).
- the estimator list and Landy-Szalay as the standard (slides 11 and 12).
- the APM result: power law with $\delta \simeq 0.7$ to 0.8, "same shape" at all depths, amplitude set by depth (slide 13).
- the scaling with depth for surveys up to $z \sim 0.2$ to 0.4 is "a further proof of the general homogeneity of the Universe on large scales" (notes p. 1.10 to 1.11).

likely oral questions:
1. *define $w(\theta)$ and write an estimator.* [1.3]; Landy-Szalay $(DD - 2DR + RR)/RR$.
2. *why does the amplitude of $w$ drop for fainter samples?* deeper samples project more unrelated pairs: $w \propto (d_0/d)\,w_L(\theta d/d_0)$.
3. *what does the APM slope tell you in 3D?* through Limber, $\gamma = \delta + 1 \simeq 1.8$.

## see also

- [[Large-scale structure of the present-day universe]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Limber equation]]
- [[Higher-order correlation functions]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.1.1 and §1.1.2, p. 1.6 to 1.11 (PDF pages 38 to 43), eqs. [1.3], [1.5], [1.5b], [1.6], [1.7].
- Rodighiero slides, Chapter 1, slides 9, 11 to 14.
- Wikipedia, [Correlation function (astronomy)](https://en.wikipedia.org/wiki/Correlation_function_(astronomy)).
- Maddox S. J., Efstathiou G., Sutherland W. J., Loveday J. 1990, MNRAS 242, 43P (APM; journal reference, pre-arXiv).
- Landy S. D. & Szalay A. S. 1993, ApJ 412, 64 (not on arXiv).
- Peebles P. J. E. & Hauser M. G. 1974, ApJS 28, 19; Davis M. & Peebles P. J. E. 1983, ApJ 267, 465 (the latter cited in the notes, p. 1.16).
