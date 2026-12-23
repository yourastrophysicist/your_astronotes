---
title: "Homework 12 - Bayesian spectrum analysis and the periodogram"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 12
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - marginalisation
  - periodogram
  - time-series
  - master-year-2
---

# Homework 12 - Bayesian spectrum analysis and the periodogram


> [!abstract] Problem 12 of homework_astrostatistics.pdf
> You have collected a data time series $D = \\{d_1 \equiv d(t_1), d_2 \equiv d(t_2), \dots, d_N \equiv d(t_N)\\}$. Your data are evenly time spaced ($t_{i+1} - t_i = \Delta$ for any $i$, $1 \le i \le N$). You assume that the time series contains a single stationary sinusoidal signal $f(t)$ plus noise. You also assume that noise is Gaussian with known variance $\sigma^2$, and that different measurements are statistically independent. Your data are therefore modeled as
>
> $$d_i = f(t_i) + n_i = B_1\cos(\omega t_i) + B_2\sin(\omega t_i) + n_i, \tag{9}$$
>
> where $B_1$ and $B_2$ are unknown amplitudes, $\omega$ is the unknown frequency of the signal, and $n_i$ are the noise contributions. In the following, always assume to work in a large frequency limit for your signal.
> - Show that the likelihood $\mathcal L(D \mid \omega, B_1, B_2, I)$ can be written in the form
>
>   $$\mathcal L = (2\pi\sigma)^{-N/2}\exp\left(-\frac{Q}{2\sigma^2}\right), \tag{10}$$
>
>   $$Q \equiv N\overline{d^2} - 2[B_1R(\omega) + B_2I(\omega)] + B_1^2c + B_2^2s, \tag{11}$$
>
>   $$R(\omega) = \sum_{i=1}^N d_i\cos(\omega t_i), \quad I(\omega) = \sum_{i=1}^N d_i\sin(\omega t_i), \quad s \equiv \sum_{i=1}^N\cos^2(\omega t_i), \quad c \equiv \sum_{i=1}^N\sin^2(\omega t_i), \tag{12-15}$$
>
>   where $\overline{d^2}$ is the arithmetic average of the square of the data in the series.
> - Show that $s$ and $c$, defined above, are well approximated as $\omega$-independent constants.
> - Consider uniform (proper or improper) priors on the three parameters of the problem $(\omega, B_1, B_2)$. Treating the amplitudes $B_1$ and $B_2$ as nuisance parameters, find the marginalized 1-parameter posterior for $\omega$. Show that the marginalized posterior can be written as
>
>   $$P(\omega \mid D, I) \propto \frac{1}{\sqrt{cs}}\exp\left[\frac{R(\omega)^2/c + I(\omega)^2/c}{2\sigma^2}\right] \tag{16}$$
>
>   (note that marginalization amounts to solving Gaussian integrals, which can be done analytically via standard techniques).
> - Finally show that the MAP estimate of the frequency of your signal is obtained as the value of $\omega$ which maximizes the discrete Fourier transform power spectrum of the signal (periodogram), $C(\omega)$:
>
>   $$C(\omega) = \frac2N\left|\sum_{k=1}^N d_k\exp(-i\omega t_k)\right|^2. \tag{17}$$
>
>   Summarize all the assumptions you made along the way, to reach this result.
> - Under which condition on $\omega$ the MAP estimate above would have been obtained via least square fitting?

> [!tldr] Answer
> 1. $\mathcal L = (2\pi\sigma^2)^{-N/2}e^{-Q/2\sigma^2}$, with $Q$ as in (11) **plus** a cross term $2B_1B_2X$, $X = \sum\cos\sin$, and with $c = \sum\cos^2$ multiplying $B_1^2$.
> 2. Exactly, $c, s = \frac N2 \pm \frac12\cos(2\omega t_{\rm mid})D_N$ and $X = \frac12\sin(2\omega t_{\rm mid})D_N$, with $D_N = \sin(N\omega\Delta)/\sin(\omega\Delta)$ and $\lvert D_N\rvert \le 1/\lvert\sin\omega\Delta\rvert$. So $c \simeq s \simeq N/2$ and $X \simeq 0$ up to relative corrections $\lesssim 1/(N\lvert\sin\omega\Delta\rvert)$, small when the signal completes many cycles over the data span and is not near the Nyquist frequency.
> 3. Marginalising $B_1, B_2$ is a 2D Gaussian integral. Exactly, $P(\omega \mid D) \propto (\det M)^{-1/2}\exp(\boldsymbol h^TM^{-1}\boldsymbol h/2\sigma^2)$, which becomes (16) with $I^2/s$ when $X \simeq 0$.
> 4. With $c \simeq s \simeq N/2$, $P(\omega \mid D) \propto \exp[C(\omega)/2\sigma^2]$, a monotonic function of the periodogram, so the MAP frequency is the periodogram peak.
> 5. Least squares maximises $\boldsymbol h^TM^{-1}\boldsymbol h$ alone. It coincides with the MAP exactly when $\det M = (N^2 - D_N^2)/4$ does not vary with $\omega$, which is the same large frequency condition, $N\lvert\sin\omega\Delta\rvert \gg 1$.

