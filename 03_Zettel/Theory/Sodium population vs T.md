---
layout: "default"
title: "Sodium population vs T"
---
Na has a low ionisation potential ($\chi_{\rm Na I} = 5.14$ eV, the lowest among common spectroscopic species), so Na is easily ionised. consequence: Na I lines (the famous D-doublet at $5890, 5896$ Å) appear only in **cool stars**.

## the setup

Saha for Na: $\chi = 5.14$ eV. at any temperature where $k_BT \gtrsim 0.5$ eV ($T \gtrsim 6000$ K), Saha factor is large and Na is mostly ionised.

within neutral Na, the lower level of D is the ground state $3\,^2S_{1/2}$, so Boltzmann factor $= 1$ for the lower level. the line strength is proportional to:
$$f_{\rm NaI}(T) = n_{\rm NaI}/n_{\rm Na} \quad\to\quad \text{decreases with $T$}$$

monotonically decreasing, not bell-shaped. at low $T$ the lines are very strong; at high $T$ they vanish.

## benchmark values

at typical photospheric $n_e \sim 10^{14}$ cm$^{-3}$:
- $T = 3000$ K (M5): $f_{\rm NaI} \approx 1$ (all Na neutral). D lines saturated, very strong.
- $T = 4000$ K (K5): $f_{\rm NaI} \approx 0.95$. D lines very strong.
- $T = 5800$ K (G2, Sun): $f_{\rm NaI} \approx 0.5$. D lines moderate strength.
- $T = 7000$ K (F0): $f_{\rm NaI} \approx 0.05$. D lines weak.
- $T = 10\,000$ K (A0): $f_{\rm NaI} \approx 10^{-3}$. D lines absent.

## the user's plot

at `course materials`. shows the monotonic Saha decline. the user can see that Na I D loses strength sharply between G and F stars.

## consequence in stellar spectroscopy

- **K and M dwarfs**: D-doublet is the strongest absorption feature in the visible.
- **G dwarfs (Sun)**: D-doublet is moderate; visible but not dominant.
- **F to A**: D-doublet weakens, then disappears.
- **B and O**: no Na I D at all.

so the Na D doublet acts as a **late-type indicator**: its presence at $\sim 5890$ Å in a stellar spectrum immediately tells you $T < 7500$ K.

## D-doublet in luminosity classes

at fixed $T$, the D-line strength differs slightly between dwarfs and giants:
- **dwarfs** (high pressure): more pressure broadening, broader Lorentzian wings, larger equivalent width.
- **giants** (low pressure): less pressure broadening, narrower core, smaller wings.

this is a **gravity discriminator**: at fixed spectral class, the D-doublet's wings are deeper for higher-gravity (smaller-radius) stars. used in [[MK luminosity classes]] determination, especially in K and M.

## D lines in the ISM and exospheres

separate from stellar spectroscopy:
- **interstellar Na D**: cold neutral diffuse ISM has Na I in the ground state. seen as narrow absorption in spectra of bright stars and quasars.
- **Mercury, Moon, Io exospheres**: Na D in **emission**, the brightest atomic line in tenuous-atmosphere bodies (resonance line, sodium fluoresces in sunlight). spectacular spectra.

<!-- spec-figures -->
## Figures

![spec_notes_fig2-08_the_sodium_partition_functions_calculated_by.png](../../assets/images/spec_notes_fig2-08_the_sodium_partition_functions_calculated_by.png)
*Figure 2.8 of Ciroi's notes: The sodium partition functions calculated by Irwin (1981).* (notes p. 28)

![spec_notes_fig2-09_the_population_of_the_fundamental_level.png](../../assets/images/spec_notes_fig2-09_the_population_of_the_fundamental_level.png)
*Figure 2.9 of Ciroi's notes: The population of the fundamental level in Na I.* (notes p. 29)

![spec_notes_fig2-10_sodium_doublet_5890_5896_in_different.png](../../assets/images/spec_notes_fig2-10_sodium_doublet_5890_5896_in_different.png)
*Figure 2.10 of Ciroi's notes: Sodium doublet $\lambda\lambda 5890, 5896$ in different spectral types. The dashed vertical lines indicate the positions of He I $\lambda 5876$ and Na I $\lambda 5890$. The Y axis is in arbitrary units to make the comparison easier.* (notes p. 29)
<!-- /spec-figures -->

## see also

- [[Sodium and alkalis]]
- [[Boltzmann equation in spectroscopy]]
- [[Saha ionisation equation]]
- [[Population of excited levels]]
- [[MK luminosity classes]]
- [[Stellar spectra and spectral classification]]
- [[Why the Sequence OBAFGKM]]
- [[Interstellar absorption]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 28, 29, 33, 34


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Saha ionization equation**. "In physics, the Saha ionization equation is an expression that relates the ionization state of a gas in thermal equilibrium to the temperature and pressure. The equation is a result of combining ideas of quantum mechanics and statistical mechanics and is used to explain the spectral classification of stars. The expression was developed by physicist Meghnad Saha in 1920." ([Wikipedia](https://en.wikipedia.org/wiki/Saha_ionization_equation))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[MK luminosity classes]]
- [[Population of excited levels]]
- [[Sodium and alkalis]]
- [[Why the Sequence OBAFGKM]]
- [[Astronomical_Spectroscopy_MOC]]

