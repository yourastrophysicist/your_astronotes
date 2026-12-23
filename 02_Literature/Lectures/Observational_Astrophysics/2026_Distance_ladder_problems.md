---
layout: "default"
title: "2026_Distance_ladder_problems"
course: "Observational Astrophysics"
sources:
  - "02_Literature/Book/OBSERVATIONAL ASTROPHYSICS/Distance_Ladder_Problems_Students.pdf"
  - "02_Literature/Book/OBSERVATIONAL ASTROPHYSICS/distance measure in cosmology.pdf"
---
# Distance Ladder: Classroom Problems (2026/27)


Direct PDFs: Distance_Ladder_Problems_Students.pdf | Deck 5 (77 slides) | Hogg (2000) Distance measures in cosmology

*Note: my solutions, no official key. All numerical values computed in Python.*

Companion lecture: [[2026_Distance_ladder]] | Index: [[Observational_Astrophysics_MOC]] (Block 5)

Standing assumptions stated on the problem sheet: all quoted calibrations and model parameters are exact unless a measurement uncertainty is explicitly given; base-10 logarithms for magnitudes.

---

## Problem 1: Parallax, distance and absolute magnitude


**Statement.** A nearby star has a measured annual parallax $p = (5.0 \pm 0.2)\text{ mas}$ and apparent $V$-band magnitude $m_V = 11.50$. Assume its apparent magnitude is measured accurately and interstellar extinction is negligible.
a) Calculate the distance in parsecs.
b) Estimate the $1\sigma$ uncertainty on the distance using first-order error propagation. What is the fractional uncertainty?
c) Calculate the $V$-band absolute magnitude $M_V$.
d) Would simply inverting the parallax still give a reliable distance if the parallax uncertainty were comparable to the parallax itself? Explain briefly.

### Solution


**a) Distance in parsecs**
Converting $p = 5.0\text{ mas} = 0.0050''$:

$$d = \frac{1}{p['']} = \frac{1}{0.0050} = 200.0\text{ pc}$$

**b) $1\sigma$ distance uncertainty and fractional uncertainty**
From $d(p) = 1/p$, $\lvert dd/dp\rvert = 1/p^2 = d/p$, so first-order propagation gives:

$$\frac{\sigma_d}{d} = \frac{\sigma_p}{p} = \frac{0.2\text{ mas}}{5.0\text{ mas}} = 0.040 = 4.0\%$$

$$\sigma_d = 0.040 \times 200.0\text{ pc} = 8.0\text{ pc}$$

So $d = 200 \pm 8\text{ pc}$.

**c) $V$-band absolute magnitude $M_V$**
With $A_V = 0$:

$$M_V = m_V - 5\log_{10}\!\left(\frac{d}{\text{pc}}\right) + 5 = 11.50 - 5\log_{10}(200) + 5 = 11.50 - 5(2.30103) + 5 = 4.995\text{ mag} \approx 4.99\text{ mag}$$

**d) When $\sigma_p \sim p$**
No. The transformation $d = 1/p$ is strongly nonlinear:
1. Symmetric Gaussian errors in $p$ map to a skewed, heavy-tailed distribution in $d$, and measured parallaxes near zero or negative values make $1/p$ diverge or become unphysical.
2. Under-estimating large fractional errors causes **Lutz-Kelker** / prior-volume bias (there is far more volume at larger distances than smaller ones, so noisy parallaxes preferentially scatter distant stars to larger apparent $p$ and bias $1/p$ low). Distances at $\sigma_p/p \gtrsim 0.2$ require Bayesian inference with an explicit spatial/luminosity prior rather than naive inversion.

Related zettels: [[Annual stellar parallax]], [[AU calibration parallax and parsec]], [[Distance modulus]].

---

## Problem 2: Cepheids, TRGB and interstellar dust