> [!warning] typos in the sheet, corrected below
> - In (10) the prefactor is $(2\pi\sigma^2)^{-N/2}$, not $(2\pi\sigma)^{-N/2}$.
> - In (14) and (15) the names are swapped. Expanding the square, $B_1^2$ multiplies $\sum\cos^2$, so with the sheet's form of (11) one needs $c \equiv \sum\cos^2(\omega t_i)$ and $s \equiv \sum\sin^2(\omega t_i)$. I use these, so that **c is for cosine and s is for sine**.
> - In (16) the second term is $I(\omega)^2/s$, not $I(\omega)^2/c$.
> - (11) omits the cross term $2B_1B_2\sum_i\cos(\omega t_i)\sin(\omega t_i)$. It is negligible in the large frequency limit (section 3), and that is part of what has to be shown.
> None of these change the final periodogram result, since $c \simeq s$ there.

**No code needed**, the problem is analytic. The one numerical statement, the closed forms of section 3, was checked against brute force sums with numpy on 2026-10-27 (random $N$, $\Delta$, $t_1$, $\omega$, all agreed).
**Lectures behind it** 2026-10-12 (square completion and marginalisation), 2026-10-14 part 2 (chi-square minimisation vs MAP), 2026-10-19 (marginalising unknown noise scale $\sigma$ to Student $t$), 2026-11-04 (Fourier transforms and Wiener-Khinchin theorem), 2026-11-18 (Jeffreys scale prior $1/\sigma$), and 2026-11-30 (Occam volume factor $\frac12\ln\det M(\omega)$ separating marginal MAP from least squares).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]], [[10_Prior_Assignment_Transformation_Invariance_and_Maximum_Entropy]], [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio]].
**Source.** This is Bretthorst's derivation of the periodogram from Bayesian probability theory (G. L. Bretthorst, *Bayesian Spectrum Analysis and Parameter Estimation*, Springer 1988), also chapter 13 of P. C. Gregory, *Bayesian Logical Data Analysis for the Physical Sciences*, CUP 2005.
**Zettels** [[Marginalization and nuisance parameters]], [[Square completion formula for a quadratic form with a linear term]], [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]], [[Homework 08 - Template fitting and the generalised least squares amplitudes]], [[Wiener-Khinchin theorem]], [[Laplace approximation of the Bayes factor for nested models]], [[Jeffreys prior for the mean and the standard deviation of a Gaussian]].

---

## 1. Assumptions, numbered so they can be cited


- **(S1) Model.** The data contain exactly one stationary sinusoid, $f(t) = B_1\cos\omega t + B_2\sin\omega t$, with no constant offset (or the sample mean has been subtracted).
- **(S2) Noise.** $n_i \sim \mathcal N(0, \sigma^2)$, independent, with $\sigma^2$ known and the same for all $i$ (white Gaussian noise).
- **(S3) Sampling.** $t_i = t_1 + (i-1)\Delta$, evenly spaced. Total span $T \equiv N\Delta$, midpoint $t_{\rm mid} \equiv (t_1 + t_N)/2$.
- **(S4) Priors.** $\omega$, $B_1$, $B_2$ independent and uniform. For the amplitudes, uniform on $[-B_{\max}, B_{\max}]$ with $B_{\max}$ much larger than the likelihood width in $B$, so that the truncated Gaussian integrals equal the full ones to any desired accuracy. For $\omega$, uniform on $(0, \pi/\Delta)$, the range below the Nyquist frequency where $\omega$ is identifiable from evenly spaced samples.
- **(S5) Large frequency limit.** $N\lvert\sin(\omega\Delta)\rvert \gg 1$, made precise in section 3.

## 2. The likelihood


By (S2) the $n_i = d_i - f(t_i)$ are independent Gaussians, so

$$\mathcal L(D \mid \omega, B_1, B_2, I) = \prod_{i=1}^N\frac{1}{\sqrt{2\pi\sigma^2}}\exp\left[-\frac{(d_i - f(t_i))^2}{2\sigma^2}\right] = (2\pi\sigma^2)^{-N/2}\exp\left(-\frac{Q}{2\sigma^2}\right),$$

