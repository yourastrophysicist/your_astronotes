---
title: "Homework 02 - Two politicians and sequential testimony"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 2
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - bayes-theorem
  - master-year-2
---

# Homework 02 - Two politicians and sequential testimony


> [!abstract] Problem 2 of homework_astrostatistics.pdf
> Politician A makes a statement about some issue you knew nothing about before. Let's call such proposition $S$ and assume your starting prior on $S$ is uniform with 0.5 probability of $S$ being either true or false. Update your probability of $S$ being true, knowing that you trust Mr. A to tell the truth with probability $\text{prob}(A_T) = 4/5$. At this point Mr B, another politician, declares that he agrees with Mr A on $S$ being true. You trust Mr. B much less, and believe that the probability of him to lie is $\text{prob}(B_T) = 3/4$. What is your final degree of belief in proposition $S$?

> [!tldr] Answer
> After A, $P(S) = 4/5$. After B, $P(S) = 4/7 \approx 0.57$. B lies three times out of four, so "B says $S$" is evidence **against** $S$, likelihood ratio $1/3$. If the sheet's symbol $B_T$ is read literally as "B tells the truth with probability 3/4", the answer is $12/13 \approx 0.92$ instead.

> [!warning] the sheet is ambiguous
> It writes "the probability of him to lie is $\text{prob}(B_T) = 3/4$". The words say lie, the subscript says truth. This note follows the words, since they also fit "you trust Mr. B much less". The other reading is solved in section 5.

**No code needed**, the problem is exact arithmetic. Write-up in submission/homework_01-03.pdf.
**Lectures behind it** 2026-09-28 (product and sum rules, Bayes theorem, today's posterior is tomorrow's prior).
**Master notes** [[01_Plausible_Reasoning_Cox_Theorem_and_Bayesian_Foundations]].
**Zettels** [[Bayes theorem and recursive belief updating]], [[Cox theorem and probability as extended logic]], [[Marginalization and nuisance parameters]].

---

## 1. Propositions and assumptions


- $S$, the proposition is true. $\bar S$, it is false. Prior $P(S \mid I) = P(\bar S \mid I) = 1/2$.
- $a$, "A asserts $S$". $b$, "B asserts $S$".
- $A_T$, "A tells the truth in this statement". Likewise $B_T$.

Assumptions (all are needed, and the answer changes if any is dropped).

- **(R) Reliability does not depend on the fact.** $P(A_T \mid S, I) = P(A_T \mid \bar S, I) = r_A = 4/5$, and $P(B_T \mid S, I) = P(B_T \mid \bar S, I) = r_B = 1/4$. A is not more honest about true statements than about false ones.
- **(T) A truthful speaker asserts what is true, a liar asserts the opposite.** Given $S$, $a$ happens exactly when $A_T$ happens. Given $\bar S$, $a$ happens exactly when A lies.
- **(CI) Independent witnesses.** Given the truth value of $S$, B's statement does not depend on A's, $P(b \mid S, a) = P(b \mid S)$ and $P(b \mid \bar S, a) = P(b \mid \bar S)$. B is not copying A.

## 2. Likelihoods from the sum rule


Marginalise over whether A is truthful, using (T) to evaluate each term,

$$P(a \mid S) = P(a \mid S, A_T)P(A_T \mid S) + P(a \mid S, \bar A_T)P(\bar A_T \mid S) = 1 \cdot r_A + 0 \cdot (1 - r_A) = r_A = \tfrac45,$$

$$P(a \mid \bar S) = 0 \cdot r_A + 1 \cdot (1 - r_A) = \tfrac15 .$$

In the same way $P(b \mid S) = r_B = \tfrac14$ and $P(b \mid \bar S) = 1 - r_B = \tfrac34$.

## 3. The two updates


**A speaks.** Bayes theorem, with the evidence written by the sum rule over the exclusive and exhaustive pair $\\{S, \bar S\\}$,

$$P(S \mid a) = \frac{P(a \mid S)P(S)}{P(a \mid S)P(S) + P(a \mid \bar S)P(\bar S)} = \frac{\tfrac45 \cdot \tfrac12}{\tfrac45 \cdot \tfrac12 + \tfrac15 \cdot \tfrac12} = \frac45 .$$

With a 50/50 prior the posterior equals A's reliability.

**B speaks.** By Bayes theorem conditioned on $a$, then (CI),

$$P(S \mid a, b) = \frac{P(b \mid S, a)P(S \mid a)}{P(b \mid S, a)P(S \mid a) + P(b \mid \bar S, a)P(\bar S \mid a)} = \frac{\tfrac14 \cdot \tfrac45}{\tfrac14 \cdot \tfrac45 + \tfrac34 \cdot \tfrac15} = \frac{4/20}{7/20} = \frac47 \approx 0.571 .$$

$$\boxed{P(S \mid a, b, I) = \frac47}$$

## 4. The same result in odds form, and why order does not matter


Write $O(S \mid \cdot) = P(S \mid \cdot)/P(\bar S \mid \cdot)$. Dividing Bayes theorem for $S$ by Bayes theorem for $\bar S$ cancels the evidence,

$$O(S \mid a, b) = O(S)\,\frac{P(a, b \mid S)}{P(a, b \mid \bar S)} \overset{\rm (CI)}{=} O(S)\,\underbrace{\frac{P(a \mid S)}{P(a \mid \bar S)}}_{\Lambda_A}\,\underbrace{\frac{P(b \mid S)}{P(b \mid \bar S)}}_{\Lambda_B} .$$

With $\Lambda_A = r_A/(1-r_A) = 4$ and $\Lambda_B = r_B/(1-r_B) = 1/3$,

$$O(S \mid a, b) = 1 \times 4 \times \tfrac13 = \tfrac43 \quad\Longrightarrow\quad P(S \mid a, b) = \frac{O}{1 + O} = \frac{4/3}{7/3} = \frac47 .$$

The product of likelihood ratios is commutative, so hearing B first and A second gives the same $4/7$, and so does one batch update with $P(a, b \mid S)$.

**What each witness is worth.** A witness of reliability $r$ multiplies the odds by $r/(1-r)$. So
- $r > 1/2$, the statement supports $S$,
- $r = 1/2$, ratio 1, the statement carries no information,
- $r < 1/2$, the statement supports $\bar S$. A consistent liar is informative, only in reverse.

## 5. The other reading, B truthful with probability 3/4


Then $\Lambda_B = 3$ and

$$O(S \mid a, b) = 1 \times 4 \times 3 = 12 \quad\Longrightarrow\quad P(S \mid a, b) = \frac{12}{13} \approx 0.923 .$$

Worth stating at the oral, since the conclusion flips direction on that one number. Agreement from a mostly honest witness raises the belief from 0.80 to 0.92, agreement from a mostly dishonest one lowers it to 0.57.

## 6. What if B is not independent?


If B simply repeats whatever A says, then $P(b \mid S, a) = P(b \mid \bar S, a) = 1$, $\Lambda_B = 1$, and the belief stays at $4/5$. Assumption (CI) is therefore not a technicality. Correlated testimony is the same mistake as counting one measurement twice.

## 7. Exam traps


- Agreement is not automatically support. What matters is the likelihood ratio of the new statement, not its content.
- Do not add or average reliabilities. Independent pieces of evidence combine by **multiplying** likelihood ratios.
- Say out loud the three assumptions (R), (T), (CI), and point to which line of the derivation uses each.

## Related


- Previous [[Homework 01 - Coin toss posterior with a uniform and a Gaussian prior]], next [[Homework 03 - Bacillum Bayesianum and the base rate]]