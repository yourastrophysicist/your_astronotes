---
layout: "default"
title: "Conservation of entropy in a comoving volume"
---
in the early universe, while interactions are fast enough to maintain thermal equilibrium, **the total entropy in a comoving volume is conserved**:
$$\frac{d(s a^3)}{dt} = 0 \quad \Leftrightarrow \quad s a^3 = \text{const}$$

with the entropy density
$$s = \frac{2\pi^2}{45}\, g_{*s}(T)\, T^3$$

---

## why entropy is conserved

in an adiabatic expansion (no entropy production), the comoving entropy of a fluid is conserved. the FRW universe with reversible interactions is, to a very good approximation, adiabatic.

violations occur only when:
- a phase transition with latent heat releases entropy
- a species annihilates and dumps its entropy into the rest of the bath
- a non-equilibrium decay process produces entropy

most of the standard model evolution conserves entropy precisely.

---

## practical use

since $s = (2\pi^2/45) g_{\ast s}(T) T^3$ and $s a^3 =$ const:
$$g_{*s}(T)\, T^3\, a^3 = \text{const}$$

so:
$$T \propto \frac{1}{a\, [g_{*s}(T)]^{1/3}}$$

across a smooth epoch with constant $g_{\ast s}$, this reduces to $T \propto 1/a$. across a transition where $g_{\ast s}$ drops (a species annihilating), $T$ falls more slowly than $1/a$, i.e., the photon temperature gets a "boost" from the absorbed entropy.

---

## the famous example - $T_\nu/T_\gamma = (4/11)^{1/3}$

this is the textbook application.

**before $e^\pm$ annihilation** ($T \gtrsim m_e/3 \sim 0.5$ MeV), the relativistic species in equilibrium include photons ($g = 2$), $e^-$ ($g = 2$), $e^+$ ($g = 2$), and three neutrinos × 2 helicities × 2 (ν, ν̄) = 6 fermionic dof.

if neutrinos have already decoupled but share $T_\gamma$:
$$g_{*s}(\text{before}) = 2 + \frac{7}{8}(2 + 2 + 6) = 2 + 7/8 \cdot 10 = 10.75$$

actually we want to think about this differently. the key step: after neutrino decoupling but before $e^\pm$ annihilation, neutrinos have temperature $T_\nu = T_\gamma$ but evolve **separately**. when $e^\pm$ annihilate at $T \sim m_e/3$, they dump their entropy *only* into photons, not into neutrinos.

let $T$ be the common temperature *just before annihilation* (when $e^\pm$ are still relativistic). entropy in the photon-electron-positron sector before annihilation:
$$s_{\gamma e e} \propto \left(2 + \frac{7}{8}\cdot 4\right) T^3 = \frac{11}{2} T^3$$

after annihilation, electrons/positrons have disappeared, photons inherit all that entropy:
$$s_\gamma \propto 2\, T_\gamma^3$$

equating (entropy conservation):
$$\frac{11}{2} T^3 = 2 T_\gamma^3 \quad \Rightarrow \quad T_\gamma = \left(\frac{11}{4}\right)^{1/3} T$$

meanwhile neutrinos, which decoupled before annihilation, kept $T_\nu = T$ throughout. so:

$$\boxed{\,\frac{T_\nu}{T_\gamma} = \left(\frac{4}{11}\right)^{1/3} \approx 0.714\,}$$

today, with $T_\gamma = 2.725$ K, this gives:
$$T_\nu \approx 1.95\,\text{K}$$

→ see [[Cosmic_inventory_neutrinos]] for the full discussion.

---

## connection to the baryon-to-photon ratio

the conservation of $n_b/s$ (baryon number per comoving volume) is what makes the **baryon-to-photon ratio** $\eta = n_b/n_\gamma$ approximately constant in time, except across transitions where $g_{\ast s}$ changes:
$$\eta = 1.8\, g_{*s}(T) \cdot \frac{n_b}{s}$$

after $e^\pm$ annihilation (everything settled), $g_{\ast s}$ is constant and $\eta$ is rigorously constant. this is why we can use the present-day $\eta \approx 6 \times 10^{-10}$ to compute BBN abundances at $T \sim 0.1$ MeV: by then $\eta$ is already at its present value.

→ see [[BBN_baryon_to_photon_ratio]].

---

## where it goes wrong

- it is $g_{\ast s}$, not $g_\ast$, that enters entropy conservation. they differ once neutrinos decouple.
- entropy is conserved only when no out-of-equilibrium process adds heat.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Thermal equilibrium in the early universe]]
- [[Decoupling and freeze-out]]
- [[BBN_baryon_to_photon_ratio]]
- [[Cosmic_inventory_neutrinos]]
- [[Brief thermal history]]
- [[Baumann_reference]] - chapter 3.2.3 has the rigorous treatment


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Entropy (statistical thermodynamics)**. "The concept entropy was first developed by German physicist Rudolf Clausius in the mid-nineteenth century as a thermodynamic property that predicts that certain spontaneous processes are irreversible or impossible. In statistical mechanics, entropy is formulated as a statistical property using probability theory." ([Wikipedia](https://en.wikipedia.org/wiki/Entropy_%28statistical_thermodynamics%29))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[BBN_baryon_to_photon_ratio]]
- [[CMB Spectral Distortions - What They Are and Where They Come From]]
- [[Cosmic_inventory_neutrinos]]
- [[Cosmic_inventory_photons_derivation]]
- [[Decoupling and freeze-out]]
- [[Matter vs radiation density scaling]]
- [[Number density and energy density at thermal equilibrium]]
- [[Temperature-time relation]]
- [[Thermal equilibrium in the early universe]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]