**Statement.** A Cepheid with period $P = 10\text{ days}$ in a nearby galaxy has observed $V$-band magnitude $m_V = 20.00$. A calibrated period-luminosity relation gives $M_V = -4.00$ at this period. Along this line of sight, $E(B-V) = 0.20\text{ mag}$ and $R_V \equiv A_V / E(B-V) = 3.1$. Assume the extinction and PL calibration are known exactly for this exercise. A TRGB measurement of the same galaxy gives $m_{I,\text{TRGB}} = 19.69$, with $M_{I,\text{TRGB}} = -4.05$ and $A_I = 1.8\,E(B-V)$. Neglect other systematics.
a) Calculate the $V$- and $I$-band extinctions, $A_V$ and $A_I$.
b) Correct the Cepheid magnitude for extinction and calculate its true distance modulus and distance.
c) What distance would you derive from the Cepheid if dust were ignored? By what percentage would the distance be overestimated?
d) Use the TRGB observation to obtain an independent distance modulus. Does it agree with the Cepheid result?
e) By what factor does dust reduce the observed $V$-band flux compared with the unobscured flux?

### Solution


**a) Extinctions $A_V$ and $A_I$**

$$A_V = R_V\,E(B-V) = 3.1 \times 0.20 = 0.62\text{ mag}$$

$$A_I = 1.8\,E(B-V) = 1.8 \times 0.20 = 0.36\text{ mag}$$

**b) Extinction-corrected Cepheid distance modulus and distance**

$$m_{V,0} = m_V - A_V = 20.00 - 0.62 = 19.38\text{ mag}$$

$$\mu_0 = m_{V,0} - M_V = 19.38 - (-4.00) = 23.38\text{ mag}$$

$$d = 10^{(\mu_0 + 5)/5}\text{ pc} = 10^{28.38/5}\text{ pc} = 10^{5.676}\text{ pc} = 474\,242\text{ pc} \approx 0.474\text{ Mpc}\text{ (or }474\text{ kpc)}$$

**c) Uncorrected Cepheid distance and overestimation**
Ignoring dust ($A_V = 0$):

$$\mu_{\rm no\ dust} = 20.00 - (-4.00) = 24.00\text{ mag} \implies d_{\rm no\ dust} = 10^{29.00/5}\text{ pc} = 10^{5.8}\text{ pc} = 630\,957\text{ pc} \approx 0.631\text{ Mpc}$$

Fractional overestimation:

$$\frac{d_{\rm no\ dust} - d}{d} = 10^{A_V/5} - 1 = 10^{0.124} - 1 = 1.33045 - 1 = +33.05\%$$

**d) Independent TRGB distance modulus**

$$m_{I,0} = m_{I,\text{TRGB}} - A_I = 19.69 - 0.36 = 19.33\text{ mag}$$

$$\mu_{0,\text{TRGB}} = m_{I,0} - M_{I,\text{TRGB}} = 19.33 - (-4.05) = 23.38\text{ mag}$$

This agrees identically with the extinction-corrected Cepheid distance modulus ($\mu_0 = 23.38\text{ mag}$, $d \approx 0.474\text{ Mpc}$).

**e) Flux reduction factor in $V$-band**
From $m_V - m_{V,0} = A_V = -2.5\log_{10}(F_{\rm obs}/F_0)$:

$$\frac{F_0}{F_{\rm obs}} = 10^{0.4 A_V} = 10^{0.4 \times 0.62} = 10^{0.248} \approx 1.770$$

Dust reduces the observed $V$-band flux by a factor of **$1.770$** (the observed flux is $10^{-0.248} = 56.49\%$ of the unobscured flux).

Related zettels: [[Cepheid period-luminosity relation]], [[TRGB tip of the red giant branch]], [[Interstellar absorption]], [[Distance modulus]].

---

## Problem 3: Dynamical parallax of a visual binary


