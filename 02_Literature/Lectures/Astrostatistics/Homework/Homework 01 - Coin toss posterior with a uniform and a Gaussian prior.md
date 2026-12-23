---
title: "Homework 01 - Coin toss posterior with a uniform and a Gaussian prior"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 1
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - bayesian-updating
  - priors
  - master-year-2
---

# Homework 01 - Coin toss posterior with a uniform and a Gaussian prior


> [!abstract] Problem 1 of homework_astrostatistics.pdf
> Consider the coin tossing example, discussed in the first lecture. Simulate 1000 tosses of the coin, setting $H = 0.3$. Consider a uniform prior and update the posterior at each toss. Plot the resulting posterior after 1, 50, 100, 300, 700, 1000 tosses. Repeat the simulated experiment by setting a Gaussian prior centered in $H = 0.5$, with standard deviation $\sigma = 0.1$. Do both posteriors converge to a similar distribution in the end? What does that mean? Which posterior converges faster and why?

> [!tldr] Answer in three lines
> Both posteriors end up as the same Gaussian, centred near the true $H = 0.3$ with width $\sqrt{H(1-H)/N} \approx 0.0145$ at $N = 1000$. This is prior wash-out, the log likelihood grows like $N$ and the log prior stays of order one.
> The Gaussian prior gives a narrower posterior early on, since it is worth about $21$ tosses of data. It also pulls the mean toward $0.5$, and that pull fades only like $9.2/\sqrt N$ posterior widths. So the uniform prior reaches the **right** answer faster, because the Gaussian prior is informative but centred on the wrong value.

**Lectures behind it** 2026-09-28 (Bayes theorem, recursive updating), 2026-09-30 (coin toss posterior, MAP, error bar from the second derivative), and 2026-11-18 (location vs scale vs transformation-invariant priors; for a Bernoulli rate $H$ the Jeffreys prior is $J(H) \propto H^{-1/2}(1-H)^{-1/2}$ rather than uniform, though both satisfy (A4) and wash out like $1/\sqrt{N}$).
**Master notes** [[01_Plausible_Reasoning_Cox_Theorem_and_Bayesian_Foundations]], [[02_Parameter_Estimation_Gaussian_Noise_and_Credible_Intervals]], [[10_Prior_Assignment_Transformation_Invariance_and_Maximum_Entropy]].
**Zettels** [[Coin toss binomial posterior and MAP estimate]], [[Bayes theorem and recursive belief updating]], [[Prior wash-out and data domination]], [[Bernstein-von Mises theorem and Bayesian asymptotics]], [[Laplace quadratic approximation of the posterior]], [[Transformation group invariance and Jeffreys prior]].
**Code** `Homework/code/hw01_coin.py` (numpy and matplotlib, seed 42). The problem asks for a simulation, so it is one of the two problems on the sheet that need code. Every number in sections 4 to 6 is printed by that script, or by the numpy check named next to it. Write-up in submission/homework_01-03.pdf.

---

## 1. Model and assumptions


Let $H \in [0,1]$ be the probability of heads and $x_n \in \\{0,1\\}$ the outcome of toss $n$ (1 for heads). The assumptions, stated once so they can be quoted at the oral.

- **(A1) Bernoulli tosses.** $P(x_n \mid H, I) = H^{x_n}(1-H)^{1-x_n}$.
- **(A2) Conditional independence.** Given $H$, the tosses are independent, $P(x_1,\dots,x_N \mid H, I) = \prod_n P(x_n \mid H, I)$.
- **(A3) One fixed $H$.** The coin does not change during the experiment.
- **(A4) Prior support.** The prior density $\pi(H)$ is positive on $(0,1)$, in particular at the true value.

With $k = \sum_{n \le N} x_n$ heads, (A1) and (A2) give the likelihood

$$\mathcal L_N(H) \equiv P(x_1,\dots,x_N \mid H, I) = H^{k}(1-H)^{N-k} . \tag{1.1}$$

It depends on the data only through $(N, k)$, so $k$ is a **sufficient statistic**.

## 2. Updating toss by toss equals one batch update


