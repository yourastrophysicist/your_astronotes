---
layout: "default"
title: "2026_Distance_ladder"
course: "Observational Astrophysics"
source: "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\5. Distance ladder.pdf"
---
# 2026 Distance Ladder (Topic 5)


Direct PDFs: 5. Distance ladder.pdf | Hogg (2000) Distance measures in cosmology | [[2026_Distance_ladder_problems\|Worked Problems (2026/27)]]

Prof. Paolo Cassata, Observational Astrophysics, A.Y. 2026/27, University of Padova (77 slides).
Primary textbook sources cited on slide 1: J. O. Bennett, M. O. Donahue, N. Schneider & M. Voit, *The Cosmic Perspective*, Chap. 20; P. Schneider, *Extragalactic Astronomy and Cosmology*, 2nd ed., Chap. 3; D. W. Hogg (2000), *Distance measures in Cosmology* (slides 64-69).

Index: [[Observational_Astrophysics_MOC]]

## What changed vs 2025 deck


The 2026/27 deck has 77 slides (up from 76 in 2025/26). One new slide was inserted at slide 70 (shifting old slides 70-76 to 71-77), and several equations, numbers, and explanations were corrected or expanded:

- **Slide 4 (Venus transit)**: added explicit note "It's a parallax method".
- **Slide 6 (AU calibration)**: fixed symbol typo $a \approx 41.4 \times 10^6$ km to $d \approx 41.4 \times 10^6$ km.
- **Slide 7 (Annual parallax)**: added footnote clarifying that max distances in the Asiago/Paranal/HST/Gaia table are illustrative values at $p = \sigma$ from the quoted angular uncertainty, not instrumental distance limits.
- **Slide 14 (Wilson-Bappu effect)**: changed "strength of the CaII line" to "width of the CaII line" and labeled plot axes ($M_V$, $\log W_0$).
- **Slide 19 (RR Lyrae metallicity relation)**: updated the Gaia DR2 Muraveva et al. (2018) calibration from $M_V = 0.26[\text{Fe/H}] + 1.04$ to $M_V = (0.34 \pm 0.03)[\text{Fe/H}] + (1.17 \pm 0.04)$.
- **Slide 20 (Variable star comparison table)**: column header $M_V$ generalized to "Typical absolute mag"; Mira range expanded from "Few Mpc" to "Few Mpc to tens of Mpc".
- **Slides 25-27 (Binary orbits and radial velocities)**: reorganized across three slides. Slide 25 retitled "Relative orbit of a binary" with Kepler's third law $a^3/P^2 = G(m_1+m_2)/(4\pi^2)$. Slide 26 adds the eccentric-orbit relation $a_i \sin i = \frac{K_i P}{2\pi}\sqrt{1 - e^2}$. Slide 27 adds $K_i = (v_{r,i,\max} - v_{r,i,\min})/2$ with worked example $K_A = (56 - (-22))/2 = 39$ km/s and notes that the binary does not need to be spatially resolved.
- **Slide 28 (Dynamic parallax)**: added footnote specifying $a = a_1 + a_2$ is the semi-major axis of the relative orbit.
- **Slide 31 (Eclipsing binary method, HD 23642 in Pleiades)**: fixed star ID (`HD2362` to `HD23642`), changed $i \approx 90^\circ$ ($\sin i \approx 1$) to "$i \approx 90^\circ$ but free parameter", updated $K_1 \approx 95$ km/s, $K_2 \approx 135$ km/s (from 100 and 140 km/s), and $M_2 = 1.52\,M_\odot$ (from $1.59\,M_\odot$).
- **Slide 35 (Hubble 1925 Andromeda)**: changed explanation of why Hubble got $d \approx 285$ kpc (vs 780 kpc) from "didn't account for different metallicity" to "wrong calibration of period-L relation, photographic magnitudes".
- **Slide 37 (Supernovae Ia)**: fixed sign typo in $\log d[\text{pc}] = 51.3/5$ (was $-51.3/5$) and tempered "the edge of the Universe!" to "almost the edge of the Universe!".
- **Slide 50 (Hubble law table)**: corrected two recession velocities calculated from $\lambda_{\rm rest}(\text{H}\alpha) = 6562.8$ Å: NGC 3516 ($\lambda_{\rm obs} = 6614.0$ Å) changed from 2649 to 2349 km/s; NGC 3627 ($\lambda_{\rm obs} = 6579.0$ Å) changed from 696 to 740 km/s. Recomputing $c\,\Delta\lambda/\lambda_{\rm rest}$ gives 2339 km/s for NGC 3516, so 2349 is still off by 10 km/s; 740 km/s is right.
- **Slide 55 (Hubble law distance modulus)**: fixed major unit bug. Replaced $DM = 5\log(cz/H_0) - 5$ with $d = cz/H_0$ [Mpc] and $DM = 5\log(cz/H_0) + 25$.
- **Slide 62 (Age of the Universe)**: added explicit formulas for order-of-magnitude $t_H = 1/H_0$ and exact $t_0 = \frac{1}{H_0}\int_0^\infty \frac{dz}{(1+z)E(z)}$.
- **Slide 66 (Comoving vs proper distance)**: fixed inverted relation from "proper distance/(1+z)" to $D_C = (1+z) D_{\rm proper}$ (for proper distance at emission) and changed low-$z$ condition to $v \ll c$ or $z \ll 1$.
- **Slide 67 (Comoving distance)**: clarified Hubble parameter is proportional to the time derivative of $\log(a)$, $\dot{a}(t)/a(t)$.
- **Slide 68 (Angular diameter distance)**: broadened the ~8 kpc/arcsec rule of thumb from $z \sim 1.5$ to $1 < z < 3$.
- **Slide 70 (NEW)**: visual diagram of K-correction showing a spectrum at $z=0$ shifted redward (emitted in R-band, observed in J-band) and stretched by $2\times$ at $z=1$, annotated with $S_\nu = (1+z)\frac{L_{\nu(1+z)}}{4\pi D_L^2}$.
- **Slide 71 (was 70, K-correction)**: fixed conceptual error from "collects light from a broader range of rest-frame wavelengths" to "narrower range of rest-frame wavelengths".
- **Slide 75 (was 74, sub-mm K-correction)**: fixed title typo from "positive K-correction in sub-mm" to "negative K-correction in sub-mm".

