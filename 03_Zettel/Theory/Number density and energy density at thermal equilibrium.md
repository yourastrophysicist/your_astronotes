---
layout: "default"
title: "Number density and energy density at thermal equilibrium"
---
at temperatures where a species is in thermal equilibrium with the rest of the universe, its phase-space density follows the Bose-Einstein or Fermi-Dirac distribution (see [[Thermal equilibrium in the early universe]]). integrating gives clean expressions for **number density**, **energy density**, and **pressure**.

---

## relativistic limit ($T \gg m$)

assuming negligible chemical potential ($\mu \approx 0$):

**bosons** with $g$ internal degrees of freedom:
$$n = \frac{\zeta(3)}{\pi^2}\, g\, T^3$$
$$\rho = \frac{\pi^2}{30}\, g\, T^4$$
$$p = \frac{1}{3}\rho \quad (\text{equation of state for radiation})$$

**fermions** (extra factor $7/8$ on energy density, $3/4$ on number density):
$$n = \frac{3}{4} \cdot \frac{\zeta(3)}{\pi^2}\, g\, T^3$$
$$\rho = \frac{7}{8} \cdot \frac{\pi^2}{30}\, g\, T^4$$
$$p = \frac{1}{3}\rho$$

with $\zeta(3) \approx 1.20206$.

---

## non-relativistic limit ($T \ll m$)

both bosons and fermions reduce to Maxwell-Boltzmann:
$$n = g\left(\frac{m T}{2\pi}\right)^{3/2} e^{-m/T}$$

(times $e^{\mu/T}$ if $\mu \neq 0$.) the **exponential Boltzmann suppression** $e^{-m/T}$ kicks in once $T$ drops below $m$.

energy density:
$$\rho \approx m\, n$$
(rest-mass energy dominates, kinetic correction is small.)

pressure:
$$p = n T \ll \rho$$
(non-relativistic, "dust-like" equation of state $w = p/\rho \approx 0$.)

---

## the effective relativistic degrees of freedom $g_\ast$

summing over all species in equilibrium:
$$\rho_{\rm rad} = \frac{\pi^2}{30}\, g_*(T)\, T^4$$

with
$$g_*(T) = \sum_{\rm bosons} g_i \left(\frac{T_i}{T}\right)^4 + \frac{7}{8}\sum_{\rm fermions} g_i \left(\frac{T_i}{T}\right)^4$$

(allowing different species to have different temperatures $T_i$ if they have decoupled.)

example values:
| epoch | $T$ | $g_\ast$ |
|---|---|---|
| today | $T_0 = 2.725$ K | small (just photons + decoupled $\nu$) |
| just before $e^\pm$ annihilation | $\sim 1$ MeV | $10.75$ |
| just after | $\sim 0.5$ MeV | $3.36$ |
| above QCD transition | $\gtrsim 200$ MeV | $\sim 61.75$ |
| above electroweak transition | $\gtrsim 100$ GeV | $\sim 106.75$ |

each mass threshold (top, $W/Z$, Higgs, etc.) drops $g_\ast$ by removing dof from the relativistic bath.

---

## the effective entropy degrees of freedom $g_{\ast s}$

separately useful: the **entropy density**
$$s = \frac{\rho + p}{T} = \frac{2\pi^2}{45}\, g_{*s}(T)\, T^3$$

with
$$g_{*s}(T) = \sum_{\rm bosons} g_i \left(\frac{T_i}{T}\right)^3 + \frac{7}{8}\sum_{\rm fermions} g_i \left(\frac{T_i}{T}\right)^3$$

note: $g_{\ast s}$ uses **cubes** of the temperature ratio, $g_\ast$ uses **fourths**. they coincide when all species share the photon temperature, but differ after neutrino decoupling.

→ see [[Conservation of entropy in a comoving volume]].

---

## the Friedmann equation for radiation domination

in the radiation-dominated era ($z \gtrsim 3300$), the universe is dominated by relativistic species. the Friedmann equation:
$$H^2 = \frac{8\pi G}{3}\rho_{\rm rad} = \frac{8\pi G}{3} \cdot \frac{\pi^2}{30}\, g_*(T)\, T^4$$

so:
$$H \propto g_*^{1/2}\, T^2$$

with $T \propto 1/a$ (entropy conservation), this gives $a \propto t^{1/2}$ and a **temperature-time relation**:
$$T \approx \frac{1}{\sqrt{2 t}\, [(8\pi^3/90)\, g_*]^{1/4}/M_{\rm Pl}^{1/2}}$$

equivalently:
$$T^2 t \approx \frac{M_{\rm Pl}}{2 \sqrt{(8\pi^3/90) g_*}}$$

with $M_{\rm Pl} = (8\pi G)^{-1/2}$ the reduced Planck mass.

→ see [[Temperature-time relation]] for the worked-out form.

---

## worked example

photons at $T_0 = 2.725$ K, with $g = 2$:

$$n_\gamma = \frac{2\zeta(3)}{\pi^2}\left(\frac{k_BT}{\hbar c}\right)^3 = 0.2436 \times (1.19 \times 10^{3}\ \text{m}^{-1})^3 = 4.1 \times 10^8\ \text{m}^{-3}$$

410 photons per cm$^3$. the mean energy per photon is $2.70\,k_BT = 6.3 \times 10^{-4}$ eV.

## where it goes wrong

- fermions get $3/4$ in number and $7/8$ in energy relative to bosons with the same $g$.
- these formulas are for relativistic species. non-relativistic ones are suppressed by $e^{-m/T}$.
- $g$ counts internal states: 2 for the photon, 2 for each neutrino and antineutrino pair per flavour.

<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Maxwell–Boltzmann statistics|500](https://commons.wikimedia.org/wiki/Special:FilePath/Maxwell-Boltzmann_distribution_1.png?width=600)
*Maxwell-Boltzmann distribution* ([Commons file page](https://commons.wikimedia.org/wiki/File:Maxwell-Boltzmann_distribution_1.png), User:Superborsuk, CC BY-SA 3.0, as used on the Wikipedia article [Maxwell–Boltzmann statistics](https://en.wikipedia.org/wiki/Maxwell%E2%80%93Boltzmann_statistics))

- **Maxwell–Boltzmann statistics**. "In statistical mechanics, Maxwell–Boltzmann statistics describes the distribution of classical material particles over various energy states in thermal equilibrium. It is applicable when the temperature is high enough or the particle density is low enough to render quantum effects negligible." ([Wikipedia](https://en.wikipedia.org/wiki/Maxwell%E2%80%93Boltzmann_statistics))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Thermal equilibrium in the early universe]]
- [[Conservation of entropy in a comoving volume]]
- [[Temperature-time relation]]
- [[Brief thermal history]]
- [[BBN_overview]]



## Linked References

- [[Boltzmann equation in spectroscopy]]
- [[CMB Spectral Distortions - What They Are and Where They Come From]]
- [[Cosmic_inventory_photons_derivation]]
- [[Partition function]]
- [[Temperature-time relation]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]