**Statement.** A visual binary is monitored over many years. A Keplerian fit to the relative astrometric orbit yields an angular semi-major axis $\alpha = 0.200\text{ arcsec}$ and period $P = 8.0\text{ years}$. Independent information gives a total stellar mass $M_1 + M_2 = 3.0\,M_\odot$. Use AU, years and solar masses in Kepler's third law.
a) Calculate the physical semi-major axis $a$ of the relative orbit in AU.
b) Determine the distance to the binary in parsecs.
c) Is $a$ the semi-major axis of either star around the barycenter, or of the relative orbit? Explain.
d) Why is it important that $\alpha$ comes from an orbital fit rather than simply taking the largest separation seen in one image?

### Solution


**a) Physical semi-major axis $a$**
In units of AU, yr, and $M_\odot$, Kepler's third law is $a^3 / P^2 = M_1 + M_2$:

$$a = \bigl[(M_1 + M_2) P^2\bigr]^{1/3} = \bigl[3.0 \times 8.0^2\bigr]^{1/3} = (192.0)^{1/3} \approx 5.769\text{ AU}$$

**b) Distance in parsecs**

$$d[\text{pc}] = \frac{a[\text{AU}]}{\alpha['']} = \frac{5.7690}{0.200} = 28.845\text{ pc} \approx 28.8\text{ pc}$$

**c) Relative orbit vs barycentric orbits**
$a$ is the semi-major axis of the **relative orbit** ($a = a_1 + a_2$), not of either individual star around the barycenter. Because $m_1 a_1 = m_2 a_2$, the individual barycentric semi-major axes are $a_1 = \frac{m_2}{m_1+m_2} a$ and $a_2 = \frac{m_1}{m_1+m_2} a$, while Kepler's third law with $(M_1 + M_2)$ governs the sum $a = a_1 + a_2$.

**d) Why a full orbital fit is required**
A single-epoch image only captures the instantaneous sky-projected separation $\rho(t)$, which is affected by orbital phase, eccentricity $e$ (up to $a(1+e)$ at apoastron), and geometric foreshortening by the orbital inclination $i$ and orientation ($\omega, \Omega$). Only fitting the full multi-epoch Keplerian ellipse de-projects the orbit to recover the true semi-major axis $\alpha$.

Related zettels: [[Dynamic parallax and eclipsing binaries]].

---

## Problem 4: A double-lined eclipsing binary


**Statement.** A double-lined eclipsing binary (SB2) has a nearly circular orbit with period $P = 5.00\text{ days}$. Its measured radial-velocity semi-amplitudes are $K_1 = 80\text{ km s}^{-1}$ and $K_2 = 120\text{ km s}^{-1}$. For this idealized exercise, assume an exactly edge-on orbit ($i = 90^\circ$), so $\sin i = 1$. Take $1\text{ AU} = 1.496 \times 10^8\text{ km}$ and $1\text{ year} = 365.25\text{ days}$.
a) Calculate the mass ratio $q \equiv M_2/M_1$. Which star is more massive?
b) Calculate the physical semi-major axis of the relative orbit, $a = a_1 + a_2$, in AU.
c) Use Kepler's third law to determine the total mass and the two individual masses in solar masses.
d) If the system did not eclipse, could the two radial-velocity curves alone determine the individual masses uniquely? What additional quantity is needed?

### Solution


**a) Mass ratio $q$**
Since $M_1 a_1 = M_2 a_2$ and $K_j = 2\pi a_j \sin i / P$:

$$q \equiv \frac{M_2}{M_1} = \frac{a_1}{a_2} = \frac{K_1}{K_2} = \frac{80}{120} = \frac{2}{3} \approx 0.667$$

**Star 1** is more massive (by a factor of $1.5$), since it moves at the smaller orbital speed.

**b) Physical semi-major axis $a$ in AU**
With $P = 5.00\text{ d} = 5.00 \times 86\,400 = 432\,000\text{ s}$ and $\sin i = 1$:

$$a_1 = \frac{K_1 P}{2\pi} = \frac{80 \times 432\,000}{2\pi} = 5.5004 \times 10^6\text{ km} = 0.036767\text{ AU}$$

$$a_2 = \frac{K_2 P}{2\pi} = \frac{120 \times 432\,000}{2\pi} = 8.2506 \times 10^6\text{ km} = 0.055151\text{ AU}$$