---

## 1. Motivation and Solar System Rungs (Slides 1-6)


Why distances matter (slide 2):
1. Flux to luminosity: $F = \frac{L}{4\pi d^2}$.
2. Angular size to physical size: $D = \theta\, d$.
3. Masses and ages depend indirectly on luminosity and size.

Distance to Venus and AU calibration (slides 4-6; see [[AU calibration parallax and parsec]]):
- **Transit of Venus** (slide 4): observed at lower conjunction near an orbital node from two Earth locations; a parallax method that does not require knowing the Earth-Sun distance beforehand.
- **Radar ranging** (slide 5): at inferior conjunction, $d = \frac{c\,\Delta t}{2}$. Received flux scales as $F_{\rm received} \propto \frac{1}{(4\pi d^2)^2} F_{\rm transmitted} \propto d^{-4}$, limiting radar to nearby solar system bodies.
- **Kepler's third law** (slide 6): $\left(\frac{P_V}{P_E}\right)^2 = \left(\frac{a_V}{a_E}\right)^3$ with $a_V = a_E - d$ gives

  $$a_E = \frac{d}{1 - (P_V/P_E)^{2/3}}$$

  Using $d \approx 41.4 \times 10^6$ km, $P_V \approx 0.615$ yr, $P_E \approx 1$ yr gives $1 - (P_V/P_E)^{2/3} \approx 0.277$ and $1\text{ AU} = a_E \approx 149.6 \times 10^6$ km.

---

## 2. Annual Stellar Parallax (Slides 7-9)


