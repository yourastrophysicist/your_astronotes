---
title: "HDI and ROPE, deciding whether a coin is fair from its posterior"
type: zettel
created: 2026-11-26
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - bayesian
---

# HDI and ROPE, deciding whether a coin is fair from its posterior

> *Draw the 95% highest density interval of the posterior and the region you would call "the same as the null". Only when the two do not overlap, or the HDI sits fully inside, can you decide.*

## The two intervals (slide 35)
- **HDI**, the highest posterior density interval, is the shortest interval holding 95% of the posterior. Every point inside has higher density than every point outside.
- **ROPE**, the region of practical equivalence, is a band around the null value that counts as "equal for practical purposes". For a fair coin the slide takes $[0.45, 0.55]$. Reference on the slide, Makowski et al. 2019, bayestestR ([JOSS 10.21105/joss.01541](https://joss.theoj.org/papers/10.21105/joss.01541)).

## Decision rule (Kruschke's, my addition)
| HDI against ROPE | decision |
| :--- | :--- |
| HDI fully outside ROPE | reject the null |
| HDI fully inside ROPE | accept the null for practical purposes |
| they overlap | undecided, collect more data |

## The coin of the lecture
80 heads in 200 flips, flat prior, posterior Beta(81, 121). 95% HDI $(0.33, 0.47)$ on the slide, my check gives $(0.334, 0.469)$. The upper end crosses 0.45, so the HDI overlaps the ROPE and the slide concludes "we cannot reject the null hypothesis, we need more samples".

> [!warning] Same data, different verdicts (my check)
> A frequentist binomial test of $p=0.5$ on the same 80 out of 200 gives a p-value of 0.0057, and $\chi^2 = 8.0$ on 1 degree of freedom gives 0.0047 (slide 43 names both tests but gives no numbers). The Bayes factor with a flat alternative is 4.85, moderate (slide 41). The ROPE rule is the most cautious of the three because it asks whether $p$ is far enough from 0.5 to matter, not only whether it is different.

## Related
- [[Beta prior conjugate to the binomial, pseudo-counts, posterior mean and posterior predictive]]
- [[Bayes factor for a fair coin against a Beta alternative, the beta-binomial marginal likelihood]]
- [[Frequentist confidence intervals versus Bayesian credible regions]]
- Lecture, 2026-11-26, slide SL35

![comp 2026-11-26 p35 hdi rope](../../assets/images/comp_2026-11-26_p35_hdi_rope.png)
*Posteriors after 200 flips with 80 heads under the three priors* (SL35)
