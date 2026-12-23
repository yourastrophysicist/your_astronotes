---
layout: "default"
title: "Astronomical_Spectroscopy_MOC"
---
# Astronomical Spectroscopy - Map of Content

My own writing for this course: Astronomical Spectroscopy, in my words | 00 Start Here


A.Y. 2025/2026, second semester at the University of Padova. **Prof. Stefano Ciroi**, with course materials based on lectures from Prof. Piero Rafanelli and Dr. Giovanni La Mura. lecture material in the vault: intro_spec.pdf (instrumentation and objects, 37 slides) and notes_28Jul2021.pdf (theory, 119 pages), in `02_Literature/Lectures/Spectroscopy/`.

unlike [[Observational_Astrophysics_MOC]] which treats the photon as a single number to be detected and calibrated, this course treats the photon as a **spectrum**: a wavelength-resolved fingerprint of the gas it last interacted with. every quantity in spectroscopy comes from one of two physical settings:

1. **stellar atmospheres**: thin photospheric layer, near-LTE, absorption lines on a continuum.
2. **photoionised nebulae**: optically thin gas, far from LTE, emission lines + recombination continuum.

the conceptual chain:
$$\text{atom physics} \to \text{level populations} \to \text{radiative transfer} \to \text{spectral lines} \to \text{spectrograph} \to \text{calibrated spectrum} \to \text{plasma diagnostics}$$

every later course (Stellar Astrophysics, Galaxies, Lab High-Energy in X-ray spectroscopy mode) builds on a piece of this chain. so this MOC sits next to [[Observational_Astrophysics_MOC]] as the **other half** of the observational toolkit.

## reference texts

- **Ciroi**, *Astronomical Spectroscopy* (Padova lecture notes, 2019-2020), the course backbone.
- **Rutten**, *Radiative Transfer in Stellar Atmospheres* (Utrecht lectures), free online, the standard graduate text.
- **Osterbrock & Ferland**, *Astrophysics of Gaseous Nebulae and Active Galactic Nuclei* (2006), the standard reference for emission-line plasmas.
- **Gray**, *The Observation and Analysis of Stellar Photospheres* (3rd ed.), the standard for stellar spectroscopy.
- **Mihalas**, *Stellar Atmospheres*, the classic rigorous treatment of radiative transfer.
- **Hansen, Kawaler, Trimble**, *Stellar Interiors* - for the connection to stellar structure.

## Block 0 - course frame

- [[Spectroscopy_course_intro]] - what this course is, the chain from atomic physics to plasma diagnostics, how it relates to other MOCs

## Block 1 - diffraction, gratings, and the spectrograph

before any astrophysics, the **instrument**: how do we disperse light into a spectrum? this block is about the physics of the dispersing element (the grating), the optical layout of the spectrograph, the figures of merit, and the families of spectrograph design.

- [[Single slit diffraction]] - Fraunhofer pattern $I = A_0^2 \sin^2\beta/\beta^2$, $\beta = (\pi/\lambda) b\sin\theta$, zeros at $b\sin\theta = m\lambda$
- [[N-slit interference and gratings]] - $I = A_0^2 (\sin^2\beta/\beta^2)(\sin^2 N\gamma/\sin^2\gamma)$, principal maxima at $d\sin\theta = m\lambda$
- [[Grating equation]] - $\sin\theta + \sin i = \rho m\lambda$, where $\rho$ = groove density, $i$ = incidence angle, $m$ = order
- [[Blazed gratings]] - sawtooth profile, blaze angle, throughput peaks at the design wavelength, multi-grating instruments
- [[Spectrograph design]] - slit, collimator, dispersing element, camera, detector. classical Boller & Chivens layout (Asiago T120)
- [[Dispersion and spectral resolution]] - $\Delta\lambda/\Delta\theta = \cos\theta/(\rho m)$, $\Delta\lambda/\Delta x = \cos\theta/(\rho m f_{\rm cam})$, $R = \lambda/\Delta\lambda = \rho m W (F_{\rm coll}/s)$, the slit width $s = \alpha f_{\rm tel}$
- [[Spectrograph types]] - longslit, echelle, multi-object (MOS), integral-field (IFU), comparison
- [[Echelle spectroscopy]] - high $m$, high $\rho$, cross-disperser, $R \sim 30\,000$ to $100\,000$
- [[Multi-object spectroscopy MOS]] - slitlets, fibers, several spectra simultaneously across the field
- [[Integral-field spectroscopy IFU]] - datacube $(x, y, \lambda)$, lenslets / fibers / slicer, MUSE, KCWI
- [[Wavelength calibration]] - comparison lamps (HeAr, ThAr, NeAr), pixel-to-wavelength polynomial
- [[Flux calibration]] - spectrophotometric standard stars, sensitivity function, atmospheric extinction
- [[Spectrum reduction pipeline]] - bias, dark, flat, sky subtraction, optimal extraction, wavelength + flux calibration

## Block 2 - atomic spectroscopy fundamentals

the **language of spectra**: every line corresponds to a transition between two specific atomic states, labelled by quantum numbers, with a specific transition probability. this block is the QM minimum needed to read a spectrum.