See [[Annual stellar parallax]].
- Definition (slide 7): $1\text{ pc}$ is the distance at which $1\text{ AU}$ subtends $1''$, so $1\text{ pc} = 206\,265\text{ AU}$ and $d[\text{pc}] = 1/p['']$.
- Rough positional uncertainty: $\sigma \approx \frac{\text{FWHM}_{\rm PSF}}{\text{S/N}}$. For $\text{S/N} \sim 5$ and $p = \sigma$ (illustrative only, not instrumental limits):
  - Asiago: $\text{FWHM} = 1''$, $\sigma = 0.2''$, $d_{\max} = 5$ pc (~50 stars)
  - Paranal: $\text{FWHM} = 0.3''$, $\sigma = 0.06''$, $d_{\max} = 17$ pc (~500 stars)
  - HST: $\text{FWHM} = 0.1''$, $\sigma = 0.02''$, $d_{\max} = 50$ pc (~80,000 faint stars)
  - Gaia: $\sigma = 10^{-4}{}''$, $d_{\max} = 10$ kpc (whole galaxy)
- Apparent annual path (slide 8): ellipse in general, circle at ecliptic pole, line segment on ecliptic, combined with proper motion.
- Long-baseline parallax (slide 9): New Horizons observation of Proxima Centauri from $7 \times 10^9$ km ($\sim 50$ AU).

---

## 3. Standard Candles, Main-Sequence Fitting, and Wilson-Bappu (Slides 10-14)


- Standard candle principle (slides 10-11): $d = \sqrt{\frac{L}{4\pi F}}$. Worked example (slide 11): solar-type star with $F = 1.0 \times 10^{-12}\text{ W/m}^2$ gives $D = 5.5 \times 10^{18}$ m ($\approx 179$ pc).
- **Main-sequence fitting** (slides 12-13; see [[Spectroscopic parallax and main-sequence fitting]]): recognize spectral type / cluster MS to assign intrinsic $L$; dust extinction between observer and standard candle biases distances upward if uncorrected.
- **Wilson-Bappu effect** (slide 14; see [[Wilson-Bappu effect]]): for cool F, G, K, M stars, the width $W_0$ of the Ca II emission line correlates with absolute magnitude:

  $$M_V = 33.2 - 18.0 \log_{10}(W_0)$$

  Limitations: F/G/K/M stars only; depends on metallicity and stellar activity.

---

## 4. Variable Stars and Galactic Structure (Slides 15-22)


- **Cepheids** (slides 15-17; see [[Cepheid period-luminosity relation]]): Henrietta Swan Leavitt (1908-1912) measured SMC Cepheids (all at approximately the same distance) and found the tight Period-Luminosity relation. Calibrated absolutely via nearby Cepheids with parallax (Hertzsprung 1913, Shapley 1920).
- **Instability strip and other variables** (slides 18-20; see [[Variable stars as standard candles]]):
  - Mira: $P \sim 100-500$ d (slide 20; ~200-1000 d on slide 18), $M \sim -2$ to $-7$, reach few Mpc to tens of Mpc in IR.
  - Classical Cepheids (Pop I): $P \sim 1-100$ d, $M \sim -3$ to $-6$, reach ~30-40 Mpc with HST/JWST.
  - Type II Cepheids: $P \sim 1-50$ d, $M \sim -1$ to $-4$, reach a few Mpc.
  - RR Lyrae (Pop II): $P \sim 0.2-1$ d, $M_V \sim +0.6$ to $+0.8$, reliable to ~100 kpc. Metallicity dependence from Gaia DR2 (Muraveva et al. 2018, slide 19):

  $$M_V = (0.34 \pm 0.03)[\text{Fe/H}] + (1.17 \pm 0.04)$$

  - $\delta$ Scuti / SX Phoenicis: hours, $M \sim +2$ to $+4$, kpc scale only.
