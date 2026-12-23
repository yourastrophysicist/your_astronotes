---
layout: "default"
title: "Adiabatic cooling of radiation and matter"
---
in an expanding universe the photon temperature falls as $T_\gamma \propto a^{-1}$ while a decoupled monatomic gas cools as $T_m \propto a^{-2}$. the two temperatures are equal while matter and radiation are coupled, and split after [[Recombination]].

## definition

Wikipedia defines an adiabatic process as one that "occurs without transferring heat between the thermodynamic system and its environment" ([Adiabatic process](https://en.wikipedia.org/wiki/Adiabatic_process)), and for a reversible ideal-gas transformation it gives $T V^{\gamma-1} = $ const.

the professor applies exactly this to a comoving volume $V \propto a^3$ of the cosmic fluid (course notes, Section 5, pp. 5.9-5.10, eqs. [5.15]-[5.17] and the "Evolution of gas" paragraph; Rodighiero slides, Chapter 5, slides 17-21). there are no walls and no heat flows in or out, because by homogeneity every neighbouring volume is in the same state.

## the formula

$$\boxed{\,T_\gamma(z) = T_0\,(1+z), \qquad T_m(z) = T_{\rm rec}\left(\frac{1+z}{1+z_{\rm rec}}\right)^{2}\ \ (z < z_{\rm rec})\,}$$

with $T_0 = 2.728$ K in the notes ([5.17]) and $T_{\rm rec} \simeq 3000$ K, $z_{\rm rec} \simeq 1000$ in the notes' gas formula.

## the derivation (radiation), as in the notes

assumptions: photons are not created or destroyed after the fluid decoupled, and they only redshift.

1. **energy density of a blackbody.** $\varepsilon_\gamma = \frac{4\pi}{c}\int I_\nu\,d\nu$ with $I_\nu = B_\nu(T)$ [5.14] gives $\varepsilon_\gamma = a_{\rm rad} T^4$.
2. **insert the radiation scaling.** from [5.8], $\rho_\gamma \propto a^{-4}$, so $T^4 \propto a^{-4}$ and $T \propto a^{-1}$ [5.15].
3. **check the shape is kept, not only the temperature.** at $t_1$ the photon number per unit frequency is $dN/d\nu = (8\pi\nu^2/c^3)/[\exp(h\nu/kT)-1]$. later, every photon frequency is divided by $(1+z)$, the frequency interval shrinks by the same factor, and the number density falls as $(1+z)^3$:

   $$\frac{dN_0}{d\nu_0} = \frac{dN/(1+z)^3}{d\nu/(1+z)} = \frac{8\pi\nu_0^2/c^3}{\exp(h\nu_0/kT_0)-1}, \qquad T_0 = \frac{T}{1+z}$$

   so a Planck spectrum stays a Planck spectrum with a lower temperature (notes p. 5.10, slide 18).

check: today $T_0 = 2.72548 \pm 0.00057$ K (Fixsen 2009, arXiv:0911.1955), and at $z = 1100$ this gives $T \approx 3000$ K (my check).

## the derivation (matter), as in the notes

assumptions: after recombination the gas exchanges no heat with the photons, it is an ideal monatomic gas ($\gamma = 5/3$), and the mean molecular weight is $\mu \approx 1$ (hydrogen dominates).

1. **equation of state.** $P_m = \rho_m k T_m/(\mu m_H)$, and for an adiabat $P_m = {\rm const}\,\rho_m^{\gamma}$.
2. **eliminate the pressure.** dividing the two gives $T_m = {\rm const}\,\rho_m^{\gamma-1}$.
3. **insert the matter scaling.** $\rho_m \propto a^{-3}$ [5.7], so

   $$T_m = 3000\,{\rm K}\left(\frac{\rho}{\rho_{\rm rec}}\right)^{\gamma-1} = 3000\,{\rm K}\left(\frac{a(t)}{a_{\rm rec}}\right)^{-3(\gamma-1)} = 3000\,{\rm K}\left(\frac{1+z}{1000}\right)^{2}$$

4. **compare.** $T_m \propto (1+z)^2$ while $T_\gamma \propto (1+z)$.

the notes give a second argument that does not need the word "adiabatic". peculiar velocities decay by Hubble drag, $v \propto a^{-1}$ (eq. 3.22 in Section 3), so the thermal (Brownian) velocities do too, and $T_m \propto \langle v^2\rangle \propto a^{-2} = (1+z)^2$ (notes p. 5.10). this is the same physics as the momentum redshift $p \propto 1/a$ for any free particle: for photons $E = pc$ gives $a^{-1}$, for slow particles $E = p^2/2m$ gives $a^{-2}$.

### checks

- the general rule: a gas with adiabatic index $\gamma$ cools as $a^{-3(\gamma-1)}$. $\gamma = 4/3$ (radiation) gives $a^{-1}$, $\gamma = 5/3$ gives $a^{-2}$. one formula, two limits.
- at $z = 30$: $T_\gamma = 2.728 \times 31 \approx 85$ K, $T_m = 3000\,(31/1000)^2 \approx 2.9$ K (my check). the notes call this "virtually zero".

![obscos deck ch5 s21](../../assets/images/obscos_deck_ch5_s21.png)
*Figure 3(B) of the course: temperature against scale factor. $T_\gamma \propto a^{-1}$ (blue) and the gas temperature (red), equal until recombination at $z \sim 1080$ (380 000 yr), then falling as $a^{-2}$, then heated again at reionization, $z \sim 10$ (Rodighiero slides, Chapter 5, slide 21; also course notes, Section 5, p. 5.14).*

## where it goes wrong

- the clean split at $z_{\rm rec}$ is the professor's simplification. a residual fraction of free electrons keeps transferring energy from the CMB to the gas by Compton scattering after recombination. order of magnitude (my check, assuming a residual $x_e \approx 2\times10^{-4}$ and the Compton coupling rate $\Gamma_C = \frac{8\sigma_T a_{\rm rad}T_\gamma^4}{3m_ec}x_e$): $\Gamma_C/H \approx 3$ at $z = 200$ and $\approx 0.5$ at $z = 100$. so $T_m \approx T_\gamma$ continues to $z$ of order 150, and the $a^{-2}$ law only applies below that. see [[CMB Spectral Distortions - What They Are and Where They Come From]] for the same Compton coupling seen from the photon side.
- the gas cooling does not distort the CMB, because the gas heat capacity is tiny: there are $\sim 10^9$ photons per baryon ([[BBN_baryon_to_photon_ratio]]).
- $T_\gamma \propto 1/a$ holds only while no species annihilates. at $e^\pm$ annihilation $T_\gamma$ falls more slowly, see [[Conservation of entropy in a comoving volume]].
- after $z \sim 10$ the gas is heated by the first sources (reionization) and $T_m$ is set by photo-heating, not by expansion.

## what the professor stresses

- the "paradox": the most perfect blackbody in nature is made of photons that have not interacted with matter for almost the whole Hubble time. the answer is that redshifting preserves the Planck shape (notes p. 5.8-5.10, slides 16-18).
- before recombination $T_m = T_\gamma$ because of the large Thomson cross section; after it the two evolve independently (notes p. 5.9).
- matter cools much faster than radiation, $T_m \propto z^2$ vs $T_\gamma \propto z$; by $z = 30$ the gas is near zero, then reheated at $z \sim 7$-$10$ (notes p. 5.10, Fig. 3B).

likely oral questions:
1. *why does the CMB keep a blackbody spectrum after decoupling?* frequency, frequency interval and number density all scale with powers of $(1+z)$ that combine into a Planck function at $T/(1+z)$.
2. *how does the gas temperature evolve after recombination, and why?* $T_m \propto a^{-2}$, from the adiabat $T \propto \rho^{\gamma-1}$ with $\gamma = 5/3$, or from Hubble drag of thermal velocities.
3. *why is the gas not cooled to almost zero at $z = 30$ in reality?* residual Compton coupling to the CMB until $z \sim 150$, then the first sources reheat it.

## sources

- course notes (Franceschini/Rodighiero), Section 5, pp. 5.8-5.10 (eqs. [5.14]-[5.17] and the gas paragraph), p. 5.14 (Fig. 3).
- Rodighiero slides, Chapter 5, slides 16-21.
- Wikipedia, [Adiabatic process](https://en.wikipedia.org/wiki/Adiabatic_process).
- Fixsen, D. J. 2009, "The Temperature of the Cosmic Microwave Background", ApJ 707, 916, arXiv:0911.1955.

## see also

- [[Brief thermal history]]
- [[Matter vs radiation density scaling]]
- [[Recombination]]
- [[Decoupling]]
- [[CMB - discovery and blackbody spectrum]]
- [[Spin temperature and 21 cm radiative transfer]]
- [[Reionization]]
- [[Observational_Cosmology_MOC]]
