---
title: "Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 7
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - multivariate-gaussian
  - mcmc
  - metropolis-hastings
  - gibbs-sampling
  - master-year-2
---

# Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs


> [!abstract] Problem 7 of homework_astrostatistics.pdf
> Consider a bivariate Gaussian distribution $\mathcal N(\boldsymbol\mu, \Sigma)$, where $\boldsymbol\mu = (4, 2)$, $\Sigma_{11} = 1.44$, $\Sigma_{22} = 0.81$, $\Sigma_{12} = \Sigma_{21} = -0.702$. Assume that such distribution describes the posterior of two parameters $X_1$ and $X_2$. Plot contours of this distribution and tell what are the boundaries of the 95% credible interval for each parameter, after marginalizing over the other. Tell how these boundaries change if, instead of marginalizing, we fix either parameter to a known value. Now, re-obtain the same boundaries via Monte Carlo sampling of the posterior, in three ways. a) By directly drawing values of $(X_1, X_2)$, by means of a Cholesky decomposition of the covariance (check in the literature how to do this). b) Via Metropolis-Hastings sampling of the posterior. c) Via Gibbs sampling of the posterior. In all cases, do not rely on pre-made code, but write your own (you can use libraries to generate known distributions, do Cholesky decomposition, and so on, but you should not use a pre-made library with a command like "Gibbs-sampling"). In all cases, provide final contour plots, and marginalized posteriors. In the MCMC analysis, produce also trace plots to test for convergence of the chains.

> [!tldr] Answer
> **Marginal 95%.** $X_1 \in [1.648,\ 6.352]$, $X_2 \in [0.236,\ 3.764]$.
> **Other parameter fixed.** The half width shrinks by $\sqrt{1-\rho^2} = 0.760$ whatever the fixed value, and the centre slides along the regression line. At the means, $X_1 \mid X_2{=}2 \in [2.213,\ 5.787]$ and $X_2 \mid X_1{=}4 \in [0.660,\ 3.340]$.
> **Samplers.** Cholesky, Metropolis-Hastings and Gibbs, all hand written, reproduce the marginal bounds within their Monte Carlo errors. Gibbs mixes with $\tau_{\rm int} = (1+\rho^2)/(1-\rho^2) = 2.46$, tuned Metropolis-Hastings with $\tau_{\rm int} \approx 14$.

> [!warning] the mean is $(4, 2)$
> The [[Homework_Problems_and_Solutions\|older combined file]] has $\boldsymbol\mu = (-4, 2)$, a copying error. The sheet says $(4, 2)$.

> [!important] what he said about this homework (2026-10-26, part 1 at 26:20)
> Homework 7 is to be **delivered**, whenever you want as long as it is before the exam. Write the samplers from scratch, "for once in your life", even though Python has many libraries for it. The case is deliberately trivial because everything is analytic, so he compares your Monte Carlo results with the analytic solutions you also have to compute. Your code must therefore print both, which `hw07_bivariate.py` does. Before handing it in, rewrite the code in your own style. This note and script are a worked reference.

**Code needed** for the samplers and plots, `Homework/code/hw07_bivariate.py`. numpy is used only for $\mathcal N(0,1)$ and $U(0,1)$ draws and `np.linalg.cholesky`, as the sheet allows. Seed 7, $N = 200\,000$ samples per method, burn-in 2000 for the chains. The script asserts that every method reproduces the analytic 95% bounds within 0.05. Every number in parts 2 to 4 is printed by it (rerun 2026-10-27, identical output).

**Lectures behind it**
- 2026-10-12 and 2026-10-14 part 1, marginal and conditional of the multivariate Gaussian.
- 2026-10-21, Markov chains, detailed balance, the Metropolis-Hastings rule.
- 2026-10-26, the detailed balance proof, weak points of Metropolis-Hastings, Gibbs sampling, trace plots and burn-in.
- 2026-10-28, Gelman-Rubin $\hat R$ from 4 dispersed chains, integrated autocorrelation time $\tau_f = 1 + 2\sum_{\tau \ge 1}\rho(\tau)$ and $N_{\rm eff} = N/\tau_f$ (computed directly in `hw07_bivariate.py`, avoiding the slide 123 prefactor error), and Hamiltonian Monte Carlo for curved/degenerate contours where Gibbs degrades.
- 2026-11-11, multi-chain WMAP MCMC tuning and step-size selection.

