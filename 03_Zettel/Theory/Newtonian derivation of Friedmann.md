---
layout: "default"
title: "Newtonian derivation of Friedmann"
---
a **Newtonian argument** that gives the same Friedmann equation as general relativity for pressureless matter: a uniform self-gravitating sphere, Gauss's theorem, mass conservation. it is how the course first approaches cosmic dynamics (notes section 0.3). companion: [[Newtonian Friedmann derivation]].

## definition

Wikipedia ([Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations)): "The Friedmann equations ... are a set of equations in physical cosmology that govern cosmic expansion in homogeneous and isotropic models of the universe within the context of general relativity." the Newtonian route reproduces their form for dust; GR is needed for pressure and $\Lambda$ (see [[GR Friedmann with Lambda]]).

the professor (notes Section 0, pp. 0.10-0.11; Rodighiero slides, Chapter 0, slide 15) calls it "a heuristic approach of using a simple Newtonian treatment", the answer to "how to constrain the evolution of $a(t)$?"

![obscos_deck_ch0_s15.png](../../assets/images/obscos_deck_ch0_s15.png)
*The Newtonian scheme: a shell of particles at proper distance x from an arbitrary observer O feels only the mass inside x; force law, mass conservation, and the dynamical equation (Rodighiero slides, Chapter 0, slide 15; notes pp. 0.10-0.11).*

## the derivation as in the notes (force route)

assumptions: homogeneous dust of density $\rho(t)$; an observer O taken as origin ("this is very arbitrary"); a shell of test particles at proper distance $x = a(t)\,r$, $r$ comoving.

1. **Gauss's theorem.** the shell feels only the mass inside $x$, "will not be affected by all the rest of the surrounding universe":
$$\mathbf F = m\ddot{\mathbf x} = -\frac{G m \rho V\,\mathbf x}{x^3} = -\frac{4\pi G m\rho\,\mathbf x}{3}$$
2. **comoving coordinates**, $\mathbf x = a\,\mathbf r$ with $\mathbf r$ fixed:
$$\ddot a(t)\,\mathbf r = -\frac{4\pi G\rho(t)\,a(t)\,\mathbf r}{3}$$
3. **mass conservation**, $\rho(t) = \rho_0\,a(t)^{-3}$:
$$\ddot a(t) = -\frac{4\pi G\rho(t)a(t)}{3} = -\frac{4\pi}{3}G\rho_0\,a(t)^{-2}$$
the "dynamical equation" of slide 15.
4. **first integral** (multiply by $2\dot a$ and integrate in time; this step is implicit in the notes):
$$\frac{d}{dt}\dot a^2 = -\frac{8\pi}{3}G\rho_0\,\frac{\dot a}{a^2} = \frac{d}{dt}\left(\frac{8\pi}{3}\frac{G\rho_0}{a}\right)$$
5. **the Friedmann law**, with $-kc^2$ the integration constant:
$$\boxed{\,\dot a^2(t) = \frac{8\pi}{3}G\rho_0\,a(t)^{-1} - k c^2\,}$$

dividing by $a^2$ and using $\rho = \rho_0 a^{-3}$ it is the familiar $H^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2}$. slide 16 labels it "energy conservation".

## the same result from energy

for a test mass $m$ on a comoving sphere of radius $R = a\,r_0$, enclosing $M = \frac{4\pi}{3}\rho R^3$:
$$E = \frac{1}{2}m\dot R^2 - \frac{GMm}{R} = \frac{1}{2}m\dot R^2 - \frac{4\pi}{3}G\rho R^2 m$$

dividing by $\frac{1}{2}mR^2$ and identifying $-2E/(m r_0^2) = kc^2$:
$$\left(\frac{\dot a}{a}\right)^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2}$$

## the constant $k$

the integration constant becomes the curvature constant of the RW metric:
- $E < 0$ ($k > 0$): bound, recollapses (if $\Lambda = 0$). closed.
- $E = 0$ ($k = 0$): marginally bound. flat.
- $E > 0$ ($k < 0$): unbound, expands forever. open.

in Newton $k$ is just energy; only GR says it is the spatial curvature (see [[Curvature parameter k]]).

**checks.** $k = 0$: $\dot a^2 \propto a^{-1}$ gives $a \propto t^{2/3}$, the Einstein-de Sitter model (notes p. 0.12). $\rho_0 = 0$, $k = -1$: $\dot a = c$, the Milne model $R \propto t$ (p. 0.11). see [[Friedmann solutions]].

## why it is not enough (notes section 0.5)

the notes list the problems (p. 0.13, slide 19):
- it "cannot include into the analysis the relativistic particle components" (photons): **pressure** gravitates in GR, $\rho + 3p/c^2$ in the acceleration equation.
- in Newton "the gravitational information travels at infinite speed", so local dynamics would feel events at infinite distance; in GR the finite speed of light limits the sphere of influence.
- $\Lambda$ has no natural place.

historically the order is the reverse: Friedmann (1922) got the equations from GR, and Milne and McCrea (1934) later showed the Newtonian shortcut.

the notes also stress that the GR equations (0.2) "without the relativistic terms $p$ and $\Lambda$ are perfectly consistent with what we previously found by simple application of the Newtonian gravity theory" (p. 0.14).

## what the professor stresses

- Gauss's theorem: only the interior mass matters (p. 0.11).
- the chain force, comoving coordinates, mass conservation, integral (slide 15).
- the two reasons GR is needed: relativistic components and finite signal speed (p. 0.13).

## likely oral questions

- *derive the Friedmann equation in Newtonian physics.* steps 1-5.
- *what is $k$ in the Newtonian picture?* the (scaled) total energy of a comoving shell.
- *what does Newton miss?* pressure as a source of gravity, $\Lambda$, causal structure.

## where it goes wrong

- choosing a centre seems to break homogeneity. it works because any point can be the centre and the result is the same.
- the acceleration equation with pressure, $\ddot a/a = -\frac{4\pi G}{3}(\rho + 3p/c^2)$, cannot come from Newton.

## sources

- course notes, Section 0, pp. 0.10-0.14
- Rodighiero slides, Chapter 0, slides 15-16, 19
- Wikipedia, [Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations)

## see also

- [[Newtonian Friedmann derivation]]
- [[Friedmann equations]]
- [[GR Friedmann with Lambda]]
- [[Friedmann solutions]]
- [[Friedmann models]]
- [[Curvature parameter k]]
- [[Cosmological principle]]
- [[Density parameters]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- added the notes' force-route derivation (Gauss, mass conservation, first integral), the professor's reasons for GR, figure, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Friedmann equations**. "The Friedmann equations, also known as the Friedmann–Lemaître (FL) equations, are a set of equations in physical cosmology that govern cosmic expansion in homogeneous and isotropic models of the universe within the context of general relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Friedmann_equations))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
