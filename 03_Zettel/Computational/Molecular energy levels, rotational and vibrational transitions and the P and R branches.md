---
title: "Molecular energy levels, rotational and vibrational transitions and the P and R branches"
type: zettel
created: 2026-11-03
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - radiative-transfer
  - spectroscopy
---

# Molecular energy levels, rotational and vibrational transitions and the P and R branches

> *Lines come from jumps between quantized levels. In atoms these are electronic, in molecules the infrared bands come from vibration with rotation on top, split into a P branch and an R branch.*

## Bohr model (slides 31 to 33)
Stationary states radiate nothing. A transition from $E_k$ to $E_j < E_k$ emits $E_k - E_j = h\tilde\nu$. With $L = n h/2\pi$,

$$E_n = -\frac{me^4}{8\epsilon_0^2h^2n^2} = -\frac{R_H hc}{n^2}, \qquad \nu = R_H\left(\frac{1}{j^2} - \frac{1}{k^2}\right),$$

$R_H = 1.097\times10^5\ {\rm cm^{-1}}$. Slide 33 shows the Lyman, Balmer and Paschen series.

## Rotation (slide 34)
Rigid rotor, $L = (h/2\pi)\sqrt{J(J+1)}$, so

$$E_J = BhcJ(J+1), \qquad B = \frac{h}{8\pi^2 Ic},$$

selection rule $\Delta J = \pm1$.

## Vibration and the bands (slides 35 to 36)
Harmonic levels $E_\upsilon = h\tilde\nu_k(\upsilon_k + 1/2)$, and together $E_{\upsilon,J} = BhcJ(J+1) + h\tilde\nu_k(\upsilon_k+1/2)$. A vibrational jump comes with $\Delta J = \pm1$ with about equal probability,

$$\nu = \nu_k + 2BJ', \ \ J' = 1,2,\dots \ (\Delta J = +1, \text{R branch}), \qquad \nu = \nu_k - 2B(J'+1), \ \ J' = 0,1,\dots \ (\Delta J = -1, \text{P branch}).$$

So lines are spaced by about $2B$ on both sides of a gap at the band centre $\nu_k$, where the Q branch ($\Delta J = 0$) is missing for a simple diatomic.

**Why it matters for atmospheres (mine).** Molecules like H$_2$O, CO$_2$, CH$_4$ and CO are identified in exoplanet spectra by these infrared bands, and line lists (ExoMol, HITRAN) are tables of exactly these transitions with their strengths $S$.

## Figures

![comp 2026-11-03 p33 hydrogen levels](../../assets/images/comp_2026-11-03_p33_hydrogen_levels.png)
*Energy levels of hydrogen with the Lyman, Balmer and Paschen series* (slide 33 of POD_CA26 Lecture 4)

![comp 2026-11-03 p34 rotational levels](../../assets/images/comp_2026-11-03_p34_rotational_levels.png)
*Rotational levels of a rigid rotor and the vibration-rotation band* (slide 34 of POD_CA26 Lecture 4)

![Hydrogen spectral series|600](https://commons.wikimedia.org/wiki/Special:FilePath/Hydrogen_spectrum.svg?width=700)
*The spectral series of hydrogen on a logarithmic scale* ([Commons file page](https://commons.wikimedia.org/wiki/File:Hydrogen_spectrum.svg), OrangeDog, CC BY-SA 3.0, as used on the Wikipedia article [Hydrogen spectral series](https://en.wikipedia.org/wiki/Hydrogen_spectral_series))

![R branch of nitric oxide|500](https://commons.wikimedia.org/wiki/Special:FilePath/NO_R-branch.png?width=600)
*R branch of NO, simulated, with lambda-doubling from the unpaired electron* ([Commons file page](https://commons.wikimedia.org/wiki/File:NO_R-branch.png), Petergans, CC BY-SA 3.0, as used on the Wikipedia article [Rotational–vibrational spectroscopy](https://en.wikipedia.org/wiki/Rotational–vibrational_spectroscopy))

---

## Wikipedia definitions

- **Hydrogen spectral series**. The emission lines of atomic hydrogen grouped by the lower level of the transition, with wavelengths given by the Rydberg formula. ([Wikipedia](https://en.wikipedia.org/wiki/Hydrogen_spectral_series))
- **Rotational-vibrational spectroscopy**. The infrared and Raman spectroscopy of gas-phase molecules in which transitions change both the vibrational and the rotational state. ([Wikipedia](https://en.wikipedia.org/wiki/Rotational%E2%80%93vibrational_spectroscopy))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Computational Astrophysics, Lecture 08
- **Prof source**: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, slides 31, 33, 34, 35
- [[Line broadening in planetary atmospheres, natural, pressure and Doppler, and where each dominates]]
- [[Atmospheric radiative transfer equation and Voigt profile]]