- [[Quantum numbers and atomic states]] - $n, \ell, m_\ell, s$, $L = \sum \vec\ell$, $S = \sum \vec s$, $J = L + S$, total $LS$ and $J$
- [[Russell-Saunders LS coupling]] - vectorial sum of $\vec L$ and $\vec S$, valid for light atoms ($Z \lesssim 30$)
- [[jj coupling]] - heavier atoms, individual $\vec j_i = \vec\ell_i + \vec s_i$ couple
- [[Atomic term symbols]] - $n^{(2S+1)}L_J^{p}$ form: example $1\,^2\!S_{1/2}^e$ for H ground, parity $(-1)^{\sum\ell_i}$
- [[Hund's rules]] - ground state from highest $S$, then highest $L$, then $J = \lvert L-S\rvert$ if shell less than half-filled, $J = L+S$ otherwise
- [[Statistical weight g]] - $g = (2L+1)(2S+1)$ for an $LS$ term, $g = 2J+1$ for a sublevel, total state degeneracy
- [[Pauli principle and electron configurations]] - $1s^2 2s^2 2p^6 3s^1$ etc., shells and valence electrons
- [[Equivalent vs nonequivalent electrons]] - counting of allowed terms (e.g. $np^2$: $^3P, ^1D, ^1S$ from $15$ microstates)
- [[Selection rules]] - $\Delta\ell = \pm 1$ for the jumping electron, $\Delta L = 0, \pm 1$ (not $0\to 0$), $\Delta J = 0, \pm 1$ (not $0 \to 0$), $\Delta S = 0$ (LS coupling), parity must change. electric dipole only.
- [[Forbidden vs permitted vs semiforbidden transitions]] - E1 (permitted), M1 + E2 (forbidden, $\sim 10^5$ to $10^8$ times weaker)
- Energy level diagrams Grötrian - plot of energy vs term, lines = allowed transitions
- [[Rydberg-Ritz formula]] - $\Delta E = R_H(1/n^2 - 1/m^2)$, $R_H = 13.6$ eV
- [[Hydrogen spectral series]] - Lyman ($n = 1$, UV), Balmer ($n = 2$, optical), Paschen ($n = 3$, NIR), Brackett ($n = 4$, NIR)
- [[Helium energy levels]] - singlet ($S = 0$, parahelium) vs triplet ($S = 1$, orthohelium), $1s^1 2s^1$, $1s^1 2p^1$ etc.
- [[Sodium and alkalis]] - $3s^1$ ground, D-doublet at $5890, 5896$ Å from $3p \to 3s$
- [[Magnesium and alkali earths]] - ground $1\,^1\!S_0$, b-triplet λ5167, 5173, 5184 Å between $3s3p\,^3P^o_{0,1,2}$ (lower, 2.71 eV) and $3s4s\,^3S_1$ (upper, 5.11 eV)
- [[Calcium and CaII H+K]] - one valence electron, ground $3p^6 4s\;^2S_{1/2}$, K $3934$ Å ($^2P_{3/2}$), H $3968$ Å ($^2P_{1/2}$), red triplet λ8498, 8542, 8662 from $3d\,^2D$, very strong in cool stars

## Block 3 - population of energy levels

a spectral line has strength $\propto$ number of atoms in the lower level. so to predict a spectrum I need to know **how atoms distribute themselves across levels and ionisation stages**. this block is the statistical-mechanics input.

- [[Boltzmann equation in spectroscopy]] - $n_i/n_j = (g_i/g_j) e^{-(E_i - E_j)/k_BT}$, populations within an ion at given $T$
- [[Saha ionisation equation]] - $n_{i+1} n_e/n_i = (g_{i+1}/g_i)\,(2\pi m_e k_B T/h^2)^{3/2}\, e^{-\chi/k_BT}$, ratio of two adjacent ionisation stages
- [[Partition function]] - $Z = \sum g_i e^{-E_i/k_BT}$, full statistical weight at temperature $T$
- [[Population of excited levels]] - Boltzmann + Saha together give $n_{ij} =$ (state $j$ of ion $i$). function of $T$, $n_e$
- [[Hydrogen population vs T]] - H I lines maximised at $T \sim 10\,000$ K (A0 stars), Saha competes with Boltzmann
- [[Helium population vs T]] - He I and He II line strengths as $T$ thermometers in O and B stars
- [[Sodium population vs T]] - Na I D lines saturate at low $T$ (cool stars)
- [[Magnesium population vs T]] - Mg I b in cool stars, Mg II h+k in UV for hotter
- [[Calcium population vs T]] - Ca II K shows up at intermediate $T \sim 5000$ K
- [[Why the Sequence OBAFGKM]] - the line-strength patterns of these elements, plotted vs $T$, naturally generate the OBAFGKM ordering. this is the main result of Cecilia Payne's 1925 thesis.

## Block 4 - radiation transport

photons emitted somewhere in a hot gas are absorbed and re-emitted on their way out. the equation of **radiative transfer** describes this. this block sets up the formalism for **stellar atmospheres** specifically.

- [[Equation of radiative transfer]] - $dI_\nu/ds = -\kappa_\nu I_\nu + j_\nu$, absorption $\kappa$ and emission $j$
- [[Optical depth]] - $\tau_\nu = \int \kappa_\nu ds$, formal solution $I_\nu(\tau) = I_\nu(0) e^{-\tau} + \int_0^\tau S_\nu(\tau') e^{-(\tau - \tau')} d\tau'$
- [[Source function]] - $S_\nu \equiv j_\nu/\kappa_\nu$, in LTE $S_\nu = B_\nu(T)$
- [[Local thermodynamic equilibrium LTE]] - populations follow Boltzmann + Saha at the local $T$, valid where collisions dominate radiation
- [[Eddington-Barbier approximation]] - $I_\nu(0) \approx S_\nu(\tau = 1)$ for an emergent ray, the photon "sees" the layer at $\tau = 1$
- [[Limb darkening]] - at the limb of the Sun the line of sight crosses cooler outer layers, intensity drops
- [[Stellar atmosphere structure]] - photosphere, chromosphere, corona, $T(\tau)$ profile
- [[Continuum opacity sources]] - H$^-$ in cool stars, electron scattering in hot stars, bound-free absorption

## Block 5 - absorption lines

how an absorption line forms, what shape it has, and what physical conditions broaden it. this block is the diagnostic-by-line-shape framework.

- [[Absorption coefficient and oscillator strength]] - $\kappa_\nu = (\pi e^2/m_e c)\, n_l\, f_{lu}\, \phi(\nu)$, $f$ = oscillator strength
- [[Line profile function phi nu]] - normalised $\int \phi(\nu)\,d\nu = 1$, sets the line shape
- [[Equivalent width]] - $W_\lambda = \int (1 - F_\lambda/F_c)\,d\lambda$, integrated absorption depth, dimensions of Å
- [[Curve of growth]] - $W$ vs column density $N$: linear regime $W \propto N$, logarithmic saturation, square-root damping wings
- [[Natural broadening Lorentzian]] - finite lifetime $\Delta E \cdot \Delta t \sim \hbar$, gives Lorentzian profile $\phi(\nu) \propto \gamma/[(\nu - \nu_0)^2 + (\gamma/2)^2]$
- [[Thermal Doppler broadening]] - Maxwell-Boltzmann velocity gives Gaussian profile, $\Delta\nu/\nu_0 = v_{\rm th}/c = \sqrt{2k_BT/m}/c$
- [[Microturbulence]] - extra Gaussian broadening above pure thermal, on scales smaller than the line-forming region
- [[Macroturbulence]] - large-scale velocity field, broadens but preserves equivalent width
- [[Collisional pressure broadening]] - perturbations from neighbouring particles, Lorentzian, $\propto P$ or $n_e$
- [[Stark broadening]] - special case of pressure broadening from electric microfields, dominant for H lines in hot stellar atmospheres
- [[Rotational broadening]] - stellar rotation $v\sin i$ broadens lines into a semi-ellipse (more parabolic with limb darkening) with sharp edges at $\pm v\sin i$, FWHM $= \sqrt3\,\lambda v\sin i/c$
- [[Voigt profile]] - convolution of Lorentzian (natural + collisional) with Gaussian (thermal + turbulent), the standard line shape
- [[Damping wings]] - Lorentzian extension of Voigt at high column density, used to fit $\log gf$ from saturated lines

## Block 6 - emission lines

in low-density photoionised gas, the line emission comes from collisional excitation, recombination cascades, and forbidden de-excitations. this block is the framework for **HII regions, planetary nebulae, AGN narrow-line regions**.

- [[Collisional excitation rate]] - $q_{lu} = \int v\,\sigma(v)\,f(v)\,dv$, function of electron $T_e$
- [[Statistical equilibrium equations]] - population balance: collisions up, collisions down, radiative decay
- [[Two-level atom]] - toy problem: collisional excitation balanced by radiative + collisional de-excitation, defines the **critical density**
- [[Critical density]] - $n_c = A_{ul}/q_{ul}$, transition from collision-limited to radiation-limited regime. forbidden lines have low $n_c$ (see below)
- [[Optically thin recombination lines]] - Case A vs Case B, $H\alpha/H\beta = 2.86$ in Case B at $T = 10^4$ K
- [[Case A vs Case B recombination]] - Case A: optically thin to Lyman lines (escape), Case B: optically thick to Lyman, $n \to 1$ transitions trapped, only Balmer and higher series escape
- [[Recombination line emissivity]] - $j_\nu \propto n_e n_p \alpha_{\rm eff}(T)$, weak $T$ dependence
- [[Forbidden lines]] - magnetic-dipole or electric-quadrupole transitions, very low $A_{ul}$, no spontaneous decay in laboratory
- [[OIII forbidden lines]] - $[OIII]\,\lambda 4959, 5007, 4363$ Å, the workhorse $T_e$ diagnostic via line ratio
- [[SII forbidden lines]] - $[SII]\,\lambda 6716, 6731$ Å doublet, the workhorse $n_e$ diagnostic
- [[Forbidden line diagnostics]] - $T_e$ from $\lambda 4363/(\lambda 4959+5007)$, $n_e$ from $\lambda 6716/\lambda 6731$, the two-tier nebular thermometer/densitometer
- [[Dust extinction in nebulae]] - Balmer decrement $H\alpha/H\beta$ vs $2.86$ measures $A_V$ along the line of sight
- [[Dilution factor]] - at distance $r$ from the central star, the radiation field is diluted by $W = (R_\star/r)^2/4$, used in low-density regions

## Block 7 - continuum sources

emission and absorption of the continuum in stellar atmospheres and ionised gas. each mechanism has a distinct spectral signature.

- [[Recombination continuum]] - free electron + ion $\to$ atom + photon. emissivity $j_\nu \propto n_e n_i T_e^{-1/2}$ above the recombination edge $h\nu \ge \chi$
- [[Balmer continuum]] - recombination of H to $n = 2$, edge at $3646$ Å, dominant nebular UV continuum
- [[Free-free continuum]] - $\equiv$ thermal bremsstrahlung. $j_\nu \propto n_e n_i T_e^{-1/2}$ exponentially cut off at $h\nu \sim k_B T_e$. see [[Bremsstrahlung]]
- [[Synchrotron continuum]] - relativistic electrons in B-field, power-law spectrum $F_\nu \propto \nu^{-\alpha}$ with $\alpha \sim 0.5$ to $1$. see [[Synchroton]]
- [[Two-photon emission]] - H I 2$s$ $\to$ 1$s$ via $2\gamma$, gives a smooth UV continuum, important in nebular UV
- [[Thermal continuum from stellar photosphere]] - approximately Planck $B_\nu(T)$, modulated by H$^-$ opacity in cool stars

## Block 8 - ionisation equilibrium

balance of photoionisations and recombinations in a photoionised cloud. determines the ionisation state of every species.

- [[Photoionization rate]] - $\Gamma = \int_{\nu_0}^\infty (4\pi J_\nu/h\nu)\,\sigma_\nu\,d\nu$ where $\sigma_\nu$ is the bound-free cross section
- [[Collisional ionisation rate]] - $C \propto n_e\,T^{1/2}\,e^{-\chi/k_BT}$, important in collisionally ionised plasmas (corona, SNR shocks)
- [[Recombination rate]] - $\alpha_A(T) = \int v\sigma_{\rm rec}(v) f(v)\,dv$, sums over all final levels (Case A) or excludes ground (Case B)
- [[Photoionisation balance]] - $n_X^{i+1} n_e \alpha = n_X^i \Gamma + n_X^i n_e C$, solve for ion fraction
- [[Ionisation parameter U]] - $U = Q_{H,\rm ion}/(4\pi r^2 n_H c)$, dimensionless ratio of photons to atoms

## Block 9 - ionisation structure

once the ionisation balance per cell is known, the **spatial structure** of an ionised region follows. the canonical case is the Strömgren sphere.

- [[Stromgren sphere]] - sphere of fully ionised H around an O star, radius $R_S = (3 Q_{H,\rm ion}/(4\pi n_H^2 \alpha_B))^{1/3}$, sharp ionisation boundary (distinguish ionisation-bounded vs matter-bounded)
- Strömgren sphere derivation - equate ionising photons emitted by the star to recombinations integrated over the sphere
- [[Ionisation stratification]] - at fixed $r$, different species are ionised to different stages (HII inside, OII just outside, OIII deeper, etc.)
- [[H I regions]] - neutral H surrounding the HII bubble, with He I, dust, and weak emission lines
- [[Photodissociation regions PDRs]] - neutral but warm boundary layers, FUV-dominated, [CII] + CO emission
- [[Ionisation parameter and ionisation state]] - $U$ controls which ions dominate, high $U$ gives high ionisation (O III, Ne III), low $U$ gives O II, S II

## Block 10 - thermal equilibrium

what sets the **temperature** of an ionised gas? balance of heating (mainly photoelectric heating) and cooling (mainly forbidden-line emission).

- [[Heating rate in HII regions]] - $G \propto n_H \int \sigma_\nu (h\nu - \chi) (4\pi J_\nu / h\nu) d\nu$, from photoelectrons leaving energy in the gas
- [[Cooling rate in HII regions]] - $L \propto n_e n_X q_{lu}\,h\nu$, mainly from collisionally excited forbidden lines
- [[Equilibrium temperature]] - $G = L$ gives $T_e \sim 10^4$ K for typical HII regions, weakly dependent on density
- [[Cooling curve]] - $\Lambda(T) = L/n_e n_H$, has features at $\sim 10^4$ K (Ly$\alpha$), $\sim 10^5$ K (CIV, OVI), $\sim 10^7$ K (free-free)

## Block 11 - applications, real-world spectra

object-by-object catalogue of what their spectra look like and what each line tells you. this is the part of the course that turns a lecture into a working diagnostic toolkit.

- [[Stellar spectra and spectral classification]] - OBAFGKM (existing note), the line strengths from Block 3 produce this sequence
- [[History of stellar classification]] - Secchi 1860s, Draper 1890, Pickering, Cannon, Payne 1925 (the temperature interpretation), MKK 1943, MK 1953
- [[MK luminosity classes]] - I (supergiants) to V (dwarfs), based on line widths reflecting surface gravity (pressure broadening)
- [[Emission line stars]] - Be stars (rotationally broadened H emission), WR stars (broad He II + N or C emission), T Tauri (accretion + emission)
- [[Galactic novae spectroscopy]] - V2491 Cyg as example, broad blueshifted absorption + emission, evolution over months
- [[Symbiotic star spectroscopy]] - cool giant + hot accreting WD, both signatures simultaneously, e.g. CI Cyg
- [[Supernova spectroscopy]] - Type Ia (Si II $6355$ Å, no H), Ib (no H, He I), Ic (no H, no He), II (broad Balmer P-Cygni)
- [[H II region spectroscopy]] - strong Balmer + forbidden lines, faint continuum, weak metal absorption
- [[Planetary nebula spectroscopy]] - emission-line dominated, $[OIII]\,\lambda 5007$ very strong, central star may show Balmer absorption
- [[Supernova remnant spectroscopy]] - older SNR like Crab, M1: emission lines on faint continuum, [SII]/H$\alpha$ ratio diagnoses shock vs photoionisation
- [[Galaxy spectroscopy by type]] - elliptical (absorption-dominated, $4000$ Å break, Mg b, Na D, no emission), Sa (mixed), starburst (strong emission lines on blue continuum)
- [[AGN spectroscopy]] - Seyfert 1 (broad + narrow), Seyfert 2 (narrow only), LINER, BL Lac (featureless continuum), quasars (broad lines + featureless UV)
- [[BPT diagram]] - $[NII]/H\alpha$ vs $[OIII]/H\beta$ diagnostic separates star-forming galaxies from AGN

## Block 12 - diagnostic toolkit

quick-reference summary of what each line ratio tells you. this is the "exam answer" version of the course.

- [[Spectroscopic Te diagnostics]] - $[OIII]\,\lambda 4363/(\lambda 4959+5007)$, $[NII]\,\lambda 5755/(\lambda 6548+6584)$
- [[Spectroscopic ne diagnostics]] - $[SII]\,\lambda 6716/\lambda 6731$, $[OII]\,\lambda 3729/3726$
- [[BPT diagram]] - galaxy classification (above)
- [[Balmer decrement]] - dust extinction (existing note)
- [[Spectroscopic redshift from line shifts]] - $z = (\lambda_{\rm obs} - \lambda_0)/\lambda_0$, several emission lines for cross-check
- [[Stellar velocity from Doppler shift]] - $v_r = c(\lambda_{\rm obs} - \lambda_0)/\lambda_0$, radial velocity surveys, exoplanets via $v \sin i$
- [[Velocity dispersion from line width]] - $\sigma_v$ in elliptical galaxies and clusters via line broadening
- [[Stellar v sin i from line shape]] - rotational broadening profile, $v\sin i$ from line-fit codes (rotbroad, ULySS)
- [[Curve of growth abundance analysis]] - log $gf$ + EW + atmospheric model $\to$ chemical abundances

---

## Literature & Primary Sources

Canonical and modern arXiv astro-ph.SR/GA benchmark papers underlying the abundance-analysis and spectral-diagnostic techniques above.

- Asplund et al. (2009) - The Chemical Composition of the Sun - 3D RHD solar abundance redetermination, solar modeling problem *(paper note removed from vault)*
- [[Nissen_Gustafsson_2018_High_Precision_Stellar_Abundances\|Nissen & Gustafsson (2018) - High-Precision Stellar Abundances]] - differential line-by-line abundance methodology
- [[Maiolino_2024_JADES_Broad_Line_AGN_High_Redshift\|Maiolino et al. (2024) - JADES Infant Black Holes at 4 < z < 11]] - JWST/NIRSpec broad-H$\alpha$ virial black-hole masses at high redshift

## connections to other MOCs

- [[Observational_Astrophysics_MOC]] - the broadband / photometric counterpart. magnitudes count photons, spectroscopy *resolves* them.
- [[Fundamentals_Astrophysics_Cosmology_MOC]] - Block 2 (radiative mechanisms) and Block 5 (Saha + recombination) overlap with this course's atomic-physics blocks.
- [[Observational_Cosmology_MOC]] - Block 9 (galaxy classification, AGN, line surveys) overlaps with this course's Block 11.
- [[Lab_High-Energy_MOC]] - X-ray spectroscopy (CCD energy resolution, XRS, microcalorimeters) is a different waveband but the same concept.
- [[General_Relativity_MOC]] - only intersects via gravitational redshift (a small but real spectroscopic effect in white dwarfs and near black holes).

## the exam-answer drafts I have

- Figure by figure - every figure of Ciroi's notes, axes, shape, step-by-step physics, numbers, traps, and the zettels for each one (24 Nov 2026)
- Block by block - the course as a sequence of exam answers
- The full story and The complete companion - the narrative versions
- Master Derivations and Mathematical Rigor - the derivations

## see also

- Moc - vault root MOC
- [[Spectroscopy_course_intro]]
- Winter_2027_Exams_Master_Plan - exam Thu 17 Dec 2026 (confirmed), backup Tue 16 Feb 2027
- Figure by figure - exam guide to every figure of the notes
- [[Bremsstrahlung]]
- [[Synchroton]]
- [[Saha equation and recombination]] - the cosmological-recombination version
- [[Balmer decrement]]
- [[Stellar spectra and spectral classification]]
- [[Appendix D - Gratings and spectrographs]]

---

## Master Figure Index (154 images)

Every figure in `07_Images/Astronomical_Spectroscopy/`, embedded as a thumbnail, with the zettels that use it. Ciroi's material is `intro_spec.pdf` (37 slides) and `notes_28Jul2021.pdf` (119 pages) in `02_Literature/Lectures/Spectroscopy/`.

### Ciroi's notes, figures cropped with their captions

> Each of these 53 figures is explained step by step in Figure by figure, with its zettels.

| Figure | What it shows | Source | Used in |
|---|---|---|---|
| ![spec notes fig1-01 ground and low excited levels of](../assets/images/spec_notes_fig1-01_ground_and_low_excited_levels_of.png) | Figure 1.1 of Ciroi's notes: Ground and low excited levels of C I. Energy values are in cm$^{-1}$ | notes Fig. 1.1 | [[Atomic term symbols]], [[Equivalent vs nonequivalent electrons]] |
| ![spec notes fig1-02 ground and low excited levels of](../assets/images/spec_notes_fig1-02_ground_and_low_excited_levels_of.png) | Figure 1.2 of Ciroi's notes: Ground and low excited levels of N I. Energy values are in cm$^{-1}$ | notes Fig. 1.2 | [[Hund's rules]] |
| ![spec notes fig1-03 ground and low excited levels of](../assets/images/spec_notes_fig1-03_ground_and_low_excited_levels_of.png) | Figure 1.3 of Ciroi's notes: Ground and low excited levels of O I. Energy values are in cm$^{-1}$ | notes Fig. 1.3 | [[Hund's rules]] |
| ![spec notes fig2-01 boltzmann equation for hydrogen the curve](../assets/images/spec_notes_fig2-01_boltzmann_equation_for_hydrogen_the_curve.png) | Figure 2.1 of Ciroi's notes: Boltzmann equation for hydrogen. The curve shows the fraction of H atoms populated at level n = 2 with the respect to the | notes Fig. 2.1 | [[Boltzmann equation in spectroscopy]] |
| ![spec notes fig2-02 partition function of h i solid](../assets/images/spec_notes_fig2-02_partition_function_of_h_i_solid.png) | Figure 2.2 of Ciroi's notes: Partition function of H I (solid red) and Na I (dashed green) according to Irwin (1981). | notes Fig. 2.2 | [[Partition function]] |
| ![spec notes fig2-03 on the left the ratio between](../assets/images/spec_notes_fig2-03_on_the_left_the_ratio_between.png) | Figure 2.3 of Ciroi's notes: On the left the ratio between the number density of ionized H atoms and neutral H atoms. On the right the ratio between t | notes Fig. 2.3 | [[Saha ionisation equation]] |
| ![spec notes fig2-04 the number density of hydrogen atoms](../assets/images/spec_notes_fig2-04_the_number_density_of_hydrogen_atoms.png) | Figure 2.4 of Ciroi's notes: The number density of hydrogen atoms populated at level n = 2 over the total as a function of temperature (in K). | notes Fig. 2.4 | [[Hydrogen population vs T]], [[Population of excited levels]] |
| ![spec notes fig2-05 h line in different spectral types](../assets/images/spec_notes_fig2-05_h_line_in_different_spectral_types.png) | Figure 2.5 of Ciroi's notes: Hα line in different spectral types. The Y axis is in arbitrary units to make the comparison easier. | notes Fig. 2.5 | [[Hydrogen population vs T]] |
| ![spec notes fig2-06 the population of level 2 in](../assets/images/spec_notes_fig2-06_the_population_of_level_2_in.png) | Figure 2.6 of Ciroi's notes: The population of level 2 in He I and level 3 in He II over the total as a function of temperature. | notes Fig. 2.6 | [[Helium population vs T]] |
| ![spec notes fig2-07 helium lines in different spectral types](../assets/images/spec_notes_fig2-07_helium_lines_in_different_spectral_types.png) | Figure 2.7 of Ciroi's notes: Helium lines in different spectral types. The dashed vertical lines indicate the positions of He I λ4471, He II λ4686, an | notes Fig. 2.7 | [[Helium energy levels]], [[Helium population vs T]] |
| ![spec notes fig2-08 the sodium partition functions calculated by](../assets/images/spec_notes_fig2-08_the_sodium_partition_functions_calculated_by.png) | Figure 2.8 of Ciroi's notes: The sodium partition functions calculated by Irwin (1981). | notes Fig. 2.8 | [[Partition function]], [[Sodium population vs T]] |
| ![spec notes fig2-09 the population of the fundamental level](../assets/images/spec_notes_fig2-09_the_population_of_the_fundamental_level.png) | Figure 2.9 of Ciroi's notes: The population of the fundamental level in Na I. | notes Fig. 2.9 | [[Sodium population vs T]] |
| ![spec notes fig2-10 sodium doublet 5890 5896 in different](../assets/images/spec_notes_fig2-10_sodium_doublet_5890_5896_in_different.png) | Figure 2.10 of Ciroi's notes: Sodium doublet λλ5890,5896 in different spectral types. The dashed vertical lines indicate the positions of He I λ5876 a | notes Fig. 2.10 | [[Sodium population vs T]] |
| ![spec notes fig2-11 the magnesium partition functions calculated by](../assets/images/spec_notes_fig2-11_the_magnesium_partition_functions_calculated_by.png) | Figure 2.11 of Ciroi's notes: The magnesium partition functions calculated by Irwin (1981). | notes Fig. 2.11 | [[Magnesium population vs T]] |
| ![spec notes fig2-12 the population of the excited level](../assets/images/spec_notes_fig2-12_the_population_of_the_excited_level.png) | Figure 2.12 of Ciroi's notes: The population of the excited level $3\,^3P_{0,1,2}$ in Mg I. | notes Fig. 2.12 | [[Magnesium population vs T]] |
| ![spec notes fig2-13 magnesium triplet 5175 in different spectral](../assets/images/spec_notes_fig2-13_magnesium_triplet_5175_in_different_spectral.png) | Figure 2.13 of Ciroi's notes: Magnesium triplet λ5175 in different spectral types. The dashed vertical lines indicate the positions of the three lines | notes Fig. 2.13 | [[Magnesium and alkali earths]], [[Magnesium population vs T]] |
| ![spec notes fig2-14 the calcium partition functions calculated by](../assets/images/spec_notes_fig2-14_the_calcium_partition_functions_calculated_by.png) | Figure 2.14 of Ciroi's notes: The calcium partition functions calculated by Irwin (1981). | notes Fig. 2.14 | [[Calcium population vs T]] |
| ![spec notes fig2-15 the population of the fundamental and](../assets/images/spec_notes_fig2-15_the_population_of_the_fundamental_and.png) | Figure 2.15 of Ciroi's notes: The population of the fundamental and the first excited levels of Ca II. | notes Fig. 2.15 | [[Calcium population vs T]] |
| ![spec notes fig2-16 ca ii k and h lines](../assets/images/spec_notes_fig2-16_ca_ii_k_and_h_lines.png) | Figure 2.16 of Ciroi's notes: Ca II K and H lines in different spectral types. The dashed vertical lines indicate their positions. The Y axis is in ar | notes Fig. 2.16 | [[Calcium and CaII H+K]], [[Calcium population vs T]] |
| ![spec notes fig2-17 a comparison between a g star](../assets/images/spec_notes_fig2-17_a_comparison_between_a_g_star.png) | Figure 2.17 of Ciroi's notes: A comparison between a G star (red) and an A star (blue) in the region of CaT. | notes Fig. 2.17 | [[Calcium population vs T]] |
| ![spec notes fig3-01 a ux of radiation goes through](../assets/images/spec_notes_fig3-01_a_ux_of_radiation_goes_through.png) | Figure 3.1 of Ciroi's notes: A flux of radiation goes through a small portion of a surface. $\vec n$ is the normal to the surface, $\vec k$ is the dir | notes Fig. 3.1 | [[Equation of radiative transfer]] |
| ![spec notes fig3-02 a beam of energy ows within](../assets/images/spec_notes_fig3-02_a_beam_of_energy_ows_within.png) | Figure 3.2 of Ciroi's notes: A beam of energy flows within a cylindrical volume, where emission and absorption processes take place. | notes Fig. 3.2 | [[Equation of radiative transfer]] |
| ![spec notes fig3-03 two reference systems applied to describe](../assets/images/spec_notes_fig3-03_two_reference_systems_applied_to_describe.png) | Figure 3.3 of Ciroi's notes: Two reference systems applied to describe the emission/absorption processes within the gaseous cloud. | notes Fig. 3.3 | [[Optical depth]] |
| ![spec notes fig3-04 the same as in fig 3](../assets/images/spec_notes_fig3-04_the_same_as_in_fig_3.png) | Figure 3.4 of Ciroi's notes: The same as in Fig. 3.1, with the azimuthal angle ϕ in addition. | notes Fig. 3.4 | [[Eddington-Barbier approximation]], [[Limb darkening]] |
| ![spec notes fig4-01 absorption line he ii 5412 ic](../assets/images/spec_notes_fig4-01_absorption_line_he_ii_5412_ic.png) | Figure 4.1 of Ciroi's notes: Absorption line He II λ5412. | notes Fig. 4.1 | [[Absorption coefficient and oscillator strength]], [[Line profile function phi nu]] |
| ![spec notes fig4-02 this sketch shows how the ew](../assets/images/spec_notes_fig4-02_this_sketch_shows_how_the_ew.png) | Figure 4.2 of Ciroi's notes: This sketch shows how the EW is calculated. The area inside the absorption line is equal to the area of the rectangle. Th | notes Fig. 4.2 | [[Equivalent width]] |
| ![spec notes fig4-03 p and q are the poles](../assets/images/spec_notes_fig4-03_p_and_q_are_the_poles.png) | Figure 4.3 of Ciroi's notes: P and Q are the poles, AB is the stellar diameter, $R_\star$ is the stellar radius, CD is the diameter a parallel at lati | notes Fig. 4.3 | [[Rotational broadening]] |
| ![spec notes fig4-04 on the left the stellar disk](../assets/images/spec_notes_fig4-04_on_the_left_the_stellar_disk.png) | Figure 4.4 of Ciroi's notes: On the left: the stellar disk projected on the sky. On the right: the pole P view of the star. | notes Fig. 4.4 | [[Rotational broadening]], [[Stellar v sin i from line shape]] |
| ![spec notes fig5-01 an observer in p receives the](../assets/images/spec_notes_fig5-01_an_observer_in_p_receives_the.png) | Figure 5.1 of Ciroi's notes: An observer in P receives the radiation from the star. | notes Fig. 5.1 | [[Dilution factor]], [[Two-level atom]] |
| ![spec notes fig5-02 figure 3 from prozesky smits 2018](../assets/images/spec_notes_fig5-02_figure_3_from_prozesky_smits_2018.png) | Figure 5.2 of Ciroi's notes: Figure 3 from Prozesky & Smits (2018). The departure coefficient $b_n$ is calculated for different temperatures and assum | notes Fig. 5.2 | [[Case A vs Case B recombination]], [[Optically thin recombination lines]] |
| ![spec notes fig5-03 the cardelli et al 1989 extinction](../assets/images/spec_notes_fig5-03_the_cardelli_et_al_1989_extinction.png) | Figure 5.3 of Ciroi's notes: The Cardelli et al. (1989) extinction law in the visible wavelength domain. | notes Fig. 5.3 | [[Dust extinction in nebulae]] |
| ![spec notes fig5-04 in black the spectrum of an](../assets/images/spec_notes_fig5-04_in_black_the_spectrum_of_an.png) | Figure 5.4 of Ciroi's notes: In black the spectrum of an A0 star, in red the same spectrum reddened by A(V) = 1 mag. | notes Fig. 5.4 | [[Dust extinction in nebulae]] |
| ![spec notes fig5-05 scheme of a 3 level atom](../assets/images/spec_notes_fig5-05_scheme_of_a_3_level_atom.png) | Figure 5.5 of Ciroi's notes: Scheme of a 3–level atom: electrons at level 3 decay to level 2 and 1, electrons at level 2 decay to level 1. | notes Fig. 5.5 | [[Forbidden lines]], [[Statistical equilibrium equations]] |
| ![spec notes fig5-06 the grotrian diagram of o iii](../assets/images/spec_notes_fig5-06_the_grotrian_diagram_of_o_iii.png) | Figure 5.6 of Ciroi's notes: The Grotrian diagram of [O III]λ2321, λ4363, λ4959, λ5007. | notes Fig. 5.6 | [[Forbidden lines]], [[Forbidden vs permitted vs semiforbidden transitions]], [[OIII forbidden lines]] |
| ![spec notes fig5-07 the temperature can be estimated from](../assets/images/spec_notes_fig5-07_the_temperature_can_be_estimated_from.png) | Figure 5.7 of Ciroi's notes: The temperature can be estimated from the [O III] lines ratio. This curve was calculated with the IRAF task TEMDEN by ass | notes Fig. 5.7 | [[Forbidden line diagnostics]], [[OIII forbidden lines]], [[Spectroscopic Te diagnostics]] |
| ![spec notes fig5-08 scheme of a 3 level atom](../assets/images/spec_notes_fig5-08_scheme_of_a_3_level_atom.png) | Figure 5.8 of Ciroi's notes: Scheme of a 3–level atom: electrons at level 2 and 3 decay to level 1. | notes Fig. 5.8 | [[SII forbidden lines]] |
| ![spec notes fig5-09 the grotrian diagram of s ii](../assets/images/spec_notes_fig5-09_the_grotrian_diagram_of_s_ii.png) | Figure 5.9 of Ciroi's notes: The Grotrian diagram of S II. The indicated transitions are forbidden because they take place between terms that are all  | notes Fig. 5.9 | [[SII forbidden lines]] |
| ![spec notes fig5-10 more precise calculations made with the](../assets/images/spec_notes_fig5-10_more_precise_calculations_made_with_the.png) | Figure 5.10 of Ciroi's notes: More precise calculations made with the IRAF task TEMDEN show slightly different limits of the [S II] emission line rati | notes Fig. 5.10 | [[Critical density]], [[Forbidden line diagnostics]], [[SII forbidden lines]], [[Spectroscopic ne diagnostics]] |
| ![spec notes fig6-01 the recombination continumm for the three](../assets/images/spec_notes_fig6-01_the_recombination_continumm_for_the_three.png) | Figure 6.1 of Ciroi's notes: The recombination continuum for the three sequences of the hydrogen atom. A temperature $T_e = 10^4$ K is assumed. | notes Fig. 6.1 | [[Balmer continuum]], [[Recombination continuum]] |
| ![spec notes fig6-02 the ratio between the exponential term](../assets/images/spec_notes_fig6-02_the_ratio_between_the_exponential_term.png) | Figure 6.2 of Ciroi's notes: The ratio between the exponential term and the square root of temperature for $\nu = 10^{15}$ Hz (visible/UV domain). | notes Fig. 6.2 | [[Free-free continuum]] |
| ![spec notes fig6-03 the comparison between the gaunt formula](../assets/images/spec_notes_fig6-03_the_comparison_between_the_gaunt_formula.png) | Figure 6.3 of Ciroi's notes: The comparison between the Gaunt formula for radio wavelengths and its approximation in case of $T_e \approx 10^4$ K. | notes Fig. 6.3 | [[Free-free continuum]] |
| ![spec notes fig6-04 the radio thermal continuum for a](../assets/images/spec_notes_fig6-04_the_radio_thermal_continuum_for_a.png) | Figure 6.4 of Ciroi's notes: The radio-thermal continuum for a nebula with thickness ℓ= 1 pc. Increasing values of density correspond to increasing va | notes Fig. 6.4 | [[Free-free continuum]] |
| ![spec notes fig6-05 the modified bessel function of the](../assets/images/spec_notes_fig6-05_the_modified_bessel_function_of_the.png) | Figure 6.5 of Ciroi's notes: The modified Bessel function of the second kind calculated and fitted by Fouka & Ouichaoui (2013, their Fig.1). | notes Fig. 6.5 | [[Synchrotron continuum]] |
| ![spec notes fig6-06 the synchrotron function calculated and fitted](../assets/images/spec_notes_fig6-06_the_synchrotron_function_calculated_and_fitted.png) | Figure 6.6 of Ciroi's notes: The synchrotron function calculated and fitted by Fouka & Ouichaoui (2013, their Fig.5) and plotted in logarithmic scale. | notes Fig. 6.6 | [[Synchrotron continuum]] |
| ![spec notes fig7-01 the f e function for different](../assets/images/spec_notes_fig7-01_the_f_e_function_for_different.png) | Figure 7.1 of Ciroi's notes: The f(E) function for different electron temperatures. The dashed line shows the lower ionization energy limit for hydrog | notes Fig. 7.1 | [[Collisional ionisation rate]] |
| ![spec notes fig7-02 the j function data have been](../assets/images/spec_notes_fig7-02_the_j_function_data_have_been.png) | Figure 7.2 of Ciroi's notes: The φj function. Data have been taken from Spitzer (2004, Table 5.2). | notes Fig. 7.2 | [[Recombination rate]] |
| ![spec notes fig8-01 the ionization degree as a function](../assets/images/spec_notes_fig8-01_the_ionization_degree_as_a_function.png) | Figure 8.1 of Ciroi's notes: The ionization degree as a function of the distance from the ionizing source in pc units. The red solid line corresponds  | notes Fig. 8.1 | [[Photoionisation balance]] |
| ![spec notes fig8-02 black body spectrum of increasing temperatures](../assets/images/spec_notes_fig8-02_black_body_spectrum_of_increasing_temperatures.png) | Figure 8.2 of Ciroi's notes: Black-body spectrum of increasing temperatures. The dashed lines indicate the hydrogen ionization potential (13.6 eV) and | notes Fig. 8.2 | [[Thermal continuum from stellar photosphere]] |
| ![spec notes fig8-03 this plot taken from osterbrock ferland](../assets/images/spec_notes_fig8-03_this_plot_taken_from_osterbrock_ferland.png) | Figure 8.3 of Ciroi's notes: This plot, taken from Osterbrock & Ferland (2006, Fig. 2.2), shows the photoionization cross-sections of H$^0$, He$^0$ an | notes Fig. 8.3 | [[Ionisation parameter and ionisation state]], [[Ionisation stratification]] |
| ![spec notes fig8-04 the ionization degree as a function](../assets/images/spec_notes_fig8-04_the_ionization_degree_as_a_function.png) | Figure 8.4 of Ciroi's notes: The ionization degree as a function of the distance in pc units. The ionizing source is a black-body of 30000 K and a rad | notes Fig. 8.4 | [[Ionisation stratification]] |
| ![spec notes fig8-05 the ionization degree as a function](../assets/images/spec_notes_fig8-05_the_ionization_degree_as_a_function.png) | Figure 8.5 of Ciroi's notes: The ionization degree as a function of the distance in pc units. The ionizing source is a black-body of 47000 K and a rad | notes Fig. 8.5 | [[Ionisation stratification]] |
| ![spec notes fig8-06 the ionization degree as a function](../assets/images/spec_notes_fig8-06_the_ionization_degree_as_a_function.png) | Figure 8.6 of Ciroi's notes: The ionization degree as a function of the distance in pc units. The ionizing source is a black-body of 120000 K and a ra | notes Fig. 8.6 | [[Ionisation stratification]] |
| ![spec notes fig9-01 thermal balance between the main heating](../assets/images/spec_notes_fig9-01_thermal_balance_between_the_main_heating.png) | Figure 9.1 of Ciroi's notes: Thermal balance between the main heating and cooling mechanisms working in a H II region. The equilibrium temperatures co | notes Fig. 9.1 | [[Cooling rate in HII regions]], [[Equilibrium temperature]], [[Heating rate in HII regions]] |

