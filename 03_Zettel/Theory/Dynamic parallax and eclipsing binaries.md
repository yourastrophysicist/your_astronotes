---
layout: "default"
title: "Dynamic parallax and eclipsing binaries"
---
binary stars provide two direct geometric distance methods that bridge trigonometric parallax and cluster main-sequence fitting: **dynamic parallax** for spatially resolved visual/interferometric binaries, and the **eclipsing binary method** for spatially unresolved double-lined spectroscopic eclipsing binaries.

## binary orbits and radial velocities

two stars of masses $m_1, m_2$ orbit their common barycenter at instantaneous separations $r_1, r_2$ obeying $r_1 m_1 = r_2 m_2$, and semi-major axes obeying $m_1 a_1 = m_2 a_2$.

the **relative orbit** (one star as seen from the other) has semi-major axis $a = a_1 + a_2$, and shares the same eccentricity $e = \sqrt{1 - b^2/a^2}$, orientation, inclination $i$, and orbital period $P$ as both barycentric orbits. Kepler's third law gives:

$$\frac{a^3}{P^2} = \frac{G(m_1 + m_2)}{4\pi^2}$$

spectroscopy measures only line-of-sight radial velocities (no spatial resolution needed). for circular orbits ($v_i = 2\pi a_i / P$), the observed radial velocity semi-amplitude is:

$$K_i = v_i \sin i = \frac{2\pi a_i \sin i}{P} = \frac{v_{r,i,\max} - v_{r,i,\min}}{2}$$

for non-circular orbits ($e \neq 0$):

$$a_i \sin i = \frac{K_i P}{2\pi}\sqrt{1 - e^2}$$

the ratio of semi-amplitudes directly gives the mass ratio:

$$q = \frac{K_1}{K_2} = \frac{v_1 \sin i}{v_2 \sin i} = \frac{a_1}{a_2} = \frac{m_2}{m_1}$$

worked example (slide 27): if a star's radial velocity varies between $v_{r,\max} = +56$ km/s and $v_{r,\min} = -22$ km/s, then $K_A = \frac{56 - (-22)}{2} = 39$ km/s.

![obs26 dist-26](../../assets/images/obs26_dist-26.png)
*Orbital inclination and line-of-sight velocity projection, including the eccentric-orbit relation (Cassata, Observational Astrophysics 2026, slide 26).*

![obs26 dist-27](../../assets/images/obs26_dist-27.png)
*Measuring radial velocity semi-amplitudes $K_i$ and mass ratio without spatially resolving the binary (Cassata, Observational Astrophysics 2026, slide 27).*

## dynamic parallax

for a visual or interferometric double star with measured period $P$ [yr] and angular semi-major axis $a['']$ of the relative orbit ($a = a_1 + a_2$):
1. estimate component masses $M_1, M_2$ [$M_\odot$] from colors, spectral types, or stellar models.
2. apply Kepler's third law in solar units:

   $$\frac{a[\text{AU}]^3}{P[\text{yr}]^2} = M_1 + M_2 \implies a[\text{AU}] = \left[(M_1 + M_2)\,P^2\right]^{1/3}$$

3. obtain distance from small-angle geometry:

   $$\boxed{\, d[\text{pc}] = \frac{a[\text{AU}]}{a['']} \,}$$

### worked examples

- **Sirius A-B** (slide 29): $P = 50$ yr, angular semi-major axis $a = 7.5''$ (major axis $\sim 15''$), $M_A = 2\,M_\odot$, $M_B = 1\,M_\odot$. Then $a = (3 \times 50^2)^{1/3} = 19.57$ AU, giving $d = 19.57 / 7.5 = 2.61$ pc.
- **Atlas binary in the Pleiades** (slide 30): main-sequence fitting gave $132 \pm 2$ pc (1950-1993), while Hipparcos parallaxes of 54 members gave $116 \pm 3$ pc (1997). Interferometry of Atlas measured $P = 0.795$ yr and $a = 12.9\text{ mas} = 0.0129''$. Iterating stellar-model masses with Kepler's third law converged to $M_{\rm tot} = 8.5\,M_\odot$, $a^3 = 5.37\text{ AU}^3$, $a = 1.75$ AU, and $d = 1.75 / 0.0129 = 135$ pc. Gaia later confirmed $d = 136-137$ pc, showing the Hipparcos Pleiades parallax had a systematic error.

## eclipsing binary method

for a spatially unresolved, double-lined spectroscopic eclipsing binary:
1. radial velocities give $q = K_1/K_2 = M_2/M_1$ and period $P$ (also from photometry).
2. eclipses constrain inclination $i \approx 90^\circ$ (treated as a free parameter in light-curve fitting), fixing $a = a_1 + a_2$ and total mass $M_{\rm tot} = a^3/P^2$, hence individual masses $M_1 = M_{\rm tot}/(1+q)$ and $M_2 = q M_1$.
3. eclipse depths and durations give relative radii $R_1/a$ and $R_2/a$, hence physical radii $R_1, R_2$.
4. spectral classification and photometry give effective temperatures $T_{1,\rm eff}, T_{2,\rm eff}$.
5. Stefan-Boltzmann law gives individual luminosities $L_i = 4\pi R_i^2 \sigma T_{i,\rm eff}^4$.
6. comparing total luminosity to total observed flux $F$ yields distance:

   $$\boxed{\, d = \sqrt{\frac{L_1 + L_2}{4\pi F}} \,}$$

### Pleiades benchmark: HD 23642 (Munari et al. 2004)

from a 28 cm telescope (photometry) and 1.93 m telescope at OHP (spectroscopy): $P = 2.46$ d, $K_1 \approx 95$ km/s, $K_2 \approx 135$ km/s $\implies q \approx 0.7$, $a \approx 0.055$ AU, $M_{\rm tot} = 3.7\,M_\odot$ ($M_1 = 2.17\,M_\odot$, $M_2 = 1.52\,M_\odot$), yielding $d = 132$ pc, independently confirming the longer Pleiades distance.

check on the slide numbers: with $\sin i = 1$, $a = (K_1 + K_2)P/2\pi$ gives $0.052$ AU for the 2026 values ($95 + 135$ km/s), while $0.055$ AU matches the 2025 values ($100 + 140$ km/s give $0.054$ AU). the slide updated $K_1, K_2$ and $M_2$ but kept $a$ and $M_{\rm tot}$, so quote the slide chain as written and know that the new $K$ values alone would lower $M_{\rm tot}$.

![obs26 dist-31](../../assets/images/obs26_dist-31.png)
*Eclipsing binary distance determination applied to HD 23642 in the Pleiades (Cassata, Observational Astrophysics 2026, slide 31).*

## where it goes wrong

- dynamic parallax relies on mass estimates from models or colors, though $a \propto M_{\rm tot}^{1/3}$ makes distance relatively insensitive to mass errors.
- eclipsing binary distances depend on $T_{\rm eff}^4$ via Stefan-Boltzmann, so accurate temperature calibration and dust extinction correction are critical.

## source

- Source 2026: [[2026_Distance_ladder]] (Deck 5 slides 23-31)

## see also

- [[Annual stellar parallax]]
- [[Spectroscopic parallax and main-sequence fitting]]
- [[Blackbody radiation and Stefan-Boltzmann]]
- [[Distance ladder derivations]]
- [[Observational_Astrophysics_MOC]]
