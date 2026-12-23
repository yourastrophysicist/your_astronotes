---
layout: "default"
title: "Prior volume shrinkage in nested sampling and the maximum of N uniform variables"
---
# Prior volume shrinkage in nested sampling and the maximum of N uniform variables

Nested sampling computes the evidence as a one-dimensional sum over prior volumes enclosed by likelihood contours. The volumes are never measured, they are assigned statistically, and the rule for that assignment rests on the distribution of the largest of $N$ uniform random numbers.

## Prior volume and the evidence sum

For a likelihood $\mathcal{L}(\vec x \mid \theta)$ and a threshold $\mathcal{L}^\ast$, the prior volume of the region above the threshold is

$$X(\mathcal{L}^*) = \int \pi(\theta)\ \mathbb{1}\!\left(\mathcal{L}(\theta) > \mathcal{L}^*\right) d\theta, \qquad X_0 = 1 \ \text{(total prior volume)}.$$

With a sequence of thresholds $\mathcal{L}^\ast_1 < \mathcal{L}^\ast_2 < \dots$ and volumes $X_1 > X_2 > \dots$ the evidence is approximated by

$$\int \mathcal{L}(\vec x \mid \theta)\, \pi(\theta)\, d\theta \simeq \sum_{i=1}^{n} \mathcal{L}^*_i\, (X_{i-1} - X_i).$$

Higher likelihood contours enclose smaller prior volumes, so $\mathcal{L}(X)$ is a decreasing curve and the sum is the area under it.

## How the points are sampled

1. Draw $N$ initial points from the prior $\pi(\theta)$.
2. Find the point with the lowest likelihood, save it, and discard it from the set.
3. Draw a new point from the prior with the constraint $\mathcal{L}(\theta) > \mathcal{L}_0$, where $\mathcal{L}_0$ is the likelihood of the point just saved (the last iso-contour).
4. Iterate.

The technique used to draw the constrained point is what defines the specific algorithm (PolyChord, MultiNest and others).

## How the volume is assigned

If the previous volume was $X_{i-1}$, the $N$ points are spread uniformly in prior volume over $[0, X_{i-1}]$, and the one being removed has the largest volume. On average

$$\frac{X_i}{X_{i-1}} = t, \qquad t = \frac{N}{N+1},$$

the expectation value of the largest of $N$ random samples from $[0, 1]$. More precisely $X_i = t_i X_{i-1}$ with

$$\mathrm{Prob}(t_i) = N\, t_i^{\,N-1}.$$

The volume therefore shrinks exponentially as the sampling proceeds, roughly as $X_i \approx \left(\frac{N}{N+1}\right)^{i} \approx e^{-i/N}$, and it becomes harder and harder to find new points that satisfy $\mathcal{L} > \mathcal{L}_0$.

## Proof that $t = N/(N+1)$

Take $N$ independent variables $x_1, \dots, x_N$, each uniform on $[0, 1]$, and let $y = \max\\{x_1, \dots, x_N\\}$.

- By independence the cumulative distribution of the maximum factorises.

  $$\mathrm{Prob}(y \leq Y) = \mathrm{Prob}(x_1 \leq Y, \dots, x_N \leq Y) = \prod_{i=1}^{N} \mathrm{Prob}(x_i \leq Y)$$

- The cumulative distribution of one uniform variable is $F(Y) = \mathrm{Prob}(x \leq Y) = Y$, the same for every $x_i$. Hence

  $$\mathrm{Prob}(y \leq Y) = [F(Y)]^{N} = Y^{N}.$$

- The density follows by differentiating.

  $$p(Y) = N\, Y^{N-1}$$

- The mean is

  $$\langle y \rangle = \int_0^1 Y \left(N Y^{N-1}\right) dY = \frac{N}{N+1}.$$

## Class version (2026-12-02)

