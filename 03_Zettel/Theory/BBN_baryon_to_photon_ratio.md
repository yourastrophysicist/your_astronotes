---
layout: "default"
title: "BBN_baryon_to_photon_ratio"
---
a critical cosmological number for nucleosynthesis: the **baryon-to-photon ratio**
$$\eta \equiv \frac{n_N}{n_\gamma}$$

(where $n_N$ is the total nucleon number density and $n_\gamma$ the photon number density.)

## definition

Wikipedia ([Baryon asymmetry](https://en.wikipedia.org/wiki/Baryon_asymmetry)) introduces $\eta$ as the quantity that "relates the overall number density difference between baryons and antibaryons" to the photon number density, and gives about 411 photons per cm$^3$ at the present CMB temperature.

the professor uses the inverse, the photon/baryon ratio, and calls $\eta$ "also the **entropy per baryon**" (course notes, Section 5, pp. 5.11-5.12, eq. [5.18]; Rodighiero slides, Chapter 5, slides 22-24). the point is that for every hydrogen atom there are about $10^9$ photons, and this number does not change with expansion.

## the professor's estimate

1. **photons.** the CMB dominates every extragalactic background in energy density (figure below). dividing its energy density $\varepsilon_\gamma \simeq 5.3\times10^{-13}$ erg cm$^{-3}$ [5.16] by a mean photon energy $h\nu$ with $\nu \simeq 2\times10^{11}$ Hz gives $n_\gamma \sim 411$ cm$^{-3}$. (my check: $5.3\times10^{-13}/(6.63\times10^{-27}\times2\times10^{11}) \approx 400$; the exact blackbody value is 410.7 cm$^{-3}$ at 2.7255 K.)
2. **baryons.** stars and galaxies give $\rho_{\rm stars} \simeq 5\times10^{-32}$ g cm$^{-3}$; the total baryon density is about 10 times more, $\rho_B \simeq 5\times10^{-31}$ g cm$^{-3}$; dividing by $m_H = 1.6\times10^{-24}$ g gives $n_B \simeq 3\times10^{-7}$ cm$^{-3}$.
3. **ratio.**
$$\eta = \frac{n_B}{n_\gamma} \approx 10^{-9} \qquad [5.18]$$
(my check: $3.1\times10^{-7}/411 = 7.6\times10^{-10}$; with Planck's $\Omega_bh^2 = 0.0224$, $6.1\times10^{-10}$.)
4. **invariance.** $n_\gamma$ and $n_B$ both scale as $a^{-3}$, so $\eta$ is a cosmic invariant as long as photons are not created or destroyed.

![obscos_deck_ch5_s22.png](../../assets/images/obscos_deck_ch5_s22.png)
*Spectral intensity $\nu I_\nu$ of the extragalactic background radiations today, from radio to gamma rays (CMB, far-IR FIB, near-IR/optical NIB, X-ray XRB, gamma-ray GRB). the CMB peak dominates by orders of magnitude, which is why only the CMB counts for $n_\gamma$ (Rodighiero slides, Chapter 5, slide 22; course notes, Section 5, p. 5.11).*

**why it matters in the course.** the same $10^9$ is used twice: it lowers the recombination temperature from 157 000 K to $\sim 3000$ K (see [[Recombination]]) and it delays deuterium survival from $2.5\times10^{10}$ K to $\sim 10^9$ K (see [[Big Bang nucleosynthesis]]). in both cases only one photon per baryon above threshold is enough, and the Wien tail holds that one photon down to $kT \approx E/20$-$27$.

likely oral questions:
1. *how many photons per baryon, and how do you estimate it?* $\sim 10^9$, from $n_\gamma \approx 411$ cm$^{-3}$ and $n_B \approx 3\times10^{-7}$ cm$^{-3}$.
2. *why is it called the entropy per baryon?* the photon number density is proportional to the entropy density ($s \approx 7\,n_\gamma$ today with neutrinos included, $s = 1.8\,g_{\ast s}\,n_\gamma$), so $n_\gamma/n_B$ is entropy per baryon up to a constant.
3. *why is it constant?* both densities dilute as $a^{-3}$, after $e^\pm$ annihilation.

---

## present-day value

a simple estimate gives $n_N = 1.38 \times 10^{-5}\,(\Omega_{0b} h^2)$ cm$^{-3}$ today, where $\Omega_{0b}$ is the baryon density parameter today.

with the photon number density $n_\gamma = (2\zeta(3)/\pi^2) T^3 \simeq 422$ cm$^{-3}$ at $T_0 = 2.725$ K (see [[Cosmic_inventory_photons]]):
$$\boxed{\,\eta = \frac{n_N}{n_\gamma} = 2.68 \times 10^{-8}\, (\Omega_{0b} h^2) \quad \text{today}\,}$$

> [!warning] 2.68 or 2.73? (check added 2026-10-20, by Claude, redo it yourself)
> The vault has both $2.68\times10^{-8}$ and $2.73\times10^{-8}$. The gap is the inputs, not the physics.
> - $n_\gamma = (2\zeta(3)/\pi^2)(k_B T/\hbar c)^3$ is $410.7$ cm$^{-3}$ at $T_0 = 2.7255$ K (Fixsen 2009) and $421.9$ cm$^{-3}$ at $2.75$ K. So the 422 above belongs to 2.75 K, not 2.725 K.
> - $n_N = \rho_{c}\,\Omega_{0b}/m = 1.878\times10^{-29}\,h^2\,\Omega_{0b}/m$ g cm$^{-3}$, which is $1.123\times10^{-5}$ with $m_p$ and $1.131\times10^{-5}$ with $m_u$ (in $\Omega_{0b}h^2$ cm$^{-3}$). The $1.38$ above looks like a typo for $1.13$, since $1.38/422$ would give $3.3\times10^{-8}$.
> - $T_0 = 2.7255$ K with $m_p$ gives $\eta = 2.734\times10^{-8}\,\Omega_{0b}h^2$. $T_0 = 2.75$ K with $m_u$ gives $2.681\times10^{-8}$. Use 2.73 with today's temperature.
> - Used in The Telescope Also Has a Selection Function.

with Planck's $\Omega_b h^2 \approx 0.0224$, this gives
$$\eta \approx 6 \times 10^{-10}$$

so the universe contains **about one nucleon per billion photons**. it is overwhelmingly photon-dominated by number.

![bbn-12.png](../../assets/images/bbn-12.png)

---

## why $\eta$ is approximately constant in time

the entropy density of the universe is
$$s = \frac{2\pi^2}{45}\, g_{*s}(T)\, T^3$$

so it scales like the number density of relativistic particles:
$$s = 1.8\, g_{*s}(T)\, n_\gamma$$

the quantity $n_N/s$ is just the *baryon number per comoving volume*, conserved unless something violates baryon number. so:
$$\eta = \frac{n_N}{n_\gamma} = 1.8\, g_{*s}(T) \cdot \frac{n_N}{s}$$

is **not strictly constant** in time, because $g_{\ast s}$ changes when species become non-relativistic and dump entropy into the rest of the plasma.

it **is** constant after $e^\pm$ annihilation (which transfers $e^\pm$ entropy to photons at $T \sim m_e/3 \sim 0.5$ MeV). after that, $g_{\ast s} =$ const and $n_\gamma \propto a^{-3}$ rigorously, so $n_N/n_\gamma$ is conserved.

since BBN happens at $T \sim 0.3$ to $0.1$ MeV (well after $e^\pm$ annihilation), we can treat $\eta$ as a constant equal to its present value during all of BBN.

![bbn-13.png](../../assets/images/bbn-13.png)

![bbn-14.png](../../assets/images/bbn-14.png)

---

## why the small $\eta$ delays nucleosynthesis

the NSE mass fractions (see [[BBN_NSE_initial_conditions]]) scale as
$$X_A \propto \eta^{A-1}$$

so for $\eta \sim 10^{-10}$:
- D ($A = 2$): $X_2 \propto \eta \sim 10^{-10}$, tiny suppression even when $T \ll B_D$
- $^4$He ($A = 4$): $X_4 \propto \eta^3 \sim 10^{-30}$, heavily suppressed at high T
- $^{12}$C ($A = 12$): $X_{12} \propto \eta^{11} \sim 10^{-110}$, negligible

→ **even when temperatures fall well below the binding energies, abundances stay tiny because of the small $\eta$.**

despite the binding energies being 1-8 MeV, the NSE abundances of nuclear species reach order unity only well below those binding energies, around 0.3 MeV. this is **due to the very high entropy of the universe** (small $\eta$), not the small binding energy of deuterium directly.

a quick estimate: nucleosynthesis is order unity for species $A$ at the temperature
$$T_{\rm NUCL} \approx \frac{B_A/(A - 1)}{\ln(\eta^{-1}) + 1.5\ln(m_N/T)}$$

so for D one finds $T_{\rm NUCL} \approx 0.07$ MeV, for $^3$He, 0.11 MeV, for $^4$He, 0.28 MeV. all far below the corresponding binding energies.

---

## $\eta$ as the master cosmological parameter for BBN

$\eta$ controls:
- when each light element starts to form ($T_{\rm NUCL}$ above)
- the final abundance of each light element ($X_A \propto \eta^{A-1}$)
- the predictions for D/H, $^3$He/H, $^4$He/H, $^7$Li/H

so measuring any one of those abundances precisely fixes $\eta$, and hence $\Omega_b h^2$. this is method 3 in [[Cosmic_inventory_baryons]].

agreement of $\Omega_b h^2$ from BBN with $\Omega_b h^2$ from CMB peaks is one of the great validations of the standard model.

---

## worked example

$\eta = 2.74 \times 10^{-8}\,\Omega_bh^2$. with $\Omega_bh^2 = 0.0224$, $\eta = 6.1 \times 10^{-10}$.

## where it goes wrong

- $\eta$ is constant only after electron-positron annihilation.

## sources

- course notes, Section 5, pp. 5.11-5.13, eqs. [5.16], [5.18]-[5.20]; Rodighiero slides, Chapter 5, slides 22-27.
- Wikipedia, [Baryon asymmetry](https://en.wikipedia.org/wiki/Baryon_asymmetry).
- Fixsen 2009, arXiv:0911.1955 ($T_0 = 2.72548 \pm 0.00057$ K); Planck Collaboration 2020, arXiv:1807.06209 ($\Omega_bh^2 = 0.0224 \pm 0.0001$).

## see also
- [[Brief thermal history]]
- [[Recombination]]
- [[Big Bang nucleosynthesis]]
- [[Observational_Cosmology_MOC]]

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[BBN_overview]]
- [[BBN_NSE_initial_conditions]]
- [[BBN_neutron_proton_ratio]]
- [[Cosmic_inventory_baryons]]
- [[Cosmic_inventory_photons]]
- [[Conservation of entropy in a comoving volume]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Baryon asymmetry|500](https://commons.wikimedia.org/wiki/Special:FilePath/ElectronPositronAnnihilation.svg?width=600)
*Annihilation of a electron and a positron creating an off shell photon which decays into an new electron positron pair* ([Commons file page](https://commons.wikimedia.org/wiki/File:ElectronPositronAnnihilation.svg), Dirk Hünniger, Joel Holdsworth, CC BY-SA 3.0, as used on the Wikipedia article [Baryon asymmetry](https://en.wikipedia.org/wiki/Baryon_asymmetry))

- **Baryon asymmetry**. "In physical cosmology, the baryon asymmetry problem, also known as the matter asymmetry problem or the matter–antimatter asymmetry problem, is the observed imbalance in baryonic matter and antibaryonic matter in the observable universe." ([Wikipedia](https://en.wikipedia.org/wiki/Baryon_asymmetry))
- **Big Bang Nucleosynthesis: 2015**. "Big-bang nucleosynthesis (BBN) describes the production of the lightest nuclides via a dynamic interplay among the four fundamental forces during the first seconds of cosmic time." ([arXiv:1505.01076](https://arxiv.org/abs/1505.01076))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[BBN_NSE_initial_conditions]]
- [[BBN_concordance_with_CMB]]
- [[BBN_neutron_proton_ratio]]
- [[BBN_predictions]]
- [[BBN_three_steps]]
- [[Baryogenesis]]
- [[Big Bang nucleosynthesis]]
- [[Conservation of entropy in a comoving volume]]
- [[Cosmic_inventory_photons_derivation]]
- [[Saha equation and recombination]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]