with

$$Q \equiv \sum_{i=1}^N(d_i - B_1\cos\omega t_i - B_2\sin\omega t_i)^2 .$$

Expanding the square term by term,

$$Q = \underbrace{\sum_i d_i^2}_{N\overline{d^2}} - 2B_1\underbrace{\sum_i d_i\cos\omega t_i}_{R(\omega)} - 2B_2\underbrace{\sum_i d_i\sin\omega t_i}_{I(\omega)} + B_1^2\underbrace{\sum_i\cos^2\omega t_i}_{c} + B_2^2\underbrace{\sum_i\sin^2\omega t_i}_{s} + 2B_1B_2\underbrace{\sum_i\cos\omega t_i\sin\omega t_i}_{X} .$$

In matrix form, with $\boldsymbol B = (B_1, B_2)^T$ and $\boldsymbol h = (R, I)^T$,

$$Q = N\overline{d^2} - 2\boldsymbol B^T\boldsymbol h + \boldsymbol B^TM\boldsymbol B, \qquad M(\omega) = \begin{pmatrix} c & X \\ X & s\end{pmatrix} . \tag{2.1}$$

This is (11) of the sheet once $X$ is shown to be negligible, which is the next section. Note that (2.1) is [[Homework 08 - Template fitting and the generalised least squares amplitudes\|problem 8]] with the two templates $\cos\omega t_i$ and $\sin\omega t_i$, $C = \sigma^2\mathbb 1$, and $M = \sigma^2F$.

## 3. The sums $c$, $s$, $X$ in closed form


> [!note] Lemma 1
> Under (S3), with $\theta \equiv \omega\Delta$ and $D_N(\theta) \equiv \dfrac{\sin N\theta}{\sin\theta}$ (for $\sin\theta \neq 0$),
>
> $$c = \frac N2 + \frac12\cos(2\omega t_{\rm mid})\,D_N, \qquad s = \frac N2 - \frac12\cos(2\omega t_{\rm mid})\,D_N, \qquad X = \frac12\sin(2\omega t_{\rm mid})\,D_N .$$

*Proof.* By $\cos^2 u = \frac12(1 + \cos 2u)$, $\sin^2 u = \frac12(1 - \cos 2u)$ and $\cos u\sin u = \frac12\sin 2u$, all three sums reduce to the real and imaginary parts of

$$\Sigma \equiv \sum_{i=1}^N e^{2i\omega t_i} = e^{2i\omega t_1}\sum_{m=0}^{N-1}e^{2i\theta m} = e^{2i\omega t_1}\,\frac{e^{2iN\theta} - 1}{e^{2i\theta} - 1} = e^{2i\omega t_1}\,\frac{e^{iN\theta}}{e^{i\theta}}\,\frac{\sin N\theta}{\sin\theta} = e^{2i\omega t_{\rm mid}}\,D_N(\theta),$$

using the geometric series, $e^{2ia} - 1 = 2ie^{ia}\sin a$, and $2t_1 + (N-1)\Delta = 2t_{\rm mid}$. Then $c = \frac N2 + \frac12\operatorname{Re}\Sigma$, $s = \frac N2 - \frac12\operatorname{Re}\Sigma$, $X = \frac12\operatorname{Im}\Sigma$. $\square$

**The approximation, with an explicit error bound.** Since $\lvert\sin N\theta\rvert \le 1$,

$$|D_N(\theta)| \le \frac{1}{|\sin\omega\Delta|} \qquad\Longrightarrow\qquad \left|\frac{c}{N/2} - 1\right|,\ \left|\frac{s}{N/2} - 1\right|,\ \frac{|X|}{N/2} \ \le\ \frac{1}{N|\sin\omega\Delta|} . \tag{3.1}$$

So

$$c \simeq s \simeq \frac N2, \qquad X \simeq 0, \qquad\text{independent of } \omega,$$

whenever $N\lvert\sin\omega\Delta\rvert \gg 1$. That is what "large frequency limit" must mean here. For $0 < \omega < \pi/\Delta$, it requires two things.
- **Far from zero frequency.** For small $\omega\Delta$, $N\sin\omega\Delta \simeq \omega T$, so $\omega T \gg 1$. The signal must complete many cycles over the span of the data. A sinusoid with less than a period in the data is not distinguishable from a trend, and $\cos^2$ does not average to $\frac12$.
- **Far from the Nyquist frequency** $\pi/\Delta$, where $\sin\omega\Delta \to 0$ again. There all samples fall on the same phase pattern and $\sin\omega t_i$ is nearly zero at every sample.