Taught in the second hour of 2 Dec, in Liguori's order. Prior volume of a contour with the indicator, $X(0) = 1$ and $X(\mathcal L_{\max}) = 0$, the sum as a discretised Lebesgue integral, then the live and dead point loop. The argument for the volumes was given in words. Prior draws are uniform in prior volume (the change of variables $dX = \pi\,d\theta$), so the $n$ live points are uniform on $[0, X_{i-1}]$, the dead point is the one with the largest $X$, and $X_i/X_{i-1}$ is the maximum of $n$ uniforms, $t = n/(n+1)$ "on average, not exactly". In practice the volume is never computed, it is replaced by $X_i = t\,X_{i-1}$ from $X_0 = 1$. He said the fluctuations scale as $1/\sqrt n$ in the number of live points. **The proof above was promised for the next lecture**, not given yet. See [[Nested sampling as Lebesgue integration, the evidence as a one dimensional integral over prior volume]] and [[Live and dead points in nested sampling, the constrained prior draw and its falling acceptance]].

Note on the error (context I added). $\langle\ln t\rangle = -1/n$ with standard deviation $1/n$, so $\ln X_i = -i/n \pm \sqrt i/n$, and the error on $\ln\mathcal Z$ is about $\sqrt{H/n}$ with $H$ the prior to posterior information (Skilling 2006).

## Class version (2026-12-09)

The proof above was given in class on 9 Dec, in the same order (CDF of the maximum by independence, ^N$, density ^{N-1}$, mean /(N+1)$). For step $, the volumes are uniform on $[0, X_{i-1}]$ and rescaling by {i-1}$ brings back the step 1 problem, so the same mean holds at every step.

Before it, Liguori proved formally that $ is uniform, since the importance sampling argument "is unconvincing". With  = \mathcal L(\theta)$, $\theta \sim \pi$,

$$p(l)\,dl = \pi(\theta)\,d\theta, \qquad X(l) = \int_l^\infty p(l')\,dl', \qquad \frac{dX}{dl} = -p(l) \quad\Longrightarrow\quad p(X) = \frac{p(l)}{|dX/dl|} = 1 .$$

This is the probability integral transform, and it needs no likelihood plateaus. See 9 Dec note, sections 2 and 4.

## Exam points

- The volume is assigned probabilistically, it is never integrated. That is what reduces a multi-dimensional integral to a one-dimensional sum.
- The discarded point is the one with the lowest likelihood, which is the one with the largest prior volume.
- More live points $N$ means slower shrinkage per step and a finer sum, so better accuracy at higher cost.

## Comp Astro angle (2026-12-14)

- Zingales (2026-12-14 Comp Astro L13, SL57–SL74) motivates the $\mathrm{Beta}(K, 1)$ rule by equivalence: one run with $K$ live points equals $K$ independent single-live-point runs ("strands") merged in likelihood order.
- When recycling the final $K$ live points at termination (SL82–SL85) or leaving a high-$K$ region in Dynamic Nested Sampling (SL136–SL138), exponential $\mathrm{Beta}(K,1)$ shrinkage transitions to **uniform shrinkage** $\frac{K-j+1}{K-j+2}$. See [[Nested sampling stopping criteria and recycling the final live points, exponential versus uniform shrinkage]].

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Computational_Astrophysics_MOC]]
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Nested sampling stopping criteria and recycling the final live points, exponential versus uniform shrinkage]]
- [[Nested sampling uncertainties, KL divergence error scaling and single-run strand bootstrapping]]
- 2026-12-14 Comp Astro L13
- [[Bayesian evidence and model selection]]
- [[Thermodynamic integration and simulated annealing for the Bayesian evidence]]
- [[Speagle_2020_dynesty_Nested_Sampling\|Speagle (2020), dynesty]]
- Source pages handwritten notes (2023 version) pp. 175 to 178
- **Verify**. Written from the handwritten notes only, this part of the course has not been taught yet in 2026/2027. The approximation $X_i \approx e^{-i/N}$ is added here and is not written in the notes. The notes use $n$ and $N$ for the number of points interchangeably.
- **Answered 2026-12-02**. Now taught in class, see the class version above.
- **Answered 2026-12-09**. The proof of $t = n/(n+1)$ and the uniformity of $X$ were given in class.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 175