### Ciroi's slides, Introduction to Astronomical Spectroscopy

| Figure | What it shows | Source | Used in |
|---|---|---|---|
| ![spec slide02 b i a0 2 sin](../assets/images/spec_slide02_b_i_a0_2_sin.png) | Single slit diffraction, Ciroi's slides | slide 2 | [[Single slit diffraction]] |
| ![spec slide03 d i a0 2 sin](../assets/images/spec_slide03_d_i_a0_2_sin.png) | N slits interference, Ciroi's slides | slide 3 | [[N-slit interference and gratings]] |
| ![spec slide04 n slit pattern](../assets/images/spec_slide04_n_slit_pattern.png) | Intensity pattern of a grating, Ciroi's slides | slide 4 | [[N-slit interference and gratings]] |
| ![spec slide05 d 3b n 25 spectral](../assets/images/spec_slide05_d_3b_n_25_spectral.png) | The spectrum in orders, one line, Ciroi's slides | slide 5 | [[N-slit interference and gratings]] |
| ![spec slide06 d sin m m 0](../assets/images/spec_slide06_d_sin_m_m_0.png) | Orders m = 0, 1, 2 for one line, Ciroi's slides | slide 6 | [[Grating equation]] |
| ![spec slide08 4400 5500 6500 4400 5500](../assets/images/spec_slide08_4400_5500_6500_4400_5500.png) | Orders for three wavelengths, overlap, Ciroi's slides | slide 8 | [[Grating equation]] |
| ![spec slide09 grating orders](../assets/images/spec_slide09_grating_orders.png) | Grating orders -2 to +2, Ciroi's slides | slide 9 | [[Grating equation]] |
| ![spec slide10 density of grating lines inclination](../assets/images/spec_slide10_density_of_grating_lines_inclination.png) | Grating equation, groove density and incidence angle, Ciroi's slides | slide 10 | [[Appendix D - Gratings and spectrographs]], [[Grating equation]] |
| ![spec slide11 boller chivens spectrograph t120 asiago](../assets/images/spec_slide11_boller_chivens_spectrograph_t120_asiago.png) | Boller & Chivens spectrograph of the Asiago T120, Ciroi's slides | slide 11 | [[Spectrograph design]] |
| ![spec slide12 cos m x cos m](../assets/images/spec_slide12_cos_m_x_cos_m.png) | Dispersion and resolution, Ciroi's slides | slide 12 | [[Dispersion and spectral resolution]] |
| ![spec slide13 x 0 03 a px](../assets/images/spec_slide13_x_0_03_a_px.png) | Low against high dispersion, 0.03 and 2.3 Å/px, Ciroi's slides | slide 13 | [[Dispersion and spectral resolution]] |
| ![spec slide14 x 0 03 a px](../assets/images/spec_slide14_x_0_03_a_px.png) | Low against high dispersion, R = 15000 and 850, Ciroi's slides | slide 14 | [[Dispersion and spectral resolution]] |
| ![spec slide15 grating blazed](../assets/images/spec_slide15_grating_blazed.png) | Blazed grating, Ciroi's slides | slide 15 | [[Appendix D - Gratings and spectrographs]], [[Blazed gratings]] |
| ![spec slide16 longslit spectroscopy](../assets/images/spec_slide16_longslit_spectroscopy.png) | Longslit spectroscopy, Ciroi's slides | slide 16 | [[Spectrograph types]], [[Spectrum reduction pipeline]], [[Wavelength calibration]] |
| ![spec slide17 echelle spectroscopy](../assets/images/spec_slide17_echelle_spectroscopy.png) | Echelle spectroscopy, Ciroi's slides | slide 17 | [[Echelle spectroscopy]], [[Spectrograph types]] |
| ![spec slide18 multiobject spectroscopy](../assets/images/spec_slide18_multiobject_spectroscopy.png) | Multiobject spectroscopy, Ciroi's slides | slide 18 | [[Multi-object spectroscopy MOS]], [[Spectrograph types]] |
| ![spec slide19 integral field spectroscopy](../assets/images/spec_slide19_integral_field_spectroscopy.png) | Integral-field spectroscopy, Ciroi's slides | slide 19 | [[Integral-field spectroscopy IFU]], [[Spectrograph types]] |
| ![spec slide20 stellar spectra n m e](../assets/images/spec_slide20_stellar_spectra_n_m_e.png) | Stellar spectra, absorption from level n to m, Na I lines, Ciroi's slides | slide 20 | [[Selection rules]], [[Sodium and alkalis]], [[Spectroscopy_course_intro]] |
| ![spec slide21 25000 50000 k 9000 10000](../assets/images/spec_slide21_25000_50000_k_9000_10000.png) | Spectra from 25000 to 3000 K, Ciroi's slides | slide 21 | [[Spectroscopy_course_intro]], [[Why the Sequence OBAFGKM]] |
| ![spec slide22 stellar classification padre angelo secchi](../assets/images/spec_slide22_stellar_classification_padre_angelo_secchi.png) | Secchi's classes, Ciroi's slides | slide 22 | [[History of stellar classification]] |
| ![spec slide23 henry draper 1837 1882 edward](../assets/images/spec_slide23_henry_draper_1837_1882_edward.png) | Draper and Pickering, Harvard 1899, Ciroi's slides | slide 23 | [[History of stellar classification]] |
| ![spec slide24 1890 draper catalogue of stellar](../assets/images/spec_slide24_1890_draper_catalogue_of_stellar.png) | Draper Catalogue 1890 and Fleming's classes, Ciroi's slides | slide 24 | [[History of stellar classification]] |
| ![spec slide25 annie jump cannon 1863 1941](../assets/images/spec_slide25_annie_jump_cannon_1863_1941.png) | Annie Jump Cannon, Ciroi's slides | slide 25 | [[History of stellar classification]] |
| ![spec slide26 harvard spectral sequence](../assets/images/spec_slide26_harvard_spectral_sequence.png) | The Harvard spectral sequence, Ciroi's slides | slide 26 | [[Why the Sequence OBAFGKM]] |
| ![spec slide27 cecilia payne gaposchkin 1900 1979](../assets/images/spec_slide27_cecilia_payne_gaposchkin_1900_1979.png) | Cecilia Payne-Gaposchkin, Ciroi's slides | slide 27 | [[History of stellar classification]] |
| ![spec slide28 yerkes observatory staff 1938 philip](../assets/images/spec_slide28_yerkes_observatory_staff_1938_philip.png) | Yerkes, Morgan, Keenan and Kellman (MK system), Ciroi's slides | slide 28 | [[History of stellar classification]], [[MK luminosity classes]] |
| ![spec slide29 emission line stars example of](../assets/images/spec_slide29_emission_line_stars_example_of.png) | Emission line stars, a Be star, Ciroi's slides | slide 29 | [[Emission line stars]] |
| ![spec slide30 example of galactic nova v2491](../assets/images/spec_slide30_example_of_galactic_nova_v2491.png) | Galactic nova V2491 Cyg, Ciroi's slides | slide 30 | [[Galactic novae spectroscopy]] |
| ![spec slide31 example of symbiotic star ci](../assets/images/spec_slide31_example_of_symbiotic_star_ci.png) | Symbiotic star CI Cyg, Ciroi's slides | slide 31 | [[Symbiotic star spectroscopy]] |
| ![spec slide32 examples of supernovae spectra](../assets/images/spec_slide32_examples_of_supernovae_spectra.png) | Supernova spectra, Ciroi's slides | slide 32 | [[Supernova spectroscopy]] |
| ![spec slide33 example of planetary nebula m57](../assets/images/spec_slide33_example_of_planetary_nebula_m57.png) | Planetary nebula M57 and H II regions, Ciroi's slides | slide 33 | [[H II region spectroscopy]], [[Planetary nebula spectroscopy]] |
| ![spec slide34 example of supernova remnant m1](../assets/images/spec_slide34_example_of_supernova_remnant_m1.png) | Supernova remnant M1, Ciroi's slides | slide 34 | [[Supernova remnant spectroscopy]] |
| ![spec slide35 galaxies example of elliptical galaxy](../assets/images/spec_slide35_galaxies_example_of_elliptical_galaxy.png) | Elliptical and Sa galaxies, Ciroi's slides | slide 35 | [[Galaxy spectroscopy by type]] |
| ![spec slide36 example of starburst galaxy](../assets/images/spec_slide36_example_of_starburst_galaxy.png) | Starburst galaxy, Ciroi's slides | slide 36 | [[Galaxy spectroscopy by type]] |
| ![spec slide37 examples of agn](../assets/images/spec_slide37_examples_of_agn.png) | AGN spectra, Ciroi's slides | slide 37 | [[AGN spectroscopy]] |

