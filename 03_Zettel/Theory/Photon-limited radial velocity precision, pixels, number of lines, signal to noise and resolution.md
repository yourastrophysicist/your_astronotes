---
title: "Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution"
type: zettel
created: 2026-11-16
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - instrumentation
---

# Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution
> *One spectral line on one pixel is worth thousands of m/s. The 1 m/s and 10 cm/s levels come from averaging thousands of lines at high signal to noise, on an instrument that does not move.*

---

## In class (16 Nov 2026)

### One line, one pixel
- On the detector a line has an $x, y$ position. What is measured is its shift $\Delta x$ from one spectrum to the next, turned into $\Delta\lambda$ and then, with Doppler, into $\Delta v$.
- Resolving power $R = \lambda/\Delta\lambda$, and Nyquist sampling puts one resolution element on at least two pixels.
- Example. $R = 50\,000$ at 5500 Å gives $\Delta\lambda = 0.11$ Å. With 15 μm pixels, one pixel is about **3000 m/s**, since $c/(2R) = 3000$ m/s.

| Target precision | Fraction of a pixel |
|---|---|
| 10 m/s | 1/300 |
| 1 m/s | 1/3000 |
| 10 cm/s | 1/30\,000 |

(computed by me, in class the last two were said as "a thousandth" and "a ten thousandth". The 2026 deck p. 28 has the same slip, it writes 1 m/s as "1/1000 pixel" but gives $5\times10^{-7}$ cm on the same line, which is 1/3000 of a 15 μm pixel. Its table on p. 29 lists the velocity per pixel from 150 km/s at $R = 1000$ to 300 m/s at $R = 500\,000$.)

### What saves the method
- **Number of lines.** Every line shares the same Doppler shift, so the error on the shift falls as $\sigma_{\rm line}/\sqrt{N_{\rm lines}}$. A wider wavelength range holds more lines, but at fixed detector size higher $R$ means a narrower range, a real design trade-off.
- **Signal to noise.** Photon counts are Poisson, $\sigma_I = \sqrt I$, so $S/N \propto \sqrt I \propto \sqrt{t_{\rm exp}}$. The RV error falls with $S/N$, but each doubling of $S/N$ costs four times the exposure, so there is a point where longer exposures are not worth it.
- **Resolution.** Narrower resolution elements centre each line better.

Together, for photon noise alone,

$$\sigma_{RV} \propto \frac{1}{S/N}\,R^{-3/2}\,B^{-1/2}$$

with $B$ the wavelength coverage in Å. The 2026 deck (p. 33) writes $\sigma = C\,(S/N)^{-1}R^{-3/2}(\Delta\lambda)^{-1/2}$ m/s with **$C \approx 2.4\times10^{11}$**, and for $R = 110\,000$, $S/N = 150$ and **$\Delta\lambda = 2000$ Å** gives 2 m/s ("100 Å" in class was misheard). The numbers give 0.98 m/s (my check), so read it as 1 to 2 m/s.
- **Exposure cost.** The deck (p. 32) writes "$S/N \propto t^2$", which should read $t_{\rm exp} \propto (S/N)^2$, consistent with $S/N = \sqrt{I}$ on p. 31.
- **Stellar terms (p. 38).** $\sigma \approx C\,(S/N)^{-1}R^{-3/2}(\Delta\lambda)^{-1/2}(v\sin i/2)^{-1}f(T_{\rm eff})$ as printed, $v\sin i$ in km/s, $f \approx 1$ for solar type, 3 for A type, 0.5 for M type (line density). The error has to grow with $v\sin i$, so the printed exponent $-1$ is probably $+1$. Ask before using it.

### Star and instrument
- The scaling assumes many narrow lines. Stars hotter than about F5 have few lines and rotate fast, so the precision collapses (see [[Giant planet occurrence rising with stellar mass, and why early-type stars are hard radial velocity targets]]).
- The photon limit is reached only if the spectrograph is stable at the same level, see [[Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal]].

---

> [!check] Settled by the deck (23 Nov)
> The 2 m/s example uses the slide's own constant $C \approx 2.4\times10^{11}$ and 2000 Å of coverage, which gives about 1 m/s. My earlier 2.6 cm/s came from the constant $1.45\times10^9$ and 100 Å, neither of which is on the slide, so drop it.

![exo 2026-11-16 p28 pixel velocity](../../assets/images/exo_2026-11-16_p28_pixel_velocity.png)
*Velocity per pixel at $R = 50\,000$* (p. 28 of lecture_EP_16_11_2026.pdf).

![exo 2026-11-16 p33 precision formula](../../assets/images/exo_2026-11-16_p33_precision_formula.png)
*The precision formula and its constant* (p. 33 of lecture_EP_16_11_2026.pdf).

![exo 2026-11-16 p38 precision stellar terms](../../assets/images/exo_2026-11-16_p38_precision_stellar_terms.png)
*Dependence on $v\sin i$ and line density* (p. 38 of lecture_EP_16_11_2026.pdf).

---

## Machine-checked in Lean (2026-11-23)


- `velocity_per_pixel` and `one_mps_fraction` check the 3000 m/s per pixel at $R = 50\,000$ and 5500 Å, and that 1 m/s is 1/3000 of a pixel ($5\times10^{-7}$ cm on 15 μm), not 1/1000.
- `variance_mean_of_lines` proves that the mean of $N$ pairwise independent line shifts, each of variance $\sigma^2$, has variance $\sigma^2/N$. That is the $1/\sqrt{N_{\rm lines}}$ of slide 30, for real random variables in Mathlib's probability theory.
- `exposure_for_double_snr` proves that with $S/N = \sqrt{rt}$, doubling $S/N$ is the same as four times the exposure, so $t \propto (S/N)^2$.
- `slide33_sigma` proves $0.98 < \sigma < 0.99$ m/s for the slide's own constant and numbers, against the 2 m/s written on p. 33.
- Still informal: the $R^{-3/2}$ and $(\Delta\lambda)^{-1/2}$ scaling itself, which comes from line-shape physics, and the constant $C$.

---

## Wikipedia definitions
- **Nyquist-Shannon sampling theorem**. A signal can be reconstructed exactly if it is sampled at a rate of at least twice its highest frequency. ([Wikipedia](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem))
- **Shot noise**. Noise from the discrete nature of photons, Poisson distributed, with standard deviation equal to the square root of the mean count. ([Wikipedia](https://en.wikipedia.org/wiki/Shot_noise))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-16 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_17_11_2025.pdf, slides 12 to 13 (2025/2026 deck) and lecture_EP_16_11_2026.pdf, slides 25 to 38 (this year)
- [[Radial velocity from stellar spectra]]
- [[Dispersion and spectral resolution]]
- [[CCD detectors and SNR]]
- [[Stellar activity signals and radial velocity jitter mitigation]]
