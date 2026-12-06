---
layout: "default"
title: "Cosmic_inventory_neutrinos"
---
cosmic neutrinos are a thermal background of relic neutrinos, analogous to the CMB. **the cosmic neutrino background (CνB) has not been directly observed yet**, because the cross-section for detecting non-relativistic neutrinos with energies $\sim k_B T_\nu \sim 10^{-4}$ eV is absurdly small.

what we *do* know:
- solar and atmospheric neutrinos have been observed, revealing **neutrinos have nonzero masses**
- at least two of the three species are non-relativistic today
- they are **fermions**, weakly interacting

even though we cannot detect the CνB directly, neutrinos leave specific imprints on the CMB and on small-scale structure formation. these imprints constrain neutrino properties.

![intro-29.png](../../assets/images/intro-29.png)

---

## decoupling

at very early times, neutrinos were in thermal equilibrium with the rest of the plasma through weak interactions:
$$\nu + e^- \leftrightarrow \nu + e^-, \quad \nu + \bar\nu \leftrightarrow e^+ + e^-, \quad \dots$$

the weak interaction rate scales as $\Gamma_w \propto T^5$, while the Hubble expansion rate scales as $H \propto T^2$ in the radiation era. so the ratio:
$$\frac{\Gamma_w}{H} \sim \left(\frac{T}{1\,\text{MeV}}\right)^3$$

this falls below 1 at $T \sim 1$ MeV: neutrinos **decouple** at this temperature. after that they free-stream, no longer in thermal contact with the rest of the plasma.

---

## the temperature offset $T_\nu/T_\gamma$

shortly after neutrino decoupling, at $T \sim m_e/3$, electrons and positrons annihilate. their entropy is dumped into photons but **not** into neutrinos (which are already decoupled). this raises the photon temperature relative to the neutrino temperature:

conservation of entropy in a comoving volume gives
$$T_\nu = \left(\frac{4}{11}\right)^{1/3} T_\gamma$$

so today, with $T_\gamma = 2.725$ K, we expect
$$T_\nu \approx 1.95~\text{K}$$

(see [[Conservation of entropy in a comoving volume]] for the derivation.)

the neutrino number density today is then
$$n_\nu = \frac{3}{4} \times \frac{4}{11} n_\gamma = \frac{3}{11} n_\gamma \approx 115~\text{cm}^{-3}$$ per species.

---

## constraints on the neutrino mass

neutrinos that are non-relativistic today contribute to the matter budget. their effect on structure formation is to **suppress small-scale power**: free-streaming washes out perturbations on scales smaller than the neutrino's free-streaming length, which depends on the mass.

so combining CMB anisotropies + lensing + BAO constrains $\sum m_\nu$:

$$\boxed{\,\sum m_\nu < 0.12\,\text{eV} \quad (95\%\,\text{CL})\,}$$
$$\boxed{\,\Omega_\nu h^2 < 0.0012\,(95\%\,\text{CL})\,}$$

(Planck 2018 + lensing + BAO.)

three light neutrino species are assumed (the standard model count). additional sterile neutrino species would change $g_\ast$ during BBN and the CMB era, providing complementary constraints, see [[BBN_predictions]].

---

## why neutrinos matter for cosmology

even though their contribution to $\Omega$ is small, neutrinos:
- imprint a specific fingerprint on the **CMB damping tail** (high-$\ell$ region of the power spectrum)
- suppress power on scales smaller than their **free-streaming length**, leaving a measurable feature in the matter power spectrum
- contribute to $g_\ast$ during BBN, thereby influencing the n/p freeze-out and primordial $^4$He abundance (see [[BBN_predictions]])
- if any single neutrino is heavier than $\sim 0.1$ eV, it is non-relativistic today and contributes to $\Omega_m$

upcoming experiments (CMB-S4, Euclid, DESI, LiteBIRD) aim to push the bound on $\sum m_\nu$ down to $\sim 0.02$ eV, which would actually *measure* the neutrino mass scale (since the inverted hierarchy demands $\sum m_\nu \gtrsim 0.1$ eV). this is one of the most exciting cosmological measurements coming in the next decade.

---

## worked example

with $T_\nu = (4/11)^{1/3}T_\gamma = 1.95$ K, each flavour has $n = 112$ cm$^{-3}$, 336 in total. if they are non-relativistic today,

$$\Omega_\nu h^2 = \frac{\sum m_\nu}{93.1\ \text{eV}}$$

for the minimum mass from oscillations, $\sum m_\nu = 0.06$ eV, $\Omega_\nu = 0.06/(93.1 \times 0.454) = 0.0014$.

## where it goes wrong

- oscillations measure differences of squared masses, not the masses themselves.
- massive neutrinos are radiation early and matter late. they move from one column of the budget to the other.
- the cosmic neutrino background has not been detected directly.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Cosmic_inventory_overview]]
- [[Decoupling and freeze-out]]
- [[Conservation of entropy in a comoving volume]]
- [[BBN_predictions]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Cosmic neutrino background**. "The cosmic neutrino background is a proposed background particle radiation composed of neutrinos. They are sometimes known as relic neutrinos or sometimes abbreviated CNB or CνB, where the symbol ν is the Greek letter nu, standard particle physics symbol for a neutrino." ([Wikipedia](https://en.wikipedia.org/wiki/Cosmic_neutrino_background))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Conservation of entropy in a comoving volume]]
- [[Cosmic_inventory_overview]]
- [[Cosmic_inventory_photons_derivation]]
- [[Decoupling]]
- [[Hot vs cold dark matter]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]

