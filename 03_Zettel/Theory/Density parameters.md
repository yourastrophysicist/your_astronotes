---
layout: "default"
title: "Density parameters"
---
**density parameters** $\Omega_X$ are dimensionless ratios of cosmic energy densities to the **critical density**. with $H_0$ they are the "cosmological parameters" of the course and the natural variables of the Friedmann equation. companion: [[Density parameters and flatness]].

## definition

Wikipedia ([Friedmann equations, Density parameter](https://en.wikipedia.org/wiki/Friedmann_equations#Density_parameter)): "The density parameter $\Omega$ is defined as the ratio of the actual (or observed) density $\rho$ to the critical density $\rho_c$ of the Friedmann universe". "Both the density $\rho(t)$ and the Hubble parameter $H(t)$ depend upon time and thus the density parameter varies with time."

the professor (notes Section 0, p. 0.15; Rodighiero slides, Chapter 0, slide 22):
$$H(t) = \frac{\dot a(t)}{a(t)}; \quad H_0 = H(t_0); \quad \Omega_m(t) = \frac{8\pi G\rho_m(t)}{3H^2(t)}; \quad \Omega_m \equiv \Omega_m(t_0) = \frac{8\pi G}{3H_0^2}\rho_m(t_0)$$
"quantities appearing without the symbol $(t)$ are defined to be the corresponding values at present time".

## the critical density

the density that makes the universe flat, $\Omega_{\rm tot} = 1$:
$$\rho_c(t_0) \equiv \frac{3 H_0^2}{8\pi G} = 1.878\times 10^{-29}\,h^2\,\text{g/cm}^3$$
dividing by the proton mass this is $11.2\,h^2$ protons per m$^3$, about 5 per m$^3$ for $h = 0.67$ (my check).

note: the notes write $\Omega_m(t) = \rho_m(t)/\rho_C(t_0)$ (p. 0.15). that is only right at $t_0$; at other times the denominator is $\rho_c(t) = 3H^2(t)/(8\pi G)$, as in the line just above it.

## the parameters

$$\Omega_\Lambda \equiv \frac{8\pi G\rho_V}{3H_0^2} = \frac{\Lambda}{3H_0^2}\ (0.4a), \qquad \Omega_m = \frac{8\pi G}{3H_0^2}\rho_m(t_0)\ (0.4b), \qquad \Omega_\gamma \equiv \frac{8\pi G\rho_\gamma}{3H_0^2}, \qquad \Omega_K \equiv 1 - \Omega_m - \Omega_\Lambda$$

the course values (notes p. 0.31): $H_0 \simeq 70$, $\Omega_m \simeq 0.3$, $\Omega_\Lambda \simeq 0.7$.

Planck 2018 $\Lambda$CDM (see [[ΛCDM current parameters]]):
- $\Omega_b \approx 0.049$ (baryons), $\Omega_c \approx 0.265$ (cold dark matter), $\Omega_m \approx 0.315$.
- $\Omega_r \approx 9.2 \times 10^{-5}$ (photons plus massless neutrinos), of which $\Omega_\gamma \approx 5.4\times10^{-5}$ (my check, from $T_0 = 2.7255$ K and $h = 0.674$).
- $\Omega_\Lambda \approx 0.685$.
- $\Omega_K = 0.0007 \pm 0.0019$.

normalisation (by definition of the Friedmann equation today):
$$\Omega_m + \Omega_r + \Omega_\Lambda + \Omega_K = 1$$

## the Friedmann equation in $\Omega$ form

(0.22) in the notes, with $a = 1/(1+z)$:
$$\frac{H(z)^2}{H_0^2} = \Omega_r(1+z)^4 + \Omega_m(1+z)^3 + \Omega_K(1+z)^2 + \Omega_\Lambda$$
each term has its own scaling, from $\rho_m \propto a^{-3}$, $\rho_\gamma \propto a^{-4}$ (p. 0.21): radiation dominates at high $z$, matter at intermediate $z$, $\Lambda$ at low $z$.

## time evolution of the parameters

![obscos_notes_s0_p022b.png](../../assets/images/obscos_notes_s0_p022b.png)
*$\Omega_\Lambda(z)$, $\Omega_m(z)$ and $\Omega_r(z)$ as fractions of the critical density against $1+z$ for a flat universe, with $t_0$, recombination and equality marked; the sum stays 1 at all times (course notes, Section 0, p. 0.22).*

the notes' point (p. 0.22): the sum "remains constant to unity in spite that all quantities vary with time. This is also required by the constancy of the $k$ parameter." if the universe is flat today, it was flat always, with $\Omega_{\rm tot}(t) = 1$ at every $t$. for a non-flat universe $\lvert\Omega_{\rm tot}(t) - 1\rvert$ grows with time in the matter and radiation eras (the flatness problem).

flat case, matter and $\Lambda$ only:
$$\Omega_m(z) = \frac{\Omega_m(1+z)^3}{\Omega_m(1+z)^3 + \Omega_\Lambda}$$
so $\Omega_m(z) \to 1$ at $z \gg 1$: the past is EdS-like (p. 0.15).

## the radiation term: a source inconsistency

the notes give $\Omega_\gamma \simeq 10^{-3}\,\Omega_m$ (0.21a), i.e. $3\times10^{-4}$, and on p. 0.31 $\Omega_\gamma \simeq 0.001$. both are larger than the CMB value $\Omega_\gamma \approx 5\times10^{-5}$ (my check). with $\Omega_r \approx 9\times10^{-5}$ equality falls at $1 + z_{\rm eq} = \Omega_m/\Omega_r \approx 3400$ (Planck 2018: $z_{\rm eq} = 3387$), consistent with the notes' "equivalence to $z \sim 3000$" (p. 0.31). I use the CMB number for calculations.

## the deceleration parameter

$$q_0 = \frac{1}{2}\Omega_m + \Omega_r - \Omega_\Lambda$$
the notes' (0.8) drops $\Omega_r$: $q_0 = \Omega_m/2 - \Omega_\Lambda = -0.55$ for $0.3$, $0.7$ (my check). see [[Deceleration parameter]].

## the $\Omega h^2$ values

the CMB measures physical densities $\Omega h^2$ directly (Planck 2018): $\Omega_b h^2 = 0.0224$, $\Omega_c h^2 = 0.120$, $\Omega_m h^2 \approx 0.143$. converting to $\Omega$ needs $H_0$, and the Hubble tension is an $\sim 8\%$ difference in $H_0$ (73.0 vs 67.4).

## what the professor stresses

- $\Omega$'s and $H_0$ are "the cosmological parameters" (p. 0.15).
- back in time the $\Omega_m/a$ term dominates, so EdS applies "during most of the Hubble time" (p. 0.15).
- the sum is 1 at all times in a flat universe (p. 0.22, slide 35).

## likely oral questions

- *define $\rho_c$ and $\Omega$; what value of $\rho_c$?* $3H_0^2/(8\pi G) \approx 10^{-29}h^2$ g/cm$^3$.
- *how does $\Omega_m(z)$ evolve?* tends to 1 at high $z$; $\Omega_\Lambda(z) \to 0$.
- *when were matter and radiation equal?* $z \approx 3400$.

## where it goes wrong

- $\Omega_K$ has the opposite sign of $k$.
- the $\Omega$ values add to one by definition, so the sum is not a test of anything.
- $\Omega_r$ is small today but dominant before $z \approx 3400$.
- $\Omega(t)$ uses $H(t)$, not $H_0$.

## sources

- course notes, Section 0, pp. 0.15-0.16, 0.20-0.22, 0.31, eqs. (0.4a,b), (0.20)-(0.22)
- Rodighiero slides, Chapter 0, slides 22, 31-35
- Wikipedia, [Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## see also

- [[Density parameters and flatness]]
- [[Friedmann equations]]
- [[Curvature parameter k]]
- [[Curvature-dynamics relation]]
- [[ΛCDM current parameters]]
- [[Hubble constant and deceleration parameter]]
- [[Cosmological constant]]
- [[Cosmic_inventory_overview]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- fixed $\rho_c$ in protons per m$^3$ ($11.2\,h^2$, not $5.1\,h^2$); flagged the notes' $\Omega_m(t) = \rho_m(t)/\rho_C(t_0)$ and their $\Omega_\gamma$ values; added time evolution figure, sources, oral questions; tension size corrected to about 8%.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Friedmann equations**. "The Friedmann equations, also known as the Friedmann–Lemaître (FL) equations, are a set of equations in physical cosmology that govern cosmic expansion in homogeneous and isotropic models of the universe within the context of general relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Friedmann_equations))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Curvature-dynamics relation]]
- [[Deceleration parameter]]
- [[Matter vs radiation density scaling]]
- [[Newtonian derivation of Friedmann]]
- [[Observational_Cosmology_MOC]]
