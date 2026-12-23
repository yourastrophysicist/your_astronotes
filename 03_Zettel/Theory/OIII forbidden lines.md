---
layout: "default"
title: "OIII forbidden lines"
---
$[OIII]$ forbidden lines are the **canonical $T_e$ diagnostic** in photoionised nebulae, and three of the brightest emission lines in HII regions, planetary nebulae, and AGN narrow-line regions.

## the energy levels

doubly ionised oxygen O$^{2+}$ has $2p^2$ valence configuration, same as neutral C. allowed terms (see [[Equivalent vs nonequivalent electrons]]):
- ground $^3P_{0,1,2}$ (Hund: $J = 0$ for less-than-half).
- $^1D_2$ at $\sim 2.5$ eV above ground.
- $^1S_0$ at $\sim 5.4$ eV above ground.

all three are even parity (from $2p^2$), so any transition between them is **parity-forbidden** at E1 and proceeds via M1.

## the famous lines

### $\lambda 4959, 5007$ Å ("the green doublet")

$^1D_2 \to ^3P_{1, 2}$:
- $\lambda 4958.91$ Å: $^1D_2 \to ^3P_1$, $A = 6.7 \times 10^{-3}$ s$^{-1}$.
- $\lambda 5006.84$ Å: $^1D_2 \to ^3P_2$, $A = 2.0 \times 10^{-2}$ s$^{-1}$.

ratio $A(5007)/A(4959) = 3.0$ exactly (statistical-weight ratio of upper to lower $J$). so $F(5007)/F(4959) = 3.0$, a fundamental atomic-physics constant.

these are often called the **"green nebular lines"** because they're the brightest visible lines in many nebulae and planetary nebulae (e.g. M57 the Ring Nebula, NGC 7027). before $1927$ they were attributed to a hypothetical "nebulium."

### $\lambda 4363$ Å ("the auroral line")

$^1S_0 \to ^1D_2$, $A = 1.7$ s$^{-1}$. a much higher upper level ($5.4$ eV) than $\lambda 4959, 5007$ ($2.5$ eV).

intrinsically much fainter (typically $1\%$ of $\lambda 5007$) but its **temperature sensitivity** comes from the high excitation energy.

## the temperature diagnostic

at low $n_e$, the line ratio is:

$$\frac{F(\lambda 4363)}{F(\lambda 4959 + \lambda 5007)} \propto \frac{A(\lambda 4363)\,e^{-E_S/k_BT_e}}{A(\lambda 4959+5007)\,e^{-E_D/k_BT_e}} = \text{const}\cdot e^{-(E_S - E_D)/k_BT_e}$$

with $E_S - E_D \approx 2.9$ eV. so:
- $T_e = 8000$ K ($k_BT_e = 0.69$ eV): ratio $\sim 0.005$.
- $T_e = 12\,000$ K: ratio $\sim 0.025$, factor $5$ change.
- $T_e = 20\,000$ K: ratio $\sim 0.06$.

very steep, hence sensitive. in practice, measuring $\lambda 4363$ requires high-quality spectra; faint compared to the green doublet.

## practical caveats

1. **density correction**: $\lambda 4363$ has higher critical density ($n_c \sim 3 \times 10^7$ cm$^{-3}$) than $\lambda 5007$ ($n_c \sim 7 \times 10^5$). at $n_e \gtrsim 10^5$, $\lambda 5007$ saturates first, biasing the ratio toward higher apparent $T_e$.
2. **$\lambda 4363$ contamination**: blended with Hg I sky line in some sites. careful sky-subtraction needed.
3. **thermal-pressure-driven $T$ gradient**: real nebulae have $T_e$ inhomogeneities; the ratio measures a $T$-weighted mean.

modern abundance work (gas-phase metallicity in extragalactic HII regions) heavily relies on $\lambda 4363$ measurements; absence of detection requires "strong-line" calibration (R23, N2, O3N2 indices).