**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[05_Monte_Carlo_Metropolis_Hastings_and_MCMC_Convergence_Diagnostics]].
**Zettels** [[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]], [[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]], [[Conditioning shifts the mean, marginalising does not]], [[Parameter correlation and the degradation of marginalized error bars]], [[Error ellipse from the eigenvectors of the precision matrix]], [[Metropolis-Hastings algorithm and detailed balance]], [[Gibbs sampling and conditional state transitions]], [[MCMC convergence diagnostics and Gelman-Rubin statistic]], [[Autocorrelation function and integrated autocorrelation time of a Markov chain]], [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase]], [[Trace plots, burn-in, poor mixing and multiple chains]].

---

## Part 1. Analytic answers


### 1.1 The numbers


$$\sigma_1 = \sqrt{1.44} = 1.2, \qquad \sigma_2 = \sqrt{0.81} = 0.9, \qquad \rho = \frac{\Sigma_{12}}{\sigma_1\sigma_2} = \frac{-0.702}{1.08} = -0.65 .$$

$$\det\Sigma = 1.44 \times 0.81 - 0.702^2 = 0.673596 > 0, \qquad V \equiv \Sigma^{-1} = \frac{1}{\det\Sigma}\begin{pmatrix} 0.81 & 0.702 \\ 0.702 & 1.44 \end{pmatrix} = \begin{pmatrix} 1.2025 & 1.0422 \\ 1.0422 & 2.1378 \end{pmatrix} .$$

