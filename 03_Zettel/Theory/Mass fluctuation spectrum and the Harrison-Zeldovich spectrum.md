---
layout: "default"
title: "Mass fluctuation spectrum and the Harrison-Zeldovich spectrum"
---
on large scales (beyond about 50 Mpc) the observed power spectrum is a power law $P(k) \propto k^n$ with $n \simeq 1$. since linear evolution keeps this shape, it is taken to be the **primordial power spectrum**. written in mass, it gives the **mass fluctuation spectrum** $\Delta(M) \propto M^{-(3+n)/6}$. the case $n = 1$ is the **Harrison-Zeldovich** (scale-invariant) spectrum.

## definition

Wikipedia: primordial fluctuations are "density variations in the early universe" thought to be the seeds of all structure ([Primordial fluctuations](https://en.wikipedia.org/wiki/Primordial_fluctuations)). there "$n_s$ is referred to as the scalar spectral index", "with $n_s = 1$ corresponding to scale invariant fluctuations", and the scale invariance is "not scale invariant in δ but in the comoving curvature perturbation ζ". the [Matter power spectrum](https://en.wikipedia.org/wiki/Matter_power_spectrum) article: "The simplest $P_0(k)$ is the Harrison–Zeldovich spectrum".

the professor's framing (notes §1.2.4, p. 1.34 to 1.36; slides 61 to 64):

$$\boxed{\,P(k) \propto k^n \quad \text{with} \quad n \simeq 1\,} \qquad [1.42]$$

"the spectral form observed on such large scales (>50 Mpc) is exactly the one originally present at very early epochs, that later evolved under the effect of self-gravity. For these reasons, the form [1.42] is called the primordial power-spectrum."

## where $n \simeq 1$ comes from in the data

the local $P(k)$ (2dFGRS, SDSS and others) is fitted by two power laws joined at $k \simeq 0.07\,h$ Mpc$^{-1}$ (about 20 Mpc) (notes [1.40], p. 1.32; slide 55):

$$\Delta^2(k) = \frac{P(k)k^3}{2\pi^2} \propto \frac{(k/k_1)^{1.8}}{1 + (k/k_2)^{-2.2}}, \qquad k_1 \simeq 0.2\,h\,\text{Mpc}^{-1},\ k_2 \simeq 0.03\,h\,\text{Mpc}^{-1} \qquad [1.40]$$

- small scales, $k \gg k_2$: $\Delta^2 \propto k^{1.8}$, so $P \propto k^{-1.2}$, $n = -1.2$, matching $\xi \propto r^{-1.8}$.
- large scales, $k \ll k_2$: $\Delta^2 \propto k^{1.8}k^{2.2} = k^4$, so $P \propto k$, $n = 1$, and $\xi \propto r^{-(3+n)} = r^{-4}$ [1.41], matching [1.14].

the turnover between the two regimes is the maximum of $P(k)$ "on a scale of $300\,h^{-1}$ Mpc" (notes Fig. 19, p. 1.33). physically it is the horizon at matter-radiation equality ([[Matter power spectrum and BAO]], [[Matter radiation equality]]).

![obscos deck ch1 s57](../../assets/images/obscos_deck_ch1_s57.png)
*Present-day $P(k)$ from CMB, SDSS galaxies, cluster abundance, weak lensing and the Lyman-$\alpha$ forest on one $\Lambda$CDM curve. the professor marks the slopes $n = 1$ on large scales (left of the peak) and $n = -1.2$ on small scales. Fig. 19 of the notes: "a very characteristic maximum on a scale of $300\,h^{-1}$ Mpc" (Rodighiero slides, Chapter 1, slide 57).*

## the derivation: mass fluctuation spectrum [1.43]

1. **mass and scale.** at fixed mean density $M \sim \langle\rho\rangle r^3$, so $r \sim M^{1/3}$.
2. **power law in $\xi$.** from [1.35], $\xi(r) \propto r^{-(3+n)}$, hence $\xi(M) \propto M^{-(3+n)/3}$.
3. **variance in mass.** $\xi(M) \propto \sigma^2(R) \propto \sigma^2(M)$, and the rms relative fluctuation is its square root:

   $$\boxed{\,\Delta(M) \equiv \frac{\delta\rho}{\rho}(M) \propto \xi^{1/2}(M) \propto M^{-(3+n)/6}\,} \qquad [1.43]$$

4. **$n = 1$.** $\Delta(M) \propto M^{-2/3}$.

check, the cosmological principle: $\Delta(M)$ must decrease with $M$ (no divergence on large scales), which needs $n > -3$. both $n = 1$ and $n = -1.2$ satisfy it.

## the derivation: why not white noise

1. **Poisson hypothesis.** suppose the fluctuations were random fluctuations in the number $N$ of mass units in a volume: $dN/N = N^{-1/2}$.
2. **in mass.** with $M \propto N$: $\Delta(M) = dM/M \sim M^{-1/2}$.
3. **compare with [1.43].** $-(3+n)/6 = -1/2$ gives $n = 0$: $P(k) = $ const, the **white-noise** spectrum, with $\xi \propto r^{-3}$ and $\xi(M) \propto M^{-1}$.
4. **conclusion.** the observed $n \simeq 1$ is not white noise. "The primordial power-spectrum has not to do with purely random fluctuations in the distribution of mass particles in the Universe" (slide 62): it requires a specific physical process, probably inflation.

## the derivation: why $n = 1$ is special

1. **density.** $\Delta^2(k) = k^3P(k)/2\pi^2 \propto k^{3+n}$.
2. **potential.** Poisson's equation in Fourier space, $k^2\Phi_k \propto \delta_k$, so $P_\Phi \propto k^{-4}P$ and

   $$\Delta^2_\Phi(k) = \frac{1}{2\pi^2}k^3P_\Phi(k) \propto k^{-4}\Delta^2(k) \propto k^{n-1}$$

3. **$n = 1$.** $\Delta^2_\Phi$ is independent of $k$: the potential fluctuation is the same on every scale, finite on both large and small scales (notes p. 1.36).

consequences listed in the notes: a much smaller $n$ would give huge metric perturbations on small scales, collapsing into black holes; $n = 1$ does not diverge on large scales; and (Section 8) the density contrast had the same amplitude on all scales when each scale entered the horizon. it is named after Harrison (1970) and Zel'dovich (1972) (slide 63).

the shape fixes nothing about the amplitude, which "has to be fixed by observations" (notes p. 1.36), through $\sigma_8$ ([[Power spectrum and correlation function as a Fourier pair]]).

## worked numbers

- between $10^{12}$ and $10^{15}\,M_\odot$ with $n = 1$ (my check): $\Delta$ drops by $(10^3)^{2/3} = 100$.
- with the small-scale $n = -1.2$ (my check): $\Delta \propto M^{-0.3}$, a drop of $10^{0.9} \approx 8$ over the same range. this flatness on galaxy scales is why small structures collapse nearly together in CDM.

## where it goes wrong

- calling the present small-scale slope $n = -1.2$ primordial. it is shaped by the transfer function (growth suppressed in the radiation era) and by non-linear evolution. only the large-scale $n \simeq 1$ is primordial.
- confusing $n$ (density spectrum, $P \propto k^n$) with the dimensionless curvature spectrum $\mathcal{P}_\mathcal{R} \propto k^{n_s - 1}$. scale invariance means $n_s = 1$ for both, but $\Delta^2$ of the density is $\propto k^4$ on large scales, not flat. see [[Scalar primordial power spectrum and spectral index]].
- the white-noise argument rules out Poisson seeds, not randomness: the primordial field is still a random (Gaussian) field.
- forgetting that Planck finds $n_s$ slightly below 1 (Wikipedia quotes $0.968 \pm 0.006$): nearly, not exactly, Harrison-Zeldovich.

## what the professor stresses

- the primordial power spectrum $P \propto k^n$, $n \approx 1$, is what we see above about 50 Mpc (slide 61).
- the mass fluctuation spectrum $\Delta(M) \sim M^{-(3+n)/6}$, $M^{-2/3}$ for $n = 1$ (slide 61).
- white noise $n = 0$ is excluded (slide 62).
- Harrison-Zeldovich and the finiteness of the potential ("alla lavagna", slides 63 and 64).

likely oral questions:
1. *what is the primordial power spectrum and how do we know it?* $P \propto k^n$ with $n \simeq 1$; it is the large-scale slope of the observed $P(k)$, preserved by linear evolution.
2. *why is $n = 1$ called scale invariant?* the potential fluctuations $\Delta^2_\Phi \propto k^{n-1}$ are the same on all scales.
3. *could the seeds be Poisson noise?* no: that is $n = 0$, $\Delta \propto M^{-1/2}$, not observed.

## see also

- [[Large-scale structure of the present-day universe]]
- [[Power spectrum and correlation function as a Fourier pair]]
- [[Matter power spectrum and BAO]]
- [[Scalar primordial power spectrum and spectral index]]
- [[Linear evolution of perturbations in expanding universe]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.2.3 p. 1.29 to 1.33 (PDF 61 to 65), eqs. [1.40], [1.41], Figs. 16 to 19; §1.2.4 p. 1.34 to 1.36 (PDF 66 to 68), eqs. [1.42], [1.43].
- Rodighiero slides, Chapter 1, slides 55 to 64.
- Wikipedia, [Primordial fluctuations](https://en.wikipedia.org/wiki/Primordial_fluctuations); [Matter power spectrum](https://en.wikipedia.org/wiki/Matter_power_spectrum).
- Harrison E. R. 1970, Phys. Rev. D 1, 2726; Zel'dovich Ya. B. 1972, MNRAS 160, 1P (pre-arXiv).
- Peacock J. A. & Dodds S. J. 1994, MNRAS 267, 1020, "Reconstructing the linear power spectrum of cosmological mass fluctuations", [arXiv:astro-ph/9311057](https://arxiv.org/abs/astro-ph/9311057).
- Tegmark M. et al. 2004, ApJ 606, 702, [arXiv:astro-ph/0310725](https://arxiv.org/abs/astro-ph/0310725).