- **Galactic structure** (slides 21-22): Shapley used globular cluster RR Lyrae ($M_V = 0.15[\text{m/H}] + 0.84$, Harris 1976; Racine & Harris 1989) to show globular clusters are spherically distributed around a center $\sim 8$ kpc away, overturning Herschel's Sun-centered model (which was biased by disk dust). 21 cm radio observations trace spiral arms; stellar orbits combine Doppler radial velocity and proper motion (which requires distance to convert to tangential speed).

![obs26 dist-19](../../../assets/images/obs26_dist-19.png)
*Luminosity-metallicity relation for RR Lyrae updated to Gaia DR2 Muraveva et al. (2018) (Cassata, Observational Astrophysics 2026, slide 19).*

---

## 5. Binary Stars, Dynamic Parallax, and Eclipsing Binaries (Slides 23-31)


See [[Dynamic parallax and eclipsing binaries]].
- **Orbits around barycenter and relative orbit** (slides 23-25): $r_1 m_1 = r_2 m_2$, $m_1 a_1 = m_2 a_2$. Relative orbit semi-major axis $a = a_1 + a_2$ shares the same eccentricity $e = \sqrt{1 - b^2/a^2}$, orientation, inclination, and period $P$:

  $$\frac{a^3}{P^2} = \frac{G(m_1 + m_2)}{4\pi^2}$$

- **Radial velocities and inclination** (slides 26-27): for circular orbits $v_i = 2\pi a_i / P$, line-of-sight semi-amplitude $K_i = v_i \sin i = \frac{2\pi a_i \sin i}{P}$, with $K_i = \frac{v_{r,i,\max} - v_{r,i,\min}}{2}$ (worked example: $K_A = (56 - (-22))/2 = 39$ km/s). For eccentric orbits ($e \neq 0$):

  $$a_i \sin i = \frac{K_i P}{2\pi}\sqrt{1 - e^2}$$

  Mass ratio from radial velocities alone (no spatial resolution needed): $\frac{K_1}{K_2} = \frac{a_1}{a_2} = \frac{m_2}{m_1}$.
- **Dynamic parallax** (slides 28-30): measure angular semi-major axis $a['']$ of the relative orbit and period $P$ [yr]; estimate $M_1 + M_2$ [$M_\odot$] from colors/models; compute $a[\text{AU}] = [(M_1+M_2)P^2]^{1/3}$ and $d[\text{pc}] = a[\text{AU}]/a['']$.
  - Sirius A-B (slide 29): $P = 50$ yr, $a = 7.5''$, $M_A = 2\,M_\odot$, $M_B = 1\,M_\odot \implies a = 19.6$ AU, $d = 2.61$ pc.
  - Atlas binary in Pleiades (slide 30): resolved the Pleiades distance controversy between MS fitting ($132 \pm 2$ pc) and Hipparcos ($116 \pm 3$ pc). With $P = 0.795$ yr, $a = 12.9$ mas, iterative mass estimate $M_{\rm tot} = 8.5\,M_\odot \implies a^3 = 5.37\text{ AU}^3$, $a = 1.75$ AU, $d = 135$ pc (confirmed by Gaia at $136-137$ pc).
- **Eclipsing binary method** (slide 31): HD 23642 in the Pleiades (Munari et al. 2004). Spatially unresolved; $P = 2.46$ d, $K_1 \approx 95$ km/s, $K_2 \approx 135$ km/s $\implies q = K_1/K_2 \approx 0.7$, $a \approx 0.055$ AU, $M_{\rm tot} = 3.7\,M_\odot$ ($M_1 = 2.17\,M_\odot$, $M_2 = 1.52\,M_\odot$). Eclipse depth/duration gives $R_1/a, R_2/a$; spectroscopy + photometry gives $T_{1,\rm eff}, T_{2,\rm eff}$; Stefan-Boltzmann $L_i = 4\pi R_i^2 \sigma T_{i,\rm eff}^4$ and observed total flux $F$ yield $d = \sqrt{\frac{L_1+L_2}{4\pi F}} = 132$ pc. The new $K$ values give $a\sin i = (K_1+K_2)P/2\pi = 0.052$ AU, not the 0.055 AU kept from 2025 (which follows from the old 100 and 140 km/s); see [[Dynamic parallax and eclipsing binaries]].