$\Sigma_{11} > 0$ and $\det\Sigma > 0$, so $\Sigma$ is positive definite (Sylvester's criterion) and the density exists. Write $\boldsymbol\delta = \boldsymbol x - \boldsymbol\mu$ and $\chi^2(\boldsymbol x) = \boldsymbol\delta^T V\boldsymbol\delta$, so $p(\boldsymbol x) \propto e^{-\chi^2/2}$.

### 1.2 Contours, and which $\chi^2$ level encloses which probability


> [!note] Lemma 1
> If $\boldsymbol x \sim \mathcal N(\boldsymbol\mu, \Sigma)$ in two dimensions, then $P(\chi^2 \le q) = 1 - e^{-q/2}$.

*Proof.* Let $\Sigma = LL^T$ (section 2.1) and $\boldsymbol z = L^{-1}\boldsymbol\delta$. Then $\boldsymbol z \sim \mathcal N(\boldsymbol 0, \mathbb 1)$ by the linear map rule of [[Homework 04 - Characteristic function of the multivariate Gaussian\|problem 4]], and $\chi^2 = \boldsymbol\delta^T (LL^T)^{-1}\boldsymbol\delta = \boldsymbol z^T\boldsymbol z = r^2$. In polar coordinates,

$$P(r^2 \le q) = \int_0^{2\pi}\!\!d\theta\int_0^{\sqrt q} \frac{e^{-r^2/2}}{2\pi}\,r\,dr = \left[-e^{-r^2/2}\right]_0^{\sqrt q} = 1 - e^{-q/2} . \qquad\square$$

So the region with probability $P$ is $\chi^2 \le -2\ln(1-P)$, which is $2.30$ for $68.3\%$ and $6.18$ for $95.4\%$. These are ellipses centred on $\boldsymbol\mu$, with axes along the eigenvectors of $V$ and semi-axes $\sqrt{q/v_i}$ for eigenvalues $v_i$ of $V$ ([[Error ellipse from the eigenvectors of the precision matrix]]). They tilt from top left to bottom right because $\rho < 0$.

![hw07 analytic contours](../../../../assets/images/hw07_analytic_contours.png)

### 1.3 Marginalised 95% intervals


> [!note] Lemma 2 (marginal)
> $X_1 \sim \mathcal N(\mu_1, \Sigma_{11})$. Marginalising keeps the corresponding entries of the **covariance**.

*Proof.* $X_1 = A\boldsymbol x$ with $A = (1\ \ 0)$. By problem 4, section 4, $X_1 \sim \mathcal N(A\boldsymbol\mu, A\Sigma A^T) = \mathcal N(\mu_1, \Sigma_{11})$. $\square$

The 95% central interval of $\mathcal N(m, s^2)$ is $m \pm z_{0.975}\,s$ with $z_{0.975} = 1.95996$. Hence

$$X_1 \in [4 \mp 1.96 \times 1.2] = [1.648,\ 6.352], \qquad X_2 \in [2 \mp 1.96 \times 0.9] = [0.236,\ 3.764] .$$

(For a symmetric unimodal posterior the central interval is also the highest density interval.)

### 1.4 Fixing the other parameter, conditioning


> [!note] Lemma 3 (conditional)
>
> $$X_1 \mid X_2 = x_2 \;\sim\; \mathcal N\!\left(\mu_1 + \frac{\Sigma_{12}}{\Sigma_{22}}(x_2 - \mu_2),\ \ \Sigma_{11} - \frac{\Sigma_{12}^2}{\Sigma_{22}}\right), \qquad \Sigma_{11} - \frac{\Sigma_{12}^2}{\Sigma_{22}} = \sigma_1^2(1 - \rho^2) = \frac{1}{V_{11}} .$$
>
> Conditioning keeps the corresponding entries of the **precision**.

*Proof.* As a function of $x_1$ at fixed $x_2$, $p(x_1 \mid x_2) \propto p(x_1, x_2)$. Complete the square in $\delta_1$,

$$\chi^2 = V_{11}\delta_1^2 + 2V_{12}\delta_1\delta_2 + V_{22}\delta_2^2 = V_{11}\Big(\delta_1 + \frac{V_{12}}{V_{11}}\delta_2\Big)^2 + \Big(V_{22} - \frac{V_{12}^2}{V_{11}}\Big)\delta_2^2 .$$

The last term does not depend on $x_1$. So $X_1 \mid x_2$ is Gaussian with mean $\mu_1 - (V_{12}/V_{11})\delta_2$ and variance $1/V_{11}$. With the 2D inverse, $V_{11} = \Sigma_{22}/\det\Sigma$ and $V_{12} = -\Sigma_{12}/\det\Sigma$, so $-V_{12}/V_{11} = \Sigma_{12}/\Sigma_{22}$ and $1/V_{11} = \det\Sigma/\Sigma_{22} = \Sigma_{11} - \Sigma_{12}^2/\Sigma_{22}$. $\square$

The same with indices swapped gives $X_2 \mid x_1$. Numbers.
- $\sigma_{1\mid 2} = 1.2\sqrt{1 - 0.4225} = 0.9119$, and the centre moves by $\Sigma_{12}/\Sigma_{22} = -0.8667$ per unit of $x_2 - 2$.
- $\sigma_{2\mid 1} = 0.9\sqrt{1 - 0.4225} = 0.6839$, and the centre moves by $\Sigma_{12}/\Sigma_{11} = -0.4875$ per unit of $x_1 - 4$.

Fixed at the means,

$$X_1 \mid X_2{=}2 \in [2.213,\ 5.787], \qquad X_2 \mid X_1{=}4 \in [0.660,\ 3.340] .$$

**How the boundaries change, two separate effects.**
1. **Width.** Both half widths shrink by $\sqrt{1 - \rho^2} = 0.760$, from $2.352$ to $1.787$ for $X_1$ and from $1.764$ to $1.340$ for $X_2$. By Lemma 3 this does **not** depend on the value at which the other parameter is fixed. Knowing $X_2$ removes the part of the $X_1$ uncertainty that came from not knowing $X_2$.
2. **Centre.** The centre moves with the fixed value along the regression line. Fixing $X_2 = 3$ instead of 2 gives $X_1 \in [1.346,\ 4.920]$, same width, centre $4 - 0.867 = 3.133$. Fixing a parameter at a wrong value gives a narrow interval in the wrong place.

In the figure above the green band is the marginal interval of $X_1$ and the red dashed lines are the conditional one at $X_2 = 2$. The marginal is the shadow of the whole ellipse on the $X_1$ axis, the conditional is one horizontal cut through it.

## Part 2. Three samplers, with the reason each one works


### 2.1 a) Direct draws with a Cholesky factor


**Algorithm.** Factor $\Sigma = LL^T$ with $L$ lower triangular. Draw $\boldsymbol z \sim \mathcal N(\boldsymbol 0, \mathbb 1)$ (two independent standard normals) and set $\boldsymbol x = \boldsymbol\mu + L\boldsymbol z$.

**Proof that $\boldsymbol x \sim \mathcal N(\boldsymbol\mu, \Sigma)$.** An affine map of a Gaussian vector is Gaussian (problem 4, section 4), with

$$E[\boldsymbol x] = \boldsymbol\mu + L\,E[\boldsymbol z] = \boldsymbol\mu, \qquad \operatorname{Cov}(\boldsymbol x) = L\,E[\boldsymbol z\boldsymbol z^T]\,L^T = LL^T = \Sigma . \qquad\square$$

Any $A$ with $AA^T = \Sigma$ works (for example $O\Lambda^{1/2}$ from the eigen decomposition). Cholesky exists and is unique with positive diagonal for every positive definite $\Sigma$, and it is the cheapest and most stable choice.

**The factor by hand.** $L = \begin{pmatrix} L_{11} & 0 \\\\ L_{21} & L_{22}\end{pmatrix}$, and $LL^T = \Sigma$ reads $L_{11}^2 = \Sigma_{11}$, $L_{21}L_{11} = \Sigma_{21}$, $L_{21}^2 + L_{22}^2 = \Sigma_{22}$. So

$$L_{11} = 1.2, \qquad L_{21} = -0.702/1.2 = -0.585, \qquad L_{22} = \sqrt{0.81 - 0.342225} = 0.68394,$$

the same as `np.linalg.cholesky`. Read it as $x_1 = 4 + 1.2\,z_1$ and $x_2 = 2 - 0.585\,z_1 + 0.684\,z_2$. The second coordinate copies part of the first, which is what builds the correlation.

The draws are independent, so there is no burn-in and no autocorrelation. This is the reference.

### 2.2 b) Metropolis-Hastings


**Algorithm** (as taught on 21 and 26 October). From the current state $\boldsymbol x$,
1. propose $\boldsymbol y = \boldsymbol x + s\,\boldsymbol z$, $\boldsymbol z \sim \mathcal N(\boldsymbol 0, \mathbb 1)$, a symmetric proposal $Q(\boldsymbol y \mid \boldsymbol x) = Q(\boldsymbol x \mid \boldsymbol y)$,
2. accept with probability $\alpha(\boldsymbol y \mid \boldsymbol x) = \min\\{1,\ \tilde p(\boldsymbol y)/\tilde p(\boldsymbol x)\\}$. In code, accept if $\ln u < \ln\tilde p(\boldsymbol y) - \ln\tilde p(\boldsymbol x)$ with $u \sim U(0,1)$. Only the unnormalised $\ln\tilde p = -\chi^2/2$ is needed,
3. if rejected, stay, and **record the current point again**.

> [!note] Proposition 4 (detailed balance)
> For $\boldsymbol y \neq \boldsymbol x$ the transition density is $T(\boldsymbol y \mid \boldsymbol x) = Q(\boldsymbol y \mid \boldsymbol x)\,\alpha(\boldsymbol y \mid \boldsymbol x)$, and $T(\boldsymbol y \mid \boldsymbol x)\,p(\boldsymbol x) = T(\boldsymbol x \mid \boldsymbol y)\,p(\boldsymbol y)$.

*Proof.* For $a, b > 0$, $\min\\{1, a/b\\} = \min\\{a, b\\}/b$. With $a = p(\boldsymbol y)Q(\boldsymbol x \mid \boldsymbol y)$ and $b = p(\boldsymbol x)Q(\boldsymbol y \mid \boldsymbol x)$ (the general Hastings ratio, which reduces to $p(\boldsymbol y)/p(\boldsymbol x)$ for symmetric $Q$),

$$T(\boldsymbol y \mid \boldsymbol x)\,p(\boldsymbol x) = Q(\boldsymbol y \mid \boldsymbol x)\,p(\boldsymbol x)\,\frac{\min\{a, b\}}{p(\boldsymbol x)Q(\boldsymbol y \mid \boldsymbol x)} = \min\{p(\boldsymbol y)Q(\boldsymbol x \mid \boldsymbol y),\ p(\boldsymbol x)Q(\boldsymbol y \mid \boldsymbol x)\},$$

which is symmetric under $\boldsymbol x \leftrightarrow \boldsymbol y$. $\square$

Detailed balance implies stationarity, $\int T(\boldsymbol y \mid \boldsymbol x)p(\boldsymbol x)\,d\boldsymbol x = p(\boldsymbol y)$ (the rejection part of the kernel balances trivially). The Gaussian proposal has positive density everywhere, so the chain is irreducible, and rejections have positive probability, so it is aperiodic. Under these conditions the chain converges to $p$ and sample averages converge to posterior expectations (the ergodic theorem quoted in class on 21 October). Only ratios of $p$ enter, so the evidence is never needed.

**Choice of step $s$.** Scan from the script, 40 000 steps each, started at the mean.

| step $s$ | acceptance | $\tau_{\rm int}(X_1)$ |
| ---: | ---: | ---: |
| 0.1 | 0.936 | 624.7 |
| 0.5 | 0.704 | 44.1 |
| 1.4 | 0.355 | 15.0 |
| 3.0 | 0.132 | 17.0 |
| 8.0 | 0.025 | 66.5 |

Small steps are almost always accepted but the chain diffuses slowly. Large steps land in the tails and are rejected, so the chain sits still. The best $\tau_{\rm int}$ is near $s \approx 1.4$ to 3, comparable to the size of the posterior ($\sigma_1 = 1.2$, $\sigma_2 = 0.9$), with acceptance between about 13% and 36%. That is the rule given in class on 26 October, scale the proposal to the expected size of the credible region. In a real problem that size is unknown, so he suggested a quick forecast (Fisher matrix, later in the course) or a short **pilot chain that is thrown away**, then a new chain with the step fixed from the start. Changing the step inside one chain breaks Proposition 4, which assumed one fixed $Q$. Here the scan plays the role of the pilot chains. The run uses $s = 1.4$, acceptance 0.360.

$\tau_{\rm int}$ is the integrated autocorrelation time, $\tau_{\rm int} = 1 + 2\sum_{k\ge1}\rho(k)$, summed until $\rho$ first turns negative. The variance of a chain average is $\tau_{\rm int}$ times that of independent samples, so the effective sample size is $N_{\rm eff} = N/\tau_{\rm int} \approx 200\,000/14 \approx 14\,000$ for $X_1$ ([[MCMC convergence diagnostics and Gelman-Rubin statistic]]).

### 2.3 c) Gibbs sampling


**Algorithm.** Alternate exact draws from the two full conditionals of Lemma 3,

$$x_1^{(t+1)} \sim \mathcal N\!\left(4 - 0.8667\,(x_2^{(t)} - 2),\ 0.9119^2\right), \qquad x_2^{(t+1)} \sim \mathcal N\!\left(2 - 0.4875\,(x_1^{(t+1)} - 4),\ 0.6839^2\right) .$$

Every draw is kept, there is no accept or reject step. The draw of $x_2$ uses the **new** $x_1^{(t+1)}$. In class he called this the crucial detail, the sampling version of Gauss-Seidel against Jacobi.

> [!note] Proposition 5 (each Gibbs half step leaves $p$ invariant)
> If $(x_1, x_2) \sim p$ and $x_1'$ is drawn from $p(x_1' \mid x_2)$, then $(x_1', x_2) \sim p$.

*Proof.* The joint density of $(x_1', x_2)$ is $\int p(x_1, x_2)\,p(x_1' \mid x_2)\,dx_1 = p(x_2)\,p(x_1' \mid x_2) = p(x_1', x_2)$. $\square$

A full sweep is the composition of two kernels that each leave $p$ invariant, so it leaves $p$ invariant. Equivalently, each half step is a Metropolis-Hastings move whose proposal is the exact conditional, and its Hastings ratio is identically 1. In class he added that the sequential scan does not by itself satisfy detailed balance (the sweep $1 \to 2$ is not the reverse of $2 \to 1$), a random scan does, and stationarity of the sequential scan is shown by the invariance argument above instead.

**How fast it mixes, computed exactly.** One sweep gives

$$\delta_1^{(t+1)} = \frac{\Sigma_{12}}{\Sigma_{22}}\,\delta_2^{(t)} + \varepsilon_1, \qquad \delta_2^{(t)} = \frac{\Sigma_{12}}{\Sigma_{11}}\,\delta_1^{(t)} + \varepsilon_2,$$

with independent zero mean Gaussian noises. Substituting the second into the first, $\delta_1$ is an AR(1) process with coefficient

$$a = \frac{\Sigma_{12}}{\Sigma_{22}}\cdot\frac{\Sigma_{12}}{\Sigma_{11}} = \rho^2 = 0.4225 .$$

An AR(1) process has autocorrelation $\rho(k) = a^k$, so

$$\tau_{\rm int} = 1 + 2\sum_{k\ge1}a^k = \frac{1 + a}{1 - a} = \frac{1.4225}{0.5775} = 2.46 .$$

The script measures $2.4$. This makes the weak point of Gibbs mentioned in class quantitative. As $\lvert\rho\rvert \to 1$ (a degeneracy), $\tau_{\rm int} \to \infty$, because each conditional is a thin slice and the chain zig-zags slowly along the ridge. At $\rho = -0.65$ Gibbs is still five to six times more efficient than tuned Metropolis-Hastings.

## Part 3. Results


| method | $X_1$ 95% | $X_2$ 95% | mean | covariance ($\Sigma_{11}, \Sigma_{12}, \Sigma_{22}$) | $\tau_{\rm int}(X_1)$ |
| :--- | :---: | :---: | :---: | :---: | ---: |
| analytic | $[1.648, 6.352]$ | $[0.236, 3.764]$ | $(4, 2)$ | $1.44,\ -0.702,\ 0.81$ | |
| a) Cholesky | $[1.653, 6.359]$ | $[0.234, 3.766]$ | $(4.000, 2.001)$ | $1.440,\ -0.704,\ 0.809$ | 1.0 |
| b) Metropolis-Hastings | $[1.632, 6.333]$ | $[0.234, 3.783]$ | $(4.005, 1.996)$ | $1.446,\ -0.705,\ 0.815$ | 14.2 |
| c) Gibbs | $[1.660, 6.355]$ | $[0.237, 3.754]$ | $(4.008, 1.993)$ | $1.430,\ -0.698,\ 0.806$ | 2.4 |

