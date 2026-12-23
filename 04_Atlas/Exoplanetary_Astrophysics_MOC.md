---
layout: "default"
title: "Exoplanetary_Astrophysics_MOC"
---
# Exoplanetary Astrophysics — Map of Content


> **Master Year 2 Semester 1** | **A.Y. 2026/2027**  
> **Lecturer**: **Prof. Giampaolo Piotto** (Guest Lectures: **Prof. Tiziano Zingales**)  
> **Schedule**: Monday 10:30 – 12:30 & Tuesday 10:30 – 12:30  
> **Classroom**: **Aula A [Edificio Ex Rizzato]**  
> **Timetable Dashboard**: Master Year 2 Semester 1 Timetable | Exams autumn 2026 sprint

---

## Course Curriculum & Thematic Pillars


Exoplanetary Astrophysics covers the detection, physical characterization, orbital dynamics, internal structure, atmospheric spectroscopy, and formation mechanisms of extrasolar planetary systems.

The course topics are detection methods (RV, transit, imaging, microlensing, astrometry), planetary interiors, atmospheric spectroscopy, formation and migration, and the space missions (Kepler, TESS, CHEOPS, PLATO, Ariel, Roman).

![Exoplanet detection methods on a logarithmic mass scale|700](https://arxiv.org/html/2404.09143v1/images/methods_Exoplanets.png)
*Exoplanet detection methods on a logarithmic mass scale, current and upcoming. Solid arrows are discoveries, open arrows earlier evaluations. Data from the NASA Exoplanet Archive and Perryman (2018). Source: Kaushik, Mattoo and Rastogi 2024, "Exoplanet Detection: A Detailed Analysis", [arXiv:2404.09143](https://arxiv.org/abs/2404.09143), Fig. 1.*

---

## Complete Chronological Lecture Index


> [!info] Figures (10 November 2026)
> The old lecture notes 01 to 22 now show the real slides from the 2025/2026 decks in place of the ASCII sketches, each credited to its deck page, and tables and flowcharts without a slide are written as Markdown tables or lists. Full list in [[#Master Figure Index (Exoplanetary Astrophysics)]].

### Module 1: Foundations, Solar System Architecture, & Taxonomy


- [[00_Introduction_and_Course_Overview\|Lecture 00: Introduction & Course Overview]] — Course syllabus, historical milestones (51 Peg b, TRAPPIST-1), IAU planet definition, exam structure, and detection methods roadmap.
- [[01_Global_Architecture_of_the_Solar_System\|Lecture 01: Global Architecture of the Solar System]] — Terrestrial vs Jovian planets, ice giants, Asteroid Belt Kirkwood gaps, outer reservoirs (Kuiper Belt, Oort Cloud), and the Solar System as a comparative baseline.
- [[02_Exoplanet_Discovery_and_Taxonomy\|Lecture 02: Exoplanet Discovery & Taxonomy]] — IAU exoplanet naming conventions, survey designations (KOI, TOI), multi-planet architectures (Kepler-90), radius-based and mass-based taxonomic classifications.

### Module 2: Demographics, Occurrence Rates, & Small Planets


- [[03_Demographics_and_Survey_Completeness\|Lecture 03: Demographics & Survey Completeness]] — Statistical parameter distributions ($M, R, P, e$), $1/V_{\text{max}}$ inverse detection efficiency, selection functions in RV ($P^{1/3}$) and transits ($P^{1/6}, P^{-2/3}$), and giant planet occurrence at the snow line.
- [[04_Small_Planets_and_Host_Star_Correlations\|Lecture 04: Small Planets & Host Star Correlations]] — Super-Earths vs sub-Neptunes, the Fulton radius valley ($1.75 R_\oplus$), photoevaporation vs core-powered mass loss, the hot Neptune desert, $\eta_\oplus$ estimation, and host star metallicity/mass correlations.

### Module 3: Wide-Orbit Detection, Timing, & Relativistic Methods


- [[05_Gravitational_Microlensing_Principles_and_Light_Curves\|Lecture 05: Gravitational Microlensing Principles & Light Curves]] — Lens equation, angular Einstein radius $\theta_E$, Paczyński magnification, binary lenses, caustics, finite source effects, microlensing parallax $\pi_E$, free-floating planets, and the Roman Space Telescope.
- [[06_Timing_Methods_and_Pulsar_Planets\|Lecture 06: Timing Methods & Pulsar Planets]] — Millisecond pulsar clock stability, Roemer delays, the benchmark PSR B1257+12 resonant system, post-supernova fallback disk formation scenarios, and light-travel-time effects (LTTE) in $\delta$ Scuti pulsators.
- [[07_Direct_Imaging_Physics_and_High_Contrast_Techniques\|Lecture 07: Direct Imaging Physics & High-Contrast Techniques]] — Contrast ratio challenge ($10^{-4}$ to $10^{-10}$), young self-luminous gas giants, hot-start vs cold-start cooling tracks, Extreme Adaptive Optics (Ex-AO), coronagraphy (Lyot, APLC), Angular Differential Imaging (ADI), and Spectral Differential Imaging (SDI).
- [[08_Direct_Imaging_Instrumentation_and_Astrometric_Synergies\|Lecture 08: Direct Imaging Instrumentation & Astrometric Synergies]] — SPHERE@VLT (SAXO, IRDIS, IFS, ZIMPOL), GPI, SHARK@LBT, protoplanetary systems (PDS 70 b/c circumplanetary disks), Proper Motion Anomaly (PMa) Hipparcos-Gaia synergies, ELT, and Habitable Worlds Observatory (HWO).
- [[09_Astrometric_Detection_and_Gaia_Capabilities\|Lecture 09: Astrometric Detection & Gaia Capabilities]] — 2D astrometric reflex wobble ($\alpha \propto a/d$), five components of celestial motion, historical false alarms (Barnard's Star), Thiele-Innes constants, true mass determination without $\sin i$, and Gaia DR4 exoplanet yields.

### Module 4: High-Precision Radial Velocity & Stellar Activity


- [[10_Radial_Velocity_Foundations_and_Keplerian_Orbits\|Lecture 10: Radial Velocity Foundations & Keplerian Orbits]] — 3D Keplerian two-body celestial mechanics, line-of-sight velocity equation, semi-amplitude $K$ derivation, planetary mass function, solving Kepler's equation, and the Cross-Correlation Function (CCF).
- [[11_High_Precision_Spectrographs_and_Doppler_Measurement\|Lecture 11: High-Precision Spectrographs & Doppler Measurement]] — Evolution from ELODIE to ESPRESSO, measuring sub-nanometer detector pixel shifts, environmental stabilization (high-vacuum tanks, $\le 1\text{ mK}$ thermal control), fiber double scrambling, and the VLT 4-UT array.
- [[12_AI_and_Machine_Learning_in_Exoplanet_Science\|Lecture 12: AI & Machine Learning in Exoplanet Science]] — *Guest Lecture by Prof. Tiziano Zingales*: Astronomical big data, 1D CNNs for transit light curve vetting (Kepler-90 i), GANs for spectral inpainting, and Transformer architectures (Exoformer) for accelerated Bayesian atmospheric retrieval.
- [[13_RV_Wavelength_Calibration_and_Error_Budgets\|Lecture 13: RV Wavelength Calibration & Error Budgets]] — Iodine ($I_2$) absorption cells vs simultaneous reference, Thorium-Argon lamps, Fabry-Pérot etalons, Laser Frequency Combs (Astro-Combs), relativistic Solar System barycentric velocity corrections ($BJD_{\text{TDB}}$), and instrumental error budgets.
- [[14_Stellar_Activity_and_Radial_Velocity_Jitter\|Lecture 14: Stellar Activity & Radial Velocity Jitter]] — Acoustic p-mode oscillations, convective blueshift suppression in faculae/plage, starspot rotational modulation, activity diagnostics ($\log R'_{HK}$, BIS, FWHM), and mitigation algorithms (Multi-dimensional Gaussian Processes, SCALPELS, Line-by-Line analysis).

### Module 5: Planetary Transits, Dynamics, & Space Missions


- [[15_Planetary_Transits_Geometry_and_Rossiter_McLaughlin\|Lecture 15: Planetary Transits Geometry & Rossiter-McLaughlin]] — Impact parameter $b$, transit probability $\mathcal{P}_{\text{tr}} \approx R_\star / a$, transit duration formulas ($T_{\text{tot}}, \tau$), Rossiter-McLaughlin velocity anomaly $\Delta v_{\text{RM}}$, and measuring the sky-projected spin-orbit obliquity $\lambda$.
- [[16_Transit_Light_Curve_Modeling_and_Limb_Darkening\|Lecture 16: Transit Light Curve Modeling & Limb Darkening]] — Physical mechanism of limb darkening, linear/quadratic/non-linear laws, Mandel & Agol analytical formulation, measuring mean stellar density $\bar{\rho}_\star$ directly from light curves, planetary surface gravity $g_p$, and Box-fitting Least Squares (BLS).
- [[17_Transit_False_Positives_and_Vetting_Protocols\|Lecture 17: Transit False Positives & Vetting Protocols]] — Blended background eclipsing binaries (BEBs), grazing binaries, white dwarf transits, pixel scales across space observatories (TESS vs Kepler), odd-even depth checks, in/out centroid shifts, multi-color photometry, and probabilistic validation (BLENDER, PASTIS, TRICERATOPS).
- [[18_Space_Transit_Surveys_TTVs_and_Resonances\|Lecture 18: Space Transit Surveys, TTVs & Resonances]] — Space survey demographics (CoRoT, Kepler, K2, TESS), Transit Timing Variations (TTVs) near Mean Motion Resonances (MMRs), TTV super-period $P_{\text{TTV}}$, measuring true planet masses from timing, Transit Duration Variations (TDVs), and exomoon signatures.
- [[19_CHEOPS_and_PLATO_Missions\|Lecture 19: CHEOPS & PLATO Space Missions]] — CHEOPS S1 mission architecture (33 cm telescope, defocused PSF, targeted follow-up, bulk density), and PLATO M3 mission architecture (26-camera segmented array, $>2.1$ Gigapixels, asteroseismology, age determination, habitable Earth-analog detection).

### Module 6: Atmospheres, Formation, & System Dynamics


- [[20_Exoplanet_Atmospheres_and_Transmission_Spectroscopy\|Lecture 20: Exoplanet Atmospheres & Transmission Spectroscopy]] — Primary transit transmission vs secondary eclipse emission, atmospheric scale height $H = k_B T / (\mu g)$, molecular fingerprints ($H_2O, CO_2, CH_4, CO$), clouds and hazes, ground-based High-Resolution Cross-Correlation Spectroscopy (HRCCS), and the Ariel space mission.
- [[21_Protoplanetary_Disks_and_Planet_Formation_Mechanisms\|Lecture 21: Protoplanetary Disks & Planet Formation Mechanisms]] — Protoplanetary disk evolution, Toomre $Q$ gravitational instability, gas drag and the meter-size drift barrier, streaming instability, planetesimal vs pebble accretion ($M_{\text{iso}}$), Core Accretion three-phase model, Type I/II migration, and dynamical resonance capture.
- [[22_Case_Study_K2_19_System_and_Atmospheric_Dynamics\|Lecture 22: Case Study - K2-19 System & Atmospheric Dynamics]] — *Seminar Case Study by A.M. Rossi*: K2-19 multi-planet system in a $3:2$ MMR, EVEREST light curve detrending, SED modeling, photodynamical TTV analysis with `juliet` + `batman` + `celerite`, GASTLI interior structure models, and the orbital eccentricity paradox ($e \sim 0.20$).

---

## Essential Mathematical Equations Reference Sheet


### 1. Radial Velocity Semi-Amplitude


$$K = \left( \frac{2\pi G}{P} \right)^{1/3} \frac{M_p \sin i}{(M_\star + M_p)^{2/3}} \frac{1}{\sqrt{1 - e^2}} \approx 28.4\text{ m s}^{-1} \left( \frac{M_p \sin i}{M_J} \right) \left( \frac{M_\star}{M_\odot} \right)^{-2/3} \left( \frac{P}{1\text{ yr}} \right)^{-1/3}$$

### 2. Transit Geometry & Durations


$$\delta = \left( \frac{R_p}{R_\star} \right)^2, \quad b = \frac{a \cos i}{R_\star} \left( \frac{1 - e^2}{1 + e \sin \omega} \right), \quad \mathcal{P}_{\text{tr}} \approx \frac{R_\star}{a}$$

$$T_{\text{tot}} \approx \frac{P R_\star}{\pi a} \sqrt{(1 + k)^2 - b^2}, \quad \tau_{\text{ingress}} \approx \frac{2 P R_p}{\pi a \sqrt{1 - b^2}}$$

### 3. Mean Stellar Density from Transit Observables


$$\bar{\rho}_\star \equiv \frac{3 M_\star}{4\pi R_\star^3} = \frac{3\pi}{G P^2} \left( \frac{a}{R_\star} \right)^3$$

### 4. Astrometric Signature


$$\alpha = \frac{M_p}{M_\star} \frac{a}{d} \approx 0.30\ \mu\text{as} \left( \frac{M_p}{M_\oplus} \right) \left( \frac{a}{1\text{ AU}} \right) \left( \frac{M_\star}{M_\odot} \right)^{-1} \left( \frac{d}{10\text{ pc}} \right)^{-1}$$

### 5. Gravitational Microlensing


$$\theta_E = \sqrt{\frac{4GM_L}{c^2} \frac{D_{LS}}{D_L D_S}}, \quad A(u) = \frac{u^2 + 2}{u \sqrt{u^2 + 4}}, \quad u(t) = \sqrt{u_0^2 + \left( \frac{t - t_0}{t_E} \right)^2}$$

### 6. Atmospheric Transmission Scale Height


$$H = \frac{k_B T_{\text{eq}}}{\mu g_p}, \quad \Delta \delta(\lambda) \approx \frac{2 R_p (N H)}{R_\star^2}$$

### 7. TTV Super-Period Near Mean Motion Resonance


$$P_{\text{TTV}} = \frac{1}{\left\lvert \frac{j}{P_2} - \frac{j - 1}{P_1} \right\rvert} = \frac{P_1}{j \lvert\Delta\rvert}, \quad \Delta = \frac{P_2}{P_1} \left( \frac{j - 1}{j} \right) - 1$$

---

## Conceptual Zettelkasten Index (`03_Zettel/Theory/`)


### Radial Velocity & Spectroscopic Detection


- [[51 Pegasi b and the Hot Jupiter Paradigm]] — Discovery milestone, extreme Doppler signature ($K \approx 56\text{ m/s}$), tidal circularization, and migration physics.
- [[Keplerian radial velocity and Doppler semi-amplitude]] — Line-of-sight velocity equation, Keplerian orbital mechanics, and $K$ semi-amplitude scaling.
- [[Orbital inclination statistics, the mean of sin i and how close a minimum mass is to the true mass]] — $\langle\sin i\rangle = \pi/4$, $P(i< i_0) = 1-\cos i_0$, 87% of minimum masses within a factor 2 (2026-11-16).
- [[Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution]] — 3000 m/s per pixel at $R = 50\,000$, $1/\sqrt{N_{\rm lines}}$, $S/N \propto \sqrt t$, the resolution and coverage trade-off (2026-11-16).
- [[High-precision spectrographs and laser frequency combs]] — Fiber double scrambling, environmental mK stabilization, and Astro-Comb wavelength calibration.
- [[Instrumental profile stability in radial velocity spectrographs]] - Why line-spread-function shape stability in vacuum is required to avoid centroid errors at the $10\text{ cm s}^{-1}$ floor (2026-11-17).
- [[Barycentric velocity correction and flux-weighted exposure time in radial velocity surveys]] - Correcting Earth's $30\text{ km s}^{-1}$ orbital and $460\text{ m s}^{-1}$ rotational motion using flux-weighted mid-times and accounting for differential exposure broadening (2026-11-17).
- [[Stellar activity signals and radial velocity jitter mitigation]] — Convective blueshift suppression, starspots, CCF BIS/FWHM indices, and Gaussian Process regression.
- [[The Sun as a star with the HARPS-N solar telescope, a decade of activity radial velocities against the Earth signal]] - Metres per second of correlated solar noise against the 9 cm/s Earth reflex, cycle 24 to 25 (2026-11-23).
- [[Blind stellar activity challenges, injected planets in real solar spectra and the comparison of mitigation methods]] - Fake planets, recovery down to about 10 Earth masses for G2, and no single best method (2026-11-23).
- [[HD 166435, an activity signal that mimics a planet, and the checks with Ca II, photometry, colour and bisectors]] - The four tests that turn a 100 m/s "planet" into a spotted star (2026-11-23).
- [[Rossiter-McLaughlin effect and spin-orbit obliquity]] — Photospheric velocity anomaly during transit and determination of sky-projected obliquity $\lambda$ (amplitude formula and HD 209458 to HAT-P-7 added 2026-11-24).
- [[Alpha Centauri Bb, a half metre per second planet that turned out to be a ghost of the time sampling]] - A 1.13 Earth-mass claim with 0.02% false alarm probability, refuted as a window-function ghost (2026-11-24).
- [[HARPS-N at the TNG, the Italian agreement, GAPS and GIARPS]] - Geneva consortium, INAF guaranteed time to 2027, GAPS and GAPS-2, GIANO in the near infrared (2026-11-24).
- [[Transit survey yield, N about one over eta times the transit probability, and why surveys watch hundreds of thousands of stars]] - One detection needs $(\eta\,p_{\rm tra})^{-1}$ stars, about 200 Sun-like stars per transiting Earth, hence continuous space surveys (2026-11-30).
- [[Solar System planets seen in transit from outside, depth, probability, duration and time in transit]] - Earth 84 ppm for 13 h at 0.47% ($N = 212$), Jupiter 1% for 29 h ($N = 1100$), Uranus 57 h and Neptune 71 h, and why a fraction of a degree in $i$ removes the transit (2026-11-30).
- [[Planet surface gravity from the RV amplitude, the period and the transit, without the planet mass]] - $2\pi K/P = g_p (R_p/a)^2$, the RV slope at conjunction scaled to the planet's surface, free of stellar models (2026-12-01).
- [[Mid-transit time precision and ephemeris drift, why follow-up can miss a transit]] - $T_n = T_0 + nP$ with error growing as $n\sigma_P$, photon limits 20 s and 500 s for Kepler, why single TESS transits endanger JWST follow-up (2026-12-01).

### Transit Photometry & Orbital Dynamics


- [[TRAPPIST-1 and Compact Resonant Planetary Systems]] — Ultra-cool M dwarf host, 7 transiting terrestrial planets, Laplace resonant chain, and TTV mass characterization.
- [[Mandel-Agol analytical transit light curve model]] — Quadratic limb darkening, elliptic integrals, transit parameter degeneracies ($k, b, a/R_\star$), and public fitting codes (`PyORBIT`, `batman`, `PyTransit`, updated 2026-12-14).
- [[Mean stellar density determination from transit observables]] — Seager & Mallén-Ornelas analytical inversion of $\bar{\rho}_\star$ and photo-eccentric diagnostics.
- [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]] - Trapezoid of a uniform star rounded by limb darkening and stretched by long exposures (updated 2026-12-01).
- [[Red noise and detrending in transit photometry, Pont 2006 and Kepler-11]] - White vs correlated noise binning $\sigma_N^2 = \sigma_w^2/N + \sigma_r^2$ and detrending before period searches (2026-12-14).
- [[Box-fitting Least Squares versus Transit Least Squares, BLS against TLS periodograms]] - Boxcar search (Kovács+2002) against limb-darkened ingress/egress template (Hippke & Heller 2019), K2-110 b SDE jump, and CPU cost trade-off (2026-12-14).
- [[Transit false positive vetting and blending validation]] — Blended eclipsing binaries (BEBs), centroid pixel shifts, multi-color checks, Bayesian FPP tools, and the five CoRoT/PLATO vetting topologies (updated 2026-12-14).
- [[Background eclipsing binary dilution, pixel scale and the magnitude contrast equation]] - Pixel scales (CoRoT $2.32''$ to TESS $21''$, PLATO $15''$), Pogson dilution equation, PLATO $\Delta m$ table, and Gaia DR3 PIC contaminants (2026-12-14).
- [[Statistical validation versus radial velocity confirmation of transiting exoplanets]] - CoRoT Initial Run (2/26), `BLENDER`/`PASTIS`/`VESPA`/Mantovan+2022, Morton+2016 KOIs, Beleznay & Kunimoto (2022) TESS rates, and dynamical-mass confirmation (2026-12-14).
- [[Transit timing variations and resonant multi-planet dynamics]] — Mean Motion Resonances (MMRs), TTV super-period $P_{\text{TTV}}$, $O-C$ diagrams (`WASP-47`, `Kepler-9`, `KOI-142.01`), `TRADES` mass confirmation, CHEOPS TTVs, and Gaia Q&A (updated 2026-12-15).
- [[Transit duration variations, barycentric velocity and inclination precession from exomoons]] — Kipping (2009) $\mathrm{TDV\text{-}V}$ ($\pi/2$ phase offset) and $\mathrm{TDV\text{-}TIP}$ ($T_{\rm dur}\propto\sqrt{1-b^2}$), limb-darkening systematics, and `Pandora`/OSE direct moon transits (2026-12-15).
- [[Ground-based wide-field transit surveys, MEarth, SuperWASP, HATNet, TRAPPIST and NGTS]] — Multi-telescope survey architectures, `LHS 1140 b`, `TRAPPIST-1`, planet prefixes, and diurnal cycle limits (2026-12-15).
- [[Lidov-Kozai mechanism, high eccentricity and inclined orbits in binary systems]] - Conserved $\sqrt{1-e^2}\cos i$ exchange, $i_{\rm crit} \approx 39.2^\circ$, 16 Cyg B, and HD 80606 b ($e = 0.93$, 2026-12-14).
- [[Space transit observatories and CHEOPS-PLATO missions]] — Evolution from Kepler/TESS to CHEOPS follow-up and PLATO multi-camera asteroseismology (updated 2026-12-21).
- [[TESS observing strategy, 27-day sectors, ecliptic-pole continuous viewing zones and the bright-star design]] - $24^\circ\times96^\circ$ sectors for 27 d, polar caps for a year, $P \lesssim 13.5$ d from one sector, bright stars for RV (2026-12-21).
- [[CHEOPS as a follow-up mission, ephemeris upkeep, TTV discoveries and targets for JWST and Ariel]] - Better radii, $\sigma_{T_n}$ kept small for Ariel and the ELT, and TTV discoveries (2026-12-21).
- [[CHEOPS low Earth orbit, South Atlantic Anomaly gaps and interrupted transit light curves]] - Dawn-dusk low orbit, about 60 min on and 30 min off, folding transits to fill the gaps (2026-12-21).
- [[PLATO camera layout, four groups of six cameras offset by 9 degrees and a field seen by 6 to 24 cameras]] - 24 plus 2 refractive cameras, 12 cm equivalent aperture, overlap 6 to 24, 2,132 deg$^2$ (2026-12-21).
- [[PLATO prime sample, two metrics for a detectable habitable-zone Earth and its radial velocity follow-up]] - 15,000 of about 245,000 stars, detection and RV metrics, consortium follow-up commitment (2026-12-21).
- [[PLATO expected yield against Kepler and TESS, noise per hour, long periods and the eta Earth constraint]] - 34 ppm per hour, S/N of an Earth transit, dominance beyond 10 d, 0 to 6 Earth analogues (2026-12-21).
- [[ESA Exoplanet Roadmap Advisory Team 2010, detection, mass-radius and atmospheres as three ladders]] - The 2010 table that ordered CHEOPS, PLATO and Ariel (2026-12-21).

### Demographics & Planetary Evolution


- [[Exoplanetary Diversity and Solar System Non-Representativeness]] — Empirical non-representativeness of the Solar System, Kepler demographic peak, and Super-Earth ubiquity.
- [[Exoplanet demographic distributions and survey completeness]] — Selection functions, $1/V_{\text{max}}$ completeness, and giant planet occurrence at the snow line.
- [[Small exoplanets and the Fulton radius valley]] — Bimodal radius distribution, $1.75 R_\oplus$ gap, atmospheric photoevaporation, and core-powered mass loss.
- [[The magnitude dichotomy between transit radius and radial velocity mass surveys]] — Faint `Kepler` transit radii ($V \sim 14\text{--}16$) against bright RV masses ($V \lesssim 11$), small-planet joint overlap gap, TTV bridge, and bright-star missions (`TESS`, `CHEOPS`, `PLATO`) (2026-12-15).

### Relativistic, Timing & Imaging Methods


- [[Gravitational microlensing of planetary systems]] — Angular Einstein radius $\theta_E$, Paczyński curves, binary lens caustics, and cold wide-orbit planets.
- [[Millisecond pulsar timing and planetary companions]] — Rotational clock stability, Roemer delays, and the benchmark PSR B1257+12 fallback disk planets.
- [[High-contrast direct imaging and extreme adaptive optics]] — Thermal contrast challenge, young cooling tracks (hot vs cold start), and Ex-AO systems.
- [[Coronagraphy and angular differential imaging]] — Lyot/APLC coronagraphs, quasi-static speckle floor, and ADI/SDI/PCA post-processing.
- [[Astrometric exoplanet detection and Gaia astrometry]] — 2D celestial wobble ($\alpha \propto a/d$), Thiele-Innes constants, true mass, and Gaia DR4 yields (updated 2026-12-13).
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]] - Why Gaia DR4 astrometric/transit candidates (including the ~550 high-probability tier) require RV dynamical mass confirmation below the $13\,M_{\rm J}$ deuterium-burning limit, versus DR4's $30\,M_{\rm J}$ brown-dwarf-desert cut (updated 2026-12-13).
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]] - Combining sky-plane $(\Delta\alpha^\star, \Delta\delta)$ with radial velocity $v_r$ to break $\sin i$, the astrometric $\pi$ node ambiguity, and twin-binary flux degeneracy, solving $\epsilon$ Eri b, HD 82943 b & c (2:1 resonance, mutual $i = 8^\circ$), and DR4 `AstroSpectroSB1` confirmations (updated 2026-12-13).
- [[Nearest planetary systems within 3 parsecs, Proxima Centauri, Barnard's Star and Lalande 21185]] - The three closest planetary systems within 3 pc (< 10 ly) hosting 8 confirmed M-dwarf planets (Proxima b & d, Barnard d/b/c/e, GJ 411 b & HD 95735 c), plus 37 new DR4 candidates within 20 pc including GJ 65 A b and LP 368-128 (2026-12-13).

### Planetary Atmospheres & Formation


- [[Exoplanet atmospheric scale height and transmission spectroscopy]] — Isothermal scale height $H = k_B T / \mu g$, wavelength transit depth variations, and molecular fingerprints.
- [[High-resolution spectroscopy of exoplanet atmospheres, Doppler trails and the square root of N lines gain]] - Combining $N_{\mathrm{lines}}$ resolved planetary lines for a $\sqrt{N_{\mathrm{lines}}}$ SNR gain, Doppler separation from stationary stellar and telluric lines, and $V_p = V_{\mathrm{RV}} + V_{\mathrm{sys}} + V_{\mathrm{bary}}$.
- [[Transiting exoplanets as double-lined spectroscopic eclipsing binaries, model-independent mass ratio and true masses]] - Cancelling $\sin i$ via $K_\star / K_p = M_p / M_\star$, non-transiting $\sin i = K_p / V_{\mathrm{orb}}$, and model-independent masses when the planet also transits.
- [[Optical reflection spectra of exoplanets, Rayleigh slopes, flat cloudy continua and blue-decreasing hazes]] - Contrast $10^{-10}$ to $10^{-7}$, clear Rayleigh slopes, flat cloudy continua (Venus), blue-decreasing hazes (Jupiter and Saturn), and $\mathrm{S/N} = 10$ detectability limits.
- [[Early exoplanet atmosphere detections from sodium to JWST, and the unconfirmed dimethyl sulfide claim]] - Progression from Charbonneau et al. (2002) sodium in HD 209458 b and Tinetti et al. water to JWST spectra and the unconfirmed DMS/DMDS claim.
- [[Protoplanetary disk evolution and core accretion paradigm]] — Gas drag, meter-size barrier, streaming instability, and the 3-phase core accretion model.
- [[Pebble accretion and planetary orbital migration]] — Aerodynamic pebble accretion, pebble isolation mass $M_{\text{iso}}$, and Type I/II disk migration.

### Historical Context & Observational Lessons


- [[Plurality of worlds from Greek atomism to Giordano Bruno]] — Atomist vortices and infinite worlds, Aristotle's single world, Copernicus, Bruno, Descartes, and the anthropocentrism debate.
- [[Beta Pictoris debris disk and pre-discovery evidence for planetary systems]] — Coronagraphic disk images in the 1980s–2000s as evidence of planet formation before the first exoplanet.
- [[Otto Struve 1952 exoplanet detection proposal]] — The 1952 proposal of radial-velocity and transit detection of hot Jupiters, 43 years before 51 Peg b.
- [[Barnard star astrometric false alarm and telescope systematics]] — The 1963 van de Kamp astrometric "planets" that turned out to be an instrumental artifact from telescope maintenance.
- [[Non-Western and Asian Astronomical Systems prior to Hellenistic Astronomy]] — Mesopotamian, Indian, Chinese, and Austronesian observational astronomy predating Greek natural philosophy.
- [[Nusantara Archaeoastronomy and Old Javanese Wariga Epigraphy]] — Old Javanese wariga court astronomy, lunar mansions on inscriptions, and temple alignments (see the correction note in the zettel).
- [[TASTE project transit timing variations and differential photometry]] — Asiago sub-millimagnitude transit photometry searching for TTVs from unseen companions (also used in [[Astrophysics_Laboratory_2_MOC]]).

- [[Pre-1995 exoplanet candidates from Campbell Walker Yang 1988 to PSR B1257+12]] - Radial velocity hints in 1988 and 1989, and the first undoubted planets found by pulsar timing in 1992.
- [[Solar System reference masses, radii and units for exoplanet science]] - Sun, Earth, Neptune and Jupiter masses and radii used as units in all exoplanet work.
- [[Solar System scale model and distances to the nearest stars]] - The 1:14 billion scale model and why finding a planet is so hard.
- [[Solar System orbital architecture, coplanar prograde, and the retrograde exoplanet puzzle]] - Coplanar prograde orbits expected from disk formation and exoplanets that break the pattern.
- [[IAU 2006 definition of a planet, dwarf planets and the Pluto reclassification]] - The three criteria, dwarf planets, Trojans and the planet and brown dwarf border.
- [[Exomoons and transiting dwarf planets as open detection problems]] - Unconfirmed exomoons, TDV/OSE searches, 2026 `CD-35 2722 B` and `STORM 58` candidate claims, and the tiny transit probability for distant dwarf planets (updated 2026-12-15).
- [[Asteroid belt, Kirkwood gaps and near-Earth asteroids]] - Leftovers of a planet that never formed, resonances with Jupiter, near-Earth objects and the first deflection test.
- [[Giant planets of the Solar System as reference values for exoplanets]] - Synopsis table of Jupiter, Saturn, Uranus and Neptune, gas and ice giants, and their use as units and density anchors.
- [[Voyager probes as the benchmark for interstellar travel times]] - Voyager 1 at one light day after 49 years, 75,000 years to the nearest star, and the Venice meeting on interstellar probes.
- [[Breakthrough Starshot, a laser-pushed light sail to Proxima Centauri]] - A 100 GW laser array, a gram-scale sail at 0.2 c, about 25 years to the first data, and the three unsolved problems (2026-11-23).
- [[Icy moons with subsurface oceans, Europa, Enceladus and Titan, and the missions JUICE, Europa Clipper and Dragonfly]] - Tidal heating, oceans under ice, Titan and Huygens, and why exomoons matter for the search of life.
- [[Pluto, the Kuiper belt and trans-Neptunian objects after New Horizons]] - Pluto as a member of the Kuiper belt, Charon, the 2015 flyby and Arrokoth.
- [[Comets and the Oort cloud as preserved primordial material]] - The reservoir of comets, the missions to comet nuclei and exocomets (to complete after 2026-10-13).
- [[Starspots, the solar activity cycle, and false positives in planet searches]] - Spot noise, the 11 year cycle, butterfly diagram and rotation-period false positives.
- [[Working classes of exoplanets by radius and by mass]] - Earths, super-Earths, Neptunes and Jupiters in Earth radii and in Earth masses, a convention and not an IAU rule.
- [[Kepler-90, the eight planet system and the record for planet multiplicity]] - Eight transiting planets, masses from timing, and letters that do not follow the distance.
- [[Host star designations from catalogues, HD, Gaia, 2MASS, KIC, KOI and the PLATO input catalogue]] - Where the first half of a planet name comes from.
- [[Exoplanet naming convention, lowercase letters from b in order of discovery]] - Inherited from spectroscopic binaries, assigned at publication by the NASA Exoplanet Archive.
- [[IAU NameExoWorlds and the public names of exoplanets]] - 31 planets in 19 systems named in 2015, 55 Cancri b as Galileo, and why papers do not use these names.
- [[Gaia astrometric planets on edge-on orbits as PLATO targets for inner transiting planets]] - Astrometric giants with known inclination as signposts for inner transiting planets, and validation against confirmation.
- [[Confirmed exoplanet census of October 2026 and the small overlap between mass and radius samples]] - 6,445 planets by method, and why densities are known for so few.
- [[Observed exoplanet distributions in radius, mass, distance and eccentricity, and their biases]] - Small planets dominate against the bias, close-in planets only because of it.
- [[Exoplanet occurrence rates, more than one planet per star, and the unknown eta Earth]] - Naive and completeness-corrected rates, more than one small planet per star, eta Earth between 0 and 80 percent.
- [[HOPS-315 and the thermostat region, catching time zero of planet formation with JWST and ALMA]] - CAIs and AOAs as the Solar System clock, silicate sublimation at 1400 to 1700 K, and the same process seen in other protostars.
- [[Habitable Worlds Observatory and the European and Italian interest]] - The post-JWST concept for imaging Earth-like planets, and the ESA and INAF involvement.
- [[Occurrence rate density in log mass and log period, power laws and the giant planet rise beyond the snow line]] - $d^2N/d\ln M\,d\ln P = C M^\alpha P^\beta$, two readings of the giant data, and the snow line.
- [[Planet-metallicity correlation, strong for giants and weaker for massive companions and small planets]] - Metal-rich stars host more giants, with the exceptions.
- [[Brown dwarf desert between the deuterium and hydrogen burning limits]] - The missing close companions between about 13 and 80 Jupiter masses.
- [[M dwarfs as targets for small and habitable-zone planets]] - Easier signals and close habitable zones, against strong activity, and TRAPPIST-1.
- [[Hot Neptune desert, the missing close-in Neptunes and their link to hot Jupiters]] - The diagonal boundary in radius and period, erosion, and hot Neptunes that behave like hot Jupiters.
- [[Two populations of giant planets, hot Jupiters and temperate giants, the period valley and the companion asymmetry]] - Hot Jupiters and cold giants, the gap at 0.1 to 1 AU, the 30-year baseline edge, and inner companions.
- [[Hot Jupiter occurrence, about 1 percent from radial velocity surveys against about 0.5 percent from Kepler]] - Two significant values from two different star samples.
- [[Giant planet occurrence rising with stellar mass, and why early-type stars are hard radial velocity targets]] - Bigger disks, more giants, and broad lines in hot fast rotators.
- [[Microlensing history from Einstein and Eddington to Paczynski 1986 and the dark matter surveys]] - From the 1919 eclipse to dark matter surveys that found planets.
- [[Free-floating planets found by microlensing]] - Planets bound to nothing, Sumi et al. 2011 (1.8 Jupiter-mass per star, not confirmed) to 21 per star at low masses in 2023.
- [[Microlensing parallax, the Einstein crossing time and how the lens mass is obtained]] - $\theta_E^2 = \kappa M_L \pi_{\rm rel}$, $M_L = \theta_E/(\kappa\pi_E)$, orbital, terrestrial and satellite parallax, and the three examples of class.
- [[Strengths and limits of microlensing, unrepeatable events, distant faint hosts and a statistical method]] - Cold and low-mass planets kiloparsecs away, against events that happen once around faint stars.
- [[Nancy Grace Roman Space Telescope, bulge microlensing and transit survey, coronagraph and complementarity with PLATO]] - The NRO mirror, 0.28 square degrees, the bulge survey, the coronagraph for HWO, statistics against Earth twins.
- [[Pulsar timing method, lighthouse beams, clock stability and the light-travel-time signal of a planet]] - Neutron stars as clocks, beams along the magnetic axis, $\tau = a_{\rm psr}\sin i/c$, and the first planets of 1992.

- [[Exoplanet detection methods compared, mass and semi-major axis coverage and biases]] - Method coverage, statistics (transit 74%, RV 20%) and why the Solar System region is empty.
- [[Combining radial velocity and transits, true mass, radius and bulk density]] - Minimum mass plus inclination plus radius gives density.
- [[Exoplanet mass-radius and mass-density diagrams and planetary diversity]] - Composition curves, `Piotto et al. (2024)` small-planet scatter, HR/CMD analogy, and why small is not always rocky (updated 2026-12-15).
- [[Habitable zone definition and its limits]] - The 0 to 100 degrees C flux criterion and why atmosphere matters.
- [[Kepler mission results, K2 and the abundance of small planets]] - The first dedicated mission, K2 ecliptic recovery, cancelled `Eddington` precursor, and faint-star bias (updated 2026-12-15).
- [[Survey design trade-offs, aperture, field of view and target brightness]] - Kepler, TESS, CHEOPS and PLATO compared, optical-magnitude dichotomy, cancelled `Eddington`, and the follow-up chain (updated 2026-12-15).
- [[PLATO mission strategy, input catalogue and ground-based follow-up]] - Field, schedule, Padova role and obligatory ground follow-up.
- [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]] - Age to 10 percent and why the star age is the planet age.
- [[Phase curves, occultations and grazing transits]] - The full light curve beyond the transit, WASP-43 b Spitzer $4.5\,\mu\text{m}$ phase curve, and grazing EBs (updated 2026-12-14).
- [[Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal]] - Instruments and the Earth signal.
- [[PLATO benchmark stars and the B1 B2 B3 levels]] - Calibration stars graded by model dependence.
- [[LACHESIS Bayesian model averaging of stellar isochrone grids]] - Honest error bars from five stellar-model grids.
- [[Solar granulation, faculae and supergranulation as noise sources]] - Convective noise for radial velocity and transits.
- [[Stellar activity timescales, the R prime HK index, and choice of target stars]] - Timescales and the best spectral types.
- [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]] - Signals near the Earth value and the Sun as a star.
- [[Two routes to exoplanet atmospheres, transmission in transit and emission from young hot planets]] - Starlight filtered in transit for old planets, own infrared light for young ones.
- [[Biosignatures as a combination of molecules, ozone and homochirality]] - Why one molecule is not a sign of life, ozone and handedness.
- [[Atmosphere facilities JWST, LBT, ELT and Ariel and the target chain from TESS and PLATO]] - Who takes the spectra and who supplies the targets.
- [[Mercury 3-2 spin-orbit resonance, Giuseppe Colombo and BepiColombo\|Mercury 3:2 spin-orbit resonance, Giuseppe Colombo and BepiColombo]] - A resonance predicted in Padova and the ESA mission.
- [[Venus and Mars as comparative planetology, atmosphere, volcanism and tectonics]] - Two rocky planets on both sides of Earth.
- [[Presenting a scientific paper in 10 minutes, and the AI-generated papers warning]] - Talk rules and the arXiv warning.
- [[Geometric transit probability R star over a]] - The probability falls with distance.
- [[Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit]] - Seven elements and the barycentric orbit.
- [[Transit contact times T14 and T23 and the circular-orbit duration relation]] - Contact times, impact parameter and stellar density.
- [[Stellar limb darkening, intensity profile and polynomial laws]] - Why transit bottoms are curved.
- [[Reflected light from a planet, phase angle, geometric and Bond albedo]] - $F_p/F_\star = A_g (R_p/a)^2\Phi(\alpha)$, the phase curve, and two albedos.
- [[Planet equilibrium temperature from the Bond albedo, and the internal heat that lifts giant planets above it]] - $T_{\rm eq}$ derived, and why giants have $T_{\rm eff} > T_{\rm eq}$.
- [[Single-aperture high-contrast imaging against interferometry, an image versus a fitted model]] - $\lambda/D$ with a picture, $\lambda/B$ with a model fit.
- [[Zodiacal and exozodiacal dust, a noise source for imaging and a probe of the planetary system]] - Dust glow as background and as a tracer of planetesimals.
- [[HR 8799, four directly imaged giants and orbits solved from multi-epoch images]] - Four young giants, seven Keck epochs, orbits and colours.
- [[Fomalhaut b, the vanishing direct imaging planet candidate]] - Announced as a planet in 2008, now read as a dust cloud.

---

## Literature & Primary Sources


**Course slides 2026/2027** (primary source beside the recordings), in `02_Literature/Lectures/Exoplanetary_Astrophysics/Slides/`:
introduction_lecture_28_09_2026.pdf, lecture_29_09_2026.pdf, lecture_05_10_2026.pdf, lecture_06_10_2026.pdf, lecture_12_10_2026.pdf, lecture_19_10_2026.pdf, lecture_20_10_2026.pdf, lecture_EP_26_10_2026.pdf, lecture_EP_27_10_2026.pdf, lecture_EP_02_11_2026.pdf, lecture_EP_03_11_2026.pdf, lecture_EP_09_11_2026.pdf, lecture_EP_10_11_2026.pdf, lecture_EP_16_11_2026.pdf, lecture_EP_17_11_2026.pdf, lecture_EP_23_11_2026.pdf, lecture_EP_24_11_2026.pdf, lecture_EP_30_11_2026.pdf, lecture_EP_01_12_2026.pdf, lecture_EP_07_12_2026.pdf.

**Reference course slides 2025/2026**, in `02_Literature/Book/EXOPLANETARY ASTROPHYSICS/`: introduction_lecture_28_09_2025.pdf, lecture_exoplanets_06_10_2025.pdf, lecture_EP_07_10_2025.pdf, lecture_EP_13_10_2025.pdf, lecture_EP_20_10_2025.pdf, lecture_EP_21_10_2025.pdf, lecture_EP_27_10_2025.pdf, lecture_EP_28_10_2025.pdf, lecture_EP_03_11_2025.pdf, lecture_EP_04_11_2025.pdf, lecture_EP_11_11_2025.pdf, lecture_EP_17_11_2025.pdf, lecture_zingales_18_11_2025.pdf, lecture_EP_24_11_2025.pdf, lecture_EP_25_11_2025.pdf, lecture_EP_01_12_2025.pdf, lecture_EP_02_12_2025.pdf, lecture_09_12_2025.pdf, lecture_16_12_2025.pdf, lecture_22_12_2025.pdf, lecture_23_12_2025.pdf, lecture_EP_12_01_2026.pdf, Rossi_ExoplanetaryAstrophysics_ppt1 (1).pdf.

Canonical and modern arXiv astro-ph.EP benchmark papers underlying the atmospheric characterization, migration, and interior-structure physics above.

- [[Rustamkulov_2023_WASP-39b_JWST_CO2_Detection\|Rustamkulov et al. (2023) — WASP-39b JWST NIRSpec PRISM]] — first exoplanet CO$_2$ detection, photochemical SO$_2$
- [[Kley_Nelson_2012_Planet_Disk_Interaction_Migration\|Kley & Nelson (2012) — Planet-Disk Interaction and Orbital Evolution]] — Type I/II migration torque formalism
- [[Kharisma_Nabila_2026_Nusantara_Archaeoastronomy_Wariga_Epigraphy\|Nabila (2026) — Wariga and Naksatra in Old Javanese Epigraphy]] — non-Western astronomy case study for the history-of-astronomy seminar; see also 2026-10-01 - Meeting Notes with Kharisma Nabila
- Nabila et al. (2025-2026) — Paper Digest — thesis, JSA, IAU supernova, Kalasan and Springer papers, with corrections to earlier notes
- [[Fortney_Marley_Barnes_2007_Planetary_Mass_Radius_Relationships\|Fortney, Marley & Barnes (2007) — Planetary Radii Across Five Orders of Magnitude]] — mass-radius-insolation model grid

---

## Related Vault MOCs and Curricular Modules


- [[Astrophysics_Laboratory_2_MOC\|Astrophysics Laboratory 2 MOC]] — Observational data reduction, CCD calibrations, aperture photometry, and TASTE light curve modeling.
- [[Computational_Astrophysics_MOC\|Computational Astrophysics MOC]] — High-performance computing, MCMC Bayesian parameter estimation, nested sampling, and radiative transfer.
- [[Fundamentals_Astrophysics_Cosmology_MOC\|Fundamentals of Astrophysics & Cosmology MOC]] — Stellar structure, equations of state, and nuclear burning regimes.
- [[Astronomical_Spectroscopy_MOC\|Astronomical Spectroscopy MOC]] — Line formation, stellar atmospheres, and spectral classification.
- Gaia DR4 MOC - 66-month Gaia DR4 documentation (15 chapters, 48 PV papers), non-single star pipelines, exoplanet candidates, and thesis recipes.

---

## Master Figure Index (Exoplanetary Astrophysics)


> Every figure is a page or crop from the course material (slides, lecture notes, handwritten notes), or from Wikipedia. Nothing is drawn or plotted by us. Slides that were only section titles or off topic were removed on 2026-10-27.

| Asset | What it shows | Source | Used in |
| :--- | :--- | :--- | :--- |
| `exo_2026-10-19_p02 to p13 (12 crops)` | Exoplanet census, mass and distance by method, eccentricity, radius valley, occurrence benchmarks | lecture_19_10_2026.pdf | 2026-10-19 lecture |
| `exo_2026-10-20_p02 to p14 (13 crops)` | Occurrence rates, simulated surveys, giants and snow line, metallicity, small planets, hot Neptune desert, eta Earth, M dwarfs | lecture_20_10_2026.pdf | 2026-10-20 lecture |
| `exo_2026-10-26_p{02,05,08,11,12,13,14,18,19,20}_*.png` | Full slide pages: M dwarfs (Dressing 2015), giant mass against semi-major axis, hot Jupiter occurrence by survey, Wei Zhu 2021 occurrence grid, methods tree, 386 microlensing planets, microlensing scheme, lens geometry, Einstein arcs, single-lens light curve | lecture_EP_26_10_2026.pdf | 2026-10-26 note, giant planet, hot Jupiter, M dwarf and microlensing zettels |
| `exo_2026-10-27_p{06,07,09,14,15}_*.png` | OGLE-2005-BLG-390, OGLE-2003-BLG-235 with its caustic map, $t_E$ and $\theta_E$ histograms (Mróz and Poleski 2024), Roman against Hubble field on Andromeda, Roman science themes | lecture_EP_27_10_2026.pdf | 2026-10-27 note, parallax, free-floating and Roman zettels |
| `exo_2026-11-02_p{02,04,05,06,09,14,16,18,20}_*.png` | Methods tree (pulsars), Crab pulsar and pulsars as clocks, TOA shift, 264 timing planets, PSR B1257+12 residuals and pulsar planet table, HW Virginis O-C, Vaulato et al. 2022, direct imaging census, planet and star spectra | lecture_EP_02_11_2026.pdf | 2026-11-02 note, pulsar, timing and direct imaging zettels |
| `exo_2026-11-03_p*.png` (20 crops) | Solar System from 10 pc, Burrows 1997 cooling tracks, Solar System albedo table, HR 8799 (Marois), Fomalhaut b (Kalas), Beta Pic b orbit, and more | lecture_EP_03_11_2026.pdf | 2026-11-03 note, albedo, temperature, imaging, HR 8799, Fomalhaut and Beta Pic zettels |
| `exo_2026-11-16_p{11,16,21,22,28,33,36,37,38}_*.png` | Solar System RV amplitudes, HD 11964, 51 Peg b and HD 66428, mean $\sin i$ and face-on probability, velocity per pixel, the precision formula, starspot line distortion, RV error against spectral type, $v\sin i$ and $f(T_{\rm eff})$ terms | lecture_EP_16_11_2026.pdf | 2026-11-16 note, Keplerian RV, inclination statistics, photon-limited precision, early-type stars, activity |
| `exo_2026-11-17_p{23,33}_*.png` | Astro-comb against ThAr lines per order and stability, known RV planets against $K = 10$ cm/s | lecture_EP_17_11_2026.pdf | 2026-11-17 note, laser frequency combs |
| `exo_2026-11-23_p{12,13,17,32,33}_*.png` | HARPS-N solar RVs cycle 24 to 25, PLATO RV data challenge, ESSP method comparison, Proxima b c d table, Alpha Cen A JWST candidate | lecture_EP_23_11_2026.pdf | 2026-11-23 note, Sun as a star, blind challenges, Proxima zettels |
| `exo_2026-11-24_p{33,37,43,44,45}_*.png` | GAPS current programme, ANDES at the ELT, planet mass against period by method (24 Nov 2026), Struve 1952, transit light curve (Winn 2011) | lecture_EP_24_11_2026.pdf | 2026-11-24 note, HARPS-N and GAPS, RV spectrographs, Struve 1952 zettels |
| `exo_2026-11-30_p{09,11,14,16,17}_*.png` | Transit probability (Winn 2011), 10,000-star hot-Jupiter yield breakdown, impact parameter $b$ and $a/R_\star$ curves, Solar System transit duration vs $a$ and $i$, Solar System from Afar table | lecture_EP_30_11_2026.pdf | 2026-11-30 note, geometric transit probability, survey yield, contact times, Solar System transit zettels |
| `exo_2026-12-01_p{03,04,06,07,15,16,17}_*.png` | Stellar mean density from transit duration, planetary surface gravity, transit geometry summary table, stellar density and planetary properties summary table, Csizmadia 2018 limb darkening laws, HD 209458 multi-wavelength light curves (Knutson+2007), photon-limit transit timing precision (Perryman eq. 6.4) | lecture_EP_01_12_2026.pdf | 2026-12-01 note, stellar density, surface gravity, limb darkening, contact times, mid-transit timing zettels |
| `exo_2026-12-07_p{03,10,11,12,13,14,15,16,17,25}_*.png` | DR4 data summary, 9,595 ASOI+TROI+RVOI avalanche, candidate mass tiers, 550 temperate giant harvest, mass-period ASOI vs. $13\,M_{\rm J}$, cumulative Dec 2 discovery jump, 37 candidates within 20 pc (GJ 65 A b, LP 368-128), $\epsilon$ Eri b & HD 82943 b/c 3D fits (Sozzetti et al. 2026), Proxima c `RvConstrained` vs `RvCombined` | lecture_EP_07_12_2026.pdf | 2026-12-07 lecture, [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]], [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]], [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]], [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]], [[Brown dwarf desert between the deuterium and hydrogen burning limits]], [[Nearest planetary systems within 3 parsecs, Proxima Centauri, Barnard's Star and Lalande 21185]] |
| `exo_2026-12-15_p{11,12,27,38}_*.png` | `CD-35 2722 B` companion (`Hoy, Zurlo et al. 2026`), `STORM 58` JWST/NIRCam exomoon candidates (`Vanderburg et al. 2026`), `NGTS` specs & `NGTS-4 b`/`38 b`, refreshed 14 Dec 2026 host-$V$-magnitude dichotomy histogram (6,151 planets, 142 small planets) | lecture_EP_15_12_2026.pdf | 2026-12-15 lecture, [[Exomoons and transiting dwarf planets as open detection problems]], [[Ground-based wide-field transit surveys, MEarth, SuperWASP, HATNet, TRAPPIST and NGTS]], [[The magnitude dichotomy between transit radius and radial velocity mass surveys]] |
| `exo_2026-12-21_p{18,19,20,47,76,81}_*.png` | TESS Dec 20, 2026 counts (8,183 TOIs, 1,031 confirmed), $\pi$ Mensae c light curve, D. Nardiello `img2lc` pipeline, CHEOPS $\nu^2$ Lupi d, `Rauer+25`/`Cabrera+26` 4-yr PLATO yields, Complete PIC (`tPIC+fgPIC+cPIC+scvPIC`, Feb 15, 2026) | lecture_EP_21_12_2026.pdf | 2026-12-21 lecture, [[TESS observing strategy, 27-day sectors, ecliptic-pole continuous viewing zones and the bright-star design]], [[CHEOPS as a follow-up mission, ephemeris upkeep, TTV discoveries and targets for JWST and Ariel]], [[PLATO expected yield against Kepler and TESS, noise per hour, long periods and the eta Earth constraint]], [[PLATO mission strategy, input catalogue and ground-based follow-up]] |
| Wikimedia Commons embeds (no local file) | Einstein ring geometry, lens with planet, OGLE-2005-BLG-006 light curve, discoveries by year, 1919 eclipse plate, rogue planet field, NGC 6553 field, Roman launch and Andromeda field, pulsar schematic, Crab Nebula, first pulsar chart, PSR B1257+12 concept, mass against semi-major axis | Wikipedia articles, credits and licences on each zettel | 2026-10-26 and 2026-10-27 microlensing, Roman and pulsar zettels |
| `exo_detection_p05.png` | IAU Resolution 6A (Prague, 16 August 2006) | lecture_exoplanets_06_10_2025.pdf, p. 5 | [[02_Exoplanet_Discovery_and_Taxonomy]] |
| `exo_spectra_p05.png` | Rotational broadening of a line profile for several $v \sin i$ (Gray, Fig | lecture_EP_01_12_2025.pdf, p. 5 | [[15_Planetary_Transits_Geometry_and_Rossiter_McLaughlin]] |
| `exo_spectra_p18.png` | Rossiter-McLaughlin anomaly of XO-3b observed with SOPHIE, with the fitted sky-projected obliquity $\lambda = 70^\circ$ (Hebrard et al | lecture_EP_01_12_2025.pdf, p. 18 | [[15_Planetary_Transits_Geometry_and_Rossiter_McLaughlin]] |
| `exo_2025-10-06_p{03,145}_*.png` | Planet density falls from the inner to the outer Solar System, and Saturn is less dense than water; The Kuiper belt and the outer planetary orbits, with the Oort cloud of comets around them | lecture_exoplanets_06_10_2025.pdf | [[01_Global_Architecture_of_the_Solar_System]] |
| `exo_2025-10-20_p{05,04,14}_*.png` | Occurrence against planet radius for periods below 100 days, with the dip between 1.5 and 2 Earth radii; Planet radius against orbital period for FGK stars and M dwarfs, and the hot Neptune desert; Giant planets and host star metallicity, cumulative distributions in [Fe/H] and orbital period for metal-rich and metal-poor hosts | lecture_EP_20_10_2025.pdf | [[04_Small_Planets_and_Host_Star_Correlations]] |
| `exo_2025-10-21_p{10,12,13}_*.png` | Deflection of a light ray from a source by a point-like lens, and the angular Einstein radius; Single-lens magnification and the light curve of OGLE-2016-BLG-1365; Source tracks across the lens plane and the resulting light curves, with the source size, the lensed images, the lens and the Einstein ring | lecture_EP_21_10_2025.pdf | [[05_Gravitational_Microlensing_Principles_and_Light_Curves]] |
| `exo_2025-10-27_p{05}_*.png` | Detecting pulsar companions | lecture_EP_27_10_2025.pdf | [[06_Timing_Methods_and_Pulsar_Planets]] |
| `exo_2025-10-28_p{22,15}_*.png` | Contrast against angular separation for planets and instruments, why imaging needs both high contrast and high angular resolution; Luminosity of low-mass objects against age, with three orders of magnitude between the tracks | lecture_EP_28_10_2025.pdf | [[07_Direct_Imaging_Physics_and_High_Contrast_Techniques]] |
| `exo_2025-11-03_p{04,08,33,36}_*.png` | SPHERE at the VLT; PDS 70 with planets b and c, the circumplanetary disk of c, and the multi-epoch images; Proper motion anomaly from Hipparcos and Gaia, and the mass against separation degeneracy of the companion; PCS at the ELT | lecture_EP_03_11_2025.pdf | [[08_Direct_Imaging_Instrumentation_and_Astrometric_Synergies]] |
| `exo_2025-11-04_p{04,12}_*.png` | Motion of the Solar System barycentre, the reflex motion of the Sun caused by the planets; Astrometric precision from Hipparchus to Gaia, for positions and parallaxes | lecture_EP_04_11_2025.pdf | [[09_Astrometric_Detection_and_Gaia_Capabilities]] |
| `exo_2025-11-11_p{14,17}_*.png` | Orbital elements that radial velocities measure and those they cannot; Radial velocity curve for an orbit with e = 0.9, showing how eccentricity changes the shape of the curve | lecture_EP_11_11_2025.pdf | [[10_Radial_Velocity_Foundations_and_Keplerian_Orbits]] |
| `exo_2025-11-17_p{02}_*.png` | Evolution of radial velocity precision with time, up to ESPRESSO at the VLT | lecture_EP_17_11_2025.pdf | [[11_High_Precision_Spectrographs_and_Doppler_Measurement]] |
| `exo_2025-11-18_p{77}_*.png` | Bayesian retrieval as a posterior corner plot, and why it is expensive | lecture_zingales_18_11_2025.pdf | [[12_AI_and_Machine_Learning_in_Exoplanet_Science]] |
| `exo_2025-11-24_p{09,10,12,16,19,23,25,26,27,30,31}_*.png` | HARPS-N@TNG specs; simultaneous ThAr trace and 1995 vs 2002 aging; absorption cell schematic and iodine cell; 4-Vesta astro-comb vs ThAr; instrumental profile broadening and shifts; barycentric motion, exposure meter centroid and differential velocity smearing | lecture_EP_24_11_2025.pdf | [[13_RV_Wavelength_Calibration_and_Error_Budgets]], 2026-11-17 lecture, and RV calibration, IP and barycentric zettels |
| `exo_2025-11-25_p07_stellar_signals.png`, `exo_2025-11-24_p{35,39,40}_*.png`, `exo_2025-11-25_p08_mitigation.png` | Types of stellar jitter ordered by timescale; intrinsic stellar variability table; rotational imbalance vs convective blueshift suppression; Sun as a star with HARPS-N Solar Telescope; mitigation methods | lecture_EP_24_11_2025.pdf, lecture_EP_25_11_2025.pdf | [[14_Stellar_Activity_and_Radial_Velocity_Jitter]] and [[Stellar activity signals and radial velocity jitter mitigation]] |
| `exo_2025-12-02_p{19,20,24,25,26,28}_*.png` | Limb darkening; Transit light curve with and without limb darkening; Kepler-11 raw vs detrended; BLS vs TLS templates and $\chi^2_{\rm red}$; K2-110 b BLS/TLS periodograms; WASP-43 b $4.5\,\mu\text{m}$ phase curve | lecture_EP_02_12_2025.pdf | [[16_Transit_Light_Curve_Modeling_and_Limb_Darkening]], 2026-12-14 lecture, and detrending, BLS/TLS, and phase curve zettels |
| `exo_2025-12-09_p{07,12,14,15,17,20,23,25,30,33}_*.png` | Grazing EB `KIC 10661783`; Giant false positive `CoRoT LRa02_E2_2249`; Blended BEB schematic & PIC; BEB magnitude-contrast table; Hierarchical triple `CoRoT LRa02_E2_0121`; Faint `CoRoT-22`; Kepler KOI dispositions & TESS HJ FP rates; HD 209458 b transit+RV; HD 80606 b & Lidov-Kozai; WASP-43 b | lecture_09_12_2025.pdf | [[17_Transit_False_Positives_and_Vetting_Protocols]], 2026-12-14 lecture, false positive, BEB, validation, and Lidov-Kozai zettels |
| `exo_2025-12-16_p{07,09,10,19,29,35,36,37,41,43,54}_*.png` | O-C diagram (`WASP-47`); TDV chord tilt; `Pandora` exomoon transit; `Kepler-9` & `KOI-142.01` TTVs; `TRAPPIST-1` light curves; optical-magnitude histogram; Super-Earth diversity (Rauer 2014); `Piotto et al. 2024` (`TOI-561`); density-mass regimes; `Earth` vs `GJ 1214 b` vs mini-gas; missions overview | lecture_16_12_2025.pdf | [[18_Space_Transit_Surveys_TTVs_and_Resonances]], 2026-12-15 lecture, TTV, TDV, exomoon, ground survey, magnitude dichotomy, and mass-radius zettels |
| `exo_2025-12-22_p{09,12,43,46,42}_*.png` | CHEOPS as a follow-up mission, radii from transits combined with masses from radial velocity surveys; The CHEOPS spacecraft, 1.3 m long and 250 kg; PLATO methods; The PLATO cameras, 24 normal and 2 fast cameras with overlapping fields; Stellar radius and mass uncertainties from asteroseismology and Gaia for PLATO stars | lecture_22_12_2025.pdf | [[19_CHEOPS_and_PLATO_Missions]] |
| `exo_2026-01-12_p{07,23,43}_*.png` | Phases of disk evolution; Growth from sub-micron dust to planetary cores, with the timescales and the meter-size barrier; Core accretion simulations for Jupiter, Saturn and Uranus, solid and gas mass against time | lecture_EP_12_01_2026.pdf | [[21_Protoplanetary_Disks_and_Planet_Formation_Mechanisms]] |
| `exo_2025-rossi_p{09,18,19}_*.png` | K2-19 overview, one inner Earth and two outer Neptunes in a 3:2 resonance; K2-19 TTVs and the mass estimates; Internal structure of K2-19 b from GASTLI, priors and posteriors | Rossi_ExoplanetaryAstrophysics_ppt1 (1).pdf | [[22_Case_Study_K2_19_System_and_Atmospheric_Dynamics]] |

---

## Professor Giampaolo Piotto Oral Exam Defense Preparation Matrix


| Exam Question                                                                | Governing Equation(s)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Blackboard Derivation Flow & Strategy                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Professor Trap Points & Pitfalls                                                                                                                                                                                                                                                                                                                                          |
| :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Radial Velocity Precision, Mass Function, and Detection Limits**        | $K = \left(\frac{2\pi G}{P}\right)^{1/3} \frac{M_p \sin i}{(M_\ast + M_p)^{2/3}} \frac{1}{\sqrt{1-e^2}}$<br>$f(m) = \frac{(M_p \sin i)^3}{(M_\ast + M_p)^2} = \frac{P K^3}{2\pi G}$                                                                                                                                                                                                                                                                                                                                 | 1. Write the 2-body Keplerian radial velocity equation $v_r(t) = \gamma + K [\cos(\nu(t) + \omega) + e \cos\omega]$.<br>2. Derive semi-amplitude $K$ from orbital mechanics.<br>3. Express $K$ in practical units: $K \approx 28.4\text{ m/s} (P/1\text{ yr})^{-1/3} (M_p \sin i / M_{\mathrm{Jup}}) (M_\ast/M_\odot)^{-2/3}$.<br>4. Contrast Jovian reflex motion ($12.5\text{ m/s}$) with Earth reflex motion ($9\text{ cm/s}$).<br>5. Discuss instrumental calibration: ThAr lamps, iodine absorption cells, and laser frequency combs.<br>6. Address astrophysical noise limits: stellar p-mode oscillations, granulation, and magnetic activity cycles.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | **Trap**: Forgetting the $\sin i$ inclination ambiguity; failing to distinguish instrumental drift from stellar magnetic activity jitter.                                                                                                                                                                                                                                 |
| **2. The Rossiter-McLaughlin Effect and 3D Orbital Architecture**            | $\Delta v_{\mathrm{RM}}(t) \approx -x_p(t) (v_\ast \sin i_\ast) \frac{\Delta F(t)}{F_\ast}$<br>$\cos \psi = \cos i_\ast \cos i + \sin i_\ast \sin i \cos \lambda$                                                                                                                                                                                                                                                                                                                                                            | 1. Draw rotating stellar disk with approaching (blueshifted) and receding (redshifted) hemispheres.<br>2. Model transiting planet blocking a localized stellar velocity component $v_{\mathrm{sub}} = x_p \Omega_\ast \sin i_\ast$.<br>3. Trace the radial velocity anomaly curve for aligned prograde orbit ($\lambda = 0^\circ$): initial redshift anomaly followed by blueshift anomaly.<br>4. Trace curve for retrograde orbit ($\lambda = 180^\circ$): inverted signature.<br>5. Trace curve for polar orbit ($\lambda = 90^\circ$): purely redshifted or blueshifted throughout transit.<br>6. Connect obliquity measurements to planetary migration models: disk migration (preserves alignment) vs planet-planet scattering and Kozai-Lidov cycles (excites high obliquities).                                                                                                                                                                                                                                                                                                                                                                          | **Trap**: Confusing sky-projected obliquity angle $\lambda$ with the true 3D spin-orbit angle $\psi$; failing to explain why the RM effect depends on stellar rotation speed $v_\ast \sin i_\ast$.                                                                                                                                                                              |
| **3. Atmospheric Transmission Spectroscopy and Scale Height**                | $\Delta \delta(\lambda) \approx \frac{2 R_p n H}{R_\ast^2}$<br>$H = \frac{k_B T_{\mathrm{eq}}}{\mu g}$                                                                                                                                                                                                                                                                                                                                                                                                           | 1. Draw transmission geometry showing the annular atmospheric ring during transit.<br>2. Derive the atmospheric scale height $H$ from hydrostatic equilibrium $dP/dr = -\rho g$.<br>3. Show that an absorption line with optical depth $\tau \approx 1$ occurring $n$ scale heights higher increases the effective transit depth by $\Delta \delta \approx \frac{2 R_p n H}{R_\ast^2}$.<br>4. Explain why transmission spectroscopy favors hot Jupiters around small stars (large $T$, low $\mu \approx 2.3$, small $R_\ast$).<br>5. Interpret JWST observations: molecular absorption bands of $\mathrm{H_2O}, \mathrm{CO_2}, \mathrm{CO}$, and photochemical $\mathrm{SO_2}$.<br>6. Explain why cloud decks (silicates, iron) and photochemical hazes mute spectral features, flattening the transmission curve.                                                                                                                                                                                                                                                                                                                                              | **Trap**: Claiming a flat transmission spectrum proves the planet has no atmosphere (clouds/hazes produce identical flat spectra); forgetting mean molecular weight $\mu$ in the denominator of scale height.                                                                                                                                                             |
| **4. Demographics, radius valley and occurrence rates** (lecture 2026-10-19) | $f = \frac{1}{N_\star}\sum_i \frac{1}{p_{ {\rm tr},i}\,p_{ {\rm det},i}}$, $p_{\rm tr} \simeq R_\star/a$<br>$\delta_\oplus = (R_\oplus/R_\odot)^2 \approx 84$ ppm                                                                                                                                                                                                                                                                                                                                               | 1. Show the census trends (small planets dominate, close-in planets dominate) and say which one fights the bias and which one follows it.<br>2. Draw the radius histogram for $P < 100$ d with the dip at 1.5 to 1.8 $R_\oplus$.<br>3. Explain photoevaporation and core-powered mass loss, and why the age dependence of the valley matters (PLATO ages).<br>4. Write the naive rate $N_{\rm det}/N_\star$ and correct it with transit probability and detection efficiency.<br>5. State the result with its box (152 ± 8 planets per 100 FGK stars for 0.5 to 16 $R_\oplus$ and 1 to 400 d, 110 ± 16 per 100 M dwarfs for $P < 30$ d, 0.39 hot Jupiters per 100 FGK stars) and why $\eta_\oplus$ is between 0 and 80 percent.<br>6. Name the five valley explanations and the age result of Kamulali et al. 2026 (super-Earth to sub-Neptune ratio 0.51 to 0.64 across 3 Gyr, core-powered loss).                                                                                                                                                                                                                                                       | **Trap**: Reading the semi-major axis histogram as nature; giving one value of $\eta_\oplus$ without its definition; saying "mass" for an RV-only planet; quoting 37.6% as "planets above Jupiter" without saying it is the true-mass sample and $M > 300\,M_\oplus$; comparing occurrence rates from different boxes.                                                    |
| **5. Occurrence density, metallicity and eta Earth** (lecture 2026-10-20)    | $\Gamma_{m,P} = \frac{\partial^2 n}{\partial\log m\,\partial\log P} = C m^{\alpha}P^{\beta}$, $\alpha = -0.31 \pm 0.20$, $\beta = 0.26 \pm 0.10$ (Cumming et al. 2008)<br>$n_i \approx N_{ {\rm det},i}/\sum_j p_{ {\rm det},ij}$<br>$\Gamma_{P,z} = C P^{\alpha} z^{\beta}$, $\beta = 3.4 \pm 0.9$ (Petigura et al. 2018), or $10^{2.0[\mathrm{Fe/H}]}$ (Fischer and Valenti 2005)<br>$\eta_\oplus = \iint \frac{\partial^2 n}{\partial\log S\,\partial\log R}$, $\Gamma_\oplus$ at $P = 1$ yr, $R = R_\oplus$ | 1. Why a density per logarithmic interval, the corrected rate per group, and the simulated surveys (SNR 10, thresholds $P^{1/3}$ and $P^{1/6}$).<br>2. Giants ($R > 4\,R_\oplus$ or $M > 20\,M_\oplus$) around 10% of Sun-like stars. The data read two ways, a power law or flat from 2 to 300 d then a factor 4 to 5 up, and the snow line as the motivation.<br>3. Small planets. Half of Sun-like stars have one with $P < 100$ d. $dn/d\log m \propto m^{-0.5}$, $dn/d\log R \propto R^{-2}$. Rise to about 10 days then flat, and the hot Neptune desert.<br>4. Metallicity. Strong for giants, weaker above 4 $M_J$ (Santos et al. 2017) and below Neptune size except at $P < 10$ d. Hot Jupiters 0.5 to 1%. Brown dwarf desert 10 to 80 $M_J$.<br>5. $\eta_\oplus$ in flux and radius, $\Gamma_\oplus$ spread over an order of magnitude (Burke et al. 2015), Bryson et al. 2021 at 0.37 to 0.60 (conservative HZ), and PLATO built to measure it.<br>6. M dwarfs, deeper transits and larger $K$, close habitable zone, but activity noise. Giants 3 to 10 times rarer, small planets 2 to 3 times more common, about two per star. TRAPPIST-1. | **Trap**: dropping the minus sign of Cumming's $\alpha$ (the slide does); presenting the snow line as proven by the occurrence plot; saying the metallicity trend holds for all planets; confusing the density $\Gamma_\oplus$ with the fraction $\eta_\oplus$; giving $\eta_\oplus$ without the radius, flux and stellar-type box; calling M dwarfs only "easy" targets. |
| **6. Giant planet populations and microlensing** (lecture 2026-10-26)        | $\theta_E = \sqrt{\frac{4GM_L}{c^2}\frac{D_S-D_L}{D_L D_S}}$, $t_E = \theta_E/\mu_{\rm rel}$<br>$A(u) = \frac{u^2+2}{u\sqrt{u^2+4}}$, $q = M_p/M_L$                                                                                                                                                                                                                                                                                                                                                           | 1. Draw mass against semi-major axis for giants. Hot Jupiters inside 0.1 AU, temperate giants beyond about 100 d, the period valley at 0.1 to 1 AU, and why RV bias cannot make it.<br>2. Hot Jupiters lack inner companions, cold giants may have them. Link to migration and the snow line.<br>3. Hot Jupiter rate, RV about 1% against Kepler 0.5%, and the stellar-sample explanation.<br>4. Occurrence with stellar mass (M dwarfs few giants, many small planets) and metallicity, and why early-type stars are hard RV targets.<br>5. Microlensing. Geometry, $\theta_E$ (0.55 mas and 2.2 AU for a typical bulge lens), the Paczynski curve, the planetary perturbation, $q$ and how the lens mass is obtained.<br>6. What only microlensing gives. Cold planets at 1 to 10 AU, Earth masses, free-floating planets, and Roman.                                                                                                                                                                                                                                                                                                                   | **Trap**: calling the 30-year edge of cold giants real; saying hot Jupiters have no companions at all; confusing microlensing with strong lensing; claiming microlensing gives $M_p$ directly; quoting a free-floating planet number without its mass range; dating general relativity to 1950.                                                                           |
| **7. Microlensing masses, Roman and pulsar timing** (lecture 2026-10-27)     | $\theta_E^2 = \kappa M_L \pi_{\rm rel}$, $\kappa \approx 8.14$ mas $M_\odot^{-1}$<br>$\pi_E = \pi_{\rm rel}/\theta_E$, $M_L = \theta_E/(\kappa\pi_E)$, $M_p = q M_L$<br>$\tau = a_{\rm psr}\sin i/c$                                                                                                                                                                                                                                                                                                          | 1. What the light curve gives directly ($q$, $s$ in Einstein radii, $t_E$) and why the lens is unknown before the event.<br>2. Derive $\theta_E^2 = \kappa M_L \pi_{\rm rel}$ from the Einstein radius. Show that $\theta_E$ (finite source) and $\pi_E$ (parallax) give the mass.<br>3. The parallax options, Earth's orbit for long events, two sites, a satellite at L2 or 1 AU, or imaging years later.<br>4. One example (OGLE-2012-BLG-0026, two planets) and the free-floating result of Sumi et al. 2011 with its later revision.<br>5. Strengths (cold, low-mass, distant population, statistics, existing data) and limits (rare, unpredictable, unrepeatable, faint hosts, no radius).<br>6. Roman (2.4 m, L2, bulge, more than 1,000 microlensing planets, many faint transits, coronagraph for HWO) against PLATO (bright stars, Earth twin).<br>7. Pulsars, the lighthouse along the magnetic axis, timing to microseconds, the light-travel-time delay and PSR B1257+12.                                                                                                                                                                   | **Trap**: claiming microlensing gives $M_p$ without $\theta_E$ and $\pi_E$; calling the caustic an observed image; putting the pulsar beam on the rotation axis; calling the Crab the first pulsar; "five years before 51 Peg b" (three); calling Roman's mirror a Hubble spare; quoting 1.8 free-floaters per star as current.                                           |
| **8. Gaia DR4 astrometry, confirmation limits, and PLATO synergy** (lectures 2026-11-10, 2026-12-07) | $\alpha = \frac{M_p}{M_\star}\frac{a}{d} \approx 0.30\,\mu{\rm as}\left(\frac{M_p}{M_\oplus}\right)\left(\frac{a}{1\,{\rm AU}}\right)\left(\frac{M_\star}{M_\odot}\right)^{-1}\left(\frac{d}{10\,{\rm pc}}\right)^{-1}$<br>$a_0 = a\\\|B - \beta\\\|$, $f(M) = (M_1+M_2)\\\|B-\beta\\\|^3$ | 1. Explain $\alpha \propto a$ and why Gaia excels at $1\text{--}5$ AU cold giants down to $\sim 10\,\mu{\rm as}$ ($G \approx 6\text{--}12$, systematic floor $\sim 30\,\mu{\rm as}$).<br>2. Distinguish Gaia DR4 candidates (8,230 `Gaia-ASOI`, ~2,300 high-confidence $< 13\,M_{\rm J}$, ~550 "as good as confirmed") from RV-confirmed planets ($M_p < 13\,M_{\rm J}$).<br>3. Contrast the $13\,M_{\rm J}$ deuterium-burning limit with DR4's $30\,M_{\rm J}$ brown-dwarf-desert cut ($20.2\,M_{\rm J}$ minimum, $23.1\,M_{\rm J}$ metallicity step).<br>4. Explain twin-binary cancellation ($B \approx \beta \implies a_0 \to 0$), HRD excess ($\Delta M_G = -0.753$ mag), and how 3D astrometry + RV breaks $\sin i$ and $\Omega+\pi$ and solves multi-planet systems (e.g. $\epsilon$ Eri b, **HD 82943 b & c** in 2:1 resonance with mutual $i = 8^\circ$, $\beta$ Pic c in `*_supp`, `AstroSpectroSB1`).<br>5. Show how edge-on Gaia outer giants ($i \approx 90^\circ$) flag PLATO targets for coplanar inner transiting Earth-analogues, and why Proxima c remains unconfirmed in DR4. | **Trap**: calling 8,230 or 550 DR4 entries "confirmed planets"; calling $13\text{--}30\,M_{\rm J}$ brown dwarfs planets; assuming the outer Gaia giant itself transits in PLATO ($p_{\rm tr} \lesssim 0.5\%$); claiming DR4 confirmed Proxima c. |

---

## Essential Formulas Quick Sheet (Exoplanetary Astrophysics)


- **RV Semi-amplitude**: $K = \frac{28.4\text{ m/s}}{\sqrt{1-e^2}} \left(\frac{M_p \sin i}{M_{\mathrm{Jup}}}\right) \left(\frac{M_\ast}{M_\odot}\right)^{-1/2} \left(\frac{a}{1\text{ AU}}\right)^{-1/2}$
- **Equilibrium Temperature**: $T_{\mathrm{eq}} = T_\ast \left(\frac{R_\ast}{2a}\right)^{1/2} (1 - A_B)^{1/4}$
- **Atmospheric Scale Height**: $H = \frac{k_B T}{\mu g}$
- **Transmission Signal Depth**: $\Delta \delta \approx \frac{2 R_p (n H)}{R_\ast^2}$ with $n \sim 5$
- **True 3D Obliquity**: $\cos \psi = \cos i_\ast \cos i + \sin i_\ast \sin i \cos \lambda$
- **Hill Sphere Radius**: $R_H = a \left(\frac{M_p}{3 M_\ast}\right)^{1/3}$
- **Occurrence Rate (completeness corrected)**: $f = \frac{1}{N_\star}\sum_{i} \left(p_{ {\rm tr},i}\, p_{ {\rm det},i}\right)^{-1}$ with $p_{\rm tr} \simeq R_\star/a$ (Earth twin $\approx 1/215$)
- **Occurrence Density (power law)**: $\frac{d^2N}{d\ln M\,d\ln P} = C\,M^{\alpha}P^{\beta}$, RV giants $\alpha \approx -0.31$, $\beta \approx 0.26$ (Cumming et al. 2008)
- **Giant Planet Metallicity Law**: $f_{\rm giant} \propto 10^{2.0\,[\mathrm{Fe/H}]}$ (Fischer and Valenti 2005), or $\Gamma_{P,z} = C P^{\alpha} z^{\beta}$ with $\beta = 3.4 \pm 0.9$ (Petigura et al. 2018)
- **Small Planet Power Laws**: $dn/d\log m \propto m^{-0.5}$, $dn/d\log R \propto R^{-2}$ (Howard et al. 2010, 2012)
- **Eta Earth**: $\eta_\oplus = \int\\!\\!\int \frac{\partial^2 n}{\partial\log S\,\partial\log R}\, d\log S\, d\log R$ over the habitable-zone box; $\Gamma_\oplus$ is the density at $P = 1$ yr, $R = R_\oplus$
- **Microlensing Lens Mass**: $\theta_E^2 = \kappa M_L \pi_{\rm rel}$, $\kappa = 4G/(c^2\,{\rm AU}) \approx 8.14$ mas $M_\odot^{-1}$, $\pi_E = \pi_{\rm rel}/\theta_E$, so $M_L = \theta_E/(\kappa\pi_E)$
- **Pulsar Timing Delay**: $\tau = \frac{a_{\rm psr}\sin i}{c} = \frac{a_p\sin i}{c}\frac{M_p}{M_{\rm psr}}$ (PSR B1257+12 c, about 1.7 ms)