## scaling with metallicity

$[OIII]$ abundance traces gas-phase oxygen. ratio of $[OIII]\,\lambda 5007$ to H$\beta$ is:

$$\frac{F(5007)}{F(H\beta)} \sim \frac{n(O^{2+})}{n_e}\cdot\frac{q_{O,1D \to ^3P}}{\alpha^{\rm eff}_{H\beta}}\cdot e^{-E/k_BT_e}$$

at low metallicity, $n(O^{2+})/n_e$ small (less O total), and $T_e$ is high (less metal cooling), so the ratio depends on metallicity in a non-monotonic way. the famous "double-valued" R23 diagnostic ($R_{23} = ([OII] + [OIII])/H\beta$) reflects this.

## oral exam notes (2026-12-17)

in the 2026-12-17 - Astronomical Spectroscopy Oral Exam, Prof. Ciroi tested two practical readings of the `[O III]` diagnostic ratio $R = I(\lambda 4959 + \lambda 5007)/I(\lambda 4363)$:
1. **reading a spectrum by eye** - because $\lambda 4363$ sits in the denominator, a very faint $\lambda 4363$ line means a **large** $R$, which implies a **lower** electron temperature $T_e$.
2. **explicit low-density validity check** - in $R \approx \frac{7.73\exp(32\,900/T_e)}{1 + 4.5\times 10^{-4}\,n_e/\sqrt{T_e}}$, taking $T_e = 10^4$ K ($\sqrt{T_e} = 10^2$) reduces the correction term to $4.5\times 10^{-6}\,n_e$. neglecting it requires $n_e \ll 10^6$ cm$^{-3}$ (practically $n_e \lesssim 10^4\text{--}10^5$ cm$^{-3}$). at high density (e.g. $n_e \sim 10^{10}$ cm$^{-3}$) the ratio depends strongly on $n_e$ and cannot isolate $T_e$ alone (the same caveat applies to `[N II]`).

<!-- spec-figures -->
## Figures

![spec notes fig5-06 the grotrian diagram of o iii](../../assets/images/spec_notes_fig5-06_the_grotrian_diagram_of_o_iii.png)
*Figure 5.6 of Ciroi's notes: The Grotrian diagram of [O III]λ2321, λ4363, λ4959, λ5007.* (notes p. 70)

![spec notes fig5-07 the temperature can be estimated from](../../assets/images/spec_notes_fig5-07_the_temperature_can_be_estimated_from.png)
*Figure 5.7 of Ciroi's notes: The temperature can be estimated from the [O III] lines ratio. This curve was calculated with the IRAF task TEMDEN by assuming $N_e = 10^3$ cm$^{-3}$.* (notes p. 73)
<!-- /spec-figures -->

## see also

- [[Forbidden lines]]
- [[Forbidden line diagnostics]]
- [[Critical density]]
- [[Two-level atom]]
- [[Spectroscopic Te diagnostics]]
- [[Selection rules]]
- [[Atomic term symbols]]
- [[Equivalent vs nonequivalent electrons]]
- [[BPT diagram]]
- [[H II region spectroscopy]]
- [[Planetary nebula spectroscopy]]



## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 73, 74, 75, 77

## Linked References

- [[BPT diagram]]
- [[Collisional excitation rate]]
- [[Cooling rate in HII regions]]
- [[Critical density]]
- [[Equilibrium temperature]]
- [[Forbidden line diagnostics]]
- [[Forbidden lines]]
- [[Forbidden vs permitted vs semiforbidden transitions]]
- [[Galactic novae spectroscopy]]
- [[Planetary nebula spectroscopy]]
- [[SII forbidden lines]]
- [[Selection rules]]
- [[Spectroscopic Te diagnostics]]
- [[Symbiotic star spectroscopy]]
- [[Two-level atom]]
- [[Astronomical_Spectroscopy_MOC]]
- 2026-12-17 - Astronomical Spectroscopy Oral Exam


