---
title: "Homework 04 - Characteristic function of the multivariate Gaussian"
type: homework
course: "Astro-Statistics and Cosmology"
lecturer: "Prof. Michele Liguori"
problem: 4
status: solved
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - homework
  - astro-statistics
  - multivariate-gaussian
  - characteristic-function
  - master-year-2
---

# Homework 04 - Characteristic function of the multivariate Gaussian


> [!abstract] Problem 4 of homework_astrostatistics.pdf
> We define the characteristic function $\phi$, for a given probability distribution, as $\phi \equiv E[\exp(-i\boldsymbol k \cdot \boldsymbol x)]$. Therefore $\phi$ is the Fourier transform of the distribution,
>
> $$\phi(\boldsymbol k) \equiv \int d^n x\, \exp(-i\boldsymbol k \cdot \boldsymbol x)\, p(\boldsymbol x). \tag{1}$$
>
> Show that the characteristic function of a multivariate Gaussian distribution $\mathcal N(\boldsymbol\mu, C)$ is equal to
>
> $$\phi(\boldsymbol k) = \exp\left(-i\boldsymbol\mu^T \boldsymbol k - \tfrac12 \boldsymbol k^T C \boldsymbol k\right). \tag{2}$$
>
> Do this in two different ways. First, start from the original multivariate Gaussian and perform the Fourier transform by completing the square in the integrand. Second, perform a suitable rotation to diagonalize the covariance, and transform the resulting distribution.

> [!tldr] Idea in one line each
> **Way 1.** Shift out the mean (a phase), complete the square with an imaginary shift $i C\boldsymbol k$, and show that a Gaussian integral does not care about an imaginary shift.
> **Way 2.** Rotate into the eigenbasis of $C$, where the Gaussian is a product of $n$ independent 1D Gaussians, transform each one, and rotate back.

> [!warning] sign convention
> The sheet uses $e^{-i\boldsymbol k\cdot\boldsymbol x}$, so the phase in (2) is $-i\boldsymbol\mu^T\boldsymbol k$. Most probability books use $e^{+i\boldsymbol k\cdot\boldsymbol x}$ and get $+i\boldsymbol\mu^T\boldsymbol k$. This note and problems 5 and 6 follow the sheet.

**No code needed**, the problem is a proof.
**Lectures behind it** 2026-10-12 (normalisation by rotation, square completion, section 12 announcement) and 2026-10-14 part 1 (section 9, sum of independent Gaussian vectors via characteristic function).
**Master notes** [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models]] (note that the master note uses the $+i\boldsymbol k^T\boldsymbol x$ convention whereas the homework sheet and Problems 4 to 6 use $-i\boldsymbol k\cdot\boldsymbol x$).
**Zettels** [[Multivariate Gaussian density, mean vector and covariance matrix]], [[Square completion formula for a quadratic form with a linear term]], [[Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix]], [[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]].

---

## 0. Setting and a common first step


$$p(\boldsymbol x) = \frac{1}{(2\pi)^{n/2}\sqrt{\det C}} \exp\left[-\tfrac12 (\boldsymbol x - \boldsymbol\mu)^T C^{-1} (\boldsymbol x - \boldsymbol\mu)\right], \qquad \boldsymbol x, \boldsymbol\mu \in \mathbb R^n,$$

with $C$ real, symmetric and positive definite. Positive definiteness is what makes $p$ integrable, and $\int p = 1$ was shown in class.

**$\phi$ exists for every $\boldsymbol k$.** $\lvert e^{-i\boldsymbol k\cdot\boldsymbol x}p(\boldsymbol x)\rvert = p(\boldsymbol x)$, which is integrable, so (1) converges absolutely.

**Shift out the mean.** Substitute $\boldsymbol y = \boldsymbol x - \boldsymbol\mu$ (a translation, Jacobian 1). Since $\boldsymbol k\cdot\boldsymbol x = \boldsymbol k^T\boldsymbol y + \boldsymbol k^T\boldsymbol\mu$,

