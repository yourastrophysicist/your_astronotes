---
layout: "default"
title: "2026_Spherical_astronomy_notes"
course: "Observational Astrophysics"
source: "C:/Users/user/Documents/Projects/1st_Semester/OBSERVATIONAL ASTROPHYSICS/2026-27/Spherical astronomy v0.1 9oct26.pdf"
---
# spherical astronomy - Paolo Cassata, 2026/27 lecture notes (v0.1, 9 Oct 2026)


Direct PDFs: Spherical astronomy v0.1 9oct26.pdf | 1.1 Spherical astronomy part 1.pdf | 1.2 Spherical astronomy part 2.pdf

*Observational Astrophysics A.Y. 2026/2027, University of Padova (49 pages; initial draft compiled with Thomas Prins).*

index: [[Observational_Astrophysics_MOC]]

this chapter connects a direction on the sky to an observing site and an instant of time. it builds spherical geometry from first principles and carries it through coordinate transformations, telescope mounts and active optics, culmination and rise/set, airmass and observing windows, solar and sidereal time, and the full astrometric correction chain from catalog coordinates to the apparent topocentric direction at the telescope.

---

## section 1 - geometry of the celestial sphere (pp. 2-7)


- **celestial sphere**: directional unit sphere; two angular coordinates specify a direction, and angular proximity does not imply physical proximity.
- **great circle vs small circle**: intersection of a sphere with a plane through (great) or not through (small) the center. shortest distance between two non-antipodal points is the shorter great-circle arc.
- **spherical triangle**: vertices $A, B, C$ and opposite sides $a, b, c$ (central angles in radians, $\lvert AB\rvert = rc$).

  $$A + B + C > 180^\circ, \qquad E = A + B + C - 180^\circ \quad ([E] = \text{rad}), \qquad \text{Area}(ABC) = E r^2$$

- **cartesian rotation derivation**: spherical coordinates $(\psi, \theta)$ on a unit sphere rotated by $\chi$ around the $x$-axis give the three master rotation equations:

  $$\cos\psi'\cos\theta' = \cos\psi\cos\theta$$

  $$\sin\psi'\cos\theta' = \sin\psi\cos\theta\cos\chi + \sin\theta\sin\chi$$

  $$\sin\theta' = \sin\theta\cos\chi - \sin\psi\cos\theta\sin\chi$$

- setting $\psi = A - 90^\circ$, $\theta = 90^\circ - b$, $\chi = c$, $\psi' = 90^\circ - B$, $\theta' = 90^\circ - a$ yields the **spherical sine rule** and **spherical cosine rule**:

  $$\frac{\sin a}{\sin A} = \frac{\sin b}{\sin B} = \frac{\sin c}{\sin C}, \qquad \cos a = \cos b\cos c + \sin b\sin c\cos A$$

- **geographic coordinates and great-circle distance**: latitude $\phi \in [-90^\circ, +90^\circ]$ (north positive, equals the altitude of the visible celestial pole), longitude $\lambda \in [-180^\circ, +180^\circ]$ (east positive). great-circle separation $\theta$:

  $$\cos\theta = \sin\phi_1\sin\phi_2 + \cos\phi_1\cos\phi_2\cos(\lambda_1 - \lambda_2)$$

- **worked example (Helsinki to La Palma)**: $\phi_1 = 60.0^\circ, \lambda_1 = 25.0^\circ$ and $\phi_2 = 28.7^\circ, \lambda_2 = -17.9^\circ$ give $\Delta\lambda = 42.9^\circ$, $\cos\theta = 0.7372$, $\theta = 42.51^\circ = 0.7419$ rad, $d = 4748$ km for $R = 6400$ km ($4727$ km for mean radius $R = 6371$ km).

touches: [[Celestial sphere and great circles]], [[Spherical trigonometry]], [[Earth coordinates]].

---

## section 2 - coordinate systems and their transformations (pp. 7-13)


- **horizontal (alt-azimuth) system**: tangent plane at the observer (horizon), zenith and nadir, vertical circles.
  - altitude $a \in [-90^\circ, +90^\circ]$, zenith distance $z = 90^\circ - a$.
  - **azimuth convention in these notes**: $A = A_S \in [0^\circ, 360^\circ)$ measured clockwise from **South**. conversion to software north-through-east convention:

    $$A_N = (A_S + 180^\circ) \bmod 360^\circ$$