$$a = a_1 + a_2 = \frac{(K_1 + K_2) P}{2\pi} = 1.3751 \times 10^7\text{ km} = 0.091918\text{ AU} \approx 0.0919\text{ AU}$$

**c) Total mass and individual masses**
Converting the period to years, $P = 5.00 / 365.25 = 0.0136893\text{ yr}$:

$$M_{\rm tot} = M_1 + M_2 = \frac{a[\text{AU}]^3}{P[\text{yr}]^2} = \frac{(0.091918)^3}{(0.0136893)^2} = \frac{7.7661 \times 10^{-4}}{1.87396 \times 10^{-4}} \approx 4.144\,M_\odot$$

Using $M_2 = q M_1 = \frac{2}{3} M_1$:

$$M_1 = \frac{M_{\rm tot}}{1 + q} = \frac{4.14426}{5/3} = 2.487\,M_\odot, \qquad M_2 = M_{\rm tot} - M_1 = 1.658\,M_\odot$$

**d) Without eclipses**
No. Radial-velocity curves measure $K_1, K_2 \propto \sin i$, so they determine only $a_j \sin i$ and therefore only the minimum masses $M_1 \sin^3 i$ and $M_2 \sin^3 i$ (though the ratio $q = K_1/K_2$ is inclination-independent). Determining the true individual masses requires an independent measurement of the **orbital inclination $i$** (from eclipses, visual/astrometric orbit, or ellipsoidal light-curve modulation).

Related zettels: [[Dynamic parallax and eclipsing binaries]].

---

## Problem 5: Type Ia supernova distance and dust bias


**Statement.** A standardized Type Ia supernova has peak absolute $B$-band magnitude $M_B = -19.30$. At maximum light its observed apparent $B$-band magnitude is $m_B = 17.70$. Independent colour information suggests total $B$-band extinction $A_B = 0.40\text{ mag}$ along the line of sight. Assume the magnitudes are otherwise consistently calibrated and set $K = 0$ for this exercise.
a) Calculate the extinction-corrected distance modulus $\mu_0$.
b) Determine the luminosity distance $D_L$ in Mpc.
c) What distance would be inferred if $A_B$ were ignored? Give the fractional bias.
d) Explain why a redder observed colour does not automatically imply a dust-free correction can be made from one colour measurement alone.

### Solution


**a) Extinction-corrected distance modulus**

$$\mu_0 = (m_B - A_B) - M_B = (17.70 - 0.40) - (-19.30) = 17.30 + 19.30 = 36.60\text{ mag}$$

**b) Luminosity distance $D_L$**

$$D_L = 10^{(\mu_0 + 5)/5}\text{ pc} = 10^{41.60/5}\text{ pc} = 10^{8.32}\text{ pc} = 2.0893 \times 10^8\text{ pc} \approx 208.9\text{ Mpc}$$

**c) Distance without extinction correction and fractional bias**
With $A_B = 0$, $\mu_{\rm no\ dust} = 17.70 - (-19.30) = 37.00\text{ mag}$:

$$D_{L,\text{no dust}} = 10^{42.00/5}\text{ pc} = 10^{8.4}\text{ pc} = 2.5119 \times 10^8\text{ pc} \approx 251.2\text{ Mpc}$$

$$\frac{D_{L,\text{no dust}} - D_L}{D_L} = 10^{A_B/5} - 1 = 10^{0.08} - 1 \approx +20.23\%$$

**d) Why one colour measurement is not enough**
Observed supernova colour $(B-V)_{\rm obs}$ mixes **intrinsic SN Ia colour variations** (correlations between peak colour, decline rate/stretch, and progenitor/metallicity physics) with **extrinsic dust reddening**. In addition, the total-to-selective extinction ratio $R_B$ / $R_V$ varies between the diffuse Milky Way ISM ($R_V \approx 3.1$), dense host-galaxy sightlines, and circumstellar dust scattering ($R_V$ often lower, $\sim 1.7\text{--}2.5$). Without multi-band photometry or light-curve shape standardization, a single colour cannot uniquely separate intrinsic colour from the exact dust $A_B$.

