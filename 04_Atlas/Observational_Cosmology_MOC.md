---
layout: "default"
title: "Observational_Cosmology_MOC"
---
# Observational Cosmology - Map of Content

> [!warning] Exam chapters (checked 2026-11-29)
> By the professor's official Section numbers (`Observational Cosmology.pdf`, pp. 0.2-0.6), combination **1-2-5 = Section 1 Large Scale Structure + Section 2 Gravitational Lensing + Section 5 Thermal History**. Distances and $\Lambda$CDM sit in **Section 0** (assumed for every combination). Confirm with Rodighiero whether `Presentation 1-2-5` (which followed the old block labels: Distances, $\Lambda$CDM, Thermal) is accepted or if LSS + Lensing + Thermal is expected.

A.Y. 2024/2025 - **Prof. Giulia Rodighiero** (Sections 0-1: Friedmann universe, distances, large-scale structure), **Dr. Andrea Enia** (Section 2: gravitational lensing), **Prof. Paolo Cassata** (Sections 3-9: perturbations, peculiar velocities, thermal history, CMB, protoclusters, structure formation, IGM), and visiting **Prof. Pablo Pérez-González** (Section 10: galaxy formation and evolution). University of Padova.

This course is the observational branch of [[Fundamentals_Astrophysics_Cosmology_MOC]]. Its central question is:

> *How do we measure the universe itself, and everything inside it, from inside it?*

Every topic connects along one observational chain:
$$\text{distant source} \to \text{cosmological redshift} \to \text{expanding geometry} \to \text{distances} \to \text{observables (flux, size, clustering, lensing)} \to \text{cosmological parameters} \to \text{thermal relics, IGM, galaxies}$$

Every measurement we make is imprinted by the universe we are trying to measure: the K-correction, the angular-diameter turnover, $(1+z)^{-4}$ surface-brightness dimming, redshift-space distortions, and gravitational lensing are all fingerprints of the expanding spacetime on its photons.

---

## Reference texts and course materials

- **Franceschini / Rodighiero**, *Observational Cosmology* (`Observational Cosmology.pdf`, 624 pp.) - the official Padova course notes defining Sections 0 through 10 (pp. 0.1-10.36).
- **Lecture slide decks** (`course materials`): Rodighiero Ch. 0 & Ch. 1 (LSS), Enia Lessons 1-2 (Lensing), Cassata Topics 1-3 (Perturbations, Peculiar velocities, Structure formation), Ch. 5 (Thermal), Ch. 6-a/6-b (CMB), Protocluster Lectures 1-2, and Pérez-González Lectures 0, 1A, 1B, 2, 3 (Galaxies).
- **Schneider**, *Extragalactic Astronomy and Cosmology*, 2nd ed. - standard reference for distances, lensing, CMB, and galaxy populations.
- **Coles & Lucchin**, *Cosmology: The Origin and Evolution of Cosmic Structure* - perturbations, correlation functions, and structure formation.
- **Peebles**, *The Large-Scale Structure of the Universe* (1980) - correlation functions, Limber equation, peculiar velocities.
- **Baumann**, *Cosmology* (Part III Cambridge notes, [[Baumann_reference]]) - thermal history, recombination, CMB.
- **Madau & Dickinson (2014)** - cosmic star formation history; **Overzier (2016)** & **Chiang et al. (2013, 2017)** - protoclusters.

---

## Timetable and lecturers

- **24 Feb - 24 Mar** - G. Rodighiero (Sections 0-1: Friedmann universe, distances, large-scale structure)
- **31 Mar - 3 Apr** - P. Pérez-González (Section 10: galaxy studies, star formation, AGN, high-$z$ JWST)
- **7-8 Apr** - A. Enia (Section 2: gravitational lensing)
- **14 Apr - 26 May** - P. Cassata (Sections 3-9: perturbations, peculiar velocities, thermal history, CMB, protoclusters, structure formation, IGM)

---

## Section 0 - Homogeneous Friedmann universe, distances, and ΛCDM

The mathematical spine assumed by every exam combination (course notes Section 0, pp. 0.1-0.32; Rodighiero Ch. 0 slides 1-57).

### Part 0A - Friedmann universe and dynamics
- [[Cosmological principle]] - homogeneity and isotropy above $\sim 100$ Mpc, fundamental observers (notes p. 0.7).
- [[Hubble law]] - $\vec v = H_0 \vec d$, recession velocity, SH0ES vs Planck $H_0$ tension (`obs_dist-51`).
- [[Robertson-Walker metric]] - $ds^2 = -c^2 dt^2 + a^2(t)[dr^2/(1-kr^2) + r^2 d\Omega^2]$, scale factor $a(t) = R(t)/R_0$.
- [[Curvature parameter k]] - closed ($k = +1$), flat ($k = 0$), open ($k = -1$) spatial geometry (notes p. 0.8).
- [[Comoving vs proper coordinates]] - $d_p(t) = a(t)\chi$, $H(t) = \dot a/a$ (Ch. 0 slide 11).
- [[Cosmological redshift]] - $1 + z = a_0/a_e = \lambda_0/\lambda_e = \nu_e/\nu_0$, time dilation, not special-relativistic Doppler (Ch. 0 slide 12).
- [[Newtonian derivation of Friedmann]] - spherical shell argument, $\dot a^2 = \frac{8\pi G\rho_0}{3}a^{-1} - kc^2$ (Ch. 0 slide 15).
- [[Friedmann solutions]] - Milne vacuum ($a \propto t$), Einstein-de Sitter ($a \propto t^{2/3}$), open and closed trajectories (notes p. 0.12).
- [[GR Friedmann with Lambda|GR Friedmann with Λ]] - Einstein field equations with perfect fluid $T_{ik}$ and vacuum energy $\rho_\Lambda = \Lambda c^2/(8\pi G)$ (Ch. 0 slide 21).
- [[Density parameters]] - $\Omega_m, \Omega_\Lambda, \Omega_r, \Omega_k$, critical density $\rho_c = 3H_0^2/(8\pi G)$ (notes p. 0.22).
- [[Matter vs radiation density scaling]] - $\rho_m \propto a^{-3}$, $\rho_r \propto a^{-4}$, equality at $z_{\rm eq} \approx 3400$, $t_{\rm eq} \approx 50\,000$ yr.
- [[Curvature-dynamics relation]] - $\Omega_k = 1 - \Omega_m - \Omega_r - \Omega_\Lambda = -kc^2/H_0^2$, flat iff $\sum\Omega = 1$ (Ch. 0 slide 25).
- [[Deceleration parameter]] - $q_0 \equiv -\ddot a a/\dot a^2|_{t_0} = \Omega_m/2 - \Omega_\Lambda \approx -0.53$ (notes p. 0.17).
- [[Time-redshift relation]] - $dt = -dz/[(1+z)H(z)]$ (notes p. 0.21).
- [[Cosmic look-back time]] - $t_L(z) = \int_0^z dz'/[(1+z')H(z')]$, age of universe $t_0 \approx 13.8$ Gyr (notes p. 0.22).

### Part 0B - Cosmological distances and Hubble diagrams
- [[Radial comoving distance]] - $d_C(z) = (c/H_0)\int_0^z dz'/E(z')$, particle horizon (notes p. 0.30, Fig. 0.1).
- [[Angular diameter distance]] - $d_A = D/d\vartheta = d_M/(1+z)$, non-monotonic turnover at $z \approx 1.6$ ($1.25$ in EdS), $\sim 8$ kpc/arcsec at $z \sim 1-3$ (notes pp. 0.23-0.25, `obs_dist-68`).
- [[Luminosity distance]] - $d_L = (1+z)d_M = (1+z)^2 d_A$ (Etherington reciprocity), energy + rate factors (notes p. 0.25, `obs_dist-69`).
- [[Surface brightness dimming]] - Tolman dimming $\Sigma \propto d_A^2/d_L^2 = (1+z)^{-4}$, independent of cosmological parameters (`obs_dist-75`).
- [[K-correction]] - bandpass shift $\nu_e = (1+z)\nu_0$ and bandwidth stretch in $m = M + 5\log d_{L,\text{Mpc}} + 25 + K(z)$.
- [[K-correction in optical vs sub-mm]] - positive $K(z)$ in optical vs negative $K(z)$ in sub-mm (flat $850\,\mu$m flux from $z \sim 1$ to $8$).
- [[Supernova Hubble diagram]] - Perlmutter, Riess, Schmidt (1998), Union2.1 (`suzuki_hubble_fig4..6`), $z \sim 0.5$ SNe Ia $\sim 0.2$ mag fainter $\implies \Omega_\Lambda \approx 0.7$.