- **equatorial system**: celestial equator, astronomical meridian (through zenith and celestial pole), vernal equinox $\gamma$ (ascending node of ecliptic on equator). declination $\delta \in [-90^\circ, +90^\circ]$, right ascension $\alpha \in [0^{\rm h}, 24^{\rm h})$ eastward from $\gamma$ ($1^{\rm h} = 15^\circ$).
- **fraction of accessible sky over 24 h**: excluding the anti-circumpolar spherical cap of half-angle $\lvert\phi\rvert$ with solid angle $\Omega_{\rm cap} = 2\pi(1 - \cos\lvert\phi\rvert)$,

  $$f_{\rm visible} = \frac{4\pi - 2\pi(1 - \cos|\phi|)}{4\pi} = \frac{1 + \cos|\phi|}{2}$$

  so $f_{\rm visible} = 1$ at $\phi = 0^\circ$, $0.883$ at $\phi = 40^\circ$, $0.854$ at $\phi = 45^\circ$, and $0.5$ at $\lvert\phi\rvert = 90^\circ$.
- **hour angle and local sidereal time**: $h$ measured westward from the local meridian ($h = 0$ at upper transit, $h > 0$ west, $h < 0$ east); $\Theta$ (LST) is the hour angle of $\gamma$:

  $$\Theta = \alpha + h, \qquad h = \Theta - \alpha$$

- **horizontal <-> equatorial transformations** (with $A = A_S$ from South):
  - $(A, a) \to (h, \delta)$:

    $$\sin h\cos\delta = \sin A\cos a, \quad \cos h\cos\delta = \cos A\cos a\sin\phi + \sin a\cos\phi, \quad \sin\delta = -\cos A\cos a\cos\phi + \sin a\sin\phi$$

  - $(h, \delta) \to (A, a)$:

    $$\sin A\cos a = \sin h\cos\delta, \quad \cos A\cos a = \cos h\cos\delta\sin\phi - \sin\delta\cos\phi, \quad \sin a = \cos h\cos\delta\cos\phi + \sin\delta\sin\phi$$

  - quadrant-safe inversion with $\operatorname{atan2}(y, x)$:

    $$A_S = \operatorname{atan2}(\sin h\cos\delta,\ \cos h\cos\delta\sin\phi - \sin\delta\cos\phi)$$

    $$h = \operatorname{atan2}(\sin A\cos a,\ \cos A\cos a\sin\phi + \sin a\cos\phi)$$

- **worked example**: $\alpha = 5^{\rm h}35^{\rm m} = 83.75^\circ$, $\delta = -5^\circ 27' = -5.45^\circ$, $\phi = 40^\circ$, $\Theta = 6^{\rm h}00^{\rm m}$ gives $h = 0^{\rm h}25^{\rm m} = 6.25^\circ$, $\sin a = 0.6970 \Rightarrow a = 44.19^\circ$, $Y_A = 0.1084$, $X_A = 0.7088$, $A_S = 8.69^\circ$ (west of South), $A_N = 188.69^\circ$.

touches: [[Horizontal alt-azimuth system]], [[Equatorial system]], [[Alt-azimuth ↔ equatorial transformations]].

---

## section 3 - telescopes: from coordinates to tracking (pp. 13-17)


- **operational distinctions**: pointing brings the target into the field; tracking follows its predicted diurnal motion; guiding uses a guide star to correct residual errors (flexure, wind, encoder errors, pointing model); field de-rotation keeps image orientation fixed on the detector; active optics maintains the telescope's optical figure.
- **equatorial mount**: polar axis parallel to Earth's rotation axis (altitude $\lvert\phi\rvert$ above the pole horizon) plus perpendicular declination axis. ideal sidereal tracking moves only the polar axis at constant rate:

  $$\frac{dh}{dt} = \omega_{\rm sid} = \frac{2\pi}{T_{\rm sid}} \approx 15^\circ/\text{sidereal hr} \approx 15.04^\circ/\text{mean solar hr}$$

  preserves field orientation automatically, but bulky for large apertures. examples: OGLE equatorial fork (Las Campanas), Galileo off-axis equatorial (Asiago, 1942).
