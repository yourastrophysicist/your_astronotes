---
layout: "default"
title: "08_Exoplanet_Atmospheric_Retrieval_Frameworks_and_TauREx"
---
# Lesson 08 – Exoplanet Atmospheric Retrieval Frameworks and TauREx


*Computational Astrophysics, Prof. Tiziano Zingales*  
*Index: [[Computational_Astrophysics_MOC]]*

> **Source check (2026-10-27).** Slides: POD_CA25_Lecture5_Retrieval_frameworks.pdf, from Ingo Waldmann's material. They cover the mission timeline, unsupervised de-trending of Spitzer/IRAC and HST/NICMOS (Waldmann 2012, 2014), wavelet-ICA, TauREx (Al-Refaie et al. 2021; Waldmann et al. 2015; Rocchetto et al. 2016), C/O, RobERt (a deep belief network trained on about 80k emission spectra; Waldmann 2016), 55 Cnc e (Tsiaras et al. 2016), the ADI population study, PlanetNet (Waldmann and Griffith 2018) and ExoAI. The lab is POD_CA25_Laboratory_TauREx.pdf. The transmission and emission equations, the Guillot profile (corrected on this date: two bands, factor $f$) and the neural posterior estimation paragraph are background, not from the slides. The invented `.par` example was replaced with a description of the lab file.

---

## Exoplanet Spectroscopy and Atmospheric Probing


When an exoplanet orbits its host star, space- and ground-based spectrographs probe the chemical composition and thermal structure of its atmosphere through time-series spectrophotometry:

Space observatories—including the Hubble Space Telescope (WFC3, STIS), Spitzer Space Telescope (IRAC, IRS), the James Webb Space Telescope (JWST NIRSpec, NIRCam, MIRI), and the upcoming ESA Ariel mission—deliver transmission and emission spectra spanning $0.2 - 28\text{ }\mu\text{m}$.

---

## Data Detrending and Systematic Removal


Observational exoplanet spectroscopy operates at the photon-noise limit, where instrumental systematics often dwarf the subtle atmospheric absorption signature ($\Delta F / F \sim 10^{-4} - 10^{-5}$):
- **HST/WFC3 Spatial Scanning Mode**: The telescope scans the stellar spectrum across the detector during exposure, introducing geometric distortions that require spatial deconvolution pipelines (Tsiaras et al. 2016).
- **Spitzer/IRAC Intra-Pixel Sensitivity**: Sub-pixel pointing oscillations across inhomogeneous detector pixel response functions produce flux variations of several percent. Unsupervised machine learning methods—such as **Independent Component Analysis (ICA)** and **Wavelet-ICA (ACICA, Waldmann 2014)** adapted from medical EEG artifact separation—extract the astronomical signal without imposing rigid parametric noise models (Morello et al. 2014, 2015; Ingalls et al. 2016).

---

## Forward Modeling vs. Inverse Retrieval


The characterization of an exoplanet atmosphere represents an **inverse problem**:

1. **Forward Model $\mathcal{F}(\mathbf{x})$**: Takes a physical parameter vector $\mathbf{x}$ and integrates the differential equations of hydrostatic balance and radiative transfer to synthesize an emergent spectrum $\mathbf{y}(\mathbf{x})$.
2. **Inverse Retrieval**: Given observed spectral points $\mathbf{D} = \\{y_{\text{obs}, k}, \sigma_k\\}_{k=1}^K$, inverts the non-linear operator $\mathcal{F}$ to infer the posterior probability distribution $P(\mathbf{x} \mid \mathbf{D})$ of atmospheric parameters.

---

## Radiative Transfer Formalism in Forward Models


### 1. Transmission Geometry (Primary Transit)


During primary transit, stellar rays graze the planetary limb at impact altitude $z$. The monochromatic slant optical depth $\tau_\lambda(z)$ integrated along the grazing path $dl$ is:

$$\tau_\lambda(z) = 2 \int_0^{l_{\max}(z)} \sum_m \sigma_m(\lambda, P(z'), T(z')) \, \chi_m(z') \, \rho_N(z') \, dl$$

