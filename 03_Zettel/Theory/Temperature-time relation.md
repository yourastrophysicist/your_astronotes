---
layout: "default"
title: "Temperature-time relation"
---
at early times the universe is **radiation-dominated**, and the Friedmann equation has a simple form. solving it gives the temperature as a function of cosmic time.

## definition

Wikipedia places the radiation-dominated era from inflation to about 47 000 yr ($z \approx 3600$), when "massless and near-massless particles such as photons and neutrinos" dominate the energy density ([Chronology of the universe](https://en.wikipedia.org/wiki/Chronology_of_the_universe), paraphrased).

the professor gets the time-temperature law in two moves (course notes, Section 5, pp. 5.4 and 5.17; Rodighiero slides, Chapter 5, slides 6 and 32): solve Friedmann for a flat radiation universe, then calibrate the constant at equivalence instead of using $g_\ast$.

## the professor's derivation

assumptions: $k = 0$ (fine for $z > 1000$), radiation dominates, $\rho \propto a^{-4}$ [5.8].

1. **Friedmann with radiation.** $\dot a^2 = \frac{8\pi G}{3}\rho a^2 \propto a^{-2}$, so $\dot a \propto a^{-1}$.
2. **integrate.** $a\,da \propto dt$ gives $a^2 \propto t$:
$$a(t) = \left(\frac{t}{t_0}\right)^{1/2} \qquad [5.11]$$
"different from Einstein-de Sitter", where $a \propto t^{2/3}$.
3. **calibrate at equivalence.** with $t_{\rm eq} \simeq 65\,000$ yr and $1 + z_{\rm eq} \simeq 3300$ [5.26], [5.28]:
$$a(t) = a_{\rm eq}\left(\frac{t}{t_{\rm eq}}\right)^{1/2}, \qquad (1+z) = 3300\left(\frac{65\,000\ {\rm yr}}{t}\right)^{1/2} \qquad [5.31]$$
4. **convert to temperature** with $T \propto 1+z$ and $T_{\rm eq} = 8200$ K:
$$\frac{T}{8200\ {\rm K}} = \left(\frac{65\,000\ {\rm yr}}{t}\right)^{1/2} \quad\Rightarrow\quad t[{\rm s}] \simeq \left(\frac{1.1\times10^{10}\ {\rm K}}{T}\right)^{2} = \left(\frac{1\ {\rm MeV}}{kT}\right)^{2} \qquad [5.32]$$

checks (my check): $65\,000$ yr $= 2.05\times10^{12}$ s, and $2.05\times10^{12}\,(8200/1.1\times10^{10})^2 \approx 1.1$ s. 1 MeV $= 1.16\times10^{10}$ K. the standard result is $t = 2.42\,g_\ast^{-1/2}\,(T/{\rm MeV})^{-2}$ s; the professor's coefficient 1 sits between $g_\ast = 10.75$ (0.74 s) and $g_\ast = 3.36$ (1.32 s), because calibrating at equivalence uses today's mix of photons and neutrinos.

the notes' readings of [5.32]: $T \sim 10^{13}$ K at $t \sim 10^{-6}$ s (end of the hadronic era), $T \sim 10^{10}$ K at 1 s ($z \sim 4\times10^9$), $T \sim 10^9$ K at about 3 min (deuterium bottleneck).

---

## the Friedmann equation in radiation domination

with the energy density of relativistic species
$$\rho_{\rm rad} = \frac{\pi^2}{30}\, g_*(T)\, T^4$$

(see [[Number density and energy density at thermal equilibrium]]), the Friedmann equation is:
$$H^2 = \frac{8\pi G}{3}\rho_{\rm rad} = \frac{8\pi^3 G}{90}\, g_*(T)\, T^4$$

so:
$$H = \sqrt{\frac{8\pi^3}{90}\, g_*}\, \frac{T^2}{M_{\rm Pl}}$$

with $M_{\rm Pl} = (8\pi G)^{-1/2} \approx 2.4 \times 10^{18}$ GeV the reduced Planck mass.

---

## solution: $T \propto 1/\sqrt t$

if $g_\ast$ is approximately constant over the time interval, then $H = 1/(2t)$ in radiation domination ($a \propto t^{1/2}$), so:
$$\frac{1}{2t} = \sqrt{\frac{8\pi^3}{90}\, g_*}\, \frac{T^2}{M_{\rm Pl}}$$

solving for $T$:
$$\boxed{\,T(t) = \left(\frac{45}{16\pi^3 g_*}\right)^{1/4}\sqrt{\frac{M_{\rm Pl}}{t}}\,}$$

equivalently:
$$T^2 t = \frac{1}{2}\sqrt{\frac{90}{8\pi^3 g_*}}\, M_{\rm Pl}$$

a useful numerical form, with $T$ in MeV and $t$ in seconds:
$$T_{\rm MeV} \approx \frac{1.56}{g_*^{1/4}}\, t_{\rm sec}^{-1/2}$$

so:
- $T = 10$ MeV at $t \approx 0.01$ s
- $T = 1$ MeV at $t \approx 1$ s (just before BBN)
- $T = 0.1$ MeV at $t \approx 100$ s (BBN proper)

---

## why $g_\ast$ matters

each mass threshold (top quark, W/Z bosons, electron) drops $g_\ast$ as that species annihilates and disappears from the relativistic plasma. so the relation $T(t)$ has **kinks** at each threshold.

the **Hubble rate** $H \propto g_\ast^{1/2} T^2$ depends on $g_\ast$, and so does the temperature at which any given particle freezes out (since $\Gamma \sim H$ defines decoupling).

> **so the abundance of any thermal relic depends on $g_\ast$ at decoupling.**

a famous BBN application: extra light degrees of freedom (a fourth neutrino species, primordial gravitational waves) would increase $g_\ast$ at $T \sim 1$ MeV, increase $H$, force earlier n/p freeze-out, and give a *higher* primordial $^4$He abundance. so observed $Y_p$ constrains the count of light species at the BBN epoch. → see [[BBN_predictions]].

---

## $T \propto 1/a$ as a corollary

combined with entropy conservation $g_{\ast s} T^3 a^3 =$ const (see [[Conservation of entropy in a comoving volume]]), this gives:
$$T \propto \frac{1}{a\, [g_{*s}]^{1/3}}$$

across smooth epochs (constant $g_{\ast s}$), this reduces to $T \propto 1/a$. the photon temperature redshifts inversely with the scale factor. that's why the CMB is so cold today even though it was 3000 K at recombination.

---

## the temperature today

extrapolating backward from $T_0 = 2.725$ K at $a = 1$ today:
- $T(z=1100) \approx 3000$ K (recombination)
- $T(z=10^6) \approx 3 \times 10^6$ K (well after $e^\pm$ annihilation, which is at $\sim 5\times10^9$ K)
- $T(z=10^9) \approx 3 \times 10^9$ K $\approx 0.3$ MeV (BBN regime, $^4$He synthesis)
- $T(z=10^{10}) \approx 3 \times 10^{10}$ K $\approx 2.3$ MeV (just before n/p freeze-out at $\sim 0.8$ MeV)

---

## where it goes wrong

- using $a \propto t^{1/2}$ all the way to recombination. after equivalence it is $t^{2/3}$, and the notes stress that even that fails for $t_{\rm rec}$ because of $\Lambda$ (p. 5.17).
- forgetting that $g_\ast$ changes. [5.32] is a single-coefficient fit, good to a factor $\sim 2$ before $e^\pm$ annihilation.

## what the professor stresses

- the radiation universe expands as $t^{1/2}$, not as Einstein-de Sitter (slide 6).
- [5.32] and [5.31] "are the equations governing the thermal history of the Universe during the first stages of the expansion" (notes p. 5.17).
- at 1 s the universe was at $10^{10}$ K with a baryon density of $\sim 30$ kg m$^{-3}$ (notes p. 5.18, slide 34).

likely oral questions:
1. *derive $a(t)$ in a radiation-dominated flat universe.* $\dot a^2 \propto a^{-2}$, so $a \propto t^{1/2}$.
2. *how hot was the universe at 1 s?* $\sim 10^{10}$ K $\approx 1$ MeV, from $t \propto T^{-2}$.

## sources

- course notes, Section 5, pp. 5.4, 5.17-5.18, eqs. [5.11], [5.31], [5.32].
- Rodighiero slides, Chapter 5, slides 6, 32, 34.
- Wikipedia, [Chronology of the universe](https://en.wikipedia.org/wiki/Chronology_of_the_universe).

## see also
- [[Observational_Cosmology_MOC]]
- [[Matter radiation equality]]
- [[Transition epochs]]

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Brief thermal history]]
- [[Number density and energy density at thermal equilibrium]]
- [[Conservation of entropy in a comoving volume]]
- Friedmann equations with Λ
- [[Friedmann models]]
- [[BBN_predictions]]

## changes 2026-11-29

- numerical coefficient 1.5 corrected to 1.56 ($= 2.42^{1/2}$); the $z = 10^6$ and $z = 10^{10}$ labels corrected (my check).


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Chronology of the universe**. "The chronology of the universe describes the history and future of the universe according to the current understanding of physical cosmology. In this model, the earliest stage that is supported by observational evidence is known as inflation, which occurred 13.8 billion years ago. During this epoch, space underwent a period of extremely rapid expansion in a tiny fraction of a second." ([Wikipedia](https://en.wikipedia.org/wiki/Chronology_of_the_universe))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Number density and energy density at thermal equilibrium]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]