Two exact special cases are worth knowing. At the Fourier frequencies $\omega_k = 2\pi k/T$ ($0 < k < N/2$) one has $\sin N\theta = 0$, so $c = s = N/2$ and $X = 0$ exactly. And choosing the time origin at the midpoint, $t_{\rm mid} = 0$, makes $X = 0$ exactly for every $\omega$, since $\sin(2\omega t_{\rm mid}) = 0$.

## 4. Marginalising the amplitudes


By Bayes theorem and (S4), on the prior range

$$P(\omega, B_1, B_2 \mid D, I) \propto \mathcal L(D \mid \omega, B_1, B_2, I),$$

and the marginal posterior of $\omega$ is

$$P(\omega \mid D, I) \propto \int dB_1\,dB_2\;\exp\left(-\frac{Q}{2\sigma^2}\right) .$$

**$M$ is positive definite.** $\boldsymbol B^TM\boldsymbol B = \sum_i(B_1\cos\omega t_i + B_2\sin\omega t_i)^2 \ge 0$, and by Lemma 1, $\det M = cs - X^2 = \frac14\big(N^2 - D_N^2\big)$. Since $\lvert D_N\rvert < N$ whenever $\sin\omega\Delta \neq 0$ (for $N \ge 2$), $\det M > 0$ and $c > 0$, so $M$ is positive definite on $0 < \omega < \pi/\Delta$.

**Completing the square in $\boldsymbol B$.** With $\hat{\boldsymbol B} = M^{-1}\boldsymbol h$,

$$Q = (\boldsymbol B - \hat{\boldsymbol B})^TM(\boldsymbol B - \hat{\boldsymbol B}) + N\overline{d^2} - \boldsymbol h^TM^{-1}\boldsymbol h . \tag{4.1}$$

(Expand the first term, $\boldsymbol B^TM\boldsymbol B - 2\boldsymbol B^T\boldsymbol h + \boldsymbol h^TM^{-1}\boldsymbol h$, and compare with (2.1).)

**The Gaussian integral.** $\int d^2B\,\exp[-\frac{1}{2\sigma^2}(\boldsymbol B - \hat{\boldsymbol B})^TM(\boldsymbol B - \hat{\boldsymbol B})] = 2\pi\sigma^2/\sqrt{\det M}$, the normalisation of a 2D Gaussian with covariance $\sigma^2M^{-1}$. Hence, **exactly**,

$$P(\omega \mid D, I) \propto \frac{1}{\sqrt{\det M(\omega)}}\exp\left[\frac{\boldsymbol h(\omega)^TM(\omega)^{-1}\boldsymbol h(\omega)}{2\sigma^2}\right], \tag{4.2}$$

where the factors $2\pi\sigma^2$ and $e^{-N\overline{d^2}/2\sigma^2}$ were dropped because they do not depend on $\omega$ ($\sigma$ is known by (S2), and $\overline{d^2}$ is a property of the data).

**The sheet's form.** When $X \simeq 0$ (section 3), $M \simeq \operatorname{diag}(c, s)$, $\det M \simeq cs$ and $\boldsymbol h^TM^{-1}\boldsymbol h \simeq R^2/c + I^2/s$, so

$$\boxed{P(\omega \mid D, I) \propto \frac{1}{\sqrt{cs}}\exp\left[\frac{R(\omega)^2/c + I(\omega)^2/s}{2\sigma^2}\right]}$$

which is (16) with the typo corrected. Equivalently, without the matrix, the integral factorises into two 1D Gaussian integrals, $\int dB_1\,e^{-(cB_1^2 - 2RB_1)/2\sigma^2} = \sqrt{2\pi\sigma^2/c}\;e^{R^2/2c\sigma^2}$, and the same for $B_2$ with $s$ and $I$.

## 5. The MAP frequency is the periodogram peak


The DFT of the data at frequency $\omega$ is

$$\sum_k d_k e^{-i\omega t_k} = \sum_k d_k\cos\omega t_k - i\sum_k d_k\sin\omega t_k = R(\omega) - iI(\omega),$$

so $\big\lvert\sum_k d_ke^{-i\omega t_k}\big\rvert^2 = R^2 + I^2$ and

$$C(\omega) = \frac2N\big(R(\omega)^2 + I(\omega)^2\big) .$$

In the large frequency limit $c \simeq s \simeq N/2$, so $\frac{1}{\sqrt{cs}} \simeq \frac2N$ is a constant and $\frac{R^2}{c} + \frac{I^2}{s} \simeq \frac{2}{N}(R^2 + I^2) = C(\omega)$. Therefore

