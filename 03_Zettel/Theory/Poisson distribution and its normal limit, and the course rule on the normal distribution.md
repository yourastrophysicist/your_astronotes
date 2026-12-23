---
title: "Poisson distribution and its normal limit, and the course rule on the normal distribution"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - statistics
  - poisson
  - exam
---

# Poisson distribution and its normal limit, and the course rule on the normal distribution

> *Photon counts are Poissonian, and for large counts a Gaussian with variance equal to the mean. Wrong answers on the normal distribution fail the exam.*

---

## Poisson
A discrete distribution for the number of events in a fixed interval, when they happen at a known constant mean rate and independently of the time since the last event,

$$P(k;\lambda) = \frac{\lambda^{k}e^{-\lambda}}{k!}, \qquad \langle k\rangle = \lambda, \qquad \mathrm{Var}(k) = \lambda .$$

## The normal limit
For large $\lambda$ the Poisson is well approximated by a normal distribution with mean $\lambda$ and variance $\lambda$, standard deviation $\sqrt\lambda$. At CCD count levels (thousands of electrons) this always holds, which is why the photon error is $\sqrt{N_e}$ and adds in quadrature with Gaussian readout noise.

## Where it is used in the pipeline
- only photoelectrons, the astrophysical signal, are Poissonian. The bias is not, so the square root is taken after debiasing;
- the variance is in electrons, so convert from ADU first;
- the flat lamp test compares the scatter of the factors with what photon noise alone allows.

## The course rule
Prof. Malavolta assumes every aspect of the normal distribution is known from bachelor courses. **Incorrect answers about the normal distribution fail the exam.** The notebook asks to check at least the Wikipedia sections *Descriptive statistics*, *Assumptions and validity* and *Parameter estimation* of the Poisson article.

Minimum to know cold for the normal distribution: the density $\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^2}$, mean, variance, the 68.3, 95.4 and 99.7% intervals at 1, 2 and 3 $\sigma$, FWHM $= 2\sqrt{2\ln 2}\,\sigma \simeq 2.355\,\sigma$, the error of the mean $\sigma/\sqrt N$, and that a sum of independent Gaussians is Gaussian with variances added.

---

## Wikipedia definitions

- **Poisson distribution**. The probability of a number of events in a fixed interval, for events at a constant mean rate and independent of the last one. ([Wikipedia](https://en.wikipedia.org/wiki/Poisson_distribution))
- **Normal distribution**. The continuous distribution with density $e^{-(x-\mu)^2/2\sigma^2}/\sigma\sqrt{2\pi}$. ([Wikipedia](https://en.wikipedia.org/wiki/Normal_distribution))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture03_science_analysis.pdf, p. 1 (Prof. Malavolta)
- [[Malavolta 03 - Science Frame Correction and Error Propagation]]
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]]
- [[Error of a calibrated science frame, readout, photon noise on the debiased frame and the master calibrations]]
- [[Normalise each flat before the median, a lamp that varies more than photon noise allows]]
- EXAM - Astrophysics Laboratory 2
- The "minimum to know" list is mine, not from the notebook.