$$\phi(\boldsymbol k) = e^{-i\boldsymbol k^T\boldsymbol\mu}\,\psi(\boldsymbol k), \qquad \psi(\boldsymbol k) \equiv \frac{1}{(2\pi)^{n/2}\sqrt{\det C}} \int d^n y\, \exp\left[-i\boldsymbol k^T\boldsymbol y - \tfrac12 \boldsymbol y^T C^{-1}\boldsymbol y\right]. \tag{3}$$

This is the translation theorem of Fourier analysis, a shift by $\boldsymbol\mu$ in $\boldsymbol x$ is a phase in $\boldsymbol k$. It remains to prove

$$\psi(\boldsymbol k) = e^{-\frac12\boldsymbol k^T C\boldsymbol k} . \tag{4}$$

## 1. First way, completing the square


**Step 1, the algebraic identity.** For every $\boldsymbol y \in \mathbb R^n$,

$$-i\boldsymbol k^T\boldsymbol y - \tfrac12 \boldsymbol y^T C^{-1}\boldsymbol y = -\tfrac12 (\boldsymbol y + iC\boldsymbol k)^T C^{-1} (\boldsymbol y + iC\boldsymbol k) - \tfrac12 \boldsymbol k^T C \boldsymbol k . \tag{5}$$

*How to find it.* Look for $\boldsymbol a$ with $(\boldsymbol y + \boldsymbol a)^T C^{-1}(\boldsymbol y + \boldsymbol a) = \boldsymbol y^T C^{-1}\boldsymbol y + 2\boldsymbol a^T C^{-1}\boldsymbol y + \boldsymbol a^T C^{-1}\boldsymbol a$ (using $C^{-1}$ symmetric) to reproduce the linear term, $-\tfrac12\cdot 2\boldsymbol a^T C^{-1}\boldsymbol y = -i\boldsymbol k^T\boldsymbol y$ for all $\boldsymbol y$. So $C^{-1}\boldsymbol a = i\boldsymbol k$, $\boldsymbol a = iC\boldsymbol k$, and $\boldsymbol a^T C^{-1}\boldsymbol a = (iC\boldsymbol k)^T(i\boldsymbol k) = -\boldsymbol k^T C\boldsymbol k$.
*Check.* Expanding the right side of (5) gives $-\tfrac12\boldsymbol y^T C^{-1}\boldsymbol y - i\boldsymbol k^T\boldsymbol y + \tfrac12\boldsymbol k^T C\boldsymbol k - \tfrac12\boldsymbol k^T C\boldsymbol k$, which is the left side.

Inserting (5) in (3),

$$\psi(\boldsymbol k) = e^{-\frac12\boldsymbol k^T C\boldsymbol k}\; g(i), \qquad g(z) \equiv \frac{1}{(2\pi)^{n/2}\sqrt{\det C}}\int d^n y\, \exp\left[-\tfrac12 (\boldsymbol y + z\boldsymbol v)^T C^{-1} (\boldsymbol y + z\boldsymbol v)\right], \quad \boldsymbol v \equiv C\boldsymbol k \in \mathbb R^n . \tag{6}$$

**Step 2, the imaginary shift does not matter.** We show $g(z) = 1$ for every $z \in \mathbb C$, in particular $g(i) = 1$.