Related zettels: [[Type Ia supernovae as standard candles]], [[Interstellar absorption]], [[Distance modulus]].

---

## Problem 6: Hubble law and peculiar velocity


**Statement.** A nearby galaxy has an extinction-corrected, independently measured distance of $d = 45.0\text{ Mpc}$ and observed cosmological-frame redshift $z_{\rm obs} = 0.00950$. Assume $H_0 = 70\text{ km s}^{-1}\text{ Mpc}^{-1}$ and use the low-redshift approximation $v_{\rm obs} \approx c z$ with $c = 299\,792\text{ km s}^{-1}$. Neglect measurement errors for this exercise.
a) Compute its observed recession velocity $cz$ and the Hubble-flow velocity $H_0 d$.
b) Calculate its line-of-sight peculiar velocity $v_{\rm pec}$, including the sign. What does the sign mean?
c) What distance would you infer from redshift alone if you ignored the peculiar velocity? By what percentage would it differ from the independently measured distance?
d) Why does the same peculiar velocity have a smaller fractional effect on redshift-based distances at higher redshift (within the low-$z$ regime)?

### Solution


**a) Observed recession velocity and Hubble-flow velocity**

$$v_{\rm obs} \approx c z_{\rm obs} = 299\,792 \times 0.00950 = 2848.02\text{ km s}^{-1}$$

$$v_H = H_0 d = 70 \times 45.0 = 3150.0\text{ km s}^{-1}$$

**b) Peculiar velocity and sign**
From $v_{\rm obs} = H_0 d + v_{\rm pec}$:

$$v_{\rm pec} = c z_{\rm obs} - H_0 d = 2848.02 - 3150.0 = -301.98\text{ km s}^{-1} \approx -302\text{ km s}^{-1}$$

The **negative sign** means the galaxy has a line-of-sight peculiar velocity component **toward us** (blueshifted relative to the pure Hubble expansion at $45.0\text{ Mpc}$).

**c) Redshift-only distance and percentage difference**

$$d_z = \frac{c z_{\rm obs}}{H_0} = \frac{2848.02}{70} = 40.686\text{ Mpc} \approx 40.7\text{ Mpc}$$

$$\frac{d_z - d}{d} = \frac{40.686 - 45.0}{45.0} = -0.09586 = -9.59\%$$

Ignoring $v_{\rm pec}$ underestimates the galaxy's distance by **$9.59\%$**.

**d) Why the fractional error shrinks at higher $z$**
Typical galaxy peculiar velocities ($v_{\rm pec} \sim 200\text{--}500\text{ km s}^{-1}$) are set by local gravitational potentials and remain roughly constant in magnitude with distance, whereas the Hubble recession velocity $v_H = H_0 d \approx cz$ increases linearly with distance. Therefore, the fractional distance error scales as:

$$\frac{\lvert d_z - d\rvert}{d} = \frac{\lvert v_{\rm pec}\rvert}{H_0 d} \propto \frac{1}{z}$$

At $z > 0.1$ ($cz \gtrsim 30\,000\text{ km s}^{-1}$), a $300\text{ km s}^{-1}$ peculiar velocity induces only a $\sim 1\%$ error.

Related zettels: [[Hubble flow distances]], [[Distance ladder derivations]].

---

## Problem 7: Cosmological distances, angular scales and K-correction


