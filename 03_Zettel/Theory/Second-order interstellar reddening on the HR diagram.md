---
layout: "default"
title: "Second-order interstellar reddening on the HR diagram"
---
the first-order extinction law $A_V = R_V E(B-V)$ with constant $R_V \approx 3.1$ shifts every star rigidly by the same vector on the HR/color-magnitude diagram. in real **broadband photometry**, however, both $A_V$ and $E(B-V)$ depend on the underlying stellar SED slope (temperature) and dust column, causing **roto-translation-stretching** of the observed HR diagram.

Source 2026: [[2026_Stars_and_stellar_populations]] (Deck 6 slides 11 to 23).

## physical origin inside a broadband filter

a broadband filter such as Johnson $B$, Johnson $V$, or HST `F435W` / `F555W` integrates photon flux across $\sim 1000\text{ Å}$. because interstellar dust extinction $A_\lambda$ increases steeply toward shorter wavelengths:
- a hot star (e.g. A0V) emits more flux on the **blue** side of the passband, so it suffers **larger effective absorption** $A_V$ and larger reddening than a cool star behind the exact same dust column.
- a cool star (e.g. M0V) concentrates flux on the **red** side of the passband, suffering **less effective absorption** inside the same filter.

consequently, the same dust column generates different $A_V$ and different $E(B-V) = A_B - A_V$ depending on stellar colour.

## empirical parameterizations

studied by Schmidt-Kaler (1961), Fernie, Dean et al., Cardelli et al., Fitzpatrick (1999), Grebel & Roberts (1995), McCall (2004), and Casagrande & VandenBerg (2014):

$$\boxed{\, R_V = 3.0 + 0.14\,(B-V)_0 + 0.025\,A_V \,}$$

at fixed $A_V$, $R_V$ shifts by $\sim 5\%$ from hot stars ($(B-V)_0 \simeq 0 \implies R_V \simeq 3.0$) to cool stars ($(B-V)_0 \simeq 1.5 \implies R_V \simeq 3.2$).

an alternative formulation easier to apply iteratively from observables is:

$$\boxed{\, R_V = 3.0 + 0.2\,(B-V)_0 + R_1\,E(B-V), \qquad R_1 = 0.026 - 0.007\,(B-V)_0 \,}$$

| Spectral type | $(B-V)_0$ | $R_1$ | $R_V$ at $E(B-V)=0.0$ | $R_V$ at $E(B-V)=1.0$ |
| :--- | :--- | :--- | :--- | :--- |
| O | $-0.30$ | $0.02810$ | $2.940$ | $2.968$ |
| A | $0.00$ | $0.02600$ | $3.000$ | $3.026$ |
| G | $0.65$ | $0.02145$ | $3.130$ | $3.151$ |
| M | $1.50$ | $0.01550$ | $3.300$ | $3.316$ |

operational steps: (1) estimate $(B-V)_0$, (2) compute $E(B-V)$ against unreddened models, (3) evaluate $R_V$, (4) compute $A_V = R_V E(B-V)$.

## effect on the HR diagram

- **first order**: rigid translation of the entire HR/CMD locus along a fixed slope $R_V = 3.1$.
- **second order**: **roto-translation-stretching**, where hot upper-MS stars and cool lower-MS/giant stars shift by vectors of different length and tilt, distorting cluster sequences (Bressan & Ortolani tracks).

## course figures

![obs26 stars-17](../../assets/images/obs26_stars-17.png)
*Second-order dependence of $R_V$ on $(B-V)_0$ and $A_V$ (Cassata/Ortolani, Observational Astrophysics 2026, slide 17).*

![obs26 stars-20](../../assets/images/obs26_stars-20.png)
*Roto-translation-stretching of the HR diagram under broadband reddening (Observational Astrophysics 2026, slide 20).*

## see also

- [[Interstellar absorption]]
- [[HR diagram]]
- [[Filter systems and bandpasses]]