- **alt-azimuth mount**: vertical azimuth axis + horizontal altitude axis. both axes move at variable speed; azimuth speed diverges near the zenith (coordinate singularity). compact and balanced for large mirrors (TNG, VLT). Nasmyth focus redirects the beam along the altitude axis onto a platform that rotates in azimuth.
- **field rotation and field de-rotator**: on an alt-az mount, the angle between the local vertical and the hour circle (the parallactic angle $q$) varies during the night, rotating the field around the guided star. a field de-rotator must act continuously during the exposure (post-exposure software rotation cannot remove star trails).
- **active optics vs adaptive optics**: active optics senses slow wavefront errors (gravity flexure, thermal changes) and adjusts primary-mirror actuators and secondary alignment. each 8.2 m VLT Unit Telescope uses a thin monolithic primary mirror (not segmented). adaptive optics instead runs fast to correct atmospheric turbulence.

touches: [[Telescope mounts tracking and active optics]], [[Adaptive optics overview]].

---

## section 4 - culmination, rising, and setting (pp. 17-20)


- **upper culmination** ($h = 0$): $a_{\max} = 90^\circ - \lvert\phi - \delta\rvert$, i.e. $90^\circ - \phi + \delta$ if $\delta < \phi$ (south of zenith) and $90^\circ + \phi - \delta$ if $\delta > \phi$ (north of zenith). never visible if $\delta < \phi - 90^\circ$ (northern hemisphere) or $\delta > \phi + 90^\circ$ (southern hemisphere).
- **lower culmination** ($h = 12^{\rm h} = 180^\circ$): $a_{\min} = \lvert\phi + \delta\rvert - 90^\circ$. circumpolar ($a_{\min} > 0$) when $\delta > 90^\circ - \phi$ (north) or $\delta < -90^\circ - \phi$ (south).
- **meridian observational methods**: from a single upper transit at known $\phi$, $\delta$ follows from $a_{\max}$ and $\alpha = \Theta$. for a northern circumpolar star culminating south of zenith, adding and subtracting $a_{\max}$ and $a_{\min}$ gives $\delta = (a_{\max} + a_{\min})/2$ and $\phi = 90^\circ - (a_{\max} - a_{\min})/2$.
- **rise and set** ($a = 0$, neglecting $\approx 34'$ horizon refraction):

  $$H_0 = \arccos(-\tan\delta\tan\phi) \in [0^\circ, 180^\circ], \qquad h_{\rm rise} = -H_0, \quad h_{\rm set} = +H_0$$

  $$\Theta_{\rm rise} = \alpha - H_0, \qquad \Theta_{\rm set} = \alpha + H_0 \pmod{24^{\rm h}}$$

- **table at $\phi = 40^\circ$**: $\delta = -30^\circ \Rightarrow H_0 = 61.0^\circ$ ($\approx 8.1$ h above horizon); $\delta = +30^\circ \Rightarrow H_0 = 119.0^\circ$ ($\approx 15.9$ h); $\delta = +50^\circ \Rightarrow 24$ h (circumpolar boundary); $\delta = -50^\circ \Rightarrow 0$ h; $\delta = 0^\circ \Rightarrow 12$ h.

touches: [[Culmination and rise-set]].

---

## section 5 - visibility, airmass, and observing windows (pp. 20-26)


- **plane-parallel airmass**:

  $$X = \frac{l}{p} = \sec z = \frac{1}{\cos z} = \frac{1}{\sin a} = \frac{1}{\cos h\cos\delta\cos\phi + \sin\delta\sin\phi}$$

  common limits: $X < 2$ ($a > 30^\circ$), $X < 1.5$ ($a \gtrsim 41.8^\circ \approx 42^\circ$).
- **spherical atmosphere (Kasten & Young 1989)**: finite at the horizon ($X(90^\circ) \approx 37.9$):

  $$X(z) \approx \left[\cos z + 0.50572\,(96.07995^\circ - z)^{-1.6364}\right]^{-1} \qquad (z \text{ in degrees})$$

- **airmass vs seeing and extinction**:
  - seeing (Kolmogorov): $\text{FWHM}(X) \approx \text{FWHM}_0 X^{3/5}$ (for $\text{FWHM}_0 = 0.8''$, $1.21''$ at $X = 2$ and $1.55''$ at $X = 3$). seeing redistributes light.
  - extinction: $F_{\rm obs}(X) = F_0 10^{-0.4 k X}$ and $m_{\rm obs}(X) = m_0 + k X$. extinction removes photons.
- **airmass nomograms**: $X(h)$ curves for Asiago ($\phi \approx 45^\circ$) vs Paranal ($\phi \approx -25^\circ$); sub-tropical sites keep $X$ nearly flat for ~2 h around transit.
- **accessible declinations above $a_0$**: $\lvert\phi - \delta\rvert \le 90^\circ - a_0$ (e.g. Asiago $\phi \approx 45^\circ, a_0 = 30^\circ \Rightarrow -15^\circ \le \delta \le 90^\circ$; Paranal $\phi \approx -25^\circ, a_0 = 40^\circ \Rightarrow -75^\circ \le \delta \le 25^\circ$; TNG $\phi \approx 30^\circ, a_0 = 40^\circ \Rightarrow -20^\circ \le \delta \le 80^\circ$).
- **time spent above $a_0$ and optimal declination**:

  $$h_0 = \arccos\left(\frac{\sin a_0 - \sin\phi\sin\delta}{\cos\phi\cos\delta}\right), \qquad t = \frac{2 h_0}{15^\circ\,\text{h}^{-1}}$$

  maximizing $h_0$ over $\delta$ gives an interior maximum when $\lvert\phi\rvert \le a_0$:

  $$\delta_{\max} = \arcsin\left(\frac{\sin\phi}{\sin a_0}\right)$$

  (e.g. Paranal $\phi = -25^\circ, a_0 = 40^\circ \Rightarrow \delta_{\max} = -41.1^\circ, t_{\max} = 7.7$ h; Mauna Kea $\phi \approx 19.8^\circ, a_0 = 40^\circ \Rightarrow \delta_{\max} = 31.8^\circ \approx 32^\circ, t_{\max} = 7.3$ h; note the PDF text prints $\phi \approx 30^\circ$ for Mauna Kea by typo while quoting the $\phi \approx 20^\circ$ result). when $\lvert\phi\rvert > a_0$ (e.g. Asiago), stars with $\lvert\delta\rvert \ge 90^\circ + a_0 - \lvert\phi\rvert$ remain above $a_0$ for all 24 sidereal hours ($\delta \ge 75^\circ$ for $a_0 = 30^\circ$, $\delta \ge 85^\circ$ for $a_0 = 40^\circ$).

touches: [[Observing windows airmass and dark time]], [[Atmospheric extinction]], [[Atmospheric seeing]].

---

## section 6 - the Sun, the ecliptic, and astronomical time (pp. 27-35)


- **ecliptic system**: obliquity $\varepsilon \approx 23.4^\circ$, ecliptic longitude $\lambda \in [0^\circ, 360^\circ)$ eastward from $\gamma$, ecliptic latitude $\beta \in [-90^\circ, +90^\circ]$. distinguishes geocentric $(\lambda, \beta)$ from heliocentric $(\lambda', \beta')$ coordinates (important within the Solar System).
  - equatorial $\to$ ecliptic:

    $$\sin\lambda\cos\beta = \sin\delta\sin\varepsilon + \cos\delta\cos\varepsilon\sin\alpha, \quad \cos\lambda\cos\beta = \cos\delta\cos\alpha, \quad \sin\beta = \sin\delta\cos\varepsilon - \cos\delta\sin\varepsilon\sin\alpha$$

  - ecliptic $\to$ equatorial:

    $$\sin\alpha\cos\delta = -\sin\beta\sin\varepsilon + \cos\beta\cos\varepsilon\sin\lambda, \quad \cos\alpha\cos\delta = \cos\beta\cos\lambda, \quad \sin\delta = \sin\beta\cos\varepsilon + \cos\beta\sin\varepsilon\sin\lambda$$

- **annual solar path**: Sun advances $\approx 1^\circ/\text{day}$; vernal equinox $(\alpha = 0^{\rm h}, \delta = 0^\circ)$, June solstice $(6^{\rm h}, +\varepsilon)$, autumnal equinox $(12^{\rm h}, 0^\circ)$, December solstice $(18^{\rm h}, -\varepsilon)$.
- **night-time observability and annual dark time**: astronomical night requires $a_\odot < -18^\circ$. annual dark time peaks around ~3500 h/yr at low latitudes and drops at higher latitudes due to oblique twilight, rising slightly near the poles in polar winter. seasonal overlap example for $(\alpha = 0^{\rm h}, \delta = 75^\circ)$ from Asiago ($\phi = 45^\circ$, $a > 40^\circ$): vernal equinox $t_{\rm dark} \approx 8.5$ h, $t_{\rm obs} = 0$ h; summer solstice $t_{\rm dark} \approx 3.3$ h, $t_{\rm obs} \approx 2.5$ h; autumnal equinox $t_{\rm dark} \approx 8.5$ h, $t_{\rm obs} \approx 8.5$ h; winter solstice $t_{\rm dark} \approx 11.7$ h, $t_{\rm obs} \approx 6.7$ h.
- **sidereal vs solar time, equation of time, analemma**:
  - sidereal day $\approx 23^{\rm h}56^{\rm m}4^{\rm s}$ (shorter than 24 h mean solar day by $24\text{ h}/365.25 \approx 3^{\rm m}56^{\rm s}$). distinguishes apparent vs mean sidereal time (nutation).
  - mean solar time $T_M = h_M + 12^{\rm h}$ (mean Sun along equator, tropical year $365\text{ d }5\text{ h }48\text{ m }46\text{ s}$); apparent solar time $T = h_\odot + 12^{\rm h}$.
  - **equation of time**: $E.T. = T - T_M$, caused by orbital eccentricity + obliquity. ranges from $\approx -14$ min (mid-Feb) to $+16$ min (early Nov); vanishes ~15 Apr, 13 Jun, 1 Sep, 25 Dec; $\approx -7.5$ min at vernal equinox and $+7.5$ min at autumnal equinox.
  - **analemma**: figure-eight traced by the Sun at fixed mean solar time over a year (N-S from $\delta_\odot$, E-W from $E.T.$, unequal lobes from eccentricity).
- **midnight-culminating right ascension**:

  $$\alpha_{\rm midnight} \approx \Theta_{\rm midnight} \approx \alpha_\odot + 12^{\rm h} \pmod{24^{\rm h}}, \qquad t_{\rm transit} \approx \alpha - \alpha_{\rm midnight}$$

  advances by $\approx 2^{\rm h}$ per month (autumnal equinox: $0^{\rm h}$; winter solstice: $6^{\rm h}$; vernal equinox: $12^{\rm h}$; summer solstice: $18^{\rm h}$).

touches: [[Ecliptic system]], [[Sidereal vs solar time]], [[Time keeping in astronomy]], [[Observing windows airmass and dark time]].

---

## section 7 - changes in apparent coordinates (pp. 35-46)


complete correction chain: catalog frame/epoch -> proper motion -> precession & nutation -> parallax & aberration -> topocentric atmospheric refraction.

- **precession and nutation**: lunisolar torque on Earth's equatorial bulge precesses the rotation axis around the ecliptic pole in $\approx 26\,000$ yr, moving $\gamma$ westward so $d\lambda/dt \approx 50''/\text{yr}$, $d\beta/dt = 0$. differentiating the ecliptic-equatorial equations yields:

  $$d\delta = \sin\varepsilon\cos\alpha\,d\lambda, \qquad d\alpha = (\sin\varepsilon\sin\alpha\tan\delta + \cos\varepsilon)\,d\lambda$$

  as annual rates (with $m = \frac{1}{15}\frac{d\lambda}{dt}\cos\varepsilon$, $n_t = \frac{1}{15}\frac{d\lambda}{dt}\sin\varepsilon$, $n = 15 n_t$):

  $$\frac{d\alpha}{dt} = m + n_t\sin\alpha\tan\delta \quad [\text{s yr}^{-1}], \qquad \frac{d\delta}{dt} = n\cos\alpha \quad [''\,\text{yr}^{-1}]$$

  at epoch 2000: $m = 3.07419\text{ s/yr}$, $n_t = 1.33589\text{ s/yr}$, $n = 20.0383''/\text{yr}$.
- **parallax**: diurnal parallax (baseline $R_\oplus$, Solar System) vs annual parallax (baseline 1 AU, peak-to-peak $2\pi$ over 6 months):

  $$\tan\pi = \frac{1\,\text{AU}}{d} \implies d(\text{pc}) \approx \frac{1}{\pi(\text{arcsec})}$$

  parallactic ellipse depends on $\beta$; direct inversion $d = 1/\pi$ requires high SNR.
- **aberration**: velocity-dependent, distance-independent displacement toward the observer's velocity vector:

  $$\theta_{\rm ab} \approx \frac{v}{c}\sin\theta \quad [\text{rad}]$$

  annual aberration ($v \approx 30$ km/s $\Rightarrow \approx 20.5''$); diurnal aberration ($\approx 0.46$ km/s at equator $\Rightarrow \approx 0.3''$). in a small field of view, aberration is mostly a common translation.
- **atmospheric refraction and dispersion**:
  - plane-parallel Snell's law: $R = z_{\rm true} - z_{\rm app} \approx (n_0 - 1)\tan z_{\rm app}$; reaches $\approx 34'$ to $\sim 50'$ near the horizon depending on $P, T$.
  - dispersion: $\Delta R(\lambda) \approx [n(\lambda) - n(\lambda_0)]\tan z$ along the vertical circle.
  - **parallactic angle $q$** (angle at source between hour circle and vertical circle), derived from the $PZS$ triangle:

    $$\sin q = \frac{\cos\phi\sin h}{\cos a}, \quad \cos q = \frac{\sin\phi\cos\delta - \cos\phi\sin\delta\cos h}{\cos a}, \quad \tan q = \frac{\sin h}{\tan\phi\cos\delta - \sin\delta\cos h}$$

  - **five long-slit mitigation strategies**: (1) observe at high elevation, (2) align slit to $q$ at mid-exposure, (3) track $q$ for point sources (but keep fixed PA for extended sources aligned to morphology/kinematics), (4) widen the slit (trades off resolving power $R = \lambda/\Delta\lambda$ and sky background), (5) use an ADC.
- **proper motion and radial velocity**:

  $$v_t(\text{km s}^{-1}) = 4.74047\,\mu(''\,\text{yr}^{-1})\,d(\text{pc})$$

  non-relativistic Doppler $\Delta\lambda/\lambda_0 \approx v_r/c$ ($\lvert v_r\rvert \ll c$); relativistic purely radial motion ($\beta = v_r/c$):

  $$\frac{\lambda_{\rm obs}}{\lambda_0} = \sqrt{\frac{1+\beta}{1-\beta}}, \qquad z = \sqrt{\frac{1+\beta}{1-\beta}} - 1$$

  cosmological redshifts are not interpreted as a single special-relativistic recession speed.

touches: [[Precession nutation aberration parallax]], [[Annual stellar parallax]], [[Atmospheric refraction]], [[Atmospheric dispersion]], [[Proper motion and stellar kinematics]].

---

## what changed vs 2025 decks (`1.1` / `1.2 Spherical astronomy`)


- **new section 3 (telescope mounts and active optics)**: equatorial vs alt-az mounts, explicit four-way separation of pointing/tracking/guiding/field de-rotation/active optics, Nasmyth focus, thin monolithic VLT mirror vs segmented mirrors, and active vs adaptive optics.
- **new section 5 (visibility, airmass, observing windows)**: Kasten & Young (1989) spherical airmass formula, seeing scaling $\text{FWHM} \propto X^{3/5}$ contrasted with extinction, Asiago vs Paranal airmass nomograms, accessible declinations $\lvert\phi - \delta\rvert \le 90^\circ - a_0$, optimal declination $\delta_{\max} = \arcsin(\sin\phi/\sin a_0)$ and the 24 h polar plateau when $\lvert\phi\rvert > a_0$.
- **new quantitative additions in sections 2, 6, 7**: accessible sky fraction $f_{\rm visible} = (1 + \cos\lvert\phi\rvert)/2$; explicit $\operatorname{atan2}$ coordinate inversion and worked example; geocentric vs heliocentric ecliptic coordinates; annual dark time vs latitude ($a_\odot < -18^\circ$) and seasonal overlap example for Asiago; equation of time and analemma; midnight-culminating RA table and 4-step seasonal visibility method; full derivation of first-order precession equations + Table 2 ($m, n_t, n$ from 1800 to 2000); full derivation of parallactic angle $\tan q$ + five spectroscopic slit-loss mitigations; relativistic Doppler formula.
- **omitted from 2026 Spherical Astronomy notes (present in 2025 decks)**: Galactic coordinate system (`obs_sph2-23..24` in old vault index; not in 2025 or 2026 `1.2` decks) and detailed atomic/dynamical timekeeping standards UT0/UT1/UTC/TAI/TT/TDB, leap seconds, JD/MJD/HJD/BJD (not in 2025 or 2026 `1.2` decks; only sidereal/solar/mean solar/equation of time/UTC time zones appear on `1.2` slides 9-13). existing vault zettels for those topics remain valid and are kept intact.

---

## 2026/27 slide decks (1.1 and 1.2) slide map and diff vs 2025


Sources: `1.1 Spherical astronomy part 1.pdf` (58 slides in 2026 vs 59 in 2025) and `1.2 Spherical astronomy part 2.pdf` (34 slides in 2026 vs 33 in 2025) in `OBSERVATIONAL ASTROPHYSICS/2026-27/`.

### exact 2026 slide map by Block 1 zettel


| Zettel | 2026 Deck 1.1 slides | 2026 Deck 1.2 slides | Notes section |
|---|---|---|---|
| [[Celestial sphere and great circles]] | 1-6 | - | sec 1 |
| [[Spherical trigonometry]] | 7-11 | - | sec 1 |
| [[Earth coordinates]] | 12-14 | - | sec 1 |
| [[Horizontal alt-azimuth system]] | 15-16, 52 | - | sec 2 |
| [[Equatorial system]] | 17-22, 52 | - | sec 2 |
| [[Alt-azimuth ↔ equatorial transformations]] | 23-25, 53-54 | 31 (parallactic angle) | sec 2, 7 |
| [[Telescope mounts tracking and active optics]] | 26-32 | - | sec 3 |
| [[Culmination and rise-set]] | 33-39, 53 | - | sec 4 |
| [[Observing windows airmass and dark time]] | 40-50, 54-58 | 5-8, 14-18 | sec 5, 6 |
| [[Ecliptic system]] | 58 | 2-4, 22 | sec 6 |
| [[Sidereal vs solar time]] | 22 | 9-17 | sec 6 |
| [[Time keeping in astronomy]] | - | 9-13 (sidereal/solar/UTC) | sec 6 |
| [[Galactic coordinate system]] | - | - | not in 2026 |
| [[Precession nutation aberration parallax]] | - | 19-21, 23-28 | sec 7 |
| [[Annual stellar parallax]] | - | 26-27, 32 | sec 7 |
| [[Atmospheric refraction]] | 38 ($34'$ note) | 29 | sec 4, 7 |
| [[Atmospheric dispersion]] | - | 30-31 | sec 7 |
| [[Proper motion and stellar kinematics]] | - | 33-34 | sec 7 |

### slide-by-slide diff: 2026 vs 2025


- **Deck 1.1 (59 -> 58 slides)**:
  - **slides 1-26**: unchanged numbering and content.
  - **slide 27**: equatorial fork caption updated from Warsaw Observatory to OGLE telescope at Las Campanas Observatory.
  - **slide 30** (`obs26_sph1-30.png`): material correction on guiding an alt-az telescope. 2025 claimed guiding removes the need to compute $\text{RA,dec} \to A,a$ continuously; 2026 clarifies that the control system continuously computes $\text{RA,dec} \to A,a$ for nominal tracking, while the guide star corrects residual tracking and pointing errors.
  - **slide 31**: minor wording edit (`for example` -> `instead`); still prints "8.4m flexible primary mirror" for VLT (note: actual VLT UT primary diameter is 8.2 m, as written in the 2026 lecture notes).
  - **slide 37 (merged from 2025 slides 37-38)**: the $\delta$ from observations problem ($a_{\rm upper}=60^\circ, a_{\rm lower}=10^\circ \Rightarrow \delta=65^\circ, \phi=35^\circ$) and its solution are merged onto one slide. **All subsequent slides shift by -1** (2025 slides 39-59 -> 2026 slides 38-58).
  - **slides 42-43** (was 43-44; `obs26_sph1-42.png`): Asiago and Paranal airmass nomograms add `no-go zone` shading/label and `δ=` curve labels.
  - **slides 45-47** (was 46-48): reordered for clarity. 45 gives the visibility condition $\lvert\phi-\delta\rvert \le 90^\circ - a_0$ (with $a_0=40^\circ$ example instead of $45^\circ$), 46 gives Asiago/Paranal/TNG examples, and 47 gives the duration inequality $\cos h \ge (\sin a_0 - \sin\delta\sin\phi)/(\cos\delta\cos\phi)$.
  - **slide 49** (was 50): material fix on Asiago ($\phi \sim 45^\circ, a_0=40^\circ$) best declination: $t_{\max}$ corrected from `~12 h` (2025) to `~24 h` (2026), since $\delta \ge 85^\circ$ stays above $40^\circ$ all day. (The third bullet still labels $\phi \sim 20^\circ, \delta_{\max}=32^\circ, t_{\max} \simeq 7\text{ h}$ as TNG, though $\phi \approx 20^\circ$ is Mauna Kea/Keck.)
  - **slide 50** (was 51): plot label `TNG (Keck)` cleaned up to `Keck`.
  - **slide 56** (was 57): bullet threshold for astronomical night updated from `-15°` to `-18°` (embedded graphic label still shows $a_\odot < -15^\circ$).
- **Deck 1.2 (33 -> 34 slides)**:
  - **slides 1-4**: unchanged.
  - **slides 5-8** (`obs26_sph2-05.png`): material fix across all four night-observability slides: astronomical night updated from $a_\odot < -15^\circ$ (2025) to $a_\odot < -18^\circ$ (2026). On slide 5 (Asiago summer solstice), observing time at airmass $< 1.5$ is updated from `~3.5h` to `~2.5h`. On slide 7 (Paranal summer solstice), typo `airmass<0h` is fixed to `airmass<1.5 for 0h`.
  - **slides 9-11, 13-20**: unchanged numbering and content; **slide 12** adds `δ` and `E.T.` axis labels to the analemma diagram.
  - **slide 21 (NEW in 2026; `obs26_sph2-21.png`)**: new precession diagram (credits: Steven Sanders) showing that stars stay fixed relative to the ecliptic while the Earth's axis circles in 26,000 yr, dragging the equator so $\beta$ is constant and $\lambda$ increases at $50''/\text{yr}$. **All subsequent slides shift by +1** (2025 slides 21-33 -> 2026 slides 22-34).
  - **slide 29** (was 28): atmospheric refraction adds note `Not so relevant for telescope observations (>30-40°)`.
  - **slide 31** (was 30): parallactic angle adds note `+ remember that the seeing also varies with elevation`.
  - **slides 22-28, 30, 32-34** (were 21-27, 29, 31-33): content unchanged, shifted by +1.

---

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[Celestial sphere and great circles]]
- [[Spherical trigonometry]]
- [[Earth coordinates]]
- [[Horizontal alt-azimuth system]]
- [[Equatorial system]]
- [[Alt-azimuth ↔ equatorial transformations]]
- [[Telescope mounts tracking and active optics]]
- [[Culmination and rise-set]]
- [[Observing windows airmass and dark time]]
- [[Ecliptic system]]
- [[Sidereal vs solar time]]
- [[Time keeping in astronomy]]
- [[Precession nutation aberration parallax]]
- [[Annual stellar parallax]]
- [[Atmospheric refraction]]
- [[Atmospheric dispersion]]
- [[Proper motion and stellar kinematics]]
