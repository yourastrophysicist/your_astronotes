---
title: "Bayes theorem and recursive belief updating"
type: zettel
created: 2026-09-28
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
  - bayesian
---

# Bayes theorem and recursive belief updating

> *Bayes' theorem is the formal mathematical rule governing how degrees of belief (plausibility) are systematically updated when confronted with new observational evidence.*

---

## Core Physical Intuition

In physical sciences, we routinely confront inductive problems: given noisy data $D$ acquired by a telescope or detector, what degree of belief should be assigned to a theoretical physical hypothesis $H$ or parameter vector $\theta$?

Classical frequentist statistics defines probability as the long-run frequency of outcomes across hypothetical infinite repetitions of an identical experiment ($P = \lim_{N \to \infty} n / N$). In cosmology and astronomy, where the observer has access to only a single unique realization of the observable universe, frequentist repetitions are physically impossible.

Under the Bayesian interpretation established by Richard T. Cox (1946) and E. T. Jaynes (2003), probability represents an extension of formal logic under conditions of incomplete knowledge. Probability is a real number $0 \le P \le 1$ representing the degree of plausible belief in a proposition given background information $I$.

---

## Mathematical Derivation from Boolean Conjunction

Let $H$ denote a physical hypothesis, and let $D$ denote an observed dataset. Both propositions depend on background information and assumptions $I$.

By the Boolean commutativity of logical conjunction:

$$(H \wedge D) \equiv (D \wedge H)$$

Applying the product rule of probability to both sides:

$$P(H, D \mid I) = P(H \mid D, I) P(D \mid I)$$

$$P(D, H \mid I) = P(D \mid H, I) P(H \mid I)$$

Equating the two expressions and solving for the conditional posterior probability $P(H \mid D, I)$:

$$P(H \mid D, I) = \frac{P(D \mid H, I) P(H \mid I)}{P(D \mid I)}$$

---

## The Four Components of Bayesian Inference

$$\underbrace{P(\theta \mid D, I)}_{\text{Posterior}} = \frac{\overbrace{P(D \mid \theta, I)}^{\text{Likelihood}} \overbrace{P(\theta \mid I)}^{\text{Prior}}}{\underbrace{P(D \mid I)}_{\text{Evidence (Marginal Likelihood)}}}$$

1. **Prior Probability $P(\theta \mid I)$**: Represents the state of knowledge or degree of plausibility assigned to parameters $\theta$ prior to incorporating the new data $D$.
2. **Likelihood Function $\mathcal{L}(\theta) \equiv P(D \mid \theta, I)$**: Evaluates the probability of observing the specific data realization $D$ under the forward generative physical model parameterized by $\theta$.
3. **Marginal Likelihood (Bayesian Evidence) $\mathcal{Z} \equiv P(D \mid I)$**: The multidimensional normalising constant ensuring $\int P(\theta \mid D, I) d\theta = 1$:

   $$\mathcal{Z} = \int_{\Omega_\theta} P(D \mid \theta, I) P(\theta \mid I) d^N\theta$$

4. **Posterior Probability $P(\theta \mid D, I)$**: The complete updated probability density function over parameters $\theta$, synthesizing prior information with the empirical data.

---

## The Recursive Updating Property

A vital property of Bayesian inference is recursive learning across sequential datasets:

Suppose an astronomer observes dataset $D_1$. The posterior becomes:

$$P(\theta \mid D_1, I) \propto P(D_1 \mid \theta, I) P(\theta \mid I)$$

When a second, independent dataset $D_2$ is observed (for example, combining Planck CMB observations with Dark Energy Survey galaxy clustering):

$$P(\theta \mid D_1, D_2, I) = \frac{P(D_2 \mid \theta, D_1, I) P(\theta \mid D_1, I)}{P(D_2 \mid D_1, I)}$$

Assuming data conditional independence $P(D_2 \mid \theta, D_1, I) = P(D_2 \mid \theta, I)$:

$$P(\theta \mid D_1, D_2, I) \propto P(D_2 \mid \theta, I) \times \left[ P(D_1 \mid \theta, I) P(\theta \mid I) \right]$$

Thus, **today's posterior is tomorrow's prior**. The order in which independent datasets are processed is commutative and irrelevant to the final state of knowledge, satisfying Cox's Third Desideratum of consistency.

### Worked example, the fake coin (Computational Astrophysics, 26 Nov 2026)
One fair coin and one two-headed coin, picked at random. After one head $P(\text{fair}\mid H) = \frac{\frac12\cdot\frac12}{\frac12\cdot\frac12+1\cdot\frac12} = \frac13$. A second head, using $\frac13$ as the new prior, gives $\frac{\frac12\cdot\frac13}{\frac12\cdot\frac13+1\cdot\frac23} = \frac15$, the same as treating $HH$ in one go (SL17, SL19, lecture note). Continuous version, [[Beta prior conjugate to the binomial, pseudo-counts, posterior mean and posterior predictive]].

---

## Connections & Zettel Links

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Master Lecture Reference**: [[01_Plausible_Reasoning_Cox_Theorem_and_Bayesian_Foundations]]
- **Related Zettels**:
  - [[Cox theorem and probability as extended logic]]
  - [[Maximum likelihood versus maximum a posteriori estimation]]
  - [[Frequentist confidence intervals versus Bayesian credible regions]]
  - [[Bernstein-von Mises theorem and Bayesian asymptotics]]
  - [[Bayesian evidence and model selection]]