**Is the agreement as good as it should be?** For $N$ independent samples, the standard error of the sample $q$-quantile is $\sqrt{q(1-q)/N}\,/\,f(x_q)$, with $f$ the marginal density at the quantile. For the $2.5\%$ quantile of $X_1$, $f = \varphi(1.96)/1.2 = 0.0487$, so the error is $\sqrt{0.025 \times 0.975/200\,000}/0.0487 \approx 0.007$. For a chain, multiply by $\sqrt{\tau_{\rm int}}$, giving $\approx 0.011$ for Gibbs and $\approx 0.027$ for Metropolis-Hastings (my estimates from that formula, not printed by the script). The observed deviations, $0.005$ (Cholesky), $0.016$ (Metropolis-Hastings) and $0.012$ (Gibbs) for the lower bound of $X_1$, all sit within about one standard error. So the three samplers agree with the analytic answer **as well as they statistically can**, and Metropolis-Hastings is noisiest because its $N_{\rm eff}$ is smallest.

Conditional intervals can be read off the samples too, by keeping only samples in a thin band around $X_2 = 2$, but that throws most of them away, which is why they are better computed analytically.

![hw07 sampler contours marginals](../../../../assets/images/hw07_sampler_contours_marginals.png)

Left column, 68% and 95% contours of the 2D histogram of the samples, analytic ellipses dotted. Middle and right, marginal histograms with the analytic Gaussian and the sample 2.5% and 97.5% quantiles (red dashed). Marginalising a sample is free, just histogram one column and ignore the other.

