---
layout: "default"
title: "Rejection sampling efficiency and the curse of dimensionality"
---
# Rejection sampling efficiency and the curse of dimensionality

Rejection sampling is the generic way to draw from any density we can evaluate ([[Rejection sampling]]). Prof. Liguori recalled it as the first candidate for sampling a posterior, then showed why it dies in many dimensions. Its acceptance rate is a volume ratio, and volume ratios collapse exponentially with dimension.

## The method in one dimension (as recalled in class)

Target $f(x)$. Take a uniform density $g(x)$ normalised on the interval and a constant $M$ such that $M g(x) \geq f(x)$ everywhere, touching it at the maximum.
1. Draw $x \sim g$, the abscissa.
2. Draw $u \sim U(0, 1)$ and set $y = u\,M g(x)$, so $0 \leq y \leq M g(x)$.
3. If $y \leq f(x)$ accept $x$, otherwise reject. Each trial is independent of the previous one.

The histogram of the accepted $x$ follows $f$.

## Acceptance rate

The fraction of accepted trials is the area under $f$ divided by the area under the envelope,

$$\eta = \frac{\int f(x)\,dx}{\int M g(x)\,dx}.$$

To get $N_{\rm acc}$ useful points you need $N_{\rm acc}/\eta$ trials. With $\eta = 0.5$, 10,000 points cost 20,000 draws. With $\eta = 0.1$, 100,000.

## In $d$ dimensions

The ratio becomes a volume under $f$ over the volume of the enclosing hyperbox, and it falls exponentially with $d$. His picture is a circle in a square, then a sphere in a cube, and so on. For a ball of radius $r$ inside the cube of side $2r$,

$$\frac{V_{\rm ball}}{V_{\rm cube}} = \frac{\pi^{d/2}}{2^d\,\Gamma\!\left(\frac d2 + 1\right)}.$$

| $d$ | $V_{\rm ball}/V_{\rm cube}$ |
| :-- | :-- |
| 1 | 1 |
| 2 | 0.785 |
| 3 | 0.524 |
| 5 | 0.164 |
| 10 | $2.49 \times 10^{-3}$ |
| 20 | $2.46 \times 10^{-8}$ |
| 50 | $1.54 \times 10^{-28}$ |
| 100 | $1.87 \times 10^{-70}$ |

(Values computed with `math.gamma` in Python, 2026-10-19.)

A peaked posterior fills even less of its box than a ball does. With hundreds or thousands of parameters, which is common, the number of trials needed for 10,000 accepted points becomes astronomical. In 20 dimensions, 10,000 points under a ball would already need about $4 \times 10^{11}$ trials. Another way to see it is that the corner $(1, 1, \dots, 1)$ sits at distance $\sqrt d$ from the centre, so almost all the volume of a high dimensional cube lies in its corners, far from the peak.

This is the **curse of dimensionality**. It "will curse us in many ways during the course".

## The lesson he drew

The method is formally correct but numerically useless in high dimension, and low dimensional problems would not need Monte Carlo at all. The failure points to the fix. The trials are independent, so an accepted point in a high posterior region tells the next trial nothing. Making the next trial depend on the last one is the idea of the Markov chain ([[From independent draws to a Markov chain, the idea behind MCMC]]).

## Wikipedia definitions

- **Curse of dimensionality**. Phenomena that arise in high dimensional spaces, where volume grows so fast that the available data or samples become sparse. ([Wikipedia](https://en.wikipedia.org/wiki/Curse_of_dimensionality))
- **Volume of an n-ball**. $V_n(R) = \pi^{n/2}R^n/\Gamma(n/2 + 1)$, which tends to zero relative to the enclosing cube as $n$ grows. ([Wikipedia](https://en.wikipedia.org/wiki/Volume_of_an_n-ball))

> Definitions are paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Rejection sampling]]
- [[Monte Carlo integration and cursed dimensions]]
- [[Posterior averages as Monte Carlo sample means]]
- [[Box-Muller transform for Gaussian random numbers]]
- Source lecture note 2026-10-19 - Astro-Statistics and Cosmology (part 2, 15:30 to 25:30)
- **Verify**. The table, the $4 \times 10^{11}$ estimate and the corner-distance remark are my own. In class he said the ratio goes down "exponentially" and mentioned a gamma function. The transcript's "$e$ to the 1,000" and "$10^{35}$ generations" are illustrative figures from a noisy recording, not checked.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 93 to 98 and notes_liguori_astrostatistics.pdf, Chapter 4
