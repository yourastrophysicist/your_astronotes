---
layout: "default"
title: "Power spectrum and correlation function as a Fourier pair"
---
the **power spectrum** $P(k)$ of the density contrast and the **two-point correlation function** $\xi(r)$ are a Fourier-transform pair (Wiener-Khinchin theorem). $P(k)$ says how much each wavelength contributes to the variance; integrating it through a window gives the variance in spheres $\sigma^2(R)$, and $\sigma_8 = \sigma(8\,h^{-1}\,\text{Mpc})$ fixes the normalisation.

## definition

Wikipedia: "The matter power spectrum describes the density contrast of the universe", and it is the Fourier transform of the matter correlation function ([Matter power spectrum](https://en.wikipedia.org/wiki/Matter_power_spectrum)).

the professor's framing (notes §1.2.1 and §1.2.2, p. 1.23 to 1.28; slides 40 to 52): treat the matter not as test particles but as a continuous fluid with density contrast

$$\Delta(\vec x) = \frac{\rho(\vec x) - \langle\rho\rangle}{\langle\rho\rangle} \qquad [1.20]$$

and expand it in plane waves, because "different Fourier modes evolve independently" while fluctuations are linear (slide 40, notes p. 1.27).

## the formula

$$\boxed{\,\xi(r) = \frac{1}{(2\pi)^3}\int P(k)\,e^{-i\vec k\cdot\vec r}\,d^3k = \langle\Delta(\vec x)\Delta(\vec x + \vec r)\rangle, \qquad P(k) = \langle\delta_k^2\rangle = \frac{1}{V}\int \xi(r)\,e^{i\vec k\cdot\vec r}\,d^3r\,} \qquad [1.31],\ [1.32]$$

isotropic form, and its two limits:

$$\xi(r) = \frac{1}{2\pi^2}\int_0^\infty P(k)\,\frac{\sin kr}{kr}\,k^2dk \quad [1.33], \qquad \xi(0) = \frac{1}{2\pi^2}\int_0^\infty P(k)\,k^2dk = \langle\sigma^2\rangle \quad [1.34]$$

dimensionless spectrum, the power per logarithmic interval of $k$:

$$\Delta^2(k) = \frac{1}{2\pi^2}P(k)\,k^3, \qquad \sigma^2 = \int_0^\infty \Delta^2(k)\,d\ln k \qquad [1.26],\ [1.27]$$

variance in spheres and the normalisation:

$$\sigma^2(R) = \frac{1}{2\pi^2}\int_0^\infty P(k)\,W_R^2(k)\,k^2dk, \qquad W_R(k) = \frac{3}{(kR)^3}[\sin(kR) - kR\cos(kR)] \qquad [1.44]$$

$$\sigma_8 \equiv \sigma(R = 8\,h^{-1}\,\text{Mpc}) \qquad [1.45]$$

## the derivation (as in the notes)

assumptions: a volume $V = L^3$ large enough to be representative; a statistically homogeneous and isotropic field; ergodicity.

1. **Fourier series.** $\Delta(\vec x) = \sum_k \delta_k\,e^{i\vec k\cdot\vec x}$ with $k_i = 2\pi n_i/L$ [1.21], [1.22], and $\delta_k = \frac{1}{V}\int_V\Delta(\vec x)e^{-i\vec k\cdot\vec x}d^3x$ [1.23]. $\delta_{k=0} = 0$ (zero mean); $\delta_{-k} = \delta_k^\ast$ (real field).
2. **variance by Parseval.** $\sigma^2 = \langle\Delta^2\rangle = \sum_k\langle\delta_k^2\rangle$ [1.24], [1.25]. in the continuum and for isotropy, $\sigma^2 = \frac{1}{2\pi^2}\int P(k)k^2dk$ with $P(k) \equiv \langle\delta_k^2\rangle$ [1.25b]. $P$ has units of volume.
3. **covariance is $\xi$.** for a point sample, $d^2P = n_V^2[1+\xi]dV_1dV_2$ and for the fluid $d^2P \propto \langle\rho(\vec x)\rho(\vec x+\vec r)\rangle$. expanding $\langle\Delta(\vec x)\Delta(\vec x+\vec r)\rangle$ gives $\langle\rho\rho\rangle/\langle\rho\rangle^2 - 1 = \xi(r)$ [1.29], [1.30]: "these are essentially the same thing".
4. **insert the Fourier series.** $\xi(r) = \frac{1}{V}\int\Delta(\vec x)\Delta(\vec x+\vec r)d^3x = \sum_{k,k'}\delta_k\delta^\ast_{k'}\frac{1}{V}\int e^{i(\vec k - \vec k')\cdot\vec x}d^3x\;e^{-i\vec k'\cdot\vec r}$. the volume integral kills $k \ne k'$, leaving $\xi(r) = \sum_k\langle\delta_k^2\rangle e^{-i\vec k\cdot\vec r}$, i.e. [1.31]. inverting gives [1.32], the Wiener-Khinchin theorem.
5. **angular integral.** the field is real, so keep $\cos(kr\cos\theta)$. integrate over directions: $\frac{1}{4\pi}\int\cos(kr\cos\theta)\,d\Omega = \frac{\sin kr}{kr}$. this gives [1.33].
6. **limits.** $r \to 0$: $\sin kr/kr \to 1$, so $\xi(0)$ is the total variance [1.34]. $kr \gg 1$: $\sin kr/kr \to 0$. the factor is a **window**: at scale $r$ only $k \lesssim 1/r$ contribute; shorter waves average out.
7. **spheres.** smoothing with a top hat of radius $R$ multiplies $\delta_k$ by $W_R(k)$, the Fourier transform of the top hat. so $\sigma^2(R)$ is [1.34] with $W_R^2$ inside [1.44]. as $R \to 0$, $W_R \to 1$ and $\sigma^2(R) \to \langle\sigma^2\rangle$.

checks:
- $W_R(k) \to 1$ for $kR \ll 1$: expand $\sin x - x\cos x = x^3/3 - x^5/30 + \dots$, so $W = 1 - x^2/10 + \dots$ (my check).
- a power law (notes [1.35], slide 52): with $P = Ak^n$ and the window cutting at $k \sim 1/r$, $\xi(r) \propto \int_0^{1/r}k^{2+n}dk \propto r^{-(3+n)}$.

## worked numbers

- galaxy scales: $\gamma = 1.8 = 3 + n$ gives $n = -1.2$ on small scales (notes p. 1.32; slide 56).
- large scales: $\xi \propto r^{-4}$ from [1.14] gives $n = 1$ (notes p. 1.28).
- normalisation: $\sigma(R)$ from galaxies is close to unity at $R = 8\,h^{-1}$ Mpc, hence the choice of $\sigma_8$; the current evaluation in the notes is $\sigma_8 \simeq 0.78$ [1.45b] (slide 66, Fig. 20).

![obscos deck ch1 s66](../../assets/images/obscos_deck_ch1_s66.png)
*Variance $\sigma_R$ of the galaxy distribution against wavenumber $k$ (bottom axis) and radius $R$ (top axis), rising from about 0.1 at $k \sim 0.01$ to about 2 at $k \sim 1\,h$ Mpc$^{-1}$; the drawn guide lines mark the levels $\sigma_R \simeq 1$ and $\simeq 0.8$ near $k \sim 0.15\,h$ Mpc$^{-1}$. Next to it, "a more precise current evaluation of the parameter: $\sigma_8 \approx 0.78$" (Rodighiero slides, Chapter 1, slide 66; course notes Fig. 20, p. 1.37).*

## why $P(k)$ and not $\xi(r)$

on large scales the modes are linear and evolve independently, while $\xi$ at any $r$ mixes many modes (notes p. 1.27). so "power-spectrum amplitudes on large scales are less affected by small-scale structure than correlation function estimates". measurement recipe (notes p. 1.30): density field from a redshift survey, Gaussian smoothing, FFT, bin in $k$.

## where it goes wrong

- reading $\sin kr/kr$ as a sharp cut. it oscillates and has negative lobes; the top-hat $W_R$ also rings. hence small wiggles in $\sigma(R)$ for steep spectra.
- confusing $P(k)$ (volume units) with $\Delta^2(k)$ (dimensionless). a flat $\Delta^2$ is $P \propto k^{-3}$, not white noise.
- using $\sigma_8$ of galaxies as $\sigma_8$ of mass: $\sigma_{8,gal} = b\,\sigma_{8,mass}$ for linear bias.
- forgetting that $P(k)$ alone describes the field fully only if it is Gaussian (random phases) (notes p. 1.28).

## what the professor stresses

- the "continuous fluid" viewpoint and why plane waves (slides 40, 44).
- the variance "does not tell us which waves contribute... the power spectrum instead tells us what scales contribute most to the field variance" (slide 46).
- [1.31], [1.32] boxed, "for a statistically homogeneous random field!" (slides 49, 50).
- $\sin kr/kr$ "operates as a window function" (slide 51).
- the normalisation through $\sigma_8$ and the top-hat window (slides 65, 66).

likely oral questions:
1. *derive the relation between $\xi$ and $P(k)$.* steps 3 to 5 above.
2. *what is $\sigma_8$ and why 8?* rms mass fluctuation in $8\,h^{-1}$ Mpc spheres; galaxies have $\sigma \approx 1$ there. current value about 0.8.
3. *if $\xi \propto r^{-\gamma}$, what is $n$?* $n = \gamma - 3$.

## see also

- [[Large-scale structure of the present-day universe]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Matter power spectrum and BAO]]
- [[Mass fluctuation spectrum and the Harrison-Zeldovich spectrum]]
- [[Galaxy power spectrum and Poisson shot noise]]
- [[Power spectrum as the diagonal covariance in Fourier space, and the two step inference]]
- [[Stationary and isotropic random fields, statistical homogeneity of cosmological fluctuations]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.2.1 to §1.2.2 p. 1.23 to 1.28 (PDF pages 55 to 60), eqs. [1.20] to [1.35]; p. 1.36 to 1.37 (PDF 68 to 69), eqs. [1.44], [1.45], [1.45b].
- Rodighiero slides, Chapter 1, slides 40 to 52, 65, 66.
- Wikipedia, [Matter power spectrum](https://en.wikipedia.org/wiki/Matter_power_spectrum).
- Tegmark M. et al. 2004, ApJ 606, 702, "The 3D power spectrum of galaxies from the SDSS", [arXiv:astro-ph/0310725](https://arxiv.org/abs/astro-ph/0310725).