where:
- $\sigma_m(\lambda, P, T)$ is the absorption cross-section of molecular species $m$ ($\text{cm}^2 \text{ molecule}^{-1}$)
- $\chi_m(z')$ is the volume mixing ratio ($VMR$) of species $m$
- $\rho_N(z')$ is the atmospheric number density ($P(z') = \rho_N(z') k_B T(z')$)
- $dl = \frac{R_p + z'}{\sqrt{(R_p + z')^2 - (R_p + z)^2}} dz'$ is the grazing geometric path element

The effective annular absorbing area $\Delta A_\lambda$ is obtained by integrating transmission extinction over all vertical shell layers:

$$\Delta A_\lambda = 2\pi \int_0^{z_{\max}} (R_p + z) \left( 1 - e^{-\tau_\lambda(z)} \right) dz$$

The total wavelength-dependent transit depth observed is:

$$\delta_\lambda = \frac{R_{p,\text{eff}}^2(\lambda)}{R_*^2} = \frac{R_p^2 + \Delta A_\lambda}{R_*^2}$$

### 2. Emission Geometry (Secondary Eclipse)


During secondary eclipse, the dayside thermal emission from the planet is occulted by the host star. Solving the plane-parallel RTE for thermal emission in LTE ($S_\lambda = B_\lambda(T)$):

$$I_\lambda(\tau = 0, \mu) = B_\lambda(T_{\text{surf}}) e^{-\tau_{\text{surf}} / \mu} + \int_0^{\tau_{\text{surf}}} B_\lambda(T(\tau)) e^{-\tau / \mu} \frac{d\tau}{\mu}$$

The planetary-to-stellar flux contrast is:

$$\frac{F_p(\lambda)}{F_*(\lambda)} = \left(\frac{R_p}{R_*}\right)^2 \frac{\int_0^1 I_\lambda(0, \mu) \mu \, d\mu}{I_*(\lambda)}$$

### 3. Temperature-Pressure ($T(P)$) Profile Parameterizations


- **Isothermal Profile**: Constant temperature $T(P) = T_0$ throughout all vertical layers.
- **Guillot (2010) Radiative Equilibrium Profile**: An analytical two-band (visible and thermal) approximation balancing incoming stellar irradiation against outgoing thermal infrared flux, with $f$ the redistribution factor:

  $$T^4(\tau) = \frac{3 T_{\text{int}}^4}{4} \left( \frac{2}{3} + \tau \right) + \frac{3 T_{\text{irr}}^4}{4} f \left[ \frac{2}{3} + \frac{1}{\gamma \sqrt{3}} + \left( \frac{\gamma}{\sqrt{3}} - \frac{1}{\gamma \sqrt{3}} \right) e^{-\gamma \tau \sqrt{3}} \right]$$

  where $\gamma \equiv \frac{\kappa_{\text{vis}}}{\kappa_{\text{IR}}}$ governs thermal inversions (stratospheres).
- **Point-wise / Spline Profiles**: Free temperature nodes distributed evenly in $\log_{10} P$ space.

---

## The TauREx 3 Retrieval Architecture


**TauREx 3** (Tau Retrieval for Exoplanets; Al-Refaie et al. 2021, Waldmann et al. 2015) is a high-performance, modular Python framework for forward modeling and Bayesian atmospheric retrieval.

| Layer | Component | Implementation | Role |
| :--- | :--- | :--- | :--- |
| Opacity data | cross-sections | ExoMol, HITRAN, HITEMP | molecular line lists |
| | CIA opacities | H₂–H₂, H₂–He | continuum background |
| Atmosphere model | pressure grid | N layers, $10^{-6}$ to $10^{2}$ bar | altitude layering |
| | chemistry | free VMR or ACE equilibrium | gas mixing ratios |
| | temperature | isothermal or Guillot | vertical thermal structure |
| Forward engine | radiative transfer | transmission or emission | path integration of the RTE |
| Inverse optimiser | Bayesian samplers | MultiNest, PolyChord | posterior and evidence |

### 1. Opacity Sources


