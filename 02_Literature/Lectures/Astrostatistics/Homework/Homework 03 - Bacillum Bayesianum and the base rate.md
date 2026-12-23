---
title: "Homework 03 - Bacillum Bayesianum and the base rate"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 3
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - bayes-theorem
  - base-rate
  - master-year-2
---

# Homework 03 - Bacillum Bayesianum and the base rate


> [!abstract] Problem 3 of homework_astrostatistics.pdf
> You are tested for a dangerous disease named "Bacillum Bayesianum" (BB). You test positive to BB. You know that the general incidence of BB in the population is 1%. Moreover, you know that your test has a false negative probability of 5% (false negative: you have BB but the test scores negative), and a false positive rate also of 5% (false positive: you do not have BB, but the test scores positive). What is the probability that you have actually contracted BB?

> [!tldr] Answer
> $P(\text{BB} \mid +) = 19/118 \approx 0.161$. A 95% accurate test cannot beat a 1% base rate in one go, because the healthy group is 99 times larger and supplies five false positives for every true one.

**No code needed**, the problem is exact arithmetic. Write-up in submission/homework_01-03.pdf.
**Lectures behind it** 2026-09-28 (Bayes theorem, the role of prior and evidence) and 2026-09-30 (marginalisation over exclusive and exhaustive states).
**Master notes** [[01_Plausible_Reasoning_Cox_Theorem_and_Bayesian_Foundations]].
**Zettels** [[Bayes theorem and recursive belief updating]], [[Marginalization and nuisance parameters]].

---

## 1. Propositions and data


- $D$, you have BB. $\bar D$, you do not. $+$ and $-$, the test result.
- **Prior (base rate).** $P(D \mid I) = \pi = 0.01$, $P(\bar D \mid I) = 0.99$.
- **False negative rate.** $P(- \mid D) = 0.05$, so the sensitivity is $P(+ \mid D) = 1 - 0.05 = 0.95$ (sum rule, $+$ and $-$ are exclusive and exhaustive).
- **False positive rate.** $P(+ \mid \bar D) = 0.05$.

**Assumption (P).** You are a random member of the population, so the population incidence is your prior. Section 5 discusses when that fails.

## 2. Bayes theorem


The evidence follows from the sum rule over the partition $\\{D, \bar D\\}$,

$$P(+) = P(+ \mid D)\,\pi + P(+ \mid \bar D)\,(1 - \pi) = 0.95 \times 0.01 + 0.05 \times 0.99 = 0.0095 + 0.0495 = 0.059 .$$

Then

$$P(D \mid +) = \frac{P(+ \mid D)\,\pi}{P(+)} = \frac{0.0095}{0.059} = \frac{95}{590} = \boxed{\frac{19}{118} \approx 0.161} .$$

## 3. The general formula and its structure


With sensitivity $s = P(+ \mid D)$ and false positive rate $f = P(+ \mid \bar D)$, the odds form gives

$$\frac{P(D \mid +)}{P(\bar D \mid +)} = \frac{\pi}{1 - \pi}\cdot\frac{s}{f} = \frac{1}{99}\cdot 19 = \frac{19}{99}, \qquad P(D \mid +) = \frac{19}{19 + 99} = \frac{19}{118} .$$

The positive result multiplies the odds by the likelihood ratio $s/f = 19$. That is a strong test, but the prior odds are $1/99$, so the posterior odds stay below one. A positive result makes the disease more likely than not only if

$$\frac{\pi}{1 - \pi}\cdot\frac{s}{f} > 1 \iff \pi > \frac{f}{s + f} = \frac{0.05}{1.00} = 5\% .$$

## 4. Why so low, in counts


Test 10 000 people. 100 have BB and 95 of them test positive. 9900 do not, and 5% of those, 495, also test positive. Of the $95 + 495 = 590$ positives only 95 are ill, and $95/590 = 0.161$. Thinking in counts is the quickest way to make this convincing at the oral.

## 5. Two extensions


**A second, independent positive test.** Today's posterior is tomorrow's prior, and the odds are multiplied by 19 again,

$$O(D \mid +, +) = \frac{1}{99}\cdot 19^2 = \frac{361}{99}, \qquad P(D \mid +, +) = \frac{361}{460} \approx 0.785 .$$

This is why a positive screening is followed by a confirmation test. It only works if the two tests fail independently given the disease status. Repeating the same test on the same sample may not satisfy that.

**When assumption (P) fails.** If you were tested because you have symptoms, the relevant population is "people with these symptoms", whose incidence is higher than 1%. The likelihoods $s, f$ belong to the test, the prior belongs to you, and the prior is the part people forget.

## 6. Exam traps


- $P(+ \mid D) = 0.95$ is not $P(D \mid +)$. Confusing them is the base rate fallacy.
- The evidence $P(+)$ must include the false positive term $P(+ \mid \bar D)P(\bar D)$, which here is the larger one.
- The prior here is not a matter of taste, it is a measured frequency, valid under assumption (P).

## Related


- Previous [[Homework 02 - Two politicians and sequential testimony]], next [[Homework 04 - Characteristic function of the multivariate Gaussian]]