### Part 0C - The ΛCDM standard model
- [[ΛCDM current parameters]] - Planck 2018 6 base parameters ($\Omega_b h^2 = 0.02237$, $\Omega_c h^2 = 0.1200$, $100\theta_* = 1.0409$, $\tau = 0.054$, $A_s$, $n_s = 0.965$), derived $H_0 = 67.4$, $\Omega_m = 0.315$, $\Omega_\Lambda = 0.685$, Hubble & $S_8$ tensions.
- [[Transition epochs]] - radiation-to-matter equality ($z_{\rm eq} \approx 3400$), recombination ($z \approx 1100$), acceleration onset ($z_{\rm acc} \approx 0.63$), matter-$\Lambda$ equality ($z_{m\Lambda} \approx 0.30$).
- [[Various models of the universe]] - Einstein-de Sitter vs open vs flat $\Lambda$CDM trajectories.

---

## Section 1 - Large-scale structure of the present-day universe *(Rodighiero)*

Quantifying the 2D and 3D cosmic web from galaxy catalogues (course notes Section 1, pp. 1.1-1.53; Rodighiero Ch. 1 deck, slides 1-70).

- [[Large-scale structure of the present-day universe]] - chapter overview: filaments, walls, voids, homogeneity scale ($\sim 100$ Mpc), and fractal analyses.
- [[Angular two-point correlation function]] - $w(\theta) = A\theta^{-\delta}$ ($\delta \approx 0.8$ from APM), estimators, depth scaling.
- [[Spatial two-point correlation function and Landy-Szalay estimator]] - $\delta^2 P = n_V^2[1+\xi(r)]dV_1 dV_2$, integral constraint, $\hat\xi_{\rm LS} = (DD-2DR+RR)/RR$, power law $\xi(r) = (r/r_0)^{-1.8}$ with $r_0 \approx 5\,h^{-1}$ Mpc (notes [1.1]-[1.14]).
- [[Limber equation]] - projecting 3D $\xi(r)$ to 2D $w(\theta)$, slope relation $\delta = \gamma - 1$, cosmological $dN/dz$ form [1.12b] (notes \S1.1.3 & App. 1.A.1).
- [[Redshift-space distortions]] - Kaiser large-scale infall squashing vs small-scale Fingers of God, $\xi(r_p, \pi)$ and $f\sigma_8$.
- [[Clustering strength of different populations and galaxy bias]] - $\xi_g = b^2\xi_m$, Kaiser peak biasing, ellipticals vs spirals vs rich clusters ($r_0 \approx 15-25\,h^{-1}$ Mpc).
- [[Higher-order correlation functions]] - 3-point $\zeta$ and $N$-point hierarchical scaling $\zeta \approx Q(\xi_{12}\xi_{23} + \text{cyc.})$.
- [[Power spectrum and correlation function as a Fourier pair]] - Wiener-Khinchin transform between $\xi(r)$ and $P(k)$ (notes [1.29]-[1.35]).
- [[Mass fluctuation spectrum and the Harrison-Zeldovich spectrum]] - $\sigma^2(M) \propto M^{-(n+3)/3}$, scale-invariant $n = 1$ ($\Delta\Phi$ scale-free) giving $\xi \propto r^{-4}$ at large $r$.
- [[Matter power spectrum and BAO]] - $P(k)$ peak at $k_{\rm eq} \approx 0.015\,h\,\text{Mpc}^{-1}$ and BAO standard ruler at $r_s \approx 147$ Mpc.
- [[Galaxy power spectrum and Poisson shot noise]] - finite sampling shot noise $1/\bar n$ in $P_g(k)$.
- [[Counts-in-cells statistics]] - cell occupancy $P_N(V)$ and void probability function $P_0(V)$.
- [[Topology of large-scale structure and the genus statistic]] - genus $g(\nu) \propto (1-\nu^2)e^{-\nu^2/2}$, sponge-like Gaussian topology vs meatball / Swiss-cheese (Gott et al. 1986).

---

## Section 2 - Deviations from homogeneity and gravitational lensing *(Rodighiero + Enia)*

Bending of light by mass concentrations as an equilibrium-free weigh-scale for dark matter, $H_0$, and cosmic shear (course notes Section 2, pp. 2.1-2.48; Enia Lessons 1-2, 120 slides).

- [[Gravitational lensing - intro]] - chapter map, achromaticity, surface-brightness conservation, strong/weak/micro regimes.
- [[Light deflection]] - Einstein angle $\hat\alpha = 4GM/(c^2 b)$ (twice Newtonian, $1.75''$ at solar limb).
- [[Lens equation and Einstein radius]] - $\vec\beta = \vec\theta - \vec\alpha(\vec\theta)$, $\theta_E = \sqrt{\frac{4GM}{c^2}\frac{d_{LS}}{d_L d_S}}$, point-mass roots $\theta_\pm$.
- [[Lensing magnification and the point-lens amplification]] - $\mu = 1/\det A = [(1-\kappa)^2 - \gamma^2]^{-1}$, point-lens total magnification $\mu_{\rm tot} = (u^2+2)/(u\sqrt{u^2+4})$.
- [[Singular isothermal sphere lens]] - $\hat\alpha = 4\pi(\sigma_v/c)^2$ (constant, $\approx 29''$ for $\sigma_v = 1000$ km/s), double images for $\beta < \theta_E$.
- [[Lensing potential, convergence and shear]] - 2D potential $\psi(\vec\theta)$, critical surface density $\Sigma_{\rm crit} = \frac{c^2}{4\pi G}\frac{d_S}{d_L d_{LS}}$, $\kappa = \Sigma/\Sigma_{\rm crit}$, complex shear $\gamma$.
- [[Critical curves and caustics]] - $\det A = 0$ curves in image plane, tangential/radial caustics in source plane, giant arcs.
- [[Strong vs weak lensing]] - supercritical ($\kappa \gtrsim 1$) multiple images/arcs vs subcritical ($\kappa \ll 1$) statistical shear.
- [[Strong lensing probability, cross-section and the cosmological constant]] - optical depth $\tau_L(z_s)$ increases sharply with $\Omega_\Lambda$, constraining $\Lambda$.
- [[Lensing time delays and H0]] - geometric + Shapiro delay $\Delta t = \frac{D_{\Delta t}}{c}\Delta\phi_{\rm Fermat} \propto H_0^{-1}$, TDCOSMO/H0LiCOW.
- [[Cluster mass from lensing, X-rays and galaxy dynamics]] - comparing lensing mass with hydrostatic X-ray and virial dynamical masses; Bullet Cluster dark matter proof.
- [[Gravitational telescopes and IRAS F10214+4724]] - cluster magnification of faint high-$z$ starbursts and JWST galaxies.
- [[Weak lensing and cosmic shear]] - shape distortions ($\sim 1\%$), shear power spectrum $C_\ell^{\gamma\gamma}$, DES/KiDS/HSC/Euclid and the $S_8$ tension.
- [[Lensing as a cosmological probe]] - synthesis of dark matter, $H_0$, $S_8$, dark energy tomography, and CMB lensing.
- [[Microlensing history from Einstein and Eddington to Paczynski 1986 and the dark matter surveys]] - MACHO/EROS/OGLE light curves ruling out compact stellar-mass halo dark matter.