## Part 4. Trace plots and convergence


![hw07 trace plots](../../../../assets/images/hw07_trace_plots.png)

Both chains start at $(0, -2)$, about $3.3\sigma$ from the mean in $X_1$ and $4.4\sigma$ in $X_2$. Reading the trace plots as in class.
- **Burn-in.** Both chains reach the stationary band within the first few tens of steps. The cut at 2000 is deliberately conservative, as recommended in class, "better be safe, cut a little more".
- **Stationary regime.** After that the traces oscillate around the true means with constant spread, no drift, no long excursions.
- **Metropolis-Hastings** shows flat segments where proposals were rejected and the point repeated, and a slower, more correlated wander. **Gibbs** looks like white noise because every step moves and $\tau_{\rm int} \approx 2.5$.
- A trace plot can show that a chain has **not** converged, but cannot prove that it has. A chain with too small a step can look stationary while it explores only part of the posterior (poor mixing, 26 October part 2).

**Running mean and several chains, as drawn in class.** In class the trace plot was the running mean $\frac1n\sum_{k \le n}\theta^{(k)}$ against $n$. It drifts during burn-in, then settles. Below, four chains of 20 000 steps from dispersed starts $(0,-2)$, $(8,6)$, $(0,6)$, $(8,-2)$, all more than $3\sigma$ out.