- *$g = 1$ on the real axis.* For $z \in \mathbb R$, substitute $\boldsymbol u = \boldsymbol y + z\boldsymbol v$ (a real translation). The integral becomes the normalisation of $\mathcal N(\boldsymbol 0, C)$, so $g(z) = 1$.
- *$g$ is entire.* For fixed $\boldsymbol y$ the integrand is an entire function of $z$. On a disc $\lvert z\rvert \le R$, writing $q \equiv \boldsymbol v^T C^{-1}\boldsymbol v$ and $\boldsymbol w \equiv C^{-1}\boldsymbol v$,

  $$\left|e^{-\frac12(\boldsymbol y + z\boldsymbol v)^T C^{-1}(\boldsymbol y + z\boldsymbol v)}\right| = e^{-\frac12\left[\boldsymbol y^T C^{-1}\boldsymbol y + 2\,\mathrm{Re}(z)\,\boldsymbol w^T\boldsymbol y + \mathrm{Re}(z^2)\,q\right]} \le e^{\frac12 R^2 q}\; e^{R\,|\boldsymbol w^T\boldsymbol y|}\; e^{-\frac12\boldsymbol y^T C^{-1}\boldsymbol y},$$

  and the right side is integrable in $\boldsymbol y$ and independent of $z$. By dominated convergence, $g$ is continuous and may be differentiated under the integral sign (or apply Morera's theorem with Fubini), so $g$ is holomorphic on every disc, hence entire.
- *Identity theorem.* An entire function equal to $1$ on $\mathbb R$, a set with accumulation points, equals $1$ everywhere.

Therefore $g(i) = 1$, (4) holds, and with (3)

$$\boxed{\phi(\boldsymbol k) = \exp\left(-i\boldsymbol\mu^T\boldsymbol k - \tfrac12 \boldsymbol k^T C \boldsymbol k\right)} . \qquad \square$$

(The physicist's phrasing, "shift the contour by $iC\boldsymbol k$, the Gaussian kills the ends", is the same argument. Reducing it to one complex variable $z$ along the fixed real direction $\boldsymbol v$ is what makes it rigorous without multivariable complex analysis.)

## 2. Second way, rotating to the eigenbasis


**Step 1, diagonalise.** By the spectral theorem, $C = O\Lambda O^T$ with $O$ orthogonal ($O^T O = \mathbb 1$) and $\Lambda = \mathrm{diag}(\lambda_1, \dots, \lambda_n)$, every $\lambda_j > 0$ by positive definiteness. Then $C^{-1} = O\Lambda^{-1}O^T$ and $\det C = \prod_j \lambda_j$.

**Step 2, rotate both $\boldsymbol y$ and $\boldsymbol k$.** Set $\boldsymbol u = O^T\boldsymbol y$ and $\boldsymbol q = O^T\boldsymbol k$. The Jacobian is $\lvert\det O\rvert = 1$, and

$$\boldsymbol y^T C^{-1}\boldsymbol y = \boldsymbol u^T\Lambda^{-1}\boldsymbol u = \sum_j \frac{u_j^2}{\lambda_j}, \qquad \boldsymbol k^T\boldsymbol y = (O\boldsymbol q)^T(O\boldsymbol u) = \boldsymbol q^T\boldsymbol u = \sum_j q_j u_j .$$

The dot product is preserved only because $\boldsymbol k$ is rotated together with $\boldsymbol y$.

**Step 3, factorise.** The integrand of (3) becomes $\prod_j \exp(-iq_ju_j - u_j^2/2\lambda_j)$, a product of absolutely integrable functions of one variable each. By Fubini the integral is the product of the 1D integrals, and with $(2\pi)^{n/2}\sqrt{\det C} = \prod_j\sqrt{2\pi\lambda_j}$,

$$\psi(\boldsymbol k) = \prod_{j=1}^n I_{\lambda_j}(q_j), \qquad I_\lambda(q) \equiv \frac{1}{\sqrt{2\pi\lambda}}\int_{-\infty}^{\infty} du\, e^{-iqu}\, e^{-u^2/2\lambda} .$$

In words, in the eigenbasis the components $u_j$ are **independent** Gaussians of variance $\lambda_j$, and the characteristic function of independent variables is the product of theirs.

**Step 4, the 1D transform, without complex shifts.** Let $g_\lambda(u) = e^{-u^2/2\lambda}/\sqrt{2\pi\lambda}$, so $u\,g_\lambda(u) = -\lambda\,g_\lambda'(u)$. Since $\lvert u\,e^{-iqu}g_\lambda(u)\rvert = \lvert u\rvert g_\lambda(u)$ is integrable, we can differentiate under the integral,

$$I_\lambda'(q) = \int du\,(-iu)\,e^{-iqu} g_\lambda(u) = i\lambda\int du\, e^{-iqu} g_\lambda'(u) = -i\lambda\int du\,(-iq)\,e^{-iqu} g_\lambda(u) = -\lambda q\, I_\lambda(q),$$

where the third equality is integration by parts and the boundary term $[e^{-iqu}g_\lambda(u)]_{-\infty}^{\infty}$ vanishes. The linear ODE $I' = -\lambda q I$ with $I(0) = \int g_\lambda = 1$ has the unique solution

$$I_\lambda(q) = e^{-\lambda q^2/2} .$$

A Gaussian of variance $\lambda$ in $u$ transforms into a Gaussian of "variance" $1/\lambda$ in $q$.

**Step 5, rotate back.**

$$\psi(\boldsymbol k) = \prod_j e^{-\lambda_j q_j^2/2} = e^{-\frac12\boldsymbol q^T\Lambda\boldsymbol q} = e^{-\frac12\boldsymbol k^T O\Lambda O^T\boldsymbol k} = e^{-\frac12\boldsymbol k^T C\boldsymbol k},$$

which is (4), so again $\phi(\boldsymbol k) = \exp(-i\boldsymbol\mu^T\boldsymbol k - \tfrac12\boldsymbol k^T C\boldsymbol k)$. $\square$

## 3. Comparing the two ways


| | completing the square | rotation |
| :--- | :--- | :--- |
| algebra | one identity, (5) | spectral theorem plus $n$ 1D integrals |
| delicate point | the imaginary shift, handled by analyticity | none, the 1D step is a real ODE |
| what it teaches | the square completion trick used all course | in the eigenbasis a Gaussian is $n$ independent 1D Gaussians |

Both show that only $\boldsymbol\mu$ and $C$ enter $\phi$. Since a characteristic function determines its distribution uniquely (Lévy's uniqueness theorem), a Gaussian is completely fixed by its mean and covariance. Problem 5 makes that explicit.

## 4. Why this is useful, two corollaries


**Linear maps.** Let $\boldsymbol z = A\boldsymbol x + \boldsymbol b$ with $A$ an $m \times n$ matrix. Then $\phi_{\boldsymbol z}(\boldsymbol k) = E[e^{-i\boldsymbol k^T(A\boldsymbol x + \boldsymbol b)}] = e^{-i\boldsymbol k^T\boldsymbol b}\phi_{\boldsymbol x}(A^T\boldsymbol k)$, so

$$\phi_{\boldsymbol z}(\boldsymbol k) = \exp\left[-i(A\boldsymbol\mu + \boldsymbol b)^T\boldsymbol k - \tfrac12\boldsymbol k^T ACA^T\boldsymbol k\right] \quad\Longrightarrow\quad \boldsymbol z \sim \mathcal N(A\boldsymbol\mu + \boldsymbol b,\ ACA^T)$$

by uniqueness. Two special cases used later.
- $A$ a row selector gives the **marginal**, keep the selected rows and columns of $C$ ([[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs\|problem 7]], section 1).
- $A = L$ with $C = LL^T$ and $\boldsymbol x \sim \mathcal N(\boldsymbol 0, \mathbb 1)$ is the **Cholesky sampler** of problem 7a.

**Sums of independent vectors.** For independent $\boldsymbol x, \boldsymbol y$, $\phi_{\boldsymbol x + \boldsymbol y} = E[e^{-i\boldsymbol k\cdot\boldsymbol x}]E[e^{-i\boldsymbol k\cdot\boldsymbol y}] = \phi_{\boldsymbol x}\phi_{\boldsymbol y}$, so the exponents add, means add and covariances add. That is the signal plus noise result $\boldsymbol d \sim \mathcal N(\boldsymbol 0, S + N)$ of 14 October, without a convolution integral.

## 5. Exam traps


- The sign of the phase follows the sign in the definition of $\phi$. Say which convention you use.
- $C^{-1}$ appears in $p$, $C$ appears in $\phi$. Wide in $\boldsymbol x$ means narrow in $\boldsymbol k$.
- When rotating, rotate $\boldsymbol k$ too, otherwise $\boldsymbol k\cdot\boldsymbol x$ is not preserved.
- "Shift the contour" needs a reason. Here it is the analyticity of $g(z)$ plus $g = 1$ on the real axis.
- A zero eigenvalue of $C$ means a degenerate Gaussian with no density, but formula (2) still holds as a characteristic function. That is one advantage of working with $\phi$.

## Related


- Previous [[Homework 03 - Bacillum Bayesianum and the base rate]], next [[Homework 05 - Moments of the multivariate Gaussian from the characteristic function]]