> [!note] Proposition 1
> Define $p_0 = \pi$ and, for $n \ge 1$,
>
> $$p_n(H) = \frac{P(x_n \mid H)\,p_{n-1}(H)}{\int_0^1 P(x_n \mid H')\,p_{n-1}(H')\,dH'} .$$
>
> Then $p_N(H) = \dfrac{\mathcal L_N(H)\,\pi(H)}{\int_0^1 \mathcal L_N(H')\,\pi(H')\,dH'}$, the posterior from all $N$ tosses at once.

*Proof.* Induction on $N$. For $N = 1$ the two expressions coincide. Suppose $p_{N-1} = \mathcal L_{N-1}\pi / Z_{N-1}$ with $Z_{N-1} = \int \mathcal L_{N-1}\pi$. Then

$$p_N \propto P(x_N \mid H)\,\mathcal L_{N-1}(H)\,\pi(H) = \mathcal L_N(H)\,\pi(H),$$

where the equality is (A2). Both sides are normalised densities on $[0,1]$, so the constant is fixed and the claim holds for $N$. $\square$

So "yesterday's posterior is today's prior" is not an extra principle, it is the product rule plus (A2). A corollary is that the order of the tosses does not matter.

**Numerics.** The script applies the update toss by toss on a grid of 2001 points in $[0,1]$, adds logarithms to avoid underflow, and normalises with the trapezoid rule.

## 3. Uniform prior, the exact posterior


With $\pi(H) = 1$ on $[0,1]$ the posterior is $\mathcal L_N / Z$ with

$$Z = \int_0^1 H^{k}(1-H)^{N-k}\,dH = B(k+1,\, N-k+1) = \frac{k!\,(N-k)!}{(N+1)!}, \tag{3.1}$$

by Euler's Beta integral $B(a,b) = \int_0^1 t^{a-1}(1-t)^{b-1}dt = \Gamma(a)\Gamma(b)/\Gamma(a+b)$. Hence

$$p(H \mid N, k) = \frac{(N+1)!}{k!\,(N-k)!}\,H^{k}(1-H)^{N-k} = \text{Beta}(H;\, k+1,\, N-k+1). \tag{3.2}$$

**Summaries.** For $\text{Beta}(\alpha,\beta)$ the mean is $\alpha/(\alpha+\beta)$ and the variance is $\alpha\beta/[(\alpha+\beta)^2(\alpha+\beta+1)]$. With $\alpha = k+1$ and $\beta = N-k+1$,

$$\hat H_{\rm MAP} = \frac{k}{N}, \qquad \langle H\rangle = \frac{k+1}{N+2}, \qquad \operatorname{Var}(H) = \frac{(k+1)(N-k+1)}{(N+2)^2(N+3)} . \tag{3.3}$$

The MAP follows from $\frac{d}{dH}\ln\mathcal L_N = \frac{k}{H} - \frac{N-k}{1-H} = 0$.

**The lecture's error bar.** With $L(H) = \ln p$, the second derivative at the maximum is

$$L''(\hat H) = -\frac{k}{\hat H^2} - \frac{N-k}{(1-\hat H)^2} = -\frac{N}{\hat H(1-\hat H)},$$

so the quadratic (Laplace) approximation gives $\sigma^2 = -1/L''(\hat H) = \hat H(1-\hat H)/N$. Expanding (3.3) for large $N$ at fixed $k/N$ gives the same leading term, $\operatorname{Var}(H) = \hat H(1-\hat H)/N + \mathcal O(N^{-2})$.

*Check against the script.* At $N = 1000$, $k = 308$, $\langle H\rangle = 309/1002 = 0.3084$ and $\sqrt{0.308 \times 0.692/1000} = 0.0146$. The grid gives $0.3084 \pm 0.0146$.

## 4. Gaussian prior, and why it acts like extra data


The prior is

$$\pi_G(H) \propto \exp\!\left[-\frac{(H - H_0)^2}{2\tau^2}\right]\mathbb 1_{[0,1]}(H), \qquad H_0 = 0.5,\quad \tau = 0.1 .$$

The truncation to $[0,1]$ is required because $H$ is a probability. It removes only the mass beyond $5\tau$ from $H_0$, a fraction $\approx 6\times 10^{-7}$, so nothing visible changes. The posterior $\propto H^k(1-H)^{N-k}e^{-(H-H_0)^2/2\tau^2}$ has no closed form, which is why it is computed on the grid.

**Laplace approximation, to understand the grid result.** For large $N$ the likelihood is close to a Gaussian in $H$ with mean $\hat H = k/N$ and variance $\sigma_N^2 = \hat H(1-\hat H)/N$ (section 3). The product of two Gaussians in the same variable is a Gaussian whose **precisions add** and whose mean is the **precision weighted mean**,

$$e^{-\frac{(H-\hat H)^2}{2\sigma_N^2}}\,e^{-\frac{(H-H_0)^2}{2\tau^2}} \propto e^{-\frac{(H-\bar H)^2}{2s^2}}, \qquad \frac{1}{s^2} = \frac{1}{\sigma_N^2} + \frac{1}{\tau^2}, \qquad \bar H = s^2\left(\frac{\hat H}{\sigma_N^2} + \frac{H_0}{\tau^2}\right). \tag{4.1}$$

*Proof.* Expand both exponents, collect the $H^2$ and $H$ terms, and complete the square ([[Square completion formula for a quadratic form with a linear term]]). The constant left over does not depend on $H$ and goes into the normalisation. $\square$

Two consequences follow from (4.1).

1. **The prior is worth $n_0$ tosses.** The data precision is $N/[\hat H(1-\hat H)]$, so the prior precision $1/\tau^2$ equals the precision of

   $$n_0 = \frac{\hat H(1-\hat H)}{\tau^2} \approx \frac{0.3 \times 0.7}{0.01} = 21 \text{ tosses,}$$

   and the posterior width is $s = \sqrt{\hat H(1-\hat H)/(N + n_0)}$.
2. **The pull toward $H_0$.** The shift of the mean is

   $$\bar H - \hat H = \frac{1/\tau^2}{1/\sigma_N^2 + 1/\tau^2}\,(H_0 - \hat H) = \frac{n_0}{N + n_0}\,(H_0 - \hat H). \tag{4.2}$$

   In units of the uniform prior width $\sigma_N$, for $N \gg n_0$,

   $$\frac{\bar H - \hat H}{\sigma_N} \simeq \frac{(H_0 - \hat H)\sqrt{\hat H(1-\hat H)}}{\tau^2}\,\frac{1}{\sqrt N} \approx \frac{9.2}{\sqrt N} \qquad (\hat H = 0.3). \tag{4.3}$$

   The width advantage decays like $1/N$. The bias, measured in posterior widths, decays only like $1/\sqrt N$.

*Check against the grid.* Laplace numbers from a numpy check of (4.1) and (4.2) run on 2026-10-27, grid numbers from `hw01_coin.py`.

| $N$ | $k$ | Laplace (4.1), $\bar H \pm s$ | grid, Gaussian prior | Laplace pull $(\bar H - \hat H)/\sigma_N$ | grid gap $(\langle H\rangle_G - \langle H\rangle_U)/\sigma_U$ |
| ---: | ---: | :---: | :---: | ---: | ---: |
| 50 | 12 | $0.310 \pm 0.052$ | $0.322 \pm 0.057$ | 1.15 | 1.20 |
| 100 | 29 | $0.326 \pm 0.041$ | $0.330 \pm 0.043$ | 0.79 | 0.80 |
| 300 | 97 | $0.335 \pm 0.026$ | $0.337 \pm 0.026$ | 0.45 | 0.45 |
| 1000 | 308 | $0.312 \pm 0.014$ | $0.312 \pm 0.015$ | 0.27 | 0.27 |

The approximation is rough at $N = 50$, where the likelihood is still skewed, and agrees to the second decimal from $N \approx 100$ on. So (4.1) to (4.3) describe what the simulation does.

## 5. Results of the simulation


![hw01 coin posteriors](../../../../assets/images/hw01_coin_posteriors.png)

| $N$ | heads $k$ | uniform prior, mean $\pm$ sd | Gaussian prior, mean $\pm$ sd | gap $(\langle H\rangle_{\rm G} - \langle H\rangle_{\rm U})/\sigma_{\rm U}$ |
| ---: | ---: | :---: | :---: | ---: |
| 1 | 0 | $0.3333 \pm 0.2357$ | $0.4800 \pm 0.0980$ | 0.62 |
| 50 | 12 | $0.2500 \pm 0.0595$ | $0.3216 \pm 0.0567$ | 1.20 |
| 100 | 29 | $0.2941 \pm 0.0449$ | $0.3300 \pm 0.0431$ | 0.80 |
| 300 | 97 | $0.3245 \pm 0.0269$ | $0.3365 \pm 0.0264$ | 0.45 |
| 700 | 207 | $0.2963 \pm 0.0172$ | $0.3022 \pm 0.0172$ | 0.34 |
| 1000 | 308 | $0.3084 \pm 0.0146$ | $0.3124 \pm 0.0145$ | 0.27 |

![hw01 coin convergence](../../../../assets/images/hw01_coin_convergence.png)

Left, the two posterior means against $N$. Right, the two standard deviations on log axes, with $\sqrt{H(1-H)/N}$ dotted.

After one toss (tails) the uniform posterior is the straight line $p = 2(1-H)$, mean $1/3$, MAP $0$. The Gaussian posterior is the prior tilted slightly to the left, mean $0.48$. Both pictures are worth sketching at the board.

## 6. Answers to the three questions


### 6.1 Do both posteriors converge to a similar distribution?


Yes. At $N = 1000$ they have the same width ($0.0146$ against $0.0145$) and their means differ by $0.004$, a quarter of a posterior width.

The theorem behind it is **Bernstein-von Mises**. Let the tosses be generated with a true value $H_\star \in (0,1)$, and let the prior be continuous and positive at $H_\star$, which is (A4). Then, as $N \to \infty$,

$$\sup_{A}\left|\,P(H \in A \mid x_{1:N}) - \mathcal N\!\left(A;\ \hat H_N,\ \tfrac{1}{N\,I(H_\star)}\right)\right| \xrightarrow{\ P\ } 0, \qquad I(H) = \frac{1}{H(1-H)},$$

where $I$ is the Fisher information of one toss and $\hat H_N = k/N$. Both priors satisfy the hypothesis, so both posteriors approach **the same** Gaussian, and therefore each other, in total variation.

### 6.2 What does it mean?


- **Data dominate.** $\ln p_N(H) = \ln\mathcal L_N(H) + \ln\pi(H) + \text{const}$. The first term is a sum of $N$ terms and grows like $N$, the second does not change. Once $N \gg n_0$ the prior is negligible ([[Prior wash-out and data domination]]).
- **Agreement between analysts.** Two people who start from different reasonable priors end up with the same posterior. The conclusion becomes a property of the data, which answers the usual objection that Bayesian results are subjective.
- **What "reasonable" hides.** (i) The prior must be positive at $H_\star$. If $\pi(H_\star) = 0$ then $p_N(H_\star) = 0$ for every $N$, so no amount of data can recover. A prior uniform on $[0.4, 0.6]$ would converge to a spike at $0.4$, the point of its support closest to $0.3$. (ii) The model must be right. If the tosses were correlated, or $H$ drifted, the posterior would still become narrow, but around the wrong value.

### 6.3 Which converges faster, and why?


"Faster" has two meanings, and each prior wins one.

- **Width.** The Gaussian prior always gives the narrower posterior, $0.098$ against $0.236$ after one toss and $0.0567$ against $0.0595$ after 50. The prior carries information worth $n_0 \approx 21$ tosses, so the width is $\sqrt{H(1-H)/(N + n_0)}$ instead of $\sqrt{H(1-H)/N}$. The advantage disappears once $N \gg 21$.
- **Location.** The Gaussian prior is centred at $0.5$, two prior standard deviations from the true $0.3$. By (4.2) it pulls the mean toward $0.5$, and by (4.3) the pull in posterior widths falls only like $9.2/\sqrt N$. That is $1.2\sigma$ at $N = 50$ and still $0.27\sigma$ at $N = 1000$. The uniform posterior is centred on the data from the first toss.

**Conclusion.** The uniform prior converges faster **to the correct answer** here, because the Gaussian prior is informative and wrong. The Gaussian prior gives a narrower posterior sooner, but narrow around a biased value. Had it been centred on $0.3$ it would have won on both counts. The general lesson is that an informative prior speeds up convergence only when it is right, and a wrong informative prior costs roughly $n_0$ extra data points to undo.

## 7. Exam traps


- Sequential updating equals batch updating **because** the likelihood factorises (A2). Say why, do not just assert it.
- "Converges" is a statement about $N \to \infty$. At $N = 1000$ a quarter of a posterior width of prior memory is still there.
- A prior that is zero somewhere cannot be corrected by data there.
- MAP $k/N$ and mean $(k+1)/(N+2)$ differ at order $1/N$. That matters after one toss (MAP $0$, mean $1/3$), not after a thousand.
- A Gaussian prior on a probability must be truncated to $[0,1]$. Here the truncation is numerically irrelevant, and saying so shows you checked.

## Related


- Next problem [[Homework 02 - Two politicians and sequential testimony]]
- [[Homework_Problems_and_Solutions\|Older combined solutions file]] (superseded by the 12 notes in this folder)