---

## 6. TRGB and Galactic/Extragalactic Overlap (Slides 32-35)


See [[TRGB tip of the red giant branch]].
- **TRGB** (slide 32): stars of $0.8-2\,M_\odot$ develop a growing degenerate He core on the RGB. When $M_{\rm core} = 0.45\,M_\odot$, the helium flash ignites and luminosity drops onto the horizontal branch, fixing a sharp cutoff at $M_I = -4$. Minimizes metallicity dependence and interstellar extinction in $I$-band; reaches ~20 Mpc with HST/JWST (at 20 Mpc, $m_I = 27.5$; a 30 pc GC subtends $0.3''$, so RGB is not resolvable even from space).
- **Overlapping methods** (slide 34):
  - Classical Cepheids (Pop I, disk): $P = 3-50$ d, $M_V \sim -2$ to $-5$; at HST limit $m_V = 27$ for $M_V = -5$, $\log d = 7.4 \implies d \approx 25$ Mpc.
  - Pop II Cepheids (bulge, GC): $P = 1-20$ d, $M_V \sim -0.5$ to $-2.5$; for $M_V = -2$, $m - M = 29 \implies d \approx 6$ Mpc.
  - TRGB examples: NGC 4258 ($m_{I,\rm TRGB} \approx 25.2$, $d = 7$ Mpc, Madore+08); NGC 4605 ($m_{I,\rm TRGB} \approx 24.7$, $d = 5.55$ Mpc, Rizzi+07).
- **Hubble 1925 Andromeda** (slide 35): Cepheids in M31 proved it is an external galaxy; Hubble obtained $d \approx 285$ kpc (vs modern 780 kpc) due to wrong calibration of the P-L relation and photographic magnitudes.

---

## 7. Type Ia Supernovae (Slides 36-44)


See [[Type Ia supernovae as standard candles]].
- Peak luminosity (slides 36-37): $L_{\rm peak} = 10^{43.25}\text{ erg/s} \approx 2 \times 10^{43}\text{ erg/s} \approx 5 \times 10^9\,L_\odot$; $M_{B,\max} = -19.3 \pm 0.3$ mag, $M_{V,\max} = -19.6 \pm 0.3$ mag. At $m_{\rm lim} = 27$ ($M_B = -19.3$), $\log d[\text{pc}] = 51.3/5 = 10.26 \implies d \approx 18$ Gpc (14-16 mag deeper in DM than Cepheids).
- Physical mechanism (slides 38-39): low-mass binary ($< 8\,M_\odot$; Raghavan+10: 44% of solar-type stars are in multiple systems, 33% in pairs). Star A evolves onto RGB, fills Roche lobe, loses envelope to become a C/O white dwarf; star B evolves onto RGB and transfers mass back onto the WD until it reaches the Chandrasekhar limit ($1.4\,M_\odot$), triggering degenerate carbon ignition and thermonuclear runaway.
- Calibration and standardization (slides 40-41): calibrated in hosts with known DM (e.g. 27 Cepheids in IC 4182, Sandage+92). Peak brightness correlates with post-peak decline rate via $^{56}\text{Ni}$ yield (Phillips+93), making SNe Ia **standardizable** candles.
- Rates and limitations (slides 43-44): $\sim 2 \times 10^{11}$ galaxies $\times (3 \times 10^{-3}\text{ yr}^{-1}) \sim 6 \times 10^8$ SN Ia/yr in the observable Universe, but only hundreds (nearby), thousands ($0.1 < z < 1$), or dozens ($z > 1$) are observed per year. Not every galaxy hosts a SN Ia, so redshifts are needed to go further.

---

## 8. Redshift, Hubble Law, and Cosmic Expansion (Slides 45-63)