$$\boxed{P(\omega \mid D, I) \propto \exp\left[\frac{C(\omega)}{2\sigma^2}\right]} .$$

The exponential is strictly increasing, so

$$\hat\omega_{\rm MAP} = \underset{\omega}{\operatorname{argmax}}\ P(\omega \mid D, I) = \underset{\omega}{\operatorname{argmax}}\ C(\omega) . \qquad\square$$

**A point worth making at the oral.** The posterior is the periodogram **exponentiated** and divided by $2\sigma^2$. A peak that stands $\Delta C$ above the rest of the periodogram is favoured by a factor $e^{\Delta C/2\sigma^2}$. For a strong signal the posterior on $\omega$ is far narrower than the width $\sim 2\pi/T$ of the periodogram peak. The periodogram width is a resolution, not an error bar (Bretthorst 1988).

**All the assumptions used, in order.**
1. (S1) one stationary sinusoid, no offset, amplitudes and frequency constant in time.
2. (S2) independent Gaussian noise with known, constant variance.
3. (S3) even sampling, used for the closed forms of $c$, $s$, $X$.
4. (S4) uniform priors on $\omega$, $B_1$, $B_2$, wide enough for the amplitudes that the Gaussian integrals are complete.
5. (S5) large frequency limit $N\lvert\sin\omega\Delta\rvert \gg 1$, used twice, to drop the cross term $X$ and to treat $c$ and $s$ as the $\omega$-independent constant $N/2$.
6. The estimate is the mode of the **marginal** posterior of $\omega$, not of the joint posterior.

## 6. When does least squares give the same frequency?


Least squares minimises $Q$ jointly over $(\omega, B_1, B_2)$. For fixed $\omega$ the minimum over $\boldsymbol B$ is reached at $\hat{\boldsymbol B} = M^{-1}\boldsymbol h$, and by (4.1)

$$\min_{\boldsymbol B}Q = N\overline{d^2} - \boldsymbol h^TM^{-1}\boldsymbol h \qquad\Longrightarrow\qquad \hat\omega_{\rm LS} = \underset{\omega}{\operatorname{argmax}}\ \boldsymbol h^TM^{-1}\boldsymbol h .$$

The marginal posterior (4.2) instead maximises

$$\ln P(\omega \mid D) = \frac{\boldsymbol h^TM^{-1}\boldsymbol h}{2\sigma^2} - \frac12\ln\det M(\omega) + \text{const} .$$

The two differ only by the term $-\frac12\ln\det M(\omega)$, which is the volume of the amplitude posterior (the Occam factor of [[Homework 11 - Analytic marginalisation over a linear amplitude\|problem 11]]). So:

> [!note] Condition
> The MAP frequency equals the least squares frequency whenever $\det M(\omega) = \frac14\big(N^2 - D_N(\omega\Delta)^2\big)$ is independent of $\omega$ near the peak. This holds when $D_N^2 \ll N^2$, that is $N\lvert\sin\omega\Delta\rvert \gg 1$: the signal frequency must be well above $1/T$ (many cycles in the data) and well below the Nyquist frequency $\pi/\Delta$. It holds exactly at the Fourier frequencies $\omega_k = 2\pi k/T$, where $D_N = 0$.

Under the same condition $\boldsymbol h^TM^{-1}\boldsymbol h \simeq C(\omega)$, so least squares, the marginal MAP and the periodogram peak all coincide. At low frequency, $\omega T \lesssim 1$, they differ, because $\det M$ then varies quickly with $\omega$.

## 7. Exam traps


- State the corrected definitions, $c = \sum\cos^2$ multiplies $B_1^2$. Copying the sheet's labels makes (11) wrong.
- The cross term is not zero in general. It is small in the large frequency limit, and exactly zero with the time origin at the centre of the data.
- "Large frequency" has two sides, $\omega T \gg 1$ and $\omega$ well below Nyquist.
- The MAP is of the marginal posterior. The joint MAP over $(\omega, \boldsymbol B)$ is the least squares answer, and differs from it by the $\det M$ term.
- $\sigma$ known matters. If $\sigma$ were unknown and marginalised with a Jeffreys prior, the exponential would become a Student t form, $\big[1 - C(\omega)/N\overline{d^2}\big]^{(2-N)/2}$ (Bretthorst 1988), with the same location of the maximum.

## Related


- Previous [[Homework 11 - Analytic marginalisation over a linear amplitude]]
- [[Homework_Problems_and_Solutions\|Older combined solutions file]] (superseded by the 12 notes in this folder)