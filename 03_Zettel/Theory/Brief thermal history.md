---
layout: "default"
title: "Brief thermal history"
---
the **thermal history of the universe** is the sequence of equilibrium states, decouplings and phase changes that the cosmic fluid went through as it expanded and cooled, from the quantum gravity wall down to today.

## definition

Wikipedia: "The chronology of the universe describes the history and future of the universe according to the current understanding" of physical cosmology, with a radiation-dominated era lasting from inflation to about 47 000 yr ($z \approx 3600$) ([Chronology of the universe](https://en.wikipedia.org/wiki/Chronology_of_the_universe)).

the professor's framing (course notes, Section 5, p. 5.1; Rodighiero slides, Chapter 5, slides 1-3): the whole thermal history follows from the **first law of thermodynamics applied to a comoving volume**, $dE = -p\,dV$ [5.1], with $E = (\rho_m + \rho_\gamma)c^2 V$ and $V \propto a^3$. this gives one equation [5.3]-[5.6],
$$\frac{d}{dt}(\rho_m a^3) + \frac{1}{a}\frac{d}{dt}(\rho_\gamma a^4) = 0,$$
"the fundamental equation with which we can study the fundamental aspects of the thermal history of the Universe". everything else (equivalence, recombination, nucleosynthesis) is built on it. $\Lambda$ is left out because it does no work.

the redshift cone picture of the same history:

![intro-38.png](../../assets/images/intro-38.png)

---

## reading the cone, today to early times

| epoch | temperature / energy | redshift | age | what happens |
|---|---|---|---|---|
| **today** | $T_0 = 2.725$ K | $z = 0$ | 13.8 Gyr | dark energy dominates, life on Earth |
| **acceleration** | $\sim 10^{-3}$ eV | $z \sim 0.7$ | $\sim 6.5$ Gyr ago | $\Lambda$ takes over, $\ddot a > 0$ |
| **galaxy formation era** | meV | $z \sim$ a few | $\sim 3$ Gyr | star formation peaks |
| **earliest visible galaxies** | meV | $z \sim 10$ | $\sim 500$ Myr | reionization (see [[Reionization]]) |
| **recombination** | $T \sim 0.25$ eV | $z_{\rm rec} \sim 1100$ | $\sim 4 \times 10^5$ yr | atoms form, CMB decouples |
| **matter domination** | $T \sim 0.7$ eV | $z_{\rm eq} \sim 3300$ | $\sim 50\,000$ yr | $\rho_m = \rho_\gamma$, gravitational collapse begins on small scales |
| **nucleosynthesis** | $T \sim 0.1\text{-}1$ MeV | - | 3 minutes | light elements created (see [[BBN_overview]]) |
| **quark-hadron transition** | $T \sim 1$ GeV | - | 1 μs | protons and neutrons form |
| **electroweak transition** | $T \sim 100$ GeV | - | 0.01 ns | EM and weak forces differentiate, supersymmetry breaking?, dark matter production? |
| **grand unification transition** | $T \sim 10^{16}$ GeV | - | $10^{-35}$ s | EM-weak and strong differentiate, baryogenesis? |
| **inflation** | $T \gtrsim 10^{16}$ GeV | - | $10^{-35}$ s | exponential expansion, quantum fluctuations stretched |
| **quantum gravity wall** | $T \sim 10^{19}$ GeV | - | $10^{-43}$ s | spacetime description breaks down |

at $T > 10^{19}$ GeV (Planck energy) we cannot describe spacetime classically. above that lies the regime of quantum gravity, beyond the reach of any current theory.

---

## three regimes

energy densities scale as $\rho_m \propto a^{-3}$, $\rho_\gamma \propto a^{-4}$, $\rho_\Lambda =$ const. so the universe goes through three distinct dynamical phases:

- **radiation-dominated** ($z \gtrsim 3300$): $a(t) \propto t^{1/2}$, photons and relativistic neutrinos rule
- **matter-dominated** ($0.7 \lesssim z \lesssim 3300$): $a(t) \propto t^{2/3}$, structures grow gravitationally
- **Λ-dominated** ($z \lesssim 0.7$): $a(t) \propto e^{Ht}$, accelerated expansion

the matter-radiation equality scale is what determines the turnover of the matter power spectrum (see [[Matter power spectrum and BAO]]).

---

## the professor's route through Section 5

the notes build the history in this order, each step using the previous one:

1. **scaling laws** from [5.6]: $\rho_m \propto a^{-3}$ [5.7], $\rho_\gamma \propto a^{-4}$ [5.8]. see [[Matter vs radiation density scaling]].
2. **equivalence**: $1+z_{\rm eq} = \rho_{m0}/\rho_{\rm rel,0} \simeq 3.0\times10^{-30}/9\times10^{-34} \simeq 3300$ [5.26], $T_{\rm eq} \simeq 8200$ K [5.27], $t_{\rm eq} \simeq 65\,000$ yr [5.28]. see [[Matter radiation equality]].
3. **radiation-dominated dynamics**: $a \propto t^{1/2}$ [5.11], calibrated at equality into $t[{\rm s}] \simeq (1.1\times10^{10}\,{\rm K}/T)^2 = (1\,{\rm MeV}/kT)^2$ [5.32]. see [[Temperature-time relation]].
4. **temperatures**: $T_\gamma \propto a^{-1}$ [5.15], $T_m \propto a^{-2}$ after decoupling. see [[Adiabatic cooling of radiation and matter]].
5. **photon/baryon ratio** $n_\gamma/n_B \sim 10^9$ [5.18]. see [[BBN_baryon_to_photon_ratio]].
6. **recombination** at $T \simeq 3000$ K, $z \simeq 1100$, $t \simeq 380\,000$ yr [5.21], [5.30], not at the naive 157 000 K. see [[Recombination]].
7. **equilibrium before recombination**: $\tau_{\rm coll}/\tau_H \propto t^{0.5} \propto a$, so if collisions beat expansion at $z_{\rm rec}$ they did so at all earlier times (notes p. 5.18-5.19). see [[Decoupling]].
8. **primordial nucleosynthesis**: $n/p$ freeze-out [5.35]-[5.36], deuterium bottleneck, $Y \simeq 0.24$ [5.38], $\Omega_b$ from D [5.40]. see [[Big Bang nucleosynthesis]] and [[BBN_neutron_proton_ratio]].

![obscos_deck_ch5_s28.png](../../assets/images/obscos_deck_ch5_s28.png)
*Figure 3(C) of the course: the scale factor $a(t)$ through the three phases, radiation dominated with $a \propto t^{0.5}$, matter dominated with $a \propto t^{2/3}$ after equivalence at $z \sim 3000$, and $\Lambda$ dominated, $a \propto \exp(\sqrt{\Lambda/3}\,t)$ (written $\exp(\Lambda t/3)$ on the slide), after $z \sim 0.7$ (Rodighiero slides, Chapter 5, slide 28; course notes, Section 5, p. 5.15).*

### the professor's worked numbers (notes p. 5.17-5.18)

| epoch | $T$ | $z$ | baryon density |
|---|---|---|---|
| recombination | 3000 K | $\simeq 1080$ | $\simeq 300$ atoms cm$^{-3}$ |
| equivalence | 8200 K | $\simeq 3000$ | $\simeq 6000$ atoms cm$^{-3}$ |
| $t = 1$ s | $\sim 10^{10}$ K | $\sim 4\times10^9$ | $\sim 30$ kg m$^{-3}$ |
| $t \simeq 3$ min | $\sim 10^9$ K | $\sim 4\times10^8$ | $\sim 30$ g m$^{-3}$ |

checks (my check): $\rho_{b,0} = 5\times10^{-31}$ g cm$^{-3}$ times $(4\times10^9)^3$ is $3.2\times10^{-2}$ g cm$^{-3}$ = 32 kg m$^{-3}$, about 30 times below water (the notes say 100 times). and $T_{\rm eq} = 2.728 \times 3300 \approx 9000$ K, the 8200 K in [5.27] corresponds to $1+z = 3000$.

## the central observable epochs

three observational windows pierce this timeline:

1. **CMB** ($z \sim 1100$, recombination/decoupling) - see [[Cosmic_inventory_photons]]
2. **BBN** ($T \sim 0.1\text{-}1$ MeV, three minutes) - see [[BBN_overview]]
3. **galaxy surveys** ($z \lesssim 10$) - see [[Observational_Cosmology_MOC]]

between BBN and the CMB there is a "blind" epoch I cannot probe directly with photons, because the universe is opaque before recombination. but I can read it indirectly through CMB anisotropies, BBN abundances, and the structure of the matter power spectrum at late times.

---

## what we want to learn from this picture

the slide says it well:
> we seek information about very early times and very high energies, $E$ up to $10^{16}$ GeV.

at energies above what any accelerator can reach, the early universe is the only laboratory we have. observational cosmology is high-energy physics on a different scale. we measure $\Omega_b h^2$ at the per-mille level from CMB peaks, then read it back into nuclear cross sections at $T \sim 0.1$ MeV. the universe is a precision instrument.

---

## worked example

$t \simeq 1\ \text{s}\,(T/1\ \text{MeV})^{-2}$ in the radiation era, with $g_\ast \approx 10$:

- $T = 1$ MeV: 1 s, neutrinos decouple
- $T = 0.1$ MeV: 100 s, nuclei form
- $T = 0.3$ eV: the formula fails, the universe is matter dominated, and the true age is 380 000 yr

## where it goes wrong

- the temperature of photons falls as $1/a$, except when a species annihilates and heats them.
- the times of events are model dependent above about 1 GeV, where no laboratory reaches.
- using $a \propto t^{2/3}$ from equivalence to compute $t_{\rm rec}$. the notes warn this is wrong because of $\Lambda$ at late epochs; the full integral gives $380\,000$ yr [5.30].
- quoting $z_{\rm eq} \approx z_{\rm rec}$. they are close (3300 vs 1100) but matter already dominates at recombination.

## what the professor stresses

- one equation, the adiabatic first law [5.6], drives the whole history (notes p. 5.2, slides 3-4).
- the radiation era is not Einstein-de Sitter: $a \propto t^{1/2}$, not $t^{2/3}$ (slide 6).
- the numbers to know: $z_{\rm eq} \simeq 3300$, $t_{\rm eq} \simeq 65\,000$ yr, $z_{\rm rec} \simeq 1100$, $t_{\rm rec} \simeq 380\,000$ yr, $T(1\,{\rm s}) \sim 10^{10}$ K (summary slides 33-34).
- before recombination the universe is opaque; what happened earlier is read indirectly, the main channel being nucleosynthesis (notes p. 5.18).

likely oral questions:
1. *derive the scaling of matter and radiation from thermodynamics.* first law on $V \propto a^3$, $p_m = 0$, $p_\gamma = \rho_\gamma c^2/3$, gives $\rho_m a^3$ and $\rho_\gamma a^4$ constant.
2. *when is equivalence and why does it matter?* $1+z_{\rm eq} = \Omega_m/\Omega_{\rm rel} \approx 3300$; before it $a \propto t^{1/2}$, after it $a \propto t^{2/3}$ and structures can grow.
3. *how old was the universe at 1 MeV?* about 1 s, from $t \propto T^{-2}$ calibrated at equality [5.32].

## sources

- course notes (Franceschini/Rodighiero), Section 5, pp. 5.1-5.25 (PDF pp. 188-212), eqs. [5.1]-[5.40], Fig. 3.
- Rodighiero slides, Chapter 5 (O.C. Chapter 5.pdf), slides 1-7, 28-34.
- Wikipedia, [Chronology of the universe](https://en.wikipedia.org/wiki/Chronology_of_the_universe).
- Planck Collaboration 2020, A&A 641, A6, arXiv:1807.06209, see [[Planck_Collaboration_2020_Cosmological_Parameters]].

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Cosmic_inventory_overview]]
- [[BBN_overview]]
- [[Saha equation and recombination]]
- [[Inflation overview]]
- [[Baumann_reference]] - chapter 3.1.3 walks through this same picture rigorously
- [[Adiabatic cooling of radiation and matter]]
- [[Temperature-time relation]]
- [[Matter radiation equality]]
- [[Recombination]]
- [[Big Bang nucleosynthesis]]
- [[Transition epochs]]
- [[Observational_Cosmology_MOC]]

---

### Observational Cosmology Data Panels & Visual Evidence

![obscos_lec0_p01.png](../../assets/images/obscos_lec0_p01.png)
*Cosmic timeline: Planck era, inflation, electroweak transition, QCD phase transition, BBN, recombination, and dark energy acceleration.*

![obscos_lec0_p05.png](../../assets/images/obscos_lec0_p05.png)
*Particle decoupling: interaction rate $\Gamma = n\sigma v$ vs expansion rate $H(t)$, Freeze-out criterion $\Gamma \sim H$.*

![obscos_lec0_p10.png](../../assets/images/obscos_lec0_p10.png)
*Relic abundance of weakly interacting massive particles (WIMPs) as cold dark matter candidates.*

![obscos_lec0_p15.png](../../assets/images/obscos_lec0_p15.png)
*Big Bang Nucleosynthesis (BBN): neutron-proton ratio freeze-out $(n/p) \approx e^{-\Delta m/T_f} \approx 1/6$, yielding primordial $^4{\rm He}$ mass fraction $Y_p \approx 0.245$.*

## changes 2026-11-29

- table fixes from the notes and my Planck 2018 check: matter domination begins at $\sim 50\,000$ yr, not 5000 yr (notes give 65 000 yr [5.28]); acceleration at $z \sim 0.7$ is $\sim 6.5$ Gyr ago, not 11 Gyr; $z \sim 10$ is $\sim 500$ Myr after the Big Bang (notes p. 5.10), not 700 Myr.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Chronology of the universe**. "The chronology of the universe describes the history and future of the universe according to the current understanding of physical cosmology. In this model, the earliest stage that is supported by observational evidence is known as inflation, which occurred 13.8 billion years ago. During this epoch, space underwent a period of extremely rapid expansion in a tiny fraction of a second." ([Wikipedia](https://en.wikipedia.org/wiki/Chronology_of_the_universe))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[BBN_overview]]
- [[Baryogenesis]]
- [[Big Bang nucleosynthesis]]
- [[CMB - discovery and blackbody spectrum]]
- [[CMB Spectral Distortions - What They Are and Where They Come From]]
- [[Conservation of entropy in a comoving volume]]
- [[Cosmic eras]]
- [[Cosmic look-back time]]
- [[Cosmic_inventory_overview]]
- [[Cosmic_inventory_photons]]
- [[Cosmic_inventory_photons_derivation]]
- [[Cosmological inflation]]
- [[Decoupling]]
- [[Friedmann models]]
- [[Inflation overview]]
- [[LambdaCDM current parameters]]
- [[Matter radiation equality]]
- [[Number density and energy density at thermal equilibrium]]
- [[Phase transitions]]
- [[Photon decoupling and CMB]]
- [[Recombination]]
- [[Reionization]]
- [[Saha equation and recombination]]
- [[Standard model problems]]
- [[Temperature-time relation]]
- [[Thermal equilibrium in the early universe]]
- [[Transition epochs]]
- [[Various models of the universe]]
- [[ΛCDM current parameters]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Cosmology_MOC]]