---

## Section 3 - Evolution of density perturbations in the cosmic fluid *(Cassata)*

Linear gravitational instability in an expanding FLRW fluid (course notes Section 3, pp. 3.1-3.36; Cassata Topic 1 deck, 60 slides).

- [[Cosmological evolution of perturbations in the cosmic fluid]] - comoving continuity/Euler/Poisson equations, master equation $\ddot\Delta_k + 2H\dot\Delta_k + (c_s^2 k^2/a^2 - 4\pi G\bar\rho)\Delta_k = 0$, Meszaros stagnation, transfer function $T(k)$ (notes Fig. 3.1).
- [[Perturbations in an expanding universe]] - super-horizon vs sub-horizon regimes, scalar/vector/tensor decoupling, adiabatic vs isocurvature modes.
- [[Jeans analysis in expanding universe]] - $\lambda_J = c_s\sqrt{\pi/(G\bar\rho)}$, $M_J \propto c_s^3\bar\rho^{-1/2}$, baryon $M_J$ plunge by $\sim 10^{10}$ at recombination vs pressureless CDM.
- [[Growth factor D(z)]] - EdS ($D \propto a$), radiation ($\ln a$), $\Lambda$ freeze-out, flat $\Lambda$ vs open models (notes eq. 3.47, Fig. 3.2), growth rate $f \approx \Omega_m^{0.55}$.

---

## Section 4 - The peculiar velocity field *(Cassata)*

Deviations from the Hubble flow as a dynamical probe of total matter density $\Omega_m$ (course notes Section 4, pp. 4.1-4.18; Cassata Topic 2 deck, 24 slides).

