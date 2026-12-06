---
layout: "default"
title: "Friedmann solutions"
---
explicit solutions of the Friedmann equation in special cases. each has a characteristic $a(t)$ and is a limiting regime of the real expansion history. the course calls them "simple geometrical/dynamical models" (notes section 0.4). see [[Friedmann models]] for more detail.

## definition

Wikipedia ([Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations)): "The physical models built on the Friedmann equations are called FRW or FLRW models and form the Standard Model of modern cosmology". the solutions below are the special FLRW models with one dominant component.

the professor (notes Section 0, pp. 0.11-0.13; Rodighiero slides, Chapter 0, slides 16-18) lists four: Milne, Einstein-de Sitter, open, closed, each labelled by $k$ and by the [[Deceleration parameter]] $q_0$ (with $q_0 = 0.5$ the flat matter case).

![obscos_notes_s0_p012.png](../../assets/images/obscos_notes_s0_p012.png)
*Einstein-de Sitter ($k = 0$, $q_0 = 0.5$, $a \propto t^{2/3}$, decelerating forever) and the open model ($k = -1$, $q_0 < 0.5$, tending to the Milne straight line at late times), with sketches of the flat and saddle-shaped geometry (course notes, Section 0, p. 0.12).*

## the master equation

for matter plus curvature (Newtonian form, notes p. 0.11):
$$\dot a^2 = \frac{8\pi}{3}G\rho_0\,a^{-1} - kc^2$$
in general (0.22):
$$\dot a^2 = H_0^2\left[\frac{\Omega_m}{a} + \frac{\Omega_\gamma}{a^2} + \Omega_\Lambda a^2 + \Omega_k\right]$$

## Milne universe ($\rho = 0$, $k = -1$)

