---
layout: "default"
title: "ΛCDM current parameters"
---
# standard ΛCDM parameters

up: [[Observational_Cosmology_MOC]] · [[Fundamentals_Astrophysics_Cosmology_MOC]]

the **current standard dynamical model**: a flat universe with cold dark matter, baryons, radiation and a cosmological constant, fixed by six parameters.

## definition

Wikipedia ([Lambda-CDM model](https://en.wikipedia.org/wiki/Lambda-CDM_model)): "The Lambda-CDM, Lambda cold dark matter, or ΛCDM model is the standard form of the Big Bang theory of cosmology". "the model postulates a cosmological constant, denoted by lambda (Λ), associated with dark energy, cold dark matter, denoted by CDM as well as ordinary matter."

the professor (notes Section 0, p. 0.31, "The current standard dynamical model of the Universe"; Rodighiero slides, Chapter 0, slide 56): "a vast variety of high-precision cosmological observations ... have determined the cosmological parameters to assume the following approximate values":
$$H_0 \simeq 70~\text{km/s/Mpc}, \quad \Omega_m \simeq 0.3, \quad \Omega_\Lambda \simeq 0.7, \quad \Omega_\gamma \simeq 0.001$$
these round values are the ones to use in exam estimates. the $\Omega_\gamma$ value is too large: the CMB gives $\Omega_\gamma \approx 5\times10^{-5}$ and all radiation $\Omega_r \approx 9\times10^{-5}$ (my check, see [[Density parameters]]).

![obscos_notes_s0_p031.png](../../assets/images/obscos_notes_s0_p031.png)
*Scale factor against time in the standard model: radiation era $a \sim t^{0.5}$, equivalence at $z \sim 3000$, matter era $a \sim t^{2/3}$, transition to the $\Lambda$-dominated phase at $z \sim 0.7$ (course notes, Section 0, p. 0.31; Rodighiero slides, Chapter 0, slide 56). the label "$a(t) \sim \exp(\Lambda t/3)$" should read $\exp(\sqrt{\Lambda/3}\,t)$.*

the three phases in the figure:
- radiation, $a \propto t^{1/2}$, until equality at $z_{\rm eq} = 3387$ (Planck 2018; "$z \sim 3000$" in the notes);
- matter, $a \propto t^{2/3}$;
- $\Lambda$, exponential, with acceleration from $z_{\rm acc} \approx 0.6$-$0.7$ and $\Lambda$-matter equality at $z \approx 0.3$ (see [[Deceleration parameter]]).

## Planck 2018 baseline parameters

six primary parameters from the Planck 2018 temperature, polarization and lensing data (TT,TE,EE+lowE+lensing):

| parameter | symbol | Planck 2018 | physical meaning |
|---|---|---|---|
| physical baryon density | $\Omega_b h^2$ | $0.02237 \pm 0.00015$ | relative heights of odd and even acoustic peaks |
| physical cold dark matter density | $\Omega_c h^2$ | $0.1200 \pm 0.0012$ | depth of potential wells, equality redshift |
| acoustic scale angle | $100\,\theta_{\rm MC}$ | $1.04092 \pm 0.00031$ | approximation to $\theta_\ast = r_\ast/D_M(z_\ast)$, the angle of the sound horizon at last scattering |
| reionization optical depth | $\tau$ | $0.0544 \pm 0.0073$ | Thomson scattering by the reionized IGM ($z_{\rm re} \approx 7.7$) |
| scalar spectral index | $n_s$ | $0.9649 \pm 0.0042$ | tilt of the primordial spectrum ($n_s < 1$ as in slow-roll inflation) |
| primordial amplitude | $\ln(10^{10} A_s)$ | $3.044 \pm 0.014$ | amplitude at $k_0 = 0.05$ Mpc$^{-1}$ |

the abstract rounds these to $\Omega_c h^2 = 0.120 \pm 0.001$, $\Omega_b h^2 = 0.0224 \pm 0.0001$, $n_s = 0.965 \pm 0.004$, $\tau = 0.054 \pm 0.007$, $100\theta_\ast = 1.0411 \pm 0.0003$.

## derived parameters

same data combination:
- $H_0 = 67.36 \pm 0.54$ km/s/Mpc (abstract: $67.4 \pm 0.5$).
- $\Omega_m = 0.3153 \pm 0.0073$ (abstract: $0.315 \pm 0.007$).
- $\Omega_\Lambda = 0.6847 \pm 0.0073$.
- $\sigma_8 = 0.8111 \pm 0.0060$.
- sound horizon at the drag epoch $r_d = 147.09 \pm 0.26$ Mpc (the BAO ruler).
- age $t_0 = 13.797 \pm 0.023$ Gyr.

with BAO added, the curvature is $\Omega_K = 0.0007 \pm 0.0019$ and the age $13.787 \pm 0.020$ Gyr; the neutrino mass bound is $\sum m_\nu < 0.12$ eV.

## other probes

- DESI 2024 BAO + CMB: $\Omega_m = 0.307 \pm 0.005$, $H_0 = 67.97 \pm 0.38$ km/s/Mpc; a $2.5\sigma$-$3.9\sigma$ preference for evolving dark energy when SNe are added ([[DESI_2024_BAO_Cosmological_Constraints]]).
- Pantheon+ SNe alone, flat: $\Omega_M = 0.334 \pm 0.018$ (Brout et al. 2022).

## the Hubble tension

the local distance ladder (SH0ES, Riess et al. 2022):
$$H_0 = 73.04 \pm 1.04~\text{km s}^{-1}\,\text{Mpc}^{-1}$$
disagrees with Planck at about $5\sigma$. proposed fixes include early dark energy, extra relativistic species, or unrecognized ladder systematics.

## what the professor stresses

- the round values $70$, $0.3$, $0.7$ as "the current standard dynamical model" (p. 0.31).
- the three-phase history of $a(t)$ (p. 0.31), and the comparison with EdS, open and flat-small-$\Lambda$ models (p. 0.32, see [[Various models of the universe]]).

## likely oral questions

- *give the standard cosmological parameters.* $H_0 \approx 70$, $\Omega_m \approx 0.3$, $\Omega_\Lambda \approx 0.7$, flat; Planck: $67.4$, $0.315$, $0.685$.
- *describe the expansion history.* radiation, equality $z \approx 3400$, matter, acceleration from $z \approx 0.7$.
- *what is the Hubble tension?* $73$ vs $67$ km/s/Mpc.

## where it goes wrong

- mixing parameter sets from different data combinations (e.g. $H_0$ without BAO and age with BAO).
- quoting $\Omega_\gamma \simeq 0.001$ from the notes in a calculation of $z_{\rm eq}$; it gives $z_{\rm eq} \approx 300$, ten times too low (my check).
- $100\theta_{\rm MC}$ and $100\theta_\ast$ are slightly different quantities.

## sources

- course notes, Section 0, pp. 0.31-0.32
- Rodighiero slides, Chapter 0, slides 56-57
- Wikipedia, [Lambda-CDM model](https://en.wikipedia.org/wiki/Lambda-CDM_model)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)
- DESI Collaboration 2024 VI, [arXiv:2404.03002](https://arxiv.org/abs/2404.03002)
- Brout et al. 2022, [arXiv:2202.04077](https://arxiv.org/abs/2202.04077)
- Riess et al. 2022, [arXiv:2112.04510](https://arxiv.org/abs/2112.04510)

## connections

- thermal context: [[Brief thermal history]], [[CMB power spectrum]]
- distances: [[Supernova Hubble diagram]], [[Distance ladder derivations]], [[Radial comoving distance]]
- dynamics: [[Density parameters]], [[Friedmann solutions]], [[Various models of the universe]]

## changes 2026-11-29

- age corrected to $13.797 \pm 0.023$ Gyr for the stated data combination (old $13.787 \pm 0.020$ is the +BAO value) and $\Omega_K$ attributed to +BAO; $\theta_\ast$ described as $r_\ast/D_M$ (comoving), not $r_s/d_A$; added the professor's standard model, figure, DESI and Pantheon+ values, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Lambda-CDM model**. "The Lambda-CDM, Lambda cold dark matter, or ΛCDM model is the standard form of the Big Bang theory of cosmology governing the chronology of the universe. As implied by its name, the model postulates a cosmological constant, denoted by lambda (Λ), associated with dark energy, cold dark matter, denoted by CDM as well as ordinary matter." ([Wikipedia](https://en.wikipedia.org/wiki/Lambda-CDM_model))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Big Bang nucleosynthesis]]
- [[CMB anisotropies]]
- [[CMB power spectrum]]
- [[Cosmological inflation]]
- [[Cosmology calculator - how to use H0 Omega_m Omega_Lambda to get dL dA t_lookback]]
- [[Curvature-dynamics relation]]
- [[Deceleration parameter]]
- [[Density parameters]]
- [[Intergalactic medium]]
- [[Lensing as a cosmological probe]]
- [[Lyman-alpha forest]]
- [[MOND]]
- [[Missing baryons]]
- [[Polarization E and B modes]]
- [[Reionization]]
- [[Strong vs weak lensing]]
- [[Transition epochs]]
- [[Various models of the universe]]
- [[Observational_Cosmology_MOC]]