![hw07 running means](../../../../assets/images/hw07_running_means.png)

Both samplers forget the start, Gibbs within about 30 steps, Metropolis-Hastings within a few hundred. The four chain means of $X_1$ after the burn-in cut are $4.029, 4.005, 3.932, 4.015$ (Metropolis-Hastings) and $4.000, 3.998, 3.981, 4.005$ (Gibbs). With $N_{\rm eff} \approx 18\,000/15 \approx 1200$ per Metropolis-Hastings chain, the expected scatter of a chain mean is $1.2/\sqrt{1200} \approx 0.035$, so the chains agree within about $2\sigma$. Turning "the chains agree" into a number is the Gelman-Rubin $\hat R$ ([[MCMC convergence diagnostics and Gelman-Rubin statistic]]).

## Part 5. Exam traps


- Marginal error uses $\Sigma_{ii}$, conditional error uses $1/V_{ii}$. Quoting $1/\sqrt{V_{11}}$ as "the error on $X_1$" understates it by the factor $\sqrt{1-\rho^2}$.
- Conditioning moves the centre, marginalising does not ([[Conditioning shifts the mean, marginalising does not]]).
- The 95% joint contour ($\chi^2 = 5.99$) does not project onto the 95% marginal interval ($\chi^2 = 3.84$). The 2D region is larger.
- In Metropolis-Hastings, rejected steps must be recorded as repeats of the current point. Dropping them breaks detailed balance and biases the histogram toward the tails.
- High acceptance is not the goal. 94% acceptance with $s = 0.1$ gives the worst chain in the table.
- Gibbs has no rejections but is not immune to correlations, its efficiency is set by $\rho^2$.
- Burn-in samples are thrown away before any histogram or average.

## Related


- Previous [[Homework 06 - The characteristic function of a Gaussian is a Gaussian]], next [[Homework 08 - Template fitting and the generalised least squares amplitudes]]