See [[Hubble flow distances]] and [[Distance ladder derivations]].
- **Redshift** (slides 45-48): $z = \frac{\lambda_{\rm obs} - \lambda_0}{\lambda_0}$. Special relativity: $1 + z = \sqrt{\frac{1+v/c}{1-v/c}}$, reducing to $z \approx v/c$ for $v \ll c$. Worked example (slide 48): $\text{H}\alpha$ at 662.9 nm ($\lambda_{\rm rest} = 656.3$ nm) and $\text{H}\beta$ at 491.0 nm ($\lambda_{\rm rest} = 486.1$ nm) both give $z \approx 0.0101$, $v \approx 3020$ km/s.
- **Hubble law** (slides 49-55): Hubble (1929) got $H_0 = 500$ km/s/Mpc due to underestimated distances; M31 is blueshifted. Modern Hubble diagram (Betoule+14, slide 54). For $z \ll 1$ with $d = cz/H_0$ in Mpc (slide 55):

  $$DM = 5\log_{10}\!\left(\frac{cz}{H_0}\right) + 25$$

- **Caveats** (slides 56-58):
  1. Depends on cosmological parameters, especially $H_0$ (73 vs 67.5 km/s/Mpc): a 10% error on $H_0$ gives a 10% error on $d$ and a 20% error on $L$ ($\Delta L/L = 2\Delta d/d$).
  2. Peculiar velocities: $v_{\rm redshift} = H_0 d + v_{\rm pec}$, with $v_{\rm pec} \sim 200-500$ km/s. Since $cz \approx 3000$ km/s at $z = 0.01$, Cassata recommends using Hubble law distances only at $z > 0.1$.
- **Dark energy** (slide 59): SNe Ia at $z > 1$ appear fainter (more distant) than low-$z$ extrapolation, revealing accelerated expansion (2011 Nobel Prize: Riess, Perlmutter, Schmidt).
- **Age of the Universe** (slide 62): order of magnitude $t_H = 1/H_0$ ($\approx 14.0$ Gyr for $H_0 = 70$ km/s/Mpc); exact age:

  $$t_0 = \frac{1}{H_0} \int_0^\infty \frac{dz}{(1+z)E(z)}$$

- **Ladder recap** (slide 63): each rung overlaps adjacent ones; any systematic error (dust, metallicity, evolution) propagates up the entire chain.

---

## 9. Cosmological Distance Measures (Slides 64-69)


Following Hogg (2000); see [[Radial comoving distance]], [[Angular diameter distance]], [[Luminosity distance]].
- **Key scales** (slide 65): $H_0 = 100\,h\text{ km s}^{-1}\text{ Mpc}^{-1}$, Hubble distance $D_H = c/H_0 = 3000\,h^{-1}$ Mpc, Hubble time $t_H = 1/H_0 = 9.78 \times 10^9\,h^{-1}$ yr, density parameters $\Omega_M = \frac{8\pi G \rho_0}{3H_0^2}$, $\Omega_\Lambda = \frac{\Lambda c^2}{3H_0^2}$, $\Omega_M + \Omega_\Lambda + \Omega_k = 1$.
- **Redshift and comoving vs proper distance** (slide 66): $1+z = a(t_0)/a(t_e)$; $D_C = (1+z)D_{\rm proper}$ (for proper distance at emission; neither $D_{\rm proper}$ nor $D_C$ is directly observable).
- **Comoving distance** (slide 67): $E(z) = \sqrt{\Omega_M(1+z)^3 + \Omega_k(1+z)^2 + \Omega_\Lambda}$, $H(z) = H_0 E(z)$,

  $$D_C = D_H \int_0^z \frac{dz'}{E(z')}$$

  Transverse comoving distance $D_M = D_C$ for a flat universe ($\Omega_k = 0$).