$\dot a^2 = c^2$ (with the notes' convention $c^2k$), so
$$R(t) \propto t$$
the notes: "the solution for $R(t)$ can be immediately found from the Friedmann by setting $\rho_0 = 0$" (p. 0.11). no deceleration, $q_0 = 0$. it is flat Minkowski space in expanding coordinates. the "empty" model is the reference line in SN residual plots (p. 0.29).

## Einstein-de Sitter ($k = 0$, $\Lambda = 0$, matter)

$\dot a^2 \propto a^{-1}$ gives
$$\boxed{\, a(t) = \left(\frac{t}{t_0}\right)^{2/3} \,}$$
with $q_0 = 0.5$ and curvature radius $R_c \to \infty$ (p. 0.12). $H = 2/(3t)$, so the age is $t_0 = 2/(3H_0) = 9.3$ Gyr for $H_0 = 70$ (my check).

EdS was the standard model from 1932 to 1998. ruled out by: ages younger than globular clusters, $\Omega_m \approx 0.3$ not 1, and the SN Ia Hubble diagram.

the notes add that EdS is still a good approximation for "most of the Hubble time": at small $a$ the $\Omega_m/a$ term dominates over curvature and $\Lambda$ (p. 0.15).

## radiation-only flat ($k = 0$, $\rho_r \propto a^{-4}$)

$\dot a^2 \propto a^{-2}$:
$$\boxed{\, a(t) \propto t^{1/2} \,}$$
$H = 1/(2t)$. valid before matter-radiation equality, $z_{\rm eq} \approx 3400$ (Planck 2018: $3387$). notes p. 0.31: "was dominated by radiation, $a(t) \sim t^{0.5}$".

## $\Lambda$-only (de Sitter)

$\rho = 0$, $k = 0$:
$$H^2 = \frac{\Lambda c^2}{3} = \text{const}, \qquad \boxed{\, a(t) \propto e^{H_\Lambda t},\quad H_\Lambda = c\sqrt{\Lambda/3} \,}$$
exponential expansion, $q = -1$. the asymptotic future of $\Lambda$CDM and the template for inflation.

note: the notes (p. 0.31) write $a(t) \sim \exp(\Lambda t/3)$. dimensionally the exponent must be $\sqrt{\Lambda/3}\,t$ (in $c = 1$ units, with $\Lambda = 8\pi G\rho_V$ as in eq. 0.3).

## closed universe (matter, $k = +1$)

cycloid, in terms of the development angle $\eta$:
$$a(\eta) = \frac{a_{\max}}{2}(1 - \cos\eta), \qquad t(\eta) = \frac{a_{\max}}{2c}(\eta - \sin\eta)$$
expands to $a_{\max}$, then recollapses. $q_0 > 0.5$ (p. 0.13, the red arc).

## open universe (matter, $k = -1$)

$$a(\eta) = \frac{a_*}{2}(\cosh\eta - 1), \qquad t(\eta) = \frac{a_*}{2c}(\sinh\eta - \eta)$$
expands forever and tends to $a \propto t$ (Milne) once curvature dominates. $q_0 < 0.5$.

## $\Lambda$CDM (matter + $\Lambda$, flat)

$$\dot a^2 = H_0^2\left[\frac{\Omega_m}{a} + \Omega_\Lambda a^2\right]$$
- small $a$: matter dominates, $a \propto t^{2/3}$.
- large $a$: $\Lambda$ dominates, $a \propto e^{H_\Lambda t}$.
- densities equal at $a = (\Omega_m/\Omega_\Lambda)^{1/3} \approx 0.77$, $z \approx 0.3$; acceleration starts earlier, at $z \approx 0.6$-$0.7$ (see [[Deceleration parameter]]).

age:
$$t_0 = \frac{2}{3 H_0\sqrt{\Omega_\Lambda}}\,\sinh^{-1}\!\sqrt{\Omega_\Lambda/\Omega_m}$$
$\approx 13.8$ Gyr for $\Omega_m = 0.315$, $H_0 = 67.4$ (my check); $13.47$ Gyr for the notes' $70$, $0.3$, $0.7$ (my check, astropy).

## why these matter

the real history passes through them in sequence (notes p. 0.31): radiation $t^{1/2}$ for $z \gtrsim 3400$, matter $t^{2/3}$, then $\Lambda$ for $z \lesssim 0.3$-$0.7$. see [[Various models of the universe]].

## what the professor stresses

- each model is labelled by $k$ and $q_0$, with $q_0 = 0.5$ separating open and closed when $\Lambda = 0$ (pp. 0.11-0.13).
- EdS approximates most of cosmic history (p. 0.15).

## likely oral questions

- *solve the Friedmann equation for a flat matter universe.* $\dot a^2 \propto 1/a \Rightarrow a \propto t^{2/3}$, $t_0 = 2/(3H_0)$.
- *what is the Milne model and why is it useful?* empty, $k=-1$, $a \propto t$; the no-deceleration reference.
- *what happens with $\Lambda$ only?* exponential expansion, $H$ constant.

## where it goes wrong

- each solution assumes one component dominates; real histories pass from one to the next.
- de Sitter has $H$ constant, so its "age" is infinite.
- closed matter universes recollapse only when $\Lambda = 0$.

## sources

- course notes, Section 0, pp. 0.11-0.13, 0.15, 0.31
- Rodighiero slides, Chapter 0, slides 16-18, 56
- Wikipedia, [Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations), [Einstein–de Sitter universe](https://en.wikipedia.org/wiki/Einstein%E2%80%93de_Sitter_universe), [Milne model](https://en.wikipedia.org/wiki/Milne_model)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## see also

- [[Friedmann models]]
- [[Friedmann equations]]
- [[GR Friedmann with Lambda]]
- [[Newtonian derivation of Friedmann]]
- [[Newtonian Friedmann derivation]]
- [[Cosmic eras]]
- [[Curvature parameter k]]
- [[Cosmological constant]]
- [[Various models of the universe]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- added missing $1/c$ in the parametric time of open and closed models; added $H_\Lambda = c\sqrt{\Lambda/3}$; flagged the notes' $\exp(\Lambda t/3)$ as dimensionally wrong; added the four models of notes section 0.4 with $q_0$ labels, figure, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Friedmann equations**. "The Friedmann equations, also known as the Friedmann–Lemaître (FL) equations, are a set of equations in physical cosmology that govern cosmic expansion in homogeneous and isotropic models of the universe within the context of general relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Friedmann_equations))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[GR Friedmann with Lambda]]
- [[Various models of the universe]]
- [[Observational_Cosmology_MOC]]