- **ExoMol Project** (Tennyson et al.): Molecular line lists containing billions of transitions computed via quantum mechanical variational methods, required for hot atmospheres ($T > 1000\text{ K}$).
- **HITRAN / HITEMP**: Standard terrestrial and high-temperature molecular databases.
- **Collision-Induced Absorption (CIA)**: In dense hydrogen-dominated gas giant envelopes, transient dipoles formed during molecular collisions ($\text{H}_2-\text{H}_2$, $\text{H}_2-\text{He}$) produce continuous absorption backgrounds across the infrared.

### 2. Configuration via Parameter Files (`.par`)


TauREx runs from a `.par` configuration file. The lab slides (POD_CA25_Laboratory_TauREx.pdf, pp. 4 to 17) build it section by section: paths to the cross sections and CIA, the chemistry (H$_2$/He ratio 0.25 for a giant planet, water as the only active gas), the PT profile, the planet model, the star model, and the model that assembles them. For a retrieval they add the path to the observed spectrum, the optimiser (Nestle in the lab) and the fitting parameters. The exact keywords are in the slides and the official guide, https://taurex3.readthedocs.io. The example file that was here was removed on 2026-10-27, because its keywords were not taken from either source.

Observed spectra for the lab come from the NASA Exoplanet Archive atmospheres catalogue. TauREx expects three columns: wavelength in micron, $(R_p/R_s)^2$, and its error (lab slide p. 23).

### 3. Execution Commands
```bash
# Run forward model and display interactive plot
taurex -i forward_model.par --plot

# Run forward model and save synthetic spectrum to disk
taurex -i forward_model.par -S synthetic_spectrum.dat

# Execute full Bayesian atmospheric retrieval
taurex -i retrieval.par --retrieval
```

---

## Machine Learning Acceleration in Atmospheric Retrieval


Standard Bayesian retrieval requires evaluating $10^5 - 10^7$ forward model iterations per spectrum, demanding days of CPU cluster time.

Machine learning enhances the retrieval workflow:
1. **RobERt (Robotic Exoplanet Recognition; Waldmann 2016)**:
   - A Deep Belief Network (DBN) trained on 80,000 synthetic spectra.
   - Performs automated feature recognition to identify which trace gases ($\text{H}_2\text{O}, \text{CO}_2, \text{CO}, \text{CH}_4$) are statistically present in noisy telescope data, eliminating unnecessary parameter dimensions from subsequent MCMC/Nested Sampling runs.
2. **Neural Posterior Estimation (NPE)**:
   - Deep generative models (Normalizing Flows and GANs) trained on millions of precomputed forward models to generate full multidimensional posterior distributions in seconds.

---

## Related Notes


- [[04_Exoplanet_Demographics_Orbital_Mechanics_and_Transits]]
- [[06_Deep_Learning_Architectures_and_Optimization]]
- [[07_Atmospheric_Radiative_Transfer_and_Line_Profiles]]
- [[09_Bayesian_Inference_and_Parameter_Estimation]]
- [[10_Nested_Sampling_and_Evidence_Computation]]

## Computational Visuals & TauREx Inverse Retrieval


![comp retrieval p05](../../../assets/images/comp_retrieval_p05.png)
*Timeline of exoplanet missions, Hubble and Spitzer to Webb, PLATO, Ariel and Roman. Source: POD_CA25_Lecture5_Retrieval_frameworks.pdf, p. 5.*

![comp retrieval p15](../../../assets/images/comp_retrieval_p15.png)
*Planet atmosphere studies as a cycle of instruments (Hubble, JWST, Ariel), data analysis, atmospheric modelling, and big data with machine learning. Source: POD_CA25_Lecture5_Retrieval_frameworks.pdf, p. 15.*

![comp retrieval p25](../../../assets/images/comp_retrieval_p25.png)
*Recognising atmospheric features with deep learning, a deep belief network that labels molecules in a spectrum (Waldmann 2016). Source: POD_CA25_Lecture5_Retrieval_frameworks.pdf, p. 25.*

## Linked References


- [[Exoplanet atmospheric retrieval and TauREx framework]]
- [[Computational_Astrophysics_MOC]]
