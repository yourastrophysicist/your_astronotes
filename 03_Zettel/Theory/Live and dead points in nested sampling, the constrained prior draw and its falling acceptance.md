---
title: "Live and dead points in nested sampling, the constrained prior draw and its falling acceptance"
type: zettel
created: 2026-12-02
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Live and dead points in nested sampling, the constrained prior draw and its falling acceptance

> *Keep $n$ live points drawn from the prior. Kill the one with the lowest likelihood, replace it with a fresh prior draw that beats it. The killed points are the slices. The catch is that the allowed region shrinks exponentially, so blind rejection from the prior soon stops working.*

---

## The loop

1. Draw $n$ points from the prior, $\theta_i \sim \pi(\theta)$, $i = 1, \dots, n$. These are the **live points**.
2. Evaluate $\mathcal L(\theta_i)$ and sort them.
3. The point with the **lowest** likelihood, $\mathcal L^\ast$, becomes a **dead point**. Save it and remove it, leaving $n - 1$ live points.
4. Draw a new point from the prior with the constraint $\mathcal L_{\rm new} > \mathcal L^\ast$, i.e. inside the contour of the dead point. The live set is back to $n$.
5. Repeat. The sequence of dead points has increasing likelihood by construction and is the slicing of [[Nested sampling as Lebesgue integration, the evidence as a one dimensional integral over prior volume]]. More iterations give finer slices.

The lowest likelihood is the largest enclosed prior volume. Every point is a random prior draw, never placed by choice, which is what lets the volumes be assigned statistically ([[Prior volume shrinkage in nested sampling and the maximum of N uniform variables]]).

## The naive constrained draw

The simplest step 4 is rejection. Draw from the whole prior, keep the point only if $\mathcal L > \mathcal L^\ast$, otherwise draw again. The probability of acceptance is the prior volume still allowed,

$$P_{\rm acc} = X_i \approx e^{-i/n},$$

so the expected number of draws per replacement grows as $e^{i/n}$. The posterior mass typically sits at $X \sim e^{-H}$, with $H$ the information gained from prior to posterior (often tens of nats in cosmology), so blind rejection becomes impossible long before the run ends. Liguori, "an exponentially higher rate of rejection, so I cannot do it at random" (2026-12-02).

## The fix, in outline

Use the live points as a guide to where the allowed region is, and take a small step from one of them instead of drawing blind. Liguori gave three ideas on 9 Dec, without details (9 Dec note, section 5).

- A Metropolis-Hastings walk started from a live point and kept inside the contour, Skilling's original proposal.
- Slice sampling in different directions, as in PolyChord.
- The covariance of the live points defines an ellipsoid, and the next point is drawn using it ("as a Gaussian", in his words).

He left the rest as "a technicality" and promised papers in an uploaded PDF. The standard choices (my summary) are bounding ellipsoids around the live points (MultiNest), slice sampling inside the contour (PolyChord), or short constrained MCMC walks started from a live point (dynesty offers all three). Whatever the method, the new point must still be distributed as the prior restricted to $\mathcal L > \mathcal L^\ast$, or the volume assignment is biased.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]], [[Computational_Astrophysics_MOC]]
- **Source lecture notes** 2026-12-02 Astro-Statistics and Cosmology, Prof. Liguori (Part 2, sections 17, 18 and 20), 2026-12-14 Comp Astro L13
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Constrained prior sampling in nested sampling, MultiNest bounding ellipsoids against PolyChord slice sampling]]
- [[Rejection sampling efficiency and the curse of dimensionality]]
- [[Speagle_2020_dynesty_Nested_Sampling\|Speagle (2020), dynesty]]