**Statement.** For a galaxy at redshift $z = 2.0$, adopt a cosmological model that gives transverse comoving distance $D_M = 5.10\text{ Gpc}$. An observed component has angular diameter $\theta = 0.20\text{ arcsec}$. Assume a flat FLRW metric, $1\text{ rad} = 206\,265\text{ arcsec}$, and ignore galaxy size evolution. For the last part only, consider a monochromatic comparison in the same nominal observed/rest-frame frequency and a local power-law spectrum $L_\nu \propto \nu^\alpha$.
a) Calculate the angular-diameter distance $D_A$ and luminosity distance $D_L$.
b) What physical transverse size corresponds to $\theta = 0.20\text{ arcsec}$?
c) By what factor does bolometric surface brightness decrease between emission and observation? Express the dimming in $\text{mag arcsec}^{-2}$.
d) Explain why the bolometric $(1+z)^{-4}$ dimming factor cannot be used without further correction for an observed broadband surface brightness.
e) Using $K = -2.5\log_{10}\\!\left[(1+z)\frac{L_\nu((1+z)\nu)}{L_\nu(\nu)}\right]$, calculate the monochromatic $K$-correction for $\alpha = -1$ and $\alpha = 0$.

### Solution


**a) Angular-diameter and luminosity distances**
At $z = 2.0$ ($1 + z = 3.0$):

$$D_A = \frac{D_M}{1+z} = \frac{5.10\text{ Gpc}}{3.0} = 1.70\text{ Gpc} = 1700\text{ Mpc}$$

$$D_L = (1+z) D_M = 3.0 \times 5.10\text{ Gpc} = 15.30\text{ Gpc}$$

**b) Physical transverse size**
Converting $\theta = 0.20'' = 0.20 / 206\,265\text{ rad} = 9.6963 \times 10^{-7}\text{ rad}$:

$$R = \theta\,D_A = \frac{0.20}{206\,265} \times 1.70 \times 10^6\text{ kpc} = 1.6484\text{ kpc} \approx 1.65\text{ kpc}$$

(Here the plate scale is $D_A / 206\,265 = 8.242\text{ kpc arcsec}^{-1}$.)

**c) Bolometric surface brightness dimming**
Because $D_L = (1+z)^2 D_A$, the bolometric surface brightness scales as:

$$\frac{\mathrm{SB}_{\rm obs}}{\mathrm{SB}_{\rm em}} = (1+z)^{-4} = 3.0^{-4} = \frac{1}{81} \approx 0.01235$$

Bolometric surface brightness drops by a factor of **$81$**. In magnitudes per square arcsecond:

$$\Delta\mu_{\rm SB} = -2.5\log_{10}\!\left[(1+z)^{-4}\right] = 10\log_{10}(1+z) = 10\log_{10}(3.0) = +4.771\text{ mag arcsec}^{-2}$$

**d) Why $(1+z)^{-4}$ alone is insufficient for broadband surface brightness**
The $(1+z)^{-4}$ law applies only to **bolometric** (total frequency-integrated) flux per unit solid angle. An observed broadband filter has fixed observed wavelength limits, so at redshift $z$ it samples a **bluer rest-frame bandpass** ($\lambda_{\rm em} = \lambda_{\rm obs}/(1+z)$) and a narrower rest-frame wavelength width ($\Delta\lambda_{\rm em} = \Delta\lambda_{\rm obs}/(1+z)$). Depending on the galaxy's SED shape (e.g. bright UV emission vs strong $4000\text{ Å}$ or Lyman break), this spectral shift adds a nonzero **$K$-correction** to the surface brightness dimming.

**e) Monochromatic $K$-correction for $L_\nu \propto \nu^\alpha$**
Since $L_\nu((1+z)\nu)/L_\nu(\nu) = (1+z)^\alpha$:

$$K = -2.5\log_{10}\!\left[(1+z)^{1+\alpha}\right] = -2.5(1+\alpha)\log_{10}(1+z)$$

- For **$\alpha = -1$** ($L_\nu \propto \nu^{-1}$, i.e. $\nu L_\nu = \text{const}$):

  $$K = -2.5(0)\log_{10}(3.0) = 0.00\text{ mag}$$

- For **$\alpha = 0$** (flat $L_\nu$ spectrum):

  $$K = -2.5(1)\log_{10}(3.0) = -1.193\text{ mag} \approx -1.19\text{ mag}$$

Related zettels: [[Radial comoving distance]], [[Angular diameter distance]], [[Luminosity distance]], [[K-correction]], [[Surface brightness dimming]].