- **Angular diameter distance** (slide 68): $D_A = \frac{D_M}{1+z}$ (observable). Turns over near $z \sim 1$ if $\Omega_M > 0$; apparent size increases after $z \sim 1.5$. Conversion $R[\text{kpc}] = \frac{r['']}{206\,265} D_A[\text{kpc}]$ (typically $\sim 8$ kpc/arcsec at $1 < z < 3$).
- **Luminosity distance** (slide 69): $D_L = \sqrt{\frac{L}{4\pi S}} = (1+z)D_M = (1+z)^2 D_A$ (observable, monotonically increasing).

---

## 10. K-Correction and Surface Brightness Dimming (Slides 70-77)


- **K-correction** (slides 70-75; see [[K-correction]]): placing an object at redshift $z$ shifts its SED redward and stretches it in wavelength, so a fixed observed bandpass samples a narrower rest-frame wavelength range.
  - Per unit frequency: $S_\nu = (1+z)\frac{L_{\nu(1+z)}}{4\pi D_L^2}$.
  - Per unit wavelength: $S_\lambda = \frac{1}{1+z}\frac{L_{\lambda/(1+z)}}{4\pi D_L^2}$.
  - Magnitude form: $m = M + DM + K$, with

  $$K = -2.5\log_{10}\!\left[(1+z)\frac{L_{\nu(1+z)}}{L_\nu}\right] = -2.5\log_{10}\!\left[\frac{1}{1+z}\frac{L_{\lambda/(1+z)}}{L_\lambda}\right]$$

  - Notes (slides 74-75): always defined between two photometric bands (e.g. observed $K$-band at $2.2\,\mu$m samples rest $J$-band at $1.1\,\mu$m for $z \sim 1$); does not apply to integrated spectral line fluxes; **negative K-correction in the sub-mm** (1100 $\mu$m, C. Casey) makes high-$z$ dusty galaxies nearly constant in flux across $z \sim 1-8$.

![obs26 dist-70](../../../assets/images/obs26_dist-70.png)
*Redshift shift and 2x wavelength stretch of a galaxy spectrum from $z=0$ to $z=1$ across fixed photometric bands (Cassata, Observational Astrophysics 2026, slide 70).*

![obs26 dist-75](../../../assets/images/obs26_dist-75.png)
*Negative K-correction in the sub-millimeter (1100 micron) compensating distance dimming at high redshift (Cassata, Observational Astrophysics 2026, slide 75).*

- **Surface brightness dimming** (slides 76-77; see [[Surface brightness dimming]]): in a static universe $SB \propto F/\Omega = \text{const}$, but in an expanding universe $F = L/(4\pi D_L^2)$ and $\Omega = A/D_A^2$ give

  $$SB_{\rm obs} = \frac{SB_{\rm int}}{(1+z)^4}, \qquad \mu_{\rm obs} = \mu_{\rm int} + 10\log_{10}(1+z)$$

  Dimming $\Delta\mu$: $3.0$ ($z=1$), $4.8$ ($z=2$), $7.8$ ($z=5$), $10.4\text{ mag/arcsec}^2$ ($z=10$). Galaxies at $z \sim 10$ remain detectable because they are compact ($R_e \lesssim 1$ kpc, $r_e < 0.1''$), young and UV-bright (rest UV observed in optical/NIR), total fluxes can be extrapolated from detected cores, and deep exposures reach $\sim 30$ mag.

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[AU calibration parallax and parsec]]
- [[Annual stellar parallax]]
- [[Spectroscopic parallax and main-sequence fitting]]
- [[Wilson-Bappu effect]]
- [[Cepheid period-luminosity relation]]
- [[Variable stars as standard candles]]
- [[Dynamic parallax and eclipsing binaries]]
- [[TRGB tip of the red giant branch]]
- [[Type Ia supernovae as standard candles]]
- [[Hubble flow distances]]
- [[Distance ladder derivations]]
- [[Radial comoving distance]]
- [[Angular diameter distance]]
- [[2026_Distance_ladder_problems]]
- [[Luminosity distance]]
- [[K-correction]]
- [[Surface brightness dimming]]