### Wikimedia Commons, credited in each zettel

| Figure | What it shows | Source | Used in |
|---|---|---|---|
| ![wiki 2012 Transit of Venus from SF](../assets/images/wiki_2012_Transit_of_Venus_from_SF.png) | Wikipedia, [Limb darkening](https://en.wikipedia.org/wiki/Limb_darkening). [2012 Transit of Venus from SF.jpg](https://commons.wikimedia.org/wiki/File | Wikimedia Commons | [[Limb darkening]] |
| ![wiki Achernar](../assets/images/wiki_Achernar.png) | Wikipedia, [Be star](https://en.wikipedia.org/wiki/Be_star). [Achernar.svg](https://commons.wikimedia.org/wiki/File:Achernar.svg), Fred the Oyster iTh | Wikimedia Commons | [[Emission line stars]], [[Stellar v sin i from line shape]] |
| ![wiki Artist s Illustration of Extragalactic Recurrent Nova noirla](../assets/images/wiki_Artist_s_Illustration_of_Extragalactic_Recurrent_Nova_noirla.png) | Wikipedia, [Nova](https://en.wikipedia.org/wiki/Nova). [Artist’s Illustration of Extragalactic Recurrent Nova (noirlab2509a).jpg](https://commons.wiki | Wikimedia Commons | [[Galactic novae spectroscopy]] |
| ![wiki Artists Impression of R Aquarii A Symbiotic Star](../assets/images/wiki_Artists_Impression_of_R_Aquarii_A_Symbiotic_Star.png) | Wikipedia, [Symbiotic binary](https://en.wikipedia.org/wiki/Symbiotic_binary). [Artists Impression of R Aquarii, A Symbiotic Star.jpg](https://commons | Wikimedia Commons | [[Symbiotic star spectroscopy]] |
| ![wiki Atomic orbitals n123 m eigenstates](../assets/images/wiki_Atomic_orbitals_n123_m_eigenstates.png) | Wikipedia, [Quantum number](https://en.wikipedia.org/wiki/Quantum_number). [Atomic orbitals n123 m-eigenstates.png](https://commons.wikimedia.org/wiki | Wikimedia Commons | [[Quantum numbers and atomic states]] |
| ![wiki Black body](../assets/images/wiki_Black_body.png) | [Black body.svg](https://commons.wikimedia.org/wiki/File:Black_body.svg), Darth Kule, Public domain, via Wikimedia Commons. | Wikimedia Commons | [[Source function]] |
| ![wiki Blazed grating](../assets/images/wiki_Blazed_grating.png) | [Blazed grating.svg](https://commons.wikimedia.org/wiki/File:Blazed_grating.svg), User:Patrick87, Public domain, via Wikimedia Commons. | Wikimedia Commons | [[Blazed gratings]] |
| ![wiki Bohr atom model](../assets/images/wiki_Bohr_atom_model.png) | [Bohr atom model.svg](https://commons.wikimedia.org/wiki/File:Bohr_atom_model.svg), JabberWok at English Wikipedia, CC BY-SA 3.0, via Wikimedia Common | Wikimedia Commons | [[Rydberg-Ritz formula]] |
| ![wiki Boltzmann distribution graph](../assets/images/wiki_Boltzmann_distribution_graph.png) | Wikipedia, [Boltzmann distribution](https://en.wikipedia.org/wiki/Boltzmann_distribution). [Boltzmann distribution graph.svg](https://commons.wikimedi | Wikimedia Commons | [[Population of excited levels]] |
| ![wiki Bremsstrahlung](../assets/images/wiki_Bremsstrahlung.png) | Wikipedia, [Bremsstrahlung](https://en.wikipedia.org/wiki/Bremsstrahlung). [Bremsstrahlung.svg](https://commons.wikimedia.org/wiki/File:Bremsstrahlung | Wikimedia Commons | [[Free-free continuum]] |
| ![wiki Crab Nebula](../assets/images/wiki_Crab_Nebula.png) | Wikipedia, [Supernova remnant](https://en.wikipedia.org/wiki/Supernova_remnant). [Crab Nebula.jpg](https://commons.wikimedia.org/wiki/File:Crab_Nebula | Wikimedia Commons | [[Supernova remnant spectroscopy]] |
| ![wiki Curve of growth](../assets/images/wiki_Curve_of_growth.png) | Wikipedia, [Curve of growth](https://en.wikipedia.org/wiki/Curve_of_growth). [Curve of growth.svg](https://commons.wikimedia.org/wiki/File:Curve_of_gr | Wikimedia Commons | [[Curve of growth]] |
| ![wiki Definition of equivalent width](../assets/images/wiki_Definition_of_equivalent_width.png) | Wikipedia, [Equivalent width](https://en.wikipedia.org/wiki/Equivalent_width). [Definition of equivalent width.svg](https://commons.wikimedia.org/wiki | Wikimedia Commons | [[Equivalent width]] |
| ![wiki Degenerate energy levels](../assets/images/wiki_Degenerate_energy_levels.png) | Wikipedia, [Degenerate energy levels](https://en.wikipedia.org/wiki/Degenerate_energy_levels). [Degenerate energy levels.svg](https://commons.wikimedi | Wikimedia Commons | [[Statistical weight g]] |
| ![wiki Diffraction grating](../assets/images/wiki_Diffraction_grating.png) | Wikipedia, [Diffraction grating](https://en.wikipedia.org/wiki/Diffraction_grating). [Diffraction grating.jpg](https://commons.wikimedia.org/wiki/File | Wikimedia Commons | [[N-slit interference and gratings]] |
| ![wiki Doppler Broadening Example](../assets/images/wiki_Doppler_Broadening_Example.png) | Wikipedia, [Doppler broadening](https://en.wikipedia.org/wiki/Doppler_broadening). [Doppler Broadening Example.png](https://commons.wikimedia.org/wiki | Wikimedia Commons | [[Thermal Doppler broadening]] |
| ![wiki Echelle Principle](../assets/images/wiki_Echelle_Principle.png) | Wikipedia, [Echelle grating](https://en.wikipedia.org/wiki/Echelle_grating). [Echelle Principle.svg](https://commons.wikimedia.org/wiki/File:Echelle_P | Wikimedia Commons | [[Echelle spectroscopy]] |
| ![wiki Electron Ionization](../assets/images/wiki_Electron_Ionization.png) | Wikipedia, [Electron ionization](https://en.wikipedia.org/wiki/Electron_ionization). [Electron Ionization.svg](https://commons.wikimedia.org/wiki/File | Wikimedia Commons | [[Collisional ionisation rate]] |
| ![wiki Electron orbitals](../assets/images/wiki_Electron_orbitals.png) | [Electron orbitals.svg](https://commons.wikimedia.org/wiki/File:Electron_orbitals.svg), Patricia.fidi, Public domain, via Wikimedia Commons. | Wikimedia Commons | [[Pauli principle and electron configurations]] |
| ![wiki Emission spectrum H](../assets/images/wiki_Emission_spectrum_H.png) | [Emission spectrum-H.svg](https://commons.wikimedia.org/wiki/File:Emission_spectrum-H.svg), Merikanto, Adrignola, CC0, via Wikimedia Commons. | Wikimedia Commons | [[Optically thin recombination lines]] |
| ![wiki Fraunhofer lines](../assets/images/wiki_Fraunhofer_lines.png) | [Fraunhofer lines.svg](https://commons.wikimedia.org/wiki/File:Fraunhofer_lines.svg), Fraunhofer_lines.jpg: nl:Gebruiker:MaureenV Spectrum-sRGB.svg: P | Wikimedia Commons | [[Absorption coefficient and oscillator strength]], [[Magnesium and alkali earths]], [[Sodium and alkalis]] |
| ![wiki HR diag no text 2](../assets/images/wiki_HR_diag_no_text_2.png) | Wikipedia, [Stellar classification](https://en.wikipedia.org/wiki/Stellar_classification). [HR-diag-no-text-2.svg](https://commons.wikimedia.org/wiki/ | Wikimedia Commons | [[Why the Sequence OBAFGKM]] |
| ![wiki Highest resolution photo of Sun NSF as of January 20 2020](../assets/images/wiki_Highest_resolution_photo_of_Sun_NSF_as_of_January_20_2020.png) | Wikipedia, [Photosphere](https://en.wikipedia.org/wiki/Photosphere). [Highest resolution photo of Sun (NSF) as of January 20, 2020.jpg](https://common | Wikimedia Commons | [[Thermal continuum from stellar photosphere]] |
| ![wiki Hydrogen spectrum](../assets/images/wiki_Hydrogen_spectrum.png) | Wikipedia, [Hydrogen spectral series](https://en.wikipedia.org/wiki/Hydrogen_spectral_series). [Hydrogen spectrum.svg](https://commons.wikimedia.org/w | Wikimedia Commons | [[Hydrogen spectral series]] |
| ![wiki Hydrogen transitions](../assets/images/wiki_Hydrogen_transitions.png) | [Hydrogen transitions.svg](https://commons.wikimedia.org/wiki/File:Hydrogen_transitions.svg), A_hidrogen_szinkepei.jpg: User:Szdori derivative work: O | Wikimedia Commons | [[Rydberg-Ritz formula]] |
| ![wiki Inverse square law](../assets/images/wiki_Inverse_square_law.png) | Wikipedia, [Inverse-square law](https://en.wikipedia.org/wiki/Inverse-square_law). [Inverse square law.svg](https://commons.wikimedia.org/wiki/File:In | Wikimedia Commons | [[Dilution factor]] |
| ![wiki LS coupling](../assets/images/wiki_LS_coupling.png) | [LS coupling.svg](https://commons.wikimedia.org/wiki/File:LS_coupling.svg), Maschen, Public domain, via Wikimedia Commons. | Wikimedia Commons | [[Russell-Saunders LS coupling]] |
| ![wiki NASA Icarus BlueSuperGiantSpectrum Hubble 20180402](../assets/images/wiki_NASA_Icarus_BlueSuperGiantSpectrum_Hubble_20180402.png) | Wikipedia, [Balmer jump](https://en.wikipedia.org/wiki/Balmer_jump). [NASA-Icarus-BlueSuperGiantSpectrum-Hubble-20180402.png](https://commons.wikimedi | Wikimedia Commons | [[Balmer continuum]] |
| ![wiki Nursery of New Stars GPN 2000 000972](../assets/images/wiki_Nursery_of_New_Stars_GPN_2000_000972.png) | Wikipedia, [H II region](https://en.wikipedia.org/wiki/H_II_region). [Nursery of New Stars - GPN-2000-000972.jpg](https://commons.wikimedia.org/wiki/F | Wikimedia Commons | [[Heating rate in HII regions]] |
| ![wiki Planetary nebulae with annotated information](../assets/images/wiki_Planetary_nebulae_with_annotated_information.png) | Wikipedia, [Planetary nebula](https://en.wikipedia.org/wiki/Planetary_nebula). [Planetary nebulae with annotated information.jpg](https://commons.wiki | Wikimedia Commons | [[Planetary nebula spectroscopy]] |
| ![wiki Principle of Integral Field Spectroscopy](../assets/images/wiki_Principle_of_Integral_Field_Spectroscopy.png) | Wikipedia, [Integral field spectrograph](https://en.wikipedia.org/wiki/Integral_field_spectrograph). [Principle of Integral Field Spectroscopy.jpg](ht | Wikimedia Commons | [[Integral-field spectroscopy IFU]] |
| ![wiki Radialgeschwindigkeit](../assets/images/wiki_Radialgeschwindigkeit.png) | Wikipedia, [Radial velocity](https://en.wikipedia.org/wiki/Radial_velocity). [Radialgeschwindigkeit.gif](https://commons.wikimedia.org/wiki/File:Radia | Wikimedia Commons | [[Stellar velocity from Doppler shift]] |
| ![wiki Redshift](../assets/images/wiki_Redshift.png) | Wikipedia, [Redshift](https://en.wikipedia.org/wiki/Redshift). [Redshift.svg](https://commons.wikimedia.org/wiki/File:Redshift.svg), Georg Wiora (Dr.  | Wikimedia Commons | [[Spectroscopic redshift from line shifts]] |
| ![wiki Rosette nebula Lanoue](../assets/images/wiki_Rosette_nebula_Lanoue.png) | Wikipedia, [Strömgren sphere](https://en.wikipedia.org/wiki/Str%C3%B6mgren_sphere). [Rosette nebula Lanoue.png](https://commons.wikimedia.org/wiki/Fil | Wikimedia Commons | [[Ionisation stratification]] |
| ![wiki SN1994D](../assets/images/wiki_SN1994D.png) | Wikipedia, [Supernova](https://en.wikipedia.org/wiki/Supernova). [SN1994D.jpg](https://commons.wikimedia.org/wiki/File:SN1994D.jpg), NASA/ESA, The Hub | Wikimedia Commons | [[Supernova spectroscopy]] |
| ![wiki STScI 01F686BHJ60D8GR8VVRMA21V8J](../assets/images/wiki_STScI_01F686BHJ60D8GR8VVRMA21V8J.png) | Wikipedia, [Photodissociation region](https://en.wikipedia.org/wiki/Photodissociation_region). [STScI-01F686BHJ60D8GR8VVRMA21V8J.png](https://commons. | Wikimedia Commons | [[Photodissociation regions PDRs]] |
| ![wiki Single slit diffraction graph](../assets/images/wiki_Single_slit_diffraction_graph.png) | [Single-slit-diffraction-graph.svg](https://commons.wikimedia.org/wiki/File:Single-slit-diffraction-graph.svg), Nmurdoch, Public domain, via Wikimedia | Wikimedia Commons | [[Single slit diffraction]] |
| ![wiki Solar eclipse 1999 4](../assets/images/wiki_Solar_eclipse_1999_4.png) | Wikipedia, [Stellar atmosphere](https://en.wikipedia.org/wiki/Stellar_atmosphere). [Solar eclipse 1999 4.jpg](https://commons.wikimedia.org/wiki/File: | Wikimedia Commons | [[Stellar atmosphere structure]] |
| ![wiki Solar spectrum en](../assets/images/wiki_Solar_spectrum_en.png) | [Solar spectrum en.svg](https://commons.wikimedia.org/wiki/File:Solar_spectrum_en.svg), Robert A. Rohde, CC BY-SA 3.0, via Wikimedia Commons. | Wikimedia Commons | [[Continuum opacity sources]] |
| ![wiki Spectrometer](../assets/images/wiki_Spectrometer.png) | Wikipedia, [Optical spectrometer](https://en.wikipedia.org/wiki/Optical_spectrometer). [Spectrometer.svg](https://commons.wikimedia.org/wiki/File:Spec | Wikimedia Commons | [[Spectrograph types]] |
| ![wiki Spectrum of blue sky](../assets/images/wiki_Spectrum_of_blue_sky.png) | Wikipedia, [Fraunhofer lines](https://en.wikipedia.org/wiki/Fraunhofer_lines). [Spectrum of blue sky.svg](https://commons.wikimedia.org/wiki/File:Spec | Wikimedia Commons | [[Calcium and CaII H+K]] |
| ![wiki Star Spectroscope](../assets/images/wiki_Star_Spectroscope.png) | Wikipedia, [Astronomical spectroscopy](https://en.wikipedia.org/wiki/Astronomical_spectroscopy). [Star-Spectroscope.jpg](https://commons.wikimedia.org | Wikimedia Commons | [[Wavelength calibration]] |
| ![wiki The dark nebula LDN 483](../assets/images/wiki_The_dark_nebula_LDN_483.png) | Wikipedia, [Extinction (astronomy)](https://en.wikipedia.org/wiki/Extinction_%28astronomy%29). [The dark nebula LDN 483.jpg](https://commons.wikimedia | Wikimedia Commons | [[Dust extinction in nebulae]] |
| ![wiki Visible spectrum of hydrogen](../assets/images/wiki_Visible_spectrum_of_hydrogen.png) | [Visible spectrum of hydrogen.jpg](https://commons.wikimedia.org/wiki/File:Visible_spectrum_of_hydrogen.jpg), Jan Homann, CC BY-SA 3.0, via Wikimedia  | Wikimedia Commons | [[Hydrogen spectral series]] |
| ![wiki VoigtPDF](../assets/images/wiki_VoigtPDF.png) | Wikipedia, [Voigt profile](https://en.wikipedia.org/wiki/Voigt_profile). [VoigtPDF.svg](https://commons.wikimedia.org/wiki/File:VoigtPDF.svg), Shiyu J | Wikimedia Commons | [[Voigt profile]] |

### Older images already in the folder

These came from earlier passes and are embedded directly in [[Stellar spectral types OBAFGKM]], [[Stellar spectra and spectral classification]] and the grating zettels: `HI_pop_T.png`, `Halfa_stelle.png`, `HeI_HeII_pop_T.png`, `HeI_HeII_stelle.png`, `HeI_NaI_stelle.png`, `HeI_pop_T.png`, `MgI_pop_T.png`, `MgI_stelle.png`, `NaI_pop_T.png`, `spec_optics_p03.png`, `spec_optics_p08.png`, `spec_optics_p14.png`, `spec_optics_p20.png`, `spec_optics_p26.png`, `spec_optics_p32.png`, `spec_theory_p104.png`, `spec_theory_p12.png`, `spec_theory_p28.png`, `spec_theory_p45.png`, `spec_theory_p62.png`, `spec_theory_p85.png`.

---

<!-- moc-sources:wiki-arxiv -->
## Wikipedia and arXiv sources

Every zettel in this map ends with a short sourced section: a definition quoted from Wikipedia (118 zettels) or from the abstract of an arXiv review (6 zettels), and, where a free figure exists, the credited lead figure of the Wikipedia article (Wikimedia Commons) or a figure from an openly licensed arXiv paper. The lecture-slide figures above are unchanged.

| Zettel | Wikipedia | arXiv review | Figure |
|---|---|---|---|
| [[Absorption coefficient and oscillator strength]] | [Oscillator strength](https://en.wikipedia.org/wiki/Oscillator_strength) |  |  |
| [[AGN spectroscopy]] | [Active galactic nucleus](https://en.wikipedia.org/wiki/Active_galactic_nucleus) | [arXiv:1505.00811](https://arxiv.org/abs/1505.00811) |  |
| [[Appendix D - Gratings and spectrographs]] | [Diffraction grating](https://en.wikipedia.org/wiki/Diffraction_grating) |  | Commons |
| [[Atomic term symbols]] | [Term symbol](https://en.wikipedia.org/wiki/Term_symbol) |  |  |
| [[Balmer continuum]] | [Balmer jump](https://en.wikipedia.org/wiki/Balmer_jump) |  | Commons |
| [[Balmer decrement]] | [Balmer series](https://en.wikipedia.org/wiki/Balmer_series) |  |  |
| [[Blazed gratings]] | [Blazed grating](https://en.wikipedia.org/wiki/Blazed_grating) |  |  |
| [[Boltzmann equation in spectroscopy]] | [Boltzmann distribution](https://en.wikipedia.org/wiki/Boltzmann_distribution) |  | Commons |
| [[BPT diagram]] | [Low-ionization nuclear emission-line region](https://en.wikipedia.org/wiki/Low-ionization_nuclear_emission-line_region) | [arXiv:1910.09730](https://arxiv.org/abs/1910.09730) | Commons |
| [[Bremsstrahlung]] | [Bremsstrahlung](https://en.wikipedia.org/wiki/Bremsstrahlung) |  | Commons |
| [[Calcium and CaII H+K]] | [Fraunhofer lines](https://en.wikipedia.org/wiki/Fraunhofer_lines) |  | Commons |
| [[Calcium population vs T]] | [Saha ionization equation](https://en.wikipedia.org/wiki/Saha_ionization_equation) |  |  |
| [[Case A vs Case B recombination]] | [Carrier generation and recombination](https://en.wikipedia.org/wiki/Carrier_generation_and_recombination) |  |  |
| [[Collisional excitation rate]] | [Collisional excitation](https://en.wikipedia.org/wiki/Collisional_excitation) |  |  |
| [[Collisional ionisation rate]] | [Electron ionization](https://en.wikipedia.org/wiki/Electron_ionization) |  | Commons |
| [[Collisional pressure broadening]] | [Spectral line](https://en.wikipedia.org/wiki/Spectral_line) |  |  |
| [[Continuum opacity sources]] | [Opacity](https://en.wikipedia.org/wiki/Opacity) |  | Commons |
| [[Cooling curve]] | [Radiative cooling](https://en.wikipedia.org/wiki/Radiative_cooling) |  |  |
| [[Cooling rate in HII regions]] | [H II region](https://en.wikipedia.org/wiki/H_II_region) | [arXiv:1910.09730](https://arxiv.org/abs/1910.09730) | Commons |
| [[Critical density]] | [Forbidden mechanism](https://en.wikipedia.org/wiki/Forbidden_mechanism) |  |  |
| [[Curve of growth abundance analysis]] | [Curve of growth](https://en.wikipedia.org/wiki/Curve_of_growth) |  | Commons |
| [[Curve of growth]] | [Curve of growth](https://en.wikipedia.org/wiki/Curve_of_growth) |  | Commons |
| [[Damping wings]] | [Spectral line shape](https://en.wikipedia.org/wiki/Spectral_line_shape) |  | Commons |
| [[Dilution factor]] | [Inverse-square law](https://en.wikipedia.org/wiki/Inverse-square_law) |  | Commons |
| [[Dispersion and spectral resolution]] | [Spectral resolution](https://en.wikipedia.org/wiki/Spectral_resolution) |  |  |
| [[Dust extinction in nebulae]] | [Extinction (astronomy)](https://en.wikipedia.org/wiki/Extinction_%28astronomy%29) |  | Commons |
| [[Echelle spectroscopy]] | [Echelle grating](https://en.wikipedia.org/wiki/Echelle_grating) |  | Commons |
| [[Eddington-Barbier approximation]] | [Limb darkening](https://en.wikipedia.org/wiki/Limb_darkening) |  | Commons |
| [[Emission line stars]] | [Be star](https://en.wikipedia.org/wiki/Be_star) |  | Commons |
| [[Equation of radiative transfer]] | [Radiative transfer](https://en.wikipedia.org/wiki/Radiative_transfer) |  |  |
| [[Equilibrium temperature]] | [Planetary equilibrium temperature](https://en.wikipedia.org/wiki/Planetary_equilibrium_temperature) |  | Commons |
| [[Equivalent vs nonequivalent electrons]] | [Electron configuration](https://en.wikipedia.org/wiki/Electron_configuration) |  | Commons |
| [[Equivalent width]] | [Equivalent width](https://en.wikipedia.org/wiki/Equivalent_width) |  | Commons |
| [[Flux calibration]] | [Spectrophotometry](https://en.wikipedia.org/wiki/Spectrophotometry) |  | Commons |
| [[Forbidden line diagnostics]] | [Forbidden mechanism](https://en.wikipedia.org/wiki/Forbidden_mechanism) |  |  |
| [[Forbidden lines]] | [Forbidden mechanism](https://en.wikipedia.org/wiki/Forbidden_mechanism) |  |  |
| [[Forbidden vs permitted vs semiforbidden transitions]] | [Selection rule](https://en.wikipedia.org/wiki/Selection_rule) |  |  |
| [[Free-free continuum]] | [Bremsstrahlung](https://en.wikipedia.org/wiki/Bremsstrahlung) |  | Commons |
| [[Galactic novae spectroscopy]] | [Nova](https://en.wikipedia.org/wiki/Nova) |  | Commons |
| [[Galaxy spectroscopy by type]] | [Galaxy](https://en.wikipedia.org/wiki/Galaxy) |  | Commons |
| [[Grating equation]] | [Diffraction grating](https://en.wikipedia.org/wiki/Diffraction_grating) |  | Commons |
| [[H I regions]] | [H I region](https://en.wikipedia.org/wiki/H_I_region) |  | Commons |
| [[H II region spectroscopy]] | [H II region](https://en.wikipedia.org/wiki/H_II_region) | [arXiv:1910.09730](https://arxiv.org/abs/1910.09730) | Commons |
| [[Heating rate in HII regions]] | [H II region](https://en.wikipedia.org/wiki/H_II_region) | [arXiv:1910.09730](https://arxiv.org/abs/1910.09730) | Commons |
| [[Helium energy levels]] | [Helium atom](https://en.wikipedia.org/wiki/Helium_atom) |  | Commons |
| [[Helium population vs T]] | [Saha ionization equation](https://en.wikipedia.org/wiki/Saha_ionization_equation) |  |  |
| [[History of stellar classification]] | [Stellar classification](https://en.wikipedia.org/wiki/Stellar_classification) |  | Commons |
| [[Hund's rules]] | [Hund's rules](https://en.wikipedia.org/wiki/Hund%27s_rules) |  |  |
| [[Hydrogen population vs T]] | [Saha ionization equation](https://en.wikipedia.org/wiki/Saha_ionization_equation) |  |  |
| [[Hydrogen spectral series]] | [Hydrogen spectral series](https://en.wikipedia.org/wiki/Hydrogen_spectral_series) |  | Commons |
| [[Integral-field spectroscopy IFU]] | [Integral field spectrograph](https://en.wikipedia.org/wiki/Integral_field_spectrograph) | [arXiv:1602.04267](https://arxiv.org/abs/1602.04267) | Commons |
| [[Ionisation parameter and ionisation state]] | [Photoionization](https://en.wikipedia.org/wiki/Photoionization) |  | Commons |
| [[Ionisation parameter U]] | [Photoionization](https://en.wikipedia.org/wiki/Photoionization) |  | Commons |
| [[Ionisation stratification]] | [Strömgren sphere](https://en.wikipedia.org/wiki/Str%C3%B6mgren_sphere) |  | Commons |
| [[jj coupling]] | [Angular momentum coupling](https://en.wikipedia.org/wiki/Angular_momentum_coupling) |  |  |
| [[Limb darkening]] | [Limb darkening](https://en.wikipedia.org/wiki/Limb_darkening) |  | Commons |
| [[Line profile function phi nu]] | [Spectral line shape](https://en.wikipedia.org/wiki/Spectral_line_shape) |  | Commons |
| [[Local thermodynamic equilibrium LTE]] | [Thermodynamic equilibrium](https://en.wikipedia.org/wiki/Thermodynamic_equilibrium) |  |  |
| [[Macroturbulence]] | [Spectral line shape](https://en.wikipedia.org/wiki/Spectral_line_shape) |  | Commons |
| [[Magnesium and alkali earths]] | [Alkaline earth metal](https://en.wikipedia.org/wiki/Alkaline_earth_metal) |  |  |
| [[Magnesium population vs T]] | [Saha ionization equation](https://en.wikipedia.org/wiki/Saha_ionization_equation) |  |  |
| [[Microturbulence]] | [Microturbulence](https://en.wikipedia.org/wiki/Microturbulence) |  |  |
| [[MK luminosity classes]] | [Stellar classification](https://en.wikipedia.org/wiki/Stellar_classification) |  | Commons |
| [[Multi-object spectroscopy MOS]] | [Optical spectrometer](https://en.wikipedia.org/wiki/Optical_spectrometer) |  | Commons |
| [[N-slit interference and gratings]] | [Diffraction grating](https://en.wikipedia.org/wiki/Diffraction_grating) |  | Commons |
| [[Natural broadening Lorentzian]] | [Spectral line shape](https://en.wikipedia.org/wiki/Spectral_line_shape) |  | Commons |
| [[OIII forbidden lines]] | [Forbidden mechanism](https://en.wikipedia.org/wiki/Forbidden_mechanism) |  |  |
| [[Optical depth]] | [Optical depth](https://en.wikipedia.org/wiki/Optical_depth) |  | Commons |
| [[Optically thin recombination lines]] | [Emission spectrum](https://en.wikipedia.org/wiki/Emission_spectrum) |  | Commons |
| [[Partition function]] | [Partition function (statistical mechanics)](https://en.wikipedia.org/wiki/Partition_function_%28statistical_mechanics%29) |  | Commons |
| [[Pauli principle and electron configurations]] | [Pauli exclusion principle](https://en.wikipedia.org/wiki/Pauli_exclusion_principle) |  |  |
| [[Photodissociation regions PDRs]] | [Photodissociation region](https://en.wikipedia.org/wiki/Photodissociation_region) |  | Commons |
| [[Photoionisation balance]] | [Photoionization](https://en.wikipedia.org/wiki/Photoionization) |  | Commons |
| [[Photoionization rate]] | [Photoionization](https://en.wikipedia.org/wiki/Photoionization) |  | Commons |
| [[Planetary nebula spectroscopy]] | [Planetary nebula](https://en.wikipedia.org/wiki/Planetary_nebula) |  | Commons |
| [[Population of excited levels]] | [Boltzmann distribution](https://en.wikipedia.org/wiki/Boltzmann_distribution) |  | Commons |
| [[Quantum numbers and atomic states]] | [Quantum number](https://en.wikipedia.org/wiki/Quantum_number) |  | Commons |
| [[Recombination continuum]] | [Carrier generation and recombination](https://en.wikipedia.org/wiki/Carrier_generation_and_recombination) |  |  |
| [[Recombination line emissivity]] | [Emission spectrum](https://en.wikipedia.org/wiki/Emission_spectrum) |  | Commons |
| [[Recombination rate]] | [Carrier generation and recombination](https://en.wikipedia.org/wiki/Carrier_generation_and_recombination) |  |  |
| [[Rotational broadening]] | [Stellar rotation](https://en.wikipedia.org/wiki/Stellar_rotation) |  | Commons |
| [[Russell-Saunders LS coupling]] | [Angular momentum coupling](https://en.wikipedia.org/wiki/Angular_momentum_coupling) |  |  |
| [[Rydberg-Ritz formula]] | [Rydberg-Ritz combination principle](https://en.wikipedia.org/wiki/Rydberg%E2%80%93Ritz_combination_principle) |  |  |
| [[Saha equation and recombination]] | [Saha ionization equation](https://en.wikipedia.org/wiki/Saha_ionization_equation) |  |  |
| [[Saha ionisation equation]] | [Saha ionization equation](https://en.wikipedia.org/wiki/Saha_ionization_equation) |  |  |
| [[Selection rules]] | [Selection rule](https://en.wikipedia.org/wiki/Selection_rule) |  |  |
| [[SII forbidden lines]] | [Forbidden mechanism](https://en.wikipedia.org/wiki/Forbidden_mechanism) |  |  |
| [[Single slit diffraction]] | [Diffraction](https://en.wikipedia.org/wiki/Diffraction) |  | Commons |
| [[Sodium and alkalis]] | [Alkali metal](https://en.wikipedia.org/wiki/Alkali_metal) |  |  |
| [[Sodium population vs T]] | [Saha ionization equation](https://en.wikipedia.org/wiki/Saha_ionization_equation) |  |  |
| [[Source function]] | [Source function](https://en.wikipedia.org/wiki/Source_function) |  |  |
| [[Spectrograph design]] | [Optical spectrometer](https://en.wikipedia.org/wiki/Optical_spectrometer) |  | Commons |
| [[Spectrograph types]] | [Optical spectrometer](https://en.wikipedia.org/wiki/Optical_spectrometer) |  | Commons |
| [[Spectroscopic ne diagnostics]] | [Plasma diagnostics](https://en.wikipedia.org/wiki/Plasma_diagnostics) |  |  |
| [[Spectroscopic redshift from line shifts]] | [Redshift](https://en.wikipedia.org/wiki/Redshift) |  | Commons |
| [[Spectroscopic Te diagnostics]] | [Plasma diagnostics](https://en.wikipedia.org/wiki/Plasma_diagnostics) |  |  |
| [[Spectrum reduction pipeline]] | [Astronomical spectroscopy](https://en.wikipedia.org/wiki/Astronomical_spectroscopy) |  | Commons |
| [[Stark broadening]] | [Stark effect](https://en.wikipedia.org/wiki/Stark_effect) |  | Commons |
| [[Statistical equilibrium equations]] | [Detailed balance](https://en.wikipedia.org/wiki/Detailed_balance) |  |  |
| [[Statistical weight g]] | [Degenerate energy levels](https://en.wikipedia.org/wiki/Degenerate_energy_levels) |  | Commons |
| [[Stellar atmosphere structure]] | [Stellar atmosphere](https://en.wikipedia.org/wiki/Stellar_atmosphere) |  | Commons |
| [[Stellar spectra and spectral classification]] | [Stellar classification](https://en.wikipedia.org/wiki/Stellar_classification) |  | Commons |
| [[Stellar spectral types OBAFGKM]] | [Stellar classification](https://en.wikipedia.org/wiki/Stellar_classification) |  | Commons |
| [[Stellar v sin i from line shape]] | [Stellar rotation](https://en.wikipedia.org/wiki/Stellar_rotation) |  | Commons |
| [[Stellar velocity from Doppler shift]] | [Radial velocity](https://en.wikipedia.org/wiki/Radial_velocity) |  | Commons |
| [[Supernova remnant spectroscopy]] | [Supernova remnant](https://en.wikipedia.org/wiki/Supernova_remnant) |  | Commons |
| [[Supernova spectroscopy]] | [Supernova](https://en.wikipedia.org/wiki/Supernova) |  | Commons |
| [[Symbiotic star spectroscopy]] | [Symbiotic binary](https://en.wikipedia.org/wiki/Symbiotic_binary) |  | Commons |
| [[Synchroton]] | [Synchrotron radiation](https://en.wikipedia.org/wiki/Synchrotron_radiation) |  |  |
| [[Synchrotron continuum]] | [Synchrotron radiation](https://en.wikipedia.org/wiki/Synchrotron_radiation) |  |  |
| [[Thermal continuum from stellar photosphere]] | [Photosphere](https://en.wikipedia.org/wiki/Photosphere) |  | Commons |
| [[Thermal Doppler broadening]] | [Doppler broadening](https://en.wikipedia.org/wiki/Doppler_broadening) |  | Commons |
| [[Two-level atom]] | [Two-state quantum system](https://en.wikipedia.org/wiki/Two-state_quantum_system) |  | Commons |
| [[Two-photon emission]] | [Two-photon absorption](https://en.wikipedia.org/wiki/Two-photon_absorption) |  | Commons |
| [[Velocity dispersion from line width]] | [Velocity dispersion](https://en.wikipedia.org/wiki/Velocity_dispersion) |  |  |
| [[Voigt profile]] | [Voigt profile](https://en.wikipedia.org/wiki/Voigt_profile) |  | Commons |
| [[Wavelength calibration]] | [Astronomical spectroscopy](https://en.wikipedia.org/wiki/Astronomical_spectroscopy) |  | Commons |
| [[Why the Sequence OBAFGKM]] | [Stellar classification](https://en.wikipedia.org/wiki/Stellar_classification) |  | Commons |

<!-- /moc-sources:wiki-arxiv -->

## Prof. Stefano Ciroi Oral Exam Defense Preparation Matrix

### Question 1 - The Grating Equation, Angular Dispersion, and Resolving Power
- **Blackboard Prompt**: *Derive the grating equation for a reflection grating. Derive the theoretical resolving power $R = \lambda/\Delta\lambda$ as a function of groove density $\rho$, order $m$, and illuminated width $W$. How does slit width limit actual resolution?*
- **Starting Equation**: 
  $$\sin\alpha + \sin\beta = \rho m \lambda = \frac{m\lambda}{d}$$
- **Derivation & Blackboard Walkthrough**:
  1. Consider parallel rays incident at angle $\alpha$ onto a grating with groove spacing $d = 1/\rho$. Diffracted rays leave at angle $\beta$.
  2. The optical path difference between rays diffracted from adjacent facets is: $\Delta = d\sin\alpha + d\sin\beta$. Constructive interference occurs when $\Delta = m\lambda$, yielding the **grating equation**.
  3. Differentiating with respect to $\lambda$ at fixed incidence $\alpha$ gives the **angular dispersion**:
     $$\cos\beta d\beta = \frac{m}{d} d\lambda \implies \frac{d\beta}{d\lambda} = \frac{m}{d\cos\beta} = \frac{\rho m}{\cos\beta}$$
  4. At the camera focal plane of focal length $f_{\rm cam}$, the linear dispersion is $\frac{dx}{d\lambda} = f_{\rm cam}\frac{d\beta}{d\lambda}$. The reciprocal linear dispersion is $P = \frac{d\lambda}{dx} = \frac{d\cos\beta}{m f_{\rm cam}}$.
  5. The diffraction limit of an aperture of width $W$ projected along the beam ($W\cos\beta$) sets the minimum angular separation (Rayleigh criterion): $\Delta\beta = \frac{\lambda}{W\cos\beta}$.
  6. Substituting into angular dispersion gives the **theoretical resolving power**:
     $$R_{\rm theo} = \frac{\lambda}{\Delta\lambda} = \lambda \frac{d\beta/d\lambda}{\Delta\beta} = \lambda \left(\frac{m}{d\cos\beta}\right) \left(\frac{W\cos\beta}{\lambda}\right) = m \frac{W}{d} = m N$$
     where $N = W/d$ is the total number of illuminated grooves.
  7. **Slit-Limited Resolution**: In practice, the entrance slit of physical width $s$ is projected onto the detector with magnification $M = f_{\rm cam}/f_{\rm coll}$. The projected slit width is $w_{\rm proj} = s \frac{f_{\rm cam}}{f_{\rm coll}} \frac{\cos\alpha}{\cos\beta}$. The actual resolving power is:
     $$R_{\rm slit} = \frac{\lambda}{\Delta\lambda_{\rm slit}} = \frac{\lambda}{w_{\rm proj} P} = \frac{\rho m W}{\alpha_{\rm slit} D_{\rm tel}}$$
     where $\alpha_{\rm slit} = s/f_{\rm tel}$ is the slit angular width on the sky.

### Question 2 - The Boltzmann-Saha Balance and the Balmer Line Maximum in A-Stars
- **Blackboard Prompt**: *Why are hydrogen Balmer absorption lines strongest in A0 stars ($T \approx 9,520$ K), and virtually vanish in both hot O-type stars ($T > 30,000$ K) and cool M-type stars ($T < 3,500$ K)? Derive the temperature of the maximum.*
- **Starting Equation**: 
  $$\frac{N_2}{N_{\rm total}} = \frac{N_2}{N_1}\frac{N_1}{N_0 + N_1 + N_2} \approx \frac{N_{1,2}}{N_1} \frac{N_1}{N_{\rm total}}$$
- **Derivation & Blackboard Walkthrough**:
  1. Balmer absorption lines (H$\alpha$, H$\beta$, etc.) originate exclusively from the $n=2$ excited level of neutral hydrogen H I.
  2. The fraction of neutral hydrogen atoms excited to $n=2$ is given by the **Boltzmann equation**:
     $$\frac{N_{1,2}}{N_{1,1}} = \frac{g_{1,2}}{g_{1,1}} e^{-\frac{E_2 - E_1}{k_B T}} = \frac{2(2)^2}{2(1)^2} e^{-\frac{10.2\,{\rm eV}}{k_B T}} = 4 e^{-\frac{1.184 \times 10^5}{T}}$$
     Because the excitation energy $\Delta E = 10.2$ eV is very high, at low temperatures ($T < 4,000$ K), virtually all atoms sit in the ground state $n=1$ ($N_{1,2}/N_1 \sim 10^{-13}$). Thus, cool stars have no Balmer lines.
  3. Conversely, the fraction of hydrogen that remains neutral is governed by the **Saha ionization equation**:
     $$\frac{N_{\rm II}}{N_{\rm I}} = \frac{2 k_B T}{P_e}\frac{u_{\rm II}}{u_{\rm I}}\left(\frac{2\pi m_e k_B T}{h^2}\right)^{3/2} e^{-\frac{\chi_{\rm ion}}{k_B T}}$$
     where $\chi_{\rm ion} = 13.6$ eV. At high temperatures ($T > 15,000$ K), hydrogen becomes almost completely ionized ($N_{\rm I}/N_{\rm total} \to 0$). Hot O and B stars have abundant free protons, but no neutral atoms to absorb Balmer photons!
  4. The population of the absorbing state is the product of Boltzmann excitation and Saha neutral fraction: $N_{1,2}(T) \propto e^{-10.2/kT} \left[1 + \frac{N_{\rm II}}{N_{\rm I}}\right]^{-1}$.
  5. Setting $\frac{d N_{1,2}}{dT} = 0$ for typical photospheric electron pressures $P_e \sim 20$ N/m$^2$ yields an exact peak at $T \approx 9,520$ K, corresponding precisely to spectral type **A0V** (Vega).

### Question 3 - Plasma Diagnostics - Electron Temperature and Density from Emission Lines
- **Blackboard Prompt**: *Explain how forbidden emission lines in photoionized gaseous nebulae (H II regions, planetary nebulae, AGN) determine electron temperature $T_e$ and electron density $n_e$. Derive the $[{\rm O\,III}]$ and $[{\rm S\,II}]$ line ratios.*
- **Derivation & Blackboard Walkthrough**:
  1. In low-density nebular plasmas ($n_e \sim 10^2-10^4\,{\rm cm}^{-3}$), collisional excitation by thermal electrons is balanced by spontaneous radiative de-excitation and collisional de-excitation.
  2. **Temperature Diagnostic ($[{\rm O\,III}]$)**:
     - The $O^{2+}$ ion ($2p^2$ configuration) has a $^3P$ ground term, a $^1D_2$ metastable level at 2.51 eV, and a $^1S_0$ level at 5.35 eV.
     - Transitions from $^1D_2 \to ^3P_{2,1}$ produce nebular green lines at $\lambda 5007$ and $\lambda 4959$ Å.
     - Transition from $^1S_0 \to ^1D_2$ produces the auroral line at $\lambda 4363$ Å.
     - The relative collisional excitation rate depends exponentially on the energy difference $\Delta E = E(^1S_0) - E(^1D_2) = 2.84$ eV:
       $$\frac{I(\lambda 4959 + \lambda 5007)}{I(\lambda 4363)} \approx \frac{7.9 \exp(3.29 \times 10^4 / T_e)}{1 + 4.5 \times 10^{-4}(n_e / \sqrt{T_e})}$$
     - Because the exponential dependence on $T_e$ dominates, this ratio serves as an exquisite **nebular thermometer** ($T_e \sim 8,000 - 15,000$ K).
  3. **Density Diagnostic ($[{\rm S\,II}]$)**:
     - The $S^+$ ion ($3p^3$ configuration) has a $^4S_{3/2}$ ground state and two close excited levels: $^2D_{5/2}$ and $^2D_{3/2}$ at nearly identical excitation energies ($E \approx 1.84$ eV, $\Delta E \ll k_B T$).
     - Spontaneous decay produces the doublet lines: $\lambda 6716$ Å ($^2D_{5/2} \to ^4S_{3/2}$, $A = 2.6 \times 10^{-4}\,{\rm s}^{-1}$) and $\lambda 6731$ Å ($^2D_{3/2} \to ^4S_{3/2}$, $A = 8.8 \times 10^{-4}\,{\rm s}^{-1}$).
     - In the low-density limit ($n_e \ll n_{\rm crit} \sim 10^3\,{\rm cm}^{-3}$), every collisional excitation leads to a photon. The ratio reflects statistical weights: $\frac{I(6716)}{I(6731)} = \frac{g_1}{g_2} = \frac{6}{4} = 1.5$.
     - In the high-density limit ($n_e \gg n_{\rm crit}$), collisional de-excitation thermalizes levels to Boltzmann distribution: $\frac{I(6716)}{I(6731)} = \frac{g_1 A_1}{g_2 A_2} = \frac{6(2.6)}{4(8.8)} \approx 0.44$.
     - Between $n_e \sim 10^2$ and $10^4\,{\rm cm}^{-3}$, the ratio drops monotonically from 1.5 to 0.44, providing a clean **nebular densitometer**!

### Oral exam questions on this course
Questions in the order they came:
1. **Balmer $n=2$ peak and Ca II H+K vs $\mathrm{H}\epsilon$ blend** (`Figs. 2.4, 2.16`): Why Balmer lines peak at A0, and why Ca II H ($\lambda 3968.47$ Å) stays deep in hot stars while Ca II K ($\lambda 3933.66$ Å) fades cleanly. See [[Hydrogen population vs T]], [[Calcium and CaII H+K]].
2. **Eddington-Barbier line depth and ground vs space spectra** (`Figs. 3.3, 4.1`): Continuum ($\tau = 2/3$ at $T_{\rm eff}$) vs wings/core, and why Earth's atmosphere changes spectral shape via airmass-dependent extinction and telluric molecular absorption rather than adding random noise. See [[Eddington-Barbier approximation]], [[Flux calibration]].
3. **Equivalent width vs raw integrated line flux** (`Fig. 4.2`): Why $W_\lambda$ normalises to the local continuum $F_c$ to measure intrinsic line strength in Å across lines with identical raw integrated area. See [[Equivalent width]].
4. **`[O III]` thermometer inversion and $n_e$ validity check** (`Figs. 5.6, 5.7`): Why a faint $\lambda 4363$ line means large $R$ and low $T_e$, and why $4.5 \times 10^{-4} n_e/\sqrt{T_e} \ll 1$ at $T_e = 10^4$ K requires $n_e \ll 10^6$ cm$^{-3}$ ($n_e \lesssim 10^4\text{--}10^5$ cm$^{-3}$). See [[OIII forbidden lines]].
5. **`[S II]` usable density interval** (`Fig. 5.10`): Why the flat plateaus below $\sim 100$ cm$^{-3}$ and above $\sim 10^4$ cm$^{-3}$ give only upper or lower limits rather than unique densities. See [[SII forbidden lines]].
6. **Optically thick radio continuum** (`Fig. 6.4`): Why $\tau_\nu \gg 1$ saturates at the Planck blackbody function $I_\nu = B_\nu(T_e) \propto T_e \nu^2$. See [[Free-free continuum]].
7. **Strömgren radius, neutral $\mathrm{H}^0$, and ionisation stratification** (`Figs. 8.1, 8.6`): $R_S$ as the photon-exhaustion limit (with 21 cm $\mathrm{H}^0$ outside in ionisation-bounded vs matter-bounded nebulae) and radial $\mathrm{He}^{++}/\mathrm{He}^+/\mathrm{He}^0$ and oxygen stratification. See [[Stromgren sphere]], [[Ionisation stratification]].
8. **H II region thermal balance and why Bremsstrahlung cools** (`Fig. 9.1`): Step-by-step physics of free-free braking decelerating electrons, reducing kinetic energy and $T_e$, distinct from forbidden-line cooling (plus a brief digression on exoplanet transmission spectroscopy contrast). See [[Bremsstrahlung]], [[Cooling rate in HII regions]], [[Exoplanet atmospheric scale height and transmission spectroscopy]].


---

## Essential Astronomical Spectroscopy Formulas Quick Sheet

| Law / Relation | Mathematical Formulation | Key Parameters & Diagnostics |
|---|---|---|
| **Grating Equation** | $m\lambda = d(\sin\alpha + \sin\beta)$ | $d = 1/\rho$ (groove spacing), $m$ (diffraction order) |
| **Angular Dispersion** | $\frac{d\beta}{d\lambda} = \frac{\rho m}{\cos\beta}$ | Rate of angular dispersion with wavelength |
| **Reciprocal Linear Dispersion** | $P = \frac{d\lambda}{dx} = \frac{d\cos\beta}{m f_{\rm cam}}$ | Å/mm or Å/pixel on CCD detector plane |
| **Theoretical Resolving Power** | $R_{\rm theo} = \frac{\lambda}{\Delta\lambda} = m N = \rho m W$ | Maximum diffraction-limited resolution of width $W$ |
| **Slit-Limited Resolving Power** | $R_{\rm slit} = \frac{\rho m W}{\alpha_{\rm slit} D_{\rm tel}}$ | Practical resolving power set by entrance slit angle $\alpha_{\rm slit}$ |
| **Blaze Wavelength** | $\lambda_B = \frac{2d}{m}\sin\theta_B \cos(\alpha - \theta_B)$ | Wavelength of maximum diffraction efficiency |
| **Boltzmann Level Population** | $\frac{N_b}{N_a} = \frac{g_b}{g_a} e^{-\frac{E_b - E_a}{k_B T}}$ | Thermal atomic level excitation ratio in LTE |
| **Saha Ionization Equation** | $\frac{N_{j+1}}{N_j} = \frac{2 k_B T}{P_e}\frac{u_{j+1}}{u_j}\left(\frac{2\pi m_e k_B T}{h^2}\right)^{3/2} e^{-\frac{\chi_j}{k_B T}}$ | Ionization stage population balance in photosphere |
| **Equivalent Width Integral** | $W_\lambda = \int \left(1 - \frac{F_\lambda}{F_{\rm cont}}\right) d\lambda$ | Integrated absorption line strength in Å |
| **Curve of Growth (Linear)** | $W_\lambda \propto N f \lambda^2$ | Optically thin regime ($\,\tau_0 \ll 1$) |
| **Curve of Growth (Damping)** | $W_\lambda \propto \sqrt{N f \gamma \lambda^4}$ | Strong pressure-broadened damping wings ($\,\tau_0 \gg 1$) |
| **[O III] Temperature Ratio** | $\frac{I(4959 + 5007)}{I(4363)} \approx 7.9 \exp(32900/T_e)$ | Electron temperature diagnostic in nebular plasmas |
| **[S II] Density Ratio** | $\frac{I(6716)}{I(6731)} \in [0.44, 1.50]$ | Electron density diagnostic between $10^2$ and $10^4\,{\rm cm}^{-3}$ |
