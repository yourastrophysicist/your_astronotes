---
layout: "default"
title: "Matter vs radiation density scaling"
---
**matter** density scales as $\rho_m \propto a^{-3}$, while **radiation** as $\rho_r \propto a^{-4}$. the extra factor of $a^{-1}$ for radiation is the **photon energy redshift**. consequence: radiation **dominates the early universe**; matter takes over after equality at $z_{\rm eq} \sim 3400$.

## definition

Wikipedia: "In cosmology, the equation of state of a perfect fluid is characterized by a dimensionless number w, equal to the ratio of its pressure p to its energy density ε"; for non-relativistic matter "its energy density decreases as ε∝a−3=V−1", for radiation "its energy density decreases as ε∝a−4" ([Equation of state (cosmology)](https://en.wikipedia.org/wiki/Equation_of_state_(cosmology))).

the professor gets the same result without the Friedmann equations, from the first law of thermodynamics on a comoving volume (course notes, Section 5, pp. 5.1-5.3, eqs. [5.1]-[5.8]; Rodighiero slides, Chapter 5, slides 2-5).

## the derivation, as in the notes

assumptions: cosmological principle (any large enough volume is representative); $\Lambda$ left out because a constant density does no work; pressure only from photons, $p = \rho_\gamma c^2/3$, matter pressureless ("dusty universe", i.e. peculiar velocities $\ll c$) [5.4].

1. **first law for an adiabatic expansion.** $dE = -p\,dV$ [5.1], with $E = (\rho_m + \rho_\gamma)c^2 V$ [5.2] and $V \propto a^3$:
$$\frac{d}{dt}(\rho a^3) + \frac{p}{c^2}\frac{d a^3}{dt} = 0 \qquad [5.3]$$
2. **insert the two components.** with $p = \rho_\gamma c^2/3$:
$$\frac{d}{dt}(\rho_m a^3) + \frac{d}{dt}(\rho_\gamma a^3) + \frac{\rho_\gamma}{3}\frac{d a^3}{dt} = 0 \qquad [5.5]$$
3. **combine the last two terms.** multiply and divide by $a$: $a^3\dot\rho_\gamma + 4\rho_\gamma a^2\dot a = \frac{1}{a}\frac{d}{dt}(\rho_\gamma a^4)$.
4. **result, the general condition of adiabatic expansion:**
$$\frac{d}{dt}(\rho_m a^3) + \frac{1}{a}\frac{d}{dt}(\rho_\gamma a^4) = 0 \qquad [5.6]$$
5. **separate the components.** if matter and radiation do not convert into each other, each term vanishes on its own: $\rho_m = \rho_{m0}\,a^{-3}$ [5.7], $\rho_\gamma = \rho_{\gamma 0}\,a^{-4}$ [5.8].

check: the same equation follows from the relativistic field equations (the continuity equation $\dot\rho + 3H(\rho + p/c^2) = 0$), as the notes remark.

the notes' physical reading: number densities of particles and photons both go as $a^{-3}$; particles keep their rest energy while each photon loses energy as $a = (1+z)^{-1}$, hence the extra factor $a^{-1}$ (p. 5.3).

![obscos_deck_ch5_s20.png](../../assets/images/obscos_deck_ch5_s20.png)
*Figure 3(A) of the course: $\log\rho$ against $\log a$; matter $\rho_m \propto a^{-3}$ and radiation $\rho_\gamma \propto a^{-4}$ cross at equivalence, $z \sim 3300$ (Rodighiero slides, Chapter 5, slide 20; course notes, Section 5, p. 5.14).*

## the scalings

from the continuity equation $\dot\rho + 3H(\rho + p) = 0$ with $p = w\rho$ (constant equation of state):
$$\rho \propto a^{-3(1+w)}$$

three canonical species:
- **matter** ($w = 0$): $\rho_m \propto a^{-3}$. dilution by volume only.
- **radiation** ($w = 1/3$): $\rho_r \propto a^{-4}$. volume × redshift.
- **dark energy** ($w = -1$): $\rho_\Lambda =$ const. doesn't dilute.

## why radiation has the extra $a^{-1}$

photons have:
- **number density** dropping as $a^{-3}$ (volume).
- **energy per photon** dropping as $a^{-1}$ (cosmological redshift).

so total energy density: $\rho_\gamma = n\,h\nu \propto a^{-3} \cdot a^{-1} = a^{-4}$.

equivalently: $\rho_\gamma \propto T^4$ + $T \propto 1/a$ (entropy conservation), giving $\rho_\gamma \propto a^{-4}$.

## matter-radiation equality

setting $\rho_m(a_{\rm eq}) = \rho_r(a_{\rm eq})$:
$$\rho_{m,0}\,a_{\rm eq}^{-3} = \rho_{r,0}\,a_{\rm eq}^{-4} \quad\Rightarrow\quad a_{\rm eq} = \rho_{r,0}/\rho_{m,0} = \Omega_r/\Omega_m$$

with current values $\Omega_r \approx 9.2 \times 10^{-5}$, $\Omega_m \approx 0.315$:
$$a_{\rm eq} \approx 1/3400, \quad z_{\rm eq} \approx 3400$$

## the cosmic eras

three regimes follow:
1. **radiation era** ($z > 3400$): $\rho_r$ dominates, $a \propto t^{1/2}$.
2. **matter era** ($0.3 < z < 3400$): $\rho_m$ dominates, $a \propto t^{2/3}$.
3. **dark-energy era** ($z < 0.3$): $\rho_\Lambda$ dominates, $a \propto e^{Ht}$.

## the energy budget today

$\Omega_r \approx 9 \times 10^{-5}$, so radiation is **today negligible** in the energy budget. but at $z \gtrsim 3400$ it dominated.

a useful number: $z_{\rm eq} \approx 3400$ corresponds to $T \approx T_0(1 + z_{\rm eq}) \approx 0.8$ eV. **before recombination** at $z = 1100$, $T = 0.26$ eV. so matter has been dominant since equality, well before recombination.

## the professor's equivalence numbers

the ratio $\rho_\gamma/\rho_m = (\rho_{\gamma0}/\rho_{m0})\,a^{-1}$ [5.9] grows into the past; setting it to 1 gives $a_{\rm eq} = \rho_{\gamma0}/\rho_{m0} = (1+z_{\rm eq})^{-1}$ [5.10]. with all relativistic species, $\rho_{\rm rel} = 1.7\rho_\gamma \simeq 9\times10^{-34}$ g cm$^{-3}$ [5.23] (the 1.7 is $1 + 0.68$ from three neutrino species, [5.22]) and $\rho_m = 0.3\rho_c \simeq 3.0\times10^{-30}$ g cm$^{-3}$ [5.25], the notes find $z_{\rm eq} \simeq 3300$ [5.26].

## the consequence: structure formation

before equality (radiation era):
- matter perturbations are **suppressed** by radiation pressure (Meszaros effect).
- linear growth is logarithmic.

after equality (matter era):
- matter perturbations grow as $\delta \propto a$.
- structures begin forming.

so the **equality scale** $k_{\rm eq}$ marks the transition in the matter power spectrum. observable.

## where it goes wrong

- writing $\rho_\gamma$ instead of $\rho_{\rm rel}$ in the equality condition. neutrinos add 68% (the notes' [5.22] writes 0.78, but $3\times\frac78\times(4/11)^{4/3} = 0.68$, my check; with 0.68 the total is the 1.7 used in [5.23]).
- forgetting that the separation of [5.6] needs no conversion between matter and radiation. during $e^\pm$ annihilation it fails.

## what the professor stresses

- the result comes from thermodynamics alone, and agrees with GR (notes p. 5.2, slide 3).
- the extra $a^{-1}$ is the photon energy redshift (notes p. 5.3).
- today matter exceeds radiation by a factor $> 1000$, but not at all times (p. 5.3, slide 5).

likely oral questions:
1. *derive $\rho_\gamma \propto a^{-4}$ without Friedmann.* first law with $p = \rho c^2/3$, steps 1-4 above.
2. *why is the photon term different from matter?* same number dilution, plus redshift of each photon's energy.

## sources

- course notes, Section 5, pp. 5.1-5.3, 5.15-5.16, eqs. [5.1]-[5.10], [5.22]-[5.26]; Fig. 3A.
- Rodighiero slides, Chapter 5, slides 2-5, 20, 29-30.
- Wikipedia, [Equation of state (cosmology)](https://en.wikipedia.org/wiki/Equation_of_state_(cosmology)).

## see also
- [[Brief thermal history]]
- [[Adiabatic cooling of radiation and matter]]

- [[Equation of state and density scaling]]
- [[Continuity equation]]
- [[Friedmann equations]]
- [[Cosmic eras]]
- [[Matter radiation equality]]
- [[Density parameters]]
- [[Cosmological redshift]]
- [[Conservation of entropy in a comoving volume]]
- [[Linear evolution of perturbations in expanding universe]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- added the professor's thermodynamic derivation; flagged the 0.78 neutrino factor in notes [5.22] as 0.68.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Scale factor (cosmology)**. "The expansion of the universe is parametrized by a dimensionless scale factor a $a$ . Also known as the cosmic scale factor or sometimes the Robertson–Walker scale factor, this is a key parameter of the Friedmann equations. In the early stages of the Big Bang, most of the energy was in the form of radiation, and that radiation was the dominant influence on the expansion of the universe." ([Wikipedia](https://en.wikipedia.org/wiki/Scale_factor_%28cosmology%29))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]

