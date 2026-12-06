---
layout: "default"
title: "Decoupling"
---
**decoupling** is the moment a particle species stops interacting with the rest of the cosmic plasma. its distribution **freezes** at that moment + free-streams thereafter. happens for different species at different epochs. for **photons**, decoupling at $z \sim 1100$ produces the CMB.

(companion: [[Photon decoupling and CMB]] + [[Decoupling and freeze-out]].)

## definition

Wikipedia: in cosmology, "decoupling is a period in the development of the universe when different types of particles fall out of thermal equilibrium" with each other, because the expansion makes their interactions less and less frequent ([Decoupling (cosmology)](https://en.wikipedia.org/wiki/Decoupling_(cosmology))).

the professor uses "decoupling" for the physical separation of matter and photons at recombination (course notes, Section 5, p. 5.8), and for neutrinos at $T \simeq 10^{10}$ K (p. 5.21; Rodighiero slides, Chapter 5, slide 38).

## the criterion

a species **decouples** when its interaction rate $\Gamma$ falls below the Hubble expansion rate $H$:
$$\Gamma(t) < H(t)$$

before this: many interactions per Hubble time, equilibrium maintained.
after: no interactions, free streaming.

## photon decoupling

photons interact with free electrons via Thomson scattering:
$$\Gamma_\gamma = n_e\,\sigma_T\,c$$

with $n_e$ free-electron density + $\sigma_T = 6.65 \times 10^{-25}$ cm$^2$.

while $X_e \sim 1$ (full ionisation), $n_e$ is high + $\Gamma \gg H$. tightly coupled.

once recombination depletes $n_e$ by $\sim 10^4$ (electrons bound in atoms), $\Gamma$ drops below $H$. photons decouple.

happens around $z \sim 1100$, $T \sim 0.26$ eV.

## the professor's argument: equilibrium held at all earlier times

the notes (pp. 5.18-5.19) show that the perfect CMB blackbody at $z_{\rm rec}$ implies equilibrium at every earlier epoch, by comparing two timescales in the radiation era.

1. **expansion time.** $\tau_{\rm dyn} \sim (G\rho)^{-1/2}$ with $\rho \propto a^{-4}$ and $a \propto t^{1/2}$ gives $\tau_{\rm dyn} \propto a^2 \propto t$; equivalently $\tau_H = H^{-1} = a/\dot a = 2t \propto a^2$.
2. **collision time.** $\tau_{\rm coll} = 1/(n\sigma c)$ with $n \propto a^{-3}$ and $\sigma \simeq \sigma_T$ gives $\tau_{\rm coll} \propto a^3 \propto t^{1.5}$.
3. **ratio.** $\tau_{\rm coll}/\tau_H \propto t^{1.5}/t = t^{0.5} \propto a$. the ratio grows with time.
4. **conclusion.** since $\tau_{\rm coll} \ll \tau_H$ at recombination (the blackbody proves it), $\tau_{\rm coll} \ll \tau_H$ held at every $t < t_{\rm rec}$.

this is the justification for treating the whole pre-recombination universe as a fluid in thermodynamic equilibrium, which the notes then use for nucleosynthesis.

## photon free streaming

after decoupling:
- mean free path $\to \infty$.
- distribution **frozen** at recombination temperature.
- redshifted as photons traverse expanding universe.
- observed today as the **CMB** at $T_0 = 2.725$ K.

so the CMB is a **fossil** of the last scattering moment.

## neutrino decoupling

neutrinos decouple much earlier. at $T \sim 1$ MeV ($z \sim 10^{10}$, $t \sim 1$ s):
$$\Gamma_\nu = n\sigma_W c \propto G_F^2 T^5$$

(with $G_F$ Fermi constant). $\Gamma_\nu$ falls faster than $H \propto T^2$ in radiation era. crossover at $T \sim 1$ MeV.

after decoupling, neutrinos free-stream. cosmic neutrino background (CνB) remains, predicted at $T_\nu = (4/11)^{1/3} T_\gamma \approx 1.95$ K today.

(the $(4/11)^{1/3}$ comes from $e^\pm$ annihilation reheating photons but not neutrinos. see Q19 - radiation universe.)

## dark matter decoupling

cold dark matter (WIMP-like) decouples when Boltzmann-suppressed annihilations stop:
$$\Gamma_\chi = n_\chi\langle\sigma v\rangle$$

happens at $T \sim m_\chi/20$ (Boltzmann suppression). leaves a **relic abundance**:
$$\Omega_\chi h^2 \sim 0.1 \cdot (3 \times 10^{-26}\,\text{cm}^3/\text{s})/\langle\sigma v\rangle$$

the **WIMP miracle**: weak-scale cross sections give the right relic. partial of the original motivation for WIMP dark matter, though direct-detection experiments have ruled out much of the parameter space.

see Dark matter relics, WIMP miracle.

## the universal pattern

every species in the cosmic plasma:
1. **interacts strongly + thermally** when $\Gamma \gg H$.
2. **decouples** when $\Gamma$ falls below $H$.
3. **free-streams** thereafter.
4. **redshifts** with the expansion.

so the universe has a **history of decouplings**:
- top quark decouples at $T \sim 100$ GeV.
- bottom quark at $\sim 5$ GeV.
- W/Z at $\sim 80$ GeV.
- charm at $\sim 1$ GeV.
- QCD transition at $\sim 200$ MeV.
- $\pi$ at $\sim 100$ MeV.
- neutrinos at $\sim 1$ MeV.
- $e^\pm$ annihilation at $\sim 0.5$ MeV.
- nucleons at much earlier (BBN at $\sim 1$ MeV).
- photons at $\sim 0.26$ eV.

each leaves a frozen relic abundance, observable today (CMB, $C\nu B$, dark matter halos, etc.).

## where it goes wrong

- decoupling is about the photons. recombination is about the gas.
- the professor's 5.8 uses "recombination" and "decoupling" as synonyms; in a precise answer, recombination ($x_e$ drops) comes slightly before photon decoupling ($\Gamma_T < H$), and the gas temperature stays coupled to the CMB through residual electrons even longer.

## what the professor stresses

- before recombination, collisions are so frequent that matter and radiation are in complete thermodynamic equilibrium, "demonstrated by the perfect Planck spectrum of the CMB" (slide 16).
- $\tau_{\rm coll}/\tau_H$ grows with time, so equilibrium at $z_{\rm rec}$ means equilibrium before (notes p. 5.19).
- neutrinos decouple when the weak rate drops below the expansion rate, and their background ends colder than the CMB (slide 38).

likely oral question: *how do you know the early universe was in thermal equilibrium?* the CMB is a blackbody at $z_{\rm rec}$, and $\tau_{\rm coll}/\tau_H$ was smaller at all earlier times.

## sources

- course notes, Section 5, pp. 5.8, 5.18-5.19, 5.21.
- Rodighiero slides, Chapter 5, slides 15-16, 38.
- Wikipedia, [Decoupling (cosmology)](https://en.wikipedia.org/wiki/Decoupling_(cosmology)).

## see also

- [[Photon decoupling and CMB]]
- [[Decoupling and freeze-out]]
- [[Recombination]]
- [[Saha equation and recombination]]
- [[Brief thermal history]]
- [[Transition epochs]]
- [[CMB - discovery and blackbody spectrum]]
- [[Adiabatic cooling of radiation and matter]]
- Dark matter relics, WIMP miracle
- [[Cosmic_inventory_neutrinos]]
- Q19 - radiation universe
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Decoupling (cosmology)**. "In cosmology, decoupling is a period in the development of the universe when different types of particles fall out of thermal equilibrium with each other. This occurs as a result of the expansion of the universe, as their interaction rates decrease (and mean free paths increase) up to this critical point." ([Wikipedia](https://en.wikipedia.org/wiki/Decoupling_%28cosmology%29))
- **Cosmic Microwave Background Anisotropies**. "Cosmic microwave background (CMB) temperature anisotropies have and will continue to revolutionize our understanding of cosmology." ([arXiv:astro-ph/0110414](https://arxiv.org/abs/astro-ph/0110414))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Big Bang nucleosynthesis]]
- [[Phase transitions]]
- [[Recombination]]
- [[Observational_Cosmology_MOC]]