- [[Peculiar velocities of galaxies and structures]] - rotational decay ($a^{-1}$) vs potential flow $\vec v_{\rm pec} \propto f(\Omega_m)\int \Delta(\vec r')\hat r/r^2 d^3r'$, scale-independent Virgo infall $v_{\rm pec}/v_{\rm Hubble} = (f/3)\Delta$, CMB dipole vs deep galaxy dipole measuring $\beta = f(\Omega_m)/b$.

---

## Section 5 - Thermal history of the universe *(Cassata)*

Running the Friedmann universe backwards through equilibrium, freeze-outs, BBN, and recombination (course notes Section 5, pp. 5.1-5.25; Ch. 5 deck, 47 slides).

- [[Brief thermal history]] - $T(z) = T_0(1+z)$ timeline from Planck scale to today, decoupling criterion $\Gamma \lesssim H$.
- [[Adiabatic cooling of radiation and matter]] - $T_r \propto a^{-1}$ vs non-relativistic gas $T_m \propto a^{-2}$ after thermal decoupling.
- [[Thermal equilibrium in the early universe]] - Bose-Einstein and Fermi-Dirac distributions, $g_*$ and $g_{*s}$ relativistic degrees of freedom.
- [[Temperature-time relation]] - radiation-era clock $t \approx 2.42\,g_*^{-1/2}(1\,\text{MeV}/T)^2$ s.
- [[Conservation of entropy in a comoving volume]] - $s a^3 = \text{const}$, $e^\pm$ annihilation heating photons to give $T_\nu/T_\gamma = (4/11)^{1/3}$ and $N_{\rm eff} = 3.044$.
- [[BBN_baryon_to_photon_ratio]] - $\eta = n_b/n_\gamma \approx 6.1\times 10^{-10}$, entropy per baryon delaying both BBN and recombination.
- [[BBN_neutron_proton_ratio]] - weak freeze-out at $T \sim 0.8$ MeV ($n/p \approx 1/5$), free neutron decay to $1/7$, helium yield $Y_p = 2(n/p)/(1+n/p) \approx 0.25$.
- [[Big Bang nucleosynthesis]] - deuterium bottleneck, D/H baryometer agreeing with Planck $\Omega_b h^2$, $^7$Li discrepancy.
- [[Saha equation and recombination]] - equilibrium ionisation fraction $X_e$, why hydrogen recombines at $T \approx 0.3$ eV ($z \approx 1100$) instead of $13.6$ eV.
- [[Recombination]] - non-equilibrium Peebles freeze-out ($X_e \sim 10^{-3}$), visibility function.
- [[Decoupling]] - Thomson rate $\Gamma_{\rm Th} = n_e \sigma_T c$ falling below $H$, release of the CMB at $z_* \approx 1090$.

---

## Section 6 - The Cosmic Microwave Background *(Cassata)*

The $2.7255$ K blackbody and its $10^{-5}$ temperature and polarisation anisotropies (course notes Section 6, pp. 6.1-6.176; Ch. 6-a & 6-b decks, 107 slides).

- [[CMB - discovery and blackbody spectrum]] - Penzias & Wilson 1965, COBE/FIRAS ($T_0 = 2.7255 \pm 0.0006$ K, peak $160$ GHz), $\mu$ and $y$ spectral-distortion limits (Ch. 6-a slide 3).
- [[CMB anisotropies]] - kinematic dipole ($369$ km/s), Sachs-Wolfe plateau ($\Delta T/T = \frac{1}{3}\Phi/c^2$), finite last-scattering thickness ($\Delta z = 120$, $\vartheta \approx 6'$, $\ell \approx 2000$), Silk damping, ISW and Sunyaev-Zel'dovich effects (Ch. 6-a slide 38).
- [[CMB power spectrum]] - spherical harmonics $\mathcal{D}_\ell$, cosmic variance, sound horizon $r_s(z_*) \approx 144.4$ Mpc, $\ell_1 \approx 220$ ($\Omega_k$), odd/even peaks ($\Omega_b h^2$), peak 3 ($\Omega_c h^2$) (Ch. 6-b slide 27, Planck 2018 TT/TE).
- [[Polarization E and B modes]] - Thomson scattering of a quadrupole, scalar + reionisation E-modes ($\tau = 0.054$), lensing vs inflationary primordial B-modes ($r < 0.036$).

---

## Section 7 - Primordial universe and protocluster detection *(Cassata)*

Original Section 7 (primordial universe and inflation) was replaced in AY 2024/2025 by detection techniques for high-$z$ protoclusters (Protocluster Lectures 1-2, 134 slides; Overzier 2016; Chiang et al. 2013, 2017).

- [[Protocluster detection techniques]] - unvirialised $10-30$ cMpc progenitors at $z = 2-10$, descendant mass $M_{z=0} = \bar\rho_{m,0}V(1+\delta_g/b)$, why X-ray/SZ/red-sequence fail, six detection methods (HzRGs, LAEs, LBGs/photo-$z$, sub-mm, Ly$\alpha$ tomography, JWST/VIMOS spectroscopy).
- [[Cosmological inflation]] - Guth/Linde slow-roll solution to horizon, flatness, and monopole problems; primordial spectrum $n_s \approx 0.965$ and tensor ratio $r$.
- [[Phase transitions]] - electroweak and QCD symmetry-breaking epochs in the early universe.

---

## Section 8 - Origin and evolution of cosmological structure *(Cassata)*

From linear power spectra to virialised dark-matter halos and the cosmic web (course notes Section 8, pp. 8.1-8.32; Cassata Topic 3 deck, 54 slides).

- [[Linear vs nonlinear regime]] - dimensionless variance $\Delta^2(k) = k^3 P(k)/(2\pi^2)$, nonlinear scale $k_{\rm nl} \approx 0.2\,h\,\text{Mpc}^{-1}$, mode coupling and non-Gaussianity.
- [[Spherical collapse]] - cycloid solution, turnaround ($\Delta = 5.55$), linear collapse threshold $\delta_c \approx 1.686$, virial overdensity $\Delta_{\rm vir} = 18\pi^2 \approx 178$, HDM vs CDM hierarchical merging (Topic 3 slides 23, 32).
- [[Press-Schechter formalism]] - Gaussian excursion-set halo mass function $dn/dM$, cloud-in-cloud factor of $2$, Sheth-Tormen and Tinker extensions.
- [[N-body simulations]] - Millennium, Bolshoi, IllustrisTNG, EAGLE; cosmic web, NFW profile, and sub-grid baryonic feedback.

---

## Section 9 - Post-recombination universe, diffuse baryons, and IGM *(Cassata)*

Tracking the $85\%-90\%$ of baryons outside galaxies from the Dark Ages to the $z = 0$ WHIM (course notes Section 9, pp. 9.1-9.32).

- [[Reionization]] - Gunn-Peterson optical depth $\tau_{\rm GP} \approx 4.9\times 10^5 x_{\rm HI}$ (completion at $z \approx 6$, Becker 2001, Fan 2006), Planck $\tau = 0.054$ ($z_{\rm mid} \approx 7.7$), 21 cm Wouthuysen-Field cosmology (Pritchard & Loeb 2012), He II reionisation at $z \sim 3$.
- [[Intergalactic medium]] - temperature-density relation $T = T_0\Delta^{\gamma-1}$ ($T_0 \approx 10^4$ K), cosmic UV background.
- [[Lyman-alpha forest|Lyman-α forest]] - Ly$\alpha$ forest ($10^{12}-10^{17}$ cm$^{-2}$), LLS ($10^{17}-2\times 10^{20}$), DLAs ($> 2\times 10^{20}$), proximity effect, small-scale $P(k)$ and $z \approx 2.4$ BAO.
- [[Missing baryons]] - $z = 0$ baryon census, $10^5-10^7$ K WHIM confirmed via X-ray O VII/O VIII absorption, SZ stacking, and FRB dispersion measures (Macquart et al. 2020).

---

## Section 10 - Galaxy formation and evolution *(Pablo Pérez-González + Cassata)*

This block is where observational cosmology touches down into actual galaxies and the data Pablo works on.

Pablo's lecture series (31 March – 3 April):

### Lecture 0 — historical introduction
- [[Pablo_01_Introduction_to_galaxy_studies]] — historical arc from Al-Sufi's "small cloud" to JWST

### Lecture 1A — statistical properties of galaxies (lecture overview)
- [[Pablo_02_Statistical_properties_of_galaxies]] — the master overview of this block

#### Distributions of galaxy parameters
- [[Color bimodality of galaxies]] — Baldry 2004 two peaks in $u-r$
- [[Red sequence and blue cloud]] — passive vs star-forming populations
- [[Green valley and quenching tracks]] — Faber 2007 evolutionary arrows
- [[Galaxy color, density and morphology]] — Hogg 2004, Blanton & Moustakas 2009

#### Counts
- [[Galaxy number counts N(m)]] — the Euclidean prediction $N(<m) \propto 10^{0.6 m}$
- [[Differential vs cumulative number counts]] — $dN/dm$ vs $N(<m)$, $dN/dS$
- [[Galaxy counts at different wavelengths]] — Durham compilation, optical to sub-mm
- [[Driver 1998 counts by morphology]] — faint blue galaxy excess

#### Sizes and biases
- [[Galaxy size-luminosity relation]] — $R_e$ vs $M_B$ across galaxy classes
- [[Redshift distribution of flux-limited samples]] — Brinchmann 2008
- [[Malmquist bias]] — flux-limited samples preferentially select luminous sources
- [[Photometric redshifts]] — Benítez 2000 likelihood, 4000 Å break
- [[Photo-z biases and catastrophic outliers]] — Oyaizu 2008, failure modes

#### Luminosity function
- [[Luminosity function definition]] — $dN = \phi(L)\, dL\, dV$
- [[Schechter function]] — $\phi(L) = (\phi^*/L^*)(L/L^*)^\alpha e^{-L/L^*}$
- [[Schechter function in magnitudes]] — the form fit to data
- [[Integrals of the Schechter function]] — number, luminosity, $N(>L^*)$ as Gamma functions
- [[1Vmax estimator]] — Schmidt 1968 non-parametric LF
- [[Schechter K-band luminosity function]] — Smith 2009: $M^*=-23.19$, $\alpha=-0.81$, $\phi^*=0.0166$
- [[Double power-law modified Schechter]] — Pérez-González 2005 bright-end excess at high $z$
- [[LF by morphology and SED]] — Driver 2006, Wolf 2003

#### Mass functions and the halo connection
- [[Stellar mass function]] — Cole 2001, Bell 2003, Pérez-González 2008
- [[Halo mass function vs galaxy mass function]] — the factor-of-six gap
- [[Halo gravity suppression of galaxy formation]] — SN feedback at low mass, AGN feedback at high mass
- [[Stellar-to-halo mass ratio]] — Behroozi 2013 peak at $M_h \sim 10^{12}\,M_\odot$

#### Cosmic histories (integrals over $z$)
- [[Cosmic star formation history]] — Madau-Dickinson plot, peak at $z \sim 2$
- [[Cosmic stellar mass density growth]] — Pérez-González 2008a buildup
- [[SFR and stellar mass density connection]] — $\rho_{SFR} = d\rho_*/dt$

#### Scaling relations
- [[Galaxy main sequence of star formation]] — Rodighiero 2011, Santini 2017
- [[Fundamental plane of ellipticals]] — $R_e \propto \sigma^{1.4} \langle I \rangle_e^{-0.9}$
- [[Tully-Fisher relation]] — $L \propto V_{\text{flat}}^4$
- [[Schmidt-Kennicutt law]] — $\Sigma_{SFR} \propto \Sigma_{\text{gas}}^{1.4}$
- [[Magorrian relation]] — $M_{BH} \approx 10^{-3}\, M_{\text{bulge}}$

### Lecture 1B — star formation in galaxies
- [[Pablo_03_Star_formation_in_galaxies]] — the master overview of this block

#### Definitions and time scales
- [[Star formation rate and sSFR]] — $\psi = dM_*/dt$, sSFR as doubling-time inverse
- [[Star formation history parametrizations]] — SSP, CON, τ, delayed, non-parametric
- [[Galaxy time scales]] — Hubble, dynamical $\sqrt{3\pi/16 G\rho}$, cooling, SF, enrichment, merger
- [[Initial mass function]] — Salpeter 1955 ($\alpha = 2.35$), Kroupa 2001, Chabrier 2003

#### SFR tracers across the spectrum
- [[UV SFR tracer]] — Kennicutt 1998, $1.4 \times 10^{-28} L_\nu$
- [[UV slope and IRX-beta relation]] — Meurer 1999, dust correction without IR
- [[Dust attenuation and extinction curves]] — Calzetti 2000, Cardelli 1989, Charlot & Fall 2000
- [[H-alpha SFR tracer]] — $7.9 \times 10^{-42} L(\text{H}\alpha)$, 10 Myr timescale
- [[Balmer decrement]] — $F(\text{H}\alpha)/F(\text{H}\beta) = 2.86$ for case B
- [[Lyman alpha SFR tracer]] — resonance scattering, Verhamme 2008
- [[OII SFR tracer]] — forbidden, metallicity-dependent, redshift-desert tool
- [[Other SFR tracer lines]] — Pα, [CII] 158 μm, PAHs, radio recombination
- [[X-ray SFR tracer]] — HMXBs + diffuse, Ranalli 2003, metallicity dependence
- [[IR SFR tracer]] — $4.5 \times 10^{-44} L_{\text{TIR}}$, Pérez-González 2006
- [[Radio SFR tracer]] — FIR-radio correlation $q \simeq 2.3$, Murphy 2011
- [[SFR tracer comparison]] — Cardiel 2003, tracer disagreements as diagnostics

#### SFH reconstruction and SPS
- [[SFH from resolved CMDs]] — Local Group, Ferguson 2002, Tolstoy 2009, Harris & Zaritsky 2004
- [[SED fitting for SFH]] — Papovich 2001, Pérez-González 2008, modern codes
- [[Stellar population synthesis]] — BC03, Maraston 2005, FSPS, Starburst99, Lick indices

#### Galaxy classes
- [[Starburst galaxies]] — M82, Wolf-Rayet, BCDs, SSCs, superwinds
- [[Post-starburst galaxies]] — E+A, Balmer absorption, Kriek 2010
- [[LIRGs ULIRGs HyLIRGs]] — IRAS 1983, Sanders & Mirabel 1996, Arp 220
- [[Galaxy mergers and SF]] — $f_m \propto (1+z)^{2-3}$, merger-ULIRG-elliptical sequence

#### Chemical evolution
- [[Chemical evolution of galaxies]] — Tinsley 1979, α/Fe clock, mass-metallicity, yields

### Lecture 1C — nuclear activity and supermassive black holes in galaxies
- [[Pablo_04_Nuclear_activity_in_galaxies]] — the master overview of accretion physics, AGN demographics, and feedback

#### Accretion engines and unified model
- [[AGN taxonomy unified model and feedback]] — Eddington limit, Antonucci-Miller unified model, Magorrian / M-sigma relations, and quasar vs radio mode feedback
- [[AGN and supermassive black holes]] — EHT event-horizon shadows (M87*, Sgr A*), relativistic jets, and GRAVITY BLR kinematics

#### Spectroscopic classification
- [[BPT emission line diagnostic diagram]] — [O III]/Hβ vs [N II]/Hα line ratios, Kewley vs Kauffmann starburst boundaries, Seyferts, and LINERs

### Lecture 1D — galaxies at cosmological distances and cosmic dawn
- [[Pablo_05_Galaxies_at_cosmological_distances]] — the master overview of high-z galaxy selection, JWST discoveries, and structural evolution

#### High-redshift selection and cosmic dawn
- [[High-redshift galaxy selection and Lyman break technique]] — 912 Å photoelectric dropouts (U, B, V dropouts), LAEs, and sub-mm galaxies
- [[Cosmic dawn and high-redshift galaxies with JWST]] — JADES-GS-z14-0 ($z=14.32$), $z > 10$ overabundance puzzle, and Little Red Dots (LRDs)

#### Morphology and SED analysis
- [[Non-parametric galaxy morphology metrics]] — CAS system ($C, A, S$), Gini coefficient ($G$), and $M_{20}$ merger diagnostics
- [[Galaxy SED fitting]] — multi-wavelength photometric redshifts, stellar mass estimation, and star formation history inversion
- [[Galaxy morphology vs physical properties]] — Hubble sequence physical drivers, visual classification, and environmental morphology-density relation

---

## Literature & Primary Sources

Canonical and modern arXiv astro-ph.CO benchmark papers underlying the BAO and weak-lensing techniques above.

- [[Eisenstein_2005_BAO_Detection_SDSS_LRGs|Eisenstein et al. (2005) — BAO Detection in SDSS LRGs]] — first BAO detection, the sound horizon as a standard ruler
- [[DESI_2024_BAO_Cosmological_Constraints|DESI Collaboration (2024) — DESI 2024 VI: BAO Cosmological Constraints]] — multi-redshift BAO, hint of dynamical dark energy ($w_0,w_a$)
- [[Bartelmann_Schneider_2001_Weak_Gravitational_Lensing|Bartelmann & Schneider (2001) — Weak Gravitational Lensing]] — convergence/shear formalism, cosmic shear power spectrum

---

## Appendices and tools

- [[Cosmology calculator - how to use H0 Omega_m Omega_Lambda to get dL dA t_lookback|Cosmology calculator — how to use H0 Ω_m Ω_Λ to get d_L, d_A, t_lookback]]
- [[Surveys to remember]] — 2dFGRS, SDSS, DEEP-2, BOSS, WiggleZ, WFMOS, 4MOST
- [[Space and ground facilities relevant for OC]] — HST, Chandra, XMM, Spitzer, Herschel, JWST, Keck, VLT, Subaru, LBT, GTC, ALMA; upcoming ELT, SKA

---

---

## Dynamic Zettel Index (Dataview)

```dataview
LIST
FROM "03_Zettel/Theory"
WHERE contains(file.outlinks, this.file.link) OR contains(file.inlinks, this.file.link)
SORT file.name ASC
```

---

## Figure index

Images in `07_Images/Observational_Cosmology/`. Captions checked against the slides on 2026-11-29 (the old index had one generic caption for every slide and filed Enia's lensing slides under growth factor and perturbations).

### Course slides, Enia (Section 2, lensing)

| Image | What it shows | Zettel |
|---|---|---|
| `![obscos_lesson1_p05.png](../assets/images/obscos_lesson1_p05.png)` | Enia Lesson 1, slide 5: outline and brief history of lensing (Michell, Laplace, Cavendish) | [[Gravitational lensing - intro]] |
| `![obscos_lesson1_p15.png](../assets/images/obscos_lesson1_p15.png)` | Enia Lesson 1, slide 15: first microlensing events (Alcock et al. 1993, Aubourg et al. 1993) | [[Microlensing history from Einstein and Eddington to Paczynski 1986 and the dark matter surveys]] |
| `![obscos_lesson1_p30.png](../assets/images/obscos_lesson1_p30.png)` | Enia Lesson 1, slide 30: light deflection in General Relativity | [[Gravitational lensing - intro]] |
| `![obscos_lesson1_p45.png](../assets/images/obscos_lesson1_p45.png)` | Enia Lesson 1, slide 45: lensing at first order, the Jacobian (linear solution) | [[Strong vs weak lensing]] |
| `![obscos_lesson2_p10.png](../assets/images/obscos_lesson2_p10.png)` | Enia Lesson 2, slide 10: mass distribution in galaxy clusters | [[Lensing as a cosmological probe]] |
| `![obscos_lesson2_p25.png](../assets/images/obscos_lesson2_p25.png)` | Enia Lesson 2, slide 25: galaxy-galaxy strong lensing and source reconstruction | [[Strong vs weak lensing]] |
| `![obscos_lesson2_p40.png](../assets/images/obscos_lesson2_p40.png)` | Enia Lesson 2, slide 40: time delays, Shapiro plus geometric term, $D_{\Delta t} \propto 1/H_0$ | [[Lensing as a cosmological probe]] |
| `![obscos_lesson2_p55.png](../assets/images/obscos_lesson2_p55.png)` | Enia Lesson 2, slide 55: weak lensing and the large-scale structure | [[Strong vs weak lensing]] |

### Course slides, Pérez-González (Section 10)

| Image | What it shows | Zettel |
|---|---|---|
| `![obscos_lec0_p01.png](../assets/images/obscos_lec0_p01.png)` | Lecture 0, slide 1: title, introduction to galaxy studies | [[Pablo_01_Introduction_to_galaxy_studies]] |
| `![obscos_lec0_p05.png](../assets/images/obscos_lec0_p05.png)` | Lecture 0, slide 5: history of galaxy studies, Galileo | [[Pablo_01_Introduction_to_galaxy_studies]] |
| `![obscos_lec0_p10.png](../assets/images/obscos_lec0_p10.png)` | Lecture 0, slide 10: history of galaxy studies | [[Pablo_01_Introduction_to_galaxy_studies]] |
| `![obscos_lec0_p15.png](../assets/images/obscos_lec0_p15.png)` | Lecture 0, slide 15: Curtis on Andromeda (the Great Debate) | [[Pablo_01_Introduction_to_galaxy_studies]] |
| `![obscos_lec1a_p02.png](../assets/images/obscos_lec1a_p02.png)` | Lecture 1A, slide 2: aims, global properties of galaxy populations | [[Pablo_02_Statistical_properties_of_galaxies]] |
| `![obscos_lec1a_p10.png](../assets/images/obscos_lec1a_p10.png)` | Lecture 1A, slide 10: galaxy number counts with luminosity evolution | [[Galaxy number counts N(m)]] |
| `![obscos_lec1a_p20.png](../assets/images/obscos_lec1a_p20.png)` | Lecture 1A, slide 20: redshift distribution and selection biases | [[Redshift distribution of flux-limited samples]] |
| `![obscos_lec1a_p30.png](../assets/images/obscos_lec1a_p30.png)` | Lecture 1A, slide 30: luminosity functions | [[Luminosity function definition]] |
| `![obscos_lec1a_p40.png](../assets/images/obscos_lec1a_p40.png)` | Lecture 1A, slide 40: stellar-to-halo mass ratio (Behroozi et al. 2013) | [[Stellar-to-halo mass ratio]] |
| `![obscos_lec1b_p05.png](../assets/images/obscos_lec1b_p05.png)` | Lecture 1B, slide 5: star formation history and timescales (Kennicutt 1998) | [[Star formation history parametrizations]] |
| `![obscos_lec1b_p15.png](../assets/images/obscos_lec1b_p15.png)` | Lecture 1B, slide 15: the initial mass function | [[Initial mass function]] |
| `![obscos_lec1b_p25.png](../assets/images/obscos_lec1b_p25.png)` | Lecture 1B, slide 25: Lyman alpha as an SFR tracer | [[Lyman alpha SFR tracer]] |
| `![obscos_lec1b_p45.png](../assets/images/obscos_lec1b_p45.png)` | Lecture 1B, slide 45: colours against stellar population models | [[SED fitting for SFH]] |
| `![obscos_lec1b_p60.png](../assets/images/obscos_lec1b_p60.png)` | Lecture 1B, slide 60: LIRGs | [[LIRGs ULIRGs HyLIRGs]] |
| `![obscos_lec2_p05.png](../assets/images/obscos_lec2_p05.png)` | Lecture 2, slide 5: observational characteristics of AGN, typical spectra | [[AGN taxonomy unified model and feedback]] |
| `![obscos_lec2_p18.png](../assets/images/obscos_lec2_p18.png)` | Lecture 2, slide 18: AGN as X-ray, gamma, mid-IR and radio emitters | [[AGN taxonomy unified model and feedback]] |
| `![obscos_lec2_p32.png](../assets/images/obscos_lec2_p32.png)` | Lecture 2, slide 32: AGN classification | [[AGN taxonomy unified model and feedback]] |
| `![obscos_lec2_p50.png](../assets/images/obscos_lec2_p50.png)` | Lecture 2, slide 50: AGN structure, torus and magnetic fields | [[AGN and supermassive black holes]] |
| `![obscos_lec3_p08.png](../assets/images/obscos_lec3_p08.png)` | Lecture 3, slide 8: photometric galaxy surveys | [[Photometric redshifts]] |
| `![obscos_lec3_p22.png](../assets/images/obscos_lec3_p22.png)` | Lecture 3, slide 22: one-colour selection at $z>1$, DRGs (Brammer et al. 2007) | [[High-redshift galaxy selection and Lyman break technique]] |
| `![obscos_lec3_p40.png](../assets/images/obscos_lec3_p40.png)` | Lecture 3, slide 40: HST plus Spitzer galaxy at $z = 6.7$ | [[Cosmic dawn and high-redshift galaxies with JWST]] |
| `![obscos_lec3_p65.png](../assets/images/obscos_lec3_p65.png)` | Lecture 3, slide 65: multi-wavelength data, IRAC 3.6 μm | [[Galaxy SED fitting]] |
| `![obscos_lec3_p85.png](../assets/images/obscos_lec3_p85.png)` | Lecture 3, slide 85: morphology of high-$z$ galaxies (van Dokkum 1999, Conselice 2003 and others) | [[Galaxy morphology vs physical properties]] |

### Papers

| Image | What it shows | Zettel |
|---|---|---|
| `![suzuki_hubble_fig4.png](../assets/images/suzuki_hubble_fig4.png)` | Union2.1 Hubble diagram, 580 SNe Ia (Suzuki et al. 2012, Fig. 4) | [[Supernova Hubble diagram]] |
| `![suzuki_hubble_fig5.png](../assets/images/suzuki_hubble_fig5.png)` | $(\Omega_m, \Omega_\Lambda)$ contours from SNe, CMB, BAO, without SN systematics (Suzuki et al. 2012, Fig. 5) | [[Supernova Hubble diagram]] |
| `![suzuki_hubble_fig6.png](../assets/images/suzuki_hubble_fig6.png)` | same contours with SN systematics (Suzuki et al. 2012, Fig. 6) | [[Supernova Hubble diagram]] |
| `![planck_TT_spectrum.png](../assets/images/planck_TT_spectrum.png)` | Planck 2018 TT angular power spectrum | [[CMB power spectrum]] |
| `![planck_TE_spectrum.png](../assets/images/planck_TE_spectrum.png)` | Planck 2018 TE angular power spectrum | [[CMB power spectrum]] |
| `![tegmark_power_spectrum.png](../assets/images/tegmark_power_spectrum.png)` | pre-WMAP concordance fit by Tegmark and collaborators: CMB temperature and cross-polarization spectra, galaxy $P(k)$, and parameter bars (not the SDSS 2004 $P(k)$) | [[Matter power spectrum and BAO]] |
| `![linder_growth_history.png](../assets/images/linder_growth_history.png)` | growth $g(a) = \delta/a$ for $\Lambda$, a braneworld model and a matched $(w_0, w_a)$ model (Linder) | [[Growth factor D(z)]] |
| `![becker_GP_spectra.png](../assets/images/becker_GP_spectra.png)` | SDSS $z \sim 6$ quasar spectra (Becker et al. 2001) | [[Reionization]] |
| `![becker_GP_trough.png](../assets/images/becker_GP_trough.png)` | the Gunn-Peterson trough (Becker et al. 2001) | [[Reionization]] |
| `![fan_quasar_spectra.png](../assets/images/fan_quasar_spectra.png)` | $z > 5.7$ quasar spectra (Fan et al. 2006) | [[Reionization]] |
| `![fan_optical_depth.png](../assets/images/fan_optical_depth.png)` | effective Ly$\alpha$ optical depth against $z$ (Fan et al. 2006) | [[Reionization]] |
| `![pritchard_loeb_21cm_fig1.png](../assets/images/pritchard_loeb_21cm_fig1.png)` | 21 cm signal (Pritchard & Loeb) | [[Reionization]] |
| `![pritchard_loeb_21cm_phases.png](../assets/images/pritchard_loeb_21cm_phases.png)` | phases of the 21 cm signal (Pritchard & Loeb) | [[Reionization]] |
| `![pritchard_loeb_temperatures.png](../assets/images/pritchard_loeb_temperatures.png)` | global 21 cm history: temperatures, ionized fraction and $\delta T_b$ against $1+z$ (Pritchard & Loeb) | [[Reionization]] |
| `![barkana_loeb_cosmic_evolution.png](../assets/images/barkana_loeb_cosmic_evolution.png)` | Barkana & Loeb review figure, image in 07_Images/Recovered | [[Cosmic dawn and high-redshift galaxies with JWST]] |
| `![barkana_loeb_halo_mass.png](../assets/images/barkana_loeb_halo_mass.png)` | Barkana & Loeb review figure, image in 07_Images/Recovered | [[Cosmic dawn and high-redshift galaxies with JWST]] |
| `![barkana_loeb_mass_fluctuations.png](../assets/images/barkana_loeb_mass_fluctuations.png)` | Barkana & Loeb review figure, image in 07_Images/Recovered | [[Cosmic dawn and high-redshift galaxies with JWST]] |
| `![barkana_loeb_reionization.png](../assets/images/barkana_loeb_reionization.png)` | Barkana & Loeb review figure, image in 07_Images/Recovered | [[Reionization]] |

### Course slides and notes, Sections 3, 4, 6, 7, 8 (rendered 2026-11-29)

| Image | What it shows | Zettel |
|---|---|---|
| `![obscos_notes_s3_p151.png](../assets/images/obscos_notes_s3_p151.png)` | Course notes Section 3, Fig. 3.1 (p. 3.18): $\log\Delta(a)$ vs $\log a$ for open models ($\Omega_\Lambda = 0$) | [[Cosmological evolution of perturbations in the cosmic fluid]] |
| `![obscos_notes_s3_p154.png](../assets/images/obscos_notes_s3_p154.png)` | Course notes Section 3, Fig. 3.2 (p. 3.21): $\log\Delta(a)$ vs $\log a$ for flat $\Lambda$ models ($\Omega_0 + \Omega_\Lambda = 1$) | [[Growth factor D(z)]] |
| `![obscos_deck_ch4_s16.png](../assets/images/obscos_deck_ch4_s16.png)` | Cassata Topic 2, slide 16: Virgo infall $v_{\rm pec}/v_{\rm Hubble} = (f(\Omega_m)/3)\Delta$, scale-independent | [[Peculiar velocities of galaxies and structures]] |
| `![obscos_deck_ch4_s20.png](../assets/images/obscos_deck_ch4_s20.png)` | Cassata Topic 2, slide 20: CMB dipole ($\pm 3354\,\mu$K) and deep galaxy dipole $\beta = f/b$ | [[Peculiar velocities of galaxies and structures]] |
| `![obscos_deck_ch6a_s03.png](../assets/images/obscos_deck_ch6a_s03.png)` | Chapter 6-a, slide 3: COBE FIRAS/DMR and Planck blackbody equations (1.0)-(1.1) | [[CMB - discovery and blackbody spectrum]] |
| `![obscos_deck_ch6a_s38.png](../assets/images/obscos_deck_ch6a_s38.png)` | Chapter 6-a, slide 38: thickness of last-scattering surface ($\Delta z = 120$, $23$ Mpc, $\vartheta \approx 6'$, $\ell \approx 2000$) | [[CMB anisotropies]] |
| `![obscos_deck_ch6b_s27.png](../assets/images/obscos_deck_ch6b_s27.png)` | Chapter 6-b, slide 27: first CMB peak $\ell_1$ in flat $\Lambda$CDM, EdS, and open models (notes label slip) | [[CMB power spectrum]] |
| `![obscos_deck_ch7a_s12.png](../assets/images/obscos_deck_ch7a_s12.png)` | Protocluster Lecture 1, slide 12: why X-ray/SZ/red-sequence fail at $z > 2$ and Muldrew+15 collapse footprint | [[Protocluster detection techniques]] |
| `![obscos_deck_ch7b_s06.png](../assets/images/obscos_deck_ch7b_s06.png)` | Protocluster Lecture 2, slide 6: $\log M_{z=0}$ vs $\delta_{\rm gal}$ at $z = 2.1-5.0$ (Lovell+18, Chiang+13) | [[Protocluster detection techniques]] |
| `![obscos_deck_ch8_s23.png](../assets/images/obscos_deck_ch8_s23.png)` | Cassata Topic 3, slide 23: HDM vs WDM vs CDM simulations and transfer function $T(k)$ | [[Spherical collapse]] |
| `![obscos_deck_ch8_s32.png](../assets/images/obscos_deck_ch8_s32.png)` | Cassata Topic 3, slide 32: evolution of $P(k)$ ($n=1$ to $n=-3$) and hierarchical bottom-up merging | [[Spherical collapse]] |

Sections 0, 1, 2, 3, 4, 5, 6, 7 (protoclusters), 8, 9, and 10 are now enriched from the professor's course notes/slides, Wikipedia, and verified arXiv papers (`obscos_notes_*`, `obscos_deck_*`, `obscos_enia_*` embedded directly in their zettels).

---

## Oral preparation matrix (CMB, Gunn-Peterson, 21 cm)

### Question 1: Physics of CMB Acoustic Peaks and Parameter Sensitivities
- **Blackboard Prompt**: *Derive the sound horizon $r_s$ at recombination. How do the positions and relative heights of the acoustic peaks in the Planck $D_\ell^{TT}$ spectrum constrain $\Omega_b h^2$, $\Omega_c h^2$, and spatial curvature $\Omega_k$?*
- **Starting Equation**: 
  $$r_s(z_*) = \int_{z_*}^\infty \frac{c_s(z)}{H(z)} dz, \quad c_s(z) = \frac{c}{\sqrt{3\left(1 + \frac{3\rho_b}{4\rho_\gamma}\right)}}$$
- **Derivation & Blackboard Walkthrough**:
  1. Prior to recombination ($z_* \approx 1090$), photons and baryons are tightly coupled by Thomson scattering into a single relativistic fluid, oscillating inside dark matter gravitational potential wells.
  2. The sound speed is $c_s = c/\sqrt{3(1 + R)}$, where $R = 3\rho_b/(4\rho_\gamma) = \frac{31500 \Omega_b h^2}{T_{\rm CMB}/2.7255}(1+z)^{-1}$.
  3. The sound horizon $r_s(z_*)$ is the maximum distance an acoustic sound wave can travel from $t=0$ until photon decoupling: $r_s \approx 144.4 \pm 0.3$ Mpc.
  4. The angular scale observed on the sky today is: $\theta_s = \frac{r_s(z_*)}{D_A(z_*)}$, where $D_A(z_*)$ is the angular diameter distance to the last scattering surface: $D_A(z_*) = \int_0^{z_*} \frac{c dz}{H(z)}$.
  5. The multipole location of the first peak is: $\ell_1 \approx \frac{\pi}{\theta_s} \approx 220$.
  6. **Parameter Sensitivities**:
     - *Spatial Curvature $\Omega_k$*: Governs geodesic geometry. If $\Omega_k < 0$ (closed), geodesics converge, making $\theta_s$ larger, shifting all peaks to lower multipoles $\ell$. Planck measures $\ell_1 = 220.0 \pm 0.5$, constraining $\lvert\Omega_k\rvert < 0.005$ (flat universe).
     - *Baryon Density $\Omega_b h^2$*: Baryons add mass to the fluid without pressure. Increasing $\Omega_b$ deepens potential wells, enhancing compression peaks (odd peaks: 1st, 3rd) relative to rarefaction peaks (2nd peak). The ratio of peak 1 to peak 2 measures $\Omega_b h^2 \approx 0.02237$.
     - *Cold Dark Matter $\Omega_c h^2$*: Governs early matter-radiation equality. Higher $\Omega_c$ moves equality earlier, shortening radiation driving and suppressing the amplitude of all peaks relative to the Sachs-Wolfe plateau.

### Question 2: The Gunn-Peterson Trough and Reionization Optical Depth
- **Blackboard Prompt**: *Derive the Gunn-Peterson optical depth for neutral hydrogen in the intergalactic medium. Why does even a tiny neutral fraction ($x_{\rm HI} \sim 10^{-4}$) produce total absorption in quasar spectra at $z > 6$?*
- **Starting Equation**: 
  $$\tau_{\rm GP} = \int \sigma_\alpha(\nu) n_{\rm HI}(z) \frac{c dt}{dz} dz$$
- **Derivation & Blackboard Walkthrough**:
  1. The resonant cross-section for the Lyman-$\alpha$ transition ($\lambda_0 = 1215.67$ Å) is: $\sigma_\alpha(\nu) = \frac{\pi e^2}{m_e c} f_{12} \phi(\nu)$, where oscillator strength $f_{12} = 0.4162$.
  2. In an expanding universe, photon frequency redshifts as $\nu(z) = \nu_{\rm obs}(1+z)$. In the narrow resonance approximation $\phi(\nu) \approx \delta(\nu - \nu_0)$, changing variables from path length $dl = c dt$ gives:
     $$\tau_{\rm GP} = \frac{\pi e^2 f_{12}}{m_e c} \frac{n_{\rm HI}(z)}{H(z) \nu_0} = \frac{\pi e^2 f_{12} \lambda_0}{m_e c} \frac{n_{\rm HI}(z)}{H(z)}$$
  3. For a high-redshift universe in the matter-dominated regime ($H(z) \approx H_0 \sqrt{\Omega_m}(1+z)^{3/2}$) with total baryon number density $n_H(z) = n_{H,0}(1+z)^3$:
     $$\tau_{\rm GP}(z) \approx 4.9 \times 10^5 \left(\frac{\Omega_b h^2}{0.022}\right) \left(\frac{\Omega_m h^2}{0.14}\right)^{-1/2} \left(\frac{1+z}{7}\right)^{3/2} x_{\rm HI}$$
  4. Notice the prefactor: $\approx 5 \times 10^5$!
  5. For transmission $e^{-\tau}$ to be measurable ($e^{-\tau} > 0.01 \implies \tau < 4.6$), the neutral fraction must be less than $x_{\rm HI} < 10^{-5}$!
  6. Therefore, the observed transmission in quasar spectra at $z < 5.5$ requires the IGM to be ionized to greater than $99.999\%$. The complete blackout observed at $z > 6$ (Becker et al. 2001, Fan et al. 2006) demonstrates that $x_{\rm HI}$ rises above $10^{-4}-10^{-3}$, marking the final percolation boundary of reionization.

### Question 3: Cosmological 21cm Line Radiative Transfer
- **Blackboard Prompt**: *Derive the differential brightness temperature $\delta T_b$ of the 21cm hydrogen hyperfine transition against the CMB. What physical mechanisms couple the spin temperature $T_S$ to the gas kinetic temperature $T_K$ vs CMB temperature $T_\gamma$?*
- **Starting Equation**: 
  $$\delta T_b(\nu) = \frac{T_S - T_\gamma}{1+z} (1 - e^{-\tau_{21}}) \approx \frac{T_S - T_\gamma}{1+z} \tau_{21}$$
- **Derivation & Blackboard Walkthrough**:
  1. The 21cm line arises from the magnetic dipole transition between the singlet ($F=0$) and triplet ($F=1$) states of neutral hydrogen (energy splitting $\Delta E = 5.87 \times 10^{-6}$ eV, $A_{10} = 2.85 \times 10^{-15}\,{\rm s}^{-1}$).
  2. The spin temperature $T_S$ parameterizes the level population: $\frac{n_1}{n_0} = \frac{g_1}{g_0}e^{-\frac{h\nu_{21}}{k_B T_S}} = 3 e^{-\frac{T_*}{T_S}}$, where $T_* = h\nu_{21}/k_B = 0.068$ K.
  3. In steady state, $T_S$ is a weighted average of radiation temperature $T_\gamma$ and gas kinetic temperature $T_K$:
     $$T_S^{-1} = \frac{T_\gamma^{-1} + x_c T_K^{-1} + x_\alpha T_\alpha^{-1}}{1 + x_c + x_\alpha}$$
     where $x_c$ is the collisional coupling coefficient ($H-H$ and $H-e^-$ collisions) and $x_\alpha$ is the Wouthuysen-Field resonant Ly$\alpha$ scattering coupling.
  4. Regimes of 21cm cosmology:
     - *Dark Ages ($z \sim 30-200$)*: High density $\implies x_c \gg 1 \implies T_S \approx T_K$. Gas expands adiabatically ($T_K \propto (1+z)^2$) faster than CMB ($T_\gamma \propto 1+z$). Hence $T_S < T_\gamma \implies \delta T_b < 0$ (**absorption**).
     - *Cosmic Dawn ($z \sim 15-30$)*: Universe expands, collisions become inefficient ($x_c \to 0$). $T_S \to T_\gamma \implies \delta T_b \approx 0$. Then first stars ignite, emitting Ly$\alpha$ photons that trigger the Wouthuysen-Field effect ($x_\alpha \gg 1$), recoupling $T_S \to T_K$. Since gas is still cold, a deep absorption trough develops (probed by EDGES/HERA).
     - *Epoch of Heating & Reionization ($z \sim 6-15$)*: X-rays from first black holes heat gas so $T_K > T_\gamma \implies T_S > T_\gamma \implies \delta T_b > 0$ (**emission**), until UV photons ionize neutral hydrogen, setting $x_{\rm HI} \to 0$ and terminating the signal.

---

## Essential Observational Cosmology Formulas Quick Sheet

| Quantity / Law | Mathematical Expression | Physical Interpretation & Cosmological Role |
|---|---|---|
| **Sound Horizon at Decoupling** | $r_s(z_*) = \int_{z_*}^\infty \frac{c_s(z)}{H(z)} dz$ | Characteristic acoustic scale imprinted on CMB ($r_s \approx 144.4$ Mpc) |
| **Acoustic Multipole Peak** | $\ell_A = \frac{\pi D_A(z_*)}{r_s(z_*)} \approx 220$ | Spacing of acoustic peaks in CMB angular power spectrum |
| **Gunn-Peterson Optical Depth** | $\tau_{\rm GP}(z) \approx 4.9 \times 10^5 x_{\rm HI} \left(\frac{1+z}{7}\right)^{3/2}$ | Resonant Ly$\alpha$ absorption in diffuse neutral IGM |
| **21cm Brightness Temperature** | $\delta T_b \approx 27 x_{\rm HI} \left(1 - \frac{T_\gamma}{T_S}\right)\left(\frac{1+z}{10}\right)^{1/2}\,{\rm mK}$ | Observable intensity of neutral hydrogen relative to CMB |
| **Linear Growth Factor Equation** | $\ddot{D} + 2H\dot{D} - 4\pi G \bar{\rho}_m D = 0$ | Governs amplitude of linear density perturbations $\delta(z) = D(z)\delta_0$ |
| **Growth Rate Parameter** | $f(z) \equiv \frac{d\ln D}{d\ln a} \approx \Omega_m(z)^{0.55}$ | Relates peculiar velocity field to density perturbations via continuity |
| **Matter-Radiation Turnover** | $k_{\rm eq} = \frac{a_{\rm eq} H_{\rm eq}}{c} \approx 0.015\,h\,{\rm Mpc}^{-1}$ | Peak of the matter power spectrum $P(k)$ at horizon entry at equality |
| **Luminosity Distance** | $d_L(z) = (1+z) c \int_0^z \frac{dz'}{H(z')}$ | Relates intrinsic bolometric luminosity to observed flux |
| **Angular Diameter Distance** | $d_A(z) = \frac{d_L(z)}{(1+z)^2}$ | Etherington reciprocity theorem relating $d_A$ and $d_L$ |
