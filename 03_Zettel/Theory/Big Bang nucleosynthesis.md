---
layout: "default"
title: "Big Bang nucleosynthesis"
---
**Big Bang Nucleosynthesis (BBN)** is the production of light elements ($^4$He, D, $^3$He, $^7$Li) in the first few minutes after the Big Bang. the only place outside stellar interiors where light elements are forged. one of the three pillars of the Hot Big Bang. (companion: [[BBN_overview]] + family of BBN notes for details.)

## definition

Wikipedia: "In physical cosmology, Big Bang nucleosynthesis (also known as primordial nucleosynthesis, and abbreviated as BBN) is a model for the production of light nuclei (including, but not limited to, 2H, 3He, 4He, and 7Li) during the first ~20 minutes of the evolution of the universe" ([Big Bang nucleosynthesis](https://en.wikipedia.org/wiki/Big_Bang_nucleosynthesis)).

the professor (course notes, Section 5, pp. 5.18-5.25; Rodighiero slides, Chapter 5, slides 35-47): between about 1 s and a few minutes the cosmic fluid had the density and temperature for thermonuclear burning of part of the hydrogen into $^4$He, D and $^7$Li. it is the main indirect window on the epoch before recombination, and it solved the old problem of the universal $\sim 28\%$ helium mass fraction in stars, which stellar burning cannot explain because stars also destroy helium (e.g. $3\,^4{\rm He} \to {}^{12}$C).

## the professor's chain of steps

1. **pair equilibrium** [5.33]. a particle of mass $m$ is created and annihilated in pairs while $kT \gtrsim mc^2$. when expansion cools the bath below that, pairs annihilate and are not replaced: the critical temperature, the annihilation epoch.
2. **hadronic era** ends at $T \sim 10^{13}$ K, $t < 10^{-6}$ s (from [5.32]); **leptonic era** lasts to $T \sim 10^{10}$ K, $t \sim 1$ s.
3. **n/p by weak reactions** [5.34]: $n + \nu_e \leftrightarrow p + e^-$, $n + e^+ \leftrightarrow p + \bar\nu_e$, $n \leftrightarrow p + e^- + \bar\nu_e$, with Boltzmann ratio
$$N_n/N_p = \exp(-\Delta m\,c^2/kT) = \exp(-1.5\times10^{10}\,{\rm K}/T) \qquad [5.35]$$
4. **freeze-out** at neutrino decoupling, $T \simeq 10^{10}$ K: $N_n/N_p \simeq 0.2$, then only free decay, $N_n/(N_n + N_p) \simeq 0.16\,\exp(-t/886\,{\rm s})$ [5.36]. details in [[BBN_neutron_proton_ratio]].
5. **two-body chain** [5.37], because at $\rho_{3\,{\rm min}} \sim 30$ g m$^{-3}$ three-body encounters are too rare:
$$n + p \to {\rm D} + \gamma,\quad {\rm D} + {\rm D} \to {}^3{\rm He} + n,\quad {}^3{\rm He} + n \to {}^3{\rm H} + p,\quad {}^3{\rm H} + {\rm D} \to {}^4{\rm He} + n$$
6. **deuterium bottleneck** (below).
7. **stop at helium.** no stable nuclei with $A = 5$ or $A = 8$, and $^4$He is very tightly bound (28 MeV), so only $^7$Li follows in significant amounts. BBN is over by $\sim 15$ min (Fig. 4).

![obscos_notes_s5_p209.png](../../assets/images/obscos_notes_s5_p209.png)
*Figure 4 of the notes: mass fractions of p, n, $^2$H, $^3$H, $^3$He, $^4$He, $^7$Be, $^7$Li, $^6$Li against time (top axis, s) and temperature $T_9$ (bottom axis, $10^9$ K), with the falling baryon density (dashed, right axis). neutrons are captured into $^4$He in a sharp step at a few hundred seconds, $T_9 \approx 0.8$. from Wagoner (1973, ApJ 179, 343) (course notes, Section 5, p. 5.22; also Rodighiero slides, Chapter 5, slide 43).*

## the timeline

| event | $T$ | $t$ |
|---|---|---|
| neutrino decoupling | $1$ MeV | $\sim 1$ s |
| $e^\pm$ annihilation | $0.5$ MeV | a few s (notes: 1-4 s) |
| **deuterium production** | $0.07$ MeV | $\sim 3$ min |
| BBN ends | $0.03$ MeV | $\sim 20$ min |

BBN happens in a **very narrow window** around $T \sim 0.1$ MeV, when the temperature is just right for nuclear reactions to fuse but not high enough for photodissociation to destroy them.

## the bottleneck

the professor's version (notes pp. 5.21-5.22, slide 41): deuterium has a weak bond, broken by photons of 2.2 MeV ($T \simeq 2.5\times10^{10}$ K). D forms at higher temperatures too, but with $10^9$ photons per baryon it is destroyed faster than made. the temperature where D survives comes from the same Wien-tail argument used for recombination ([5.20], see [[Recombination]]): divide by $\sim 20$,
$$T \sim 2.5\times10^{10}\,{\rm K}/20 \sim 10^9\ {\rm K}$$
reached about 3 minutes after the Big Bang. then the chain [5.37] runs quickly and almost all surviving neutrons end up in $^4$He.

before $T \sim 0.07$ MeV, **deuterium is destroyed** by Wien-tail photons faster than it forms. but $T$ is high enough for nuclear reactions.

once $T$ drops to $\sim 0.07$ MeV, deuterium **survives** + becomes the seed for further fusion: D + p → $^3$He, D + D → $^3$He / $^3$T, etc., eventually producing $^4$He.

since there are no stable nuclei with $A = 5$ or $8$, the chain stalls at $^4$He and almost all neutrons end up there.

## the predicted abundances

light element fractions (mass fractions $Y_X$):
- **$^4$He**: $Y_{\rm He} \approx 0.247$. set mainly by the n/p ratio at the bottleneck (weak freeze-out, neutron lifetime, expansion rate); it depends on $\eta$ only logarithmically, through the time at which the bottleneck opens.
- **D/H**: $\sim 2.5 \times 10^{-5}$. very sensitive to $\eta$.
- **$^3$He/H**: $\sim 1 \times 10^{-5}$.
- **$^7$Li/H**: $\sim 5 \times 10^{-10}$.

## the professor's helium prediction

at $t \simeq 200$ s, the moment of maximal activity in Fig. 4, the neutron mass fraction from [5.36] is
$$X_n = \frac{N_n}{N_n + N_p} \simeq 0.16\,\exp(-200/886) \simeq 0.12$$
each $^4$He has two neutrons and two protons of nearly equal mass, so the helium mass fraction is twice the neutron one:
$$Y \equiv X_{\rm He} \simeq 2\times0.12 = 0.24 \qquad [5.38]$$
and by number $n_{\rm He}/(n_{\rm He} + n_H) \simeq 0.06$. (footnote 6 of the notes works this through: all neutrons sit in helium, which is half neutrons by mass, so $X_{\rm He} = 2X_n$.) check (my check): $0.16\,e^{-200/886} = 0.128$, so $Y \approx 0.25$ before rounding.

observed: helium in hot stars (UV lines) and in HII regions, extrapolated to zero metallicity because stars add helium. Fig. 5 of the notes (Olive 2000) gives $Y = 0.238 \pm 0.005$, "spectacularly consistent". the professor calls it a test with no free parameter, resting only on the CMB photon number and temperature and on laboratory cross sections (notes p. 5.24). method: [[Primordial helium abundance from HII regions]].

## the baryometer: D, $^3$He, $^7$Li

D and $^7$Li depend strongly on the baryon density at BBN (notes pp. 5.24-5.25, slide 46). high density: the chain runs to completion and burns D into He. low density: two-body encounters are rare and D, $^3$He are left unburned. since comoving baryon density is conserved, a primordial D/H in unprocessed gas measures $\Omega_b$ today. the notes' value from D:
$$\Omega_b \simeq (0.041 \pm 0.002)\left(\frac{H_0}{71\ {\rm km\,s^{-1}\,Mpc^{-1}}}\right)^{-2} \qquad [5.40]$$
i.e. $\Omega_b h^2 \simeq 0.021$ (my check), about 10 times the baryons in stars. the rest is believed to be a hard-to-see plasma at $\sim 10^5$ K (see [[Missing baryons]]).

modern D/H: $(2.527 \pm 0.030)\times10^{-5}$ from quasar absorbers (Cooke, Pettini & Steidel 2018, arXiv:1710.11129).

![obscos_notes_s5_p212.png](../../assets/images/obscos_notes_s5_p212.png)
*Figure 6 of the notes: predicted $^4$He mass fraction (green), D/H (red), $^3$He/H (blue) and $^7$Li/H (purple) against baryon density ($10^{-31}$ g cm$^{-3}$; top axis as fraction of critical density). boxes are observed ranges, the vertical band the concordant baryon density. from Schneider, Extragalactic Astronomy and Cosmology (course notes, Section 5, p. 5.25; Rodighiero slides, Chapter 5, slide 47).*

## the baryon-to-photon ratio $\eta$

$\eta$ is the **only free parameter** in standard BBN (assuming standard model + 3 neutrino species). measuring light-element abundances pins down $\eta$.

modern values from BBN abundances:
$$\eta_{\rm BBN} = 6.1 \times 10^{-10}$$

equivalent to:
$$\Omega_b h^2 = 0.0224$$

## the agreement with CMB

independent measurement: CMB acoustic peak structure gives $\Omega_b h^2$:
$$\Omega_b h^2 = 0.0224 \pm 0.0001\quad(\text{Planck 2018, arXiv:1807.06209})$$

**identical** to BBN value to high precision. **the great triumph** of $\Lambda$CDM: two independent probes of the universe at $z \sim 10^9$ + $z \sim 1100$ giving the same baryon density.

## the lithium problem

predicted $^7$Li/H: $\sim 5 \times 10^{-10}$. observed in metal-poor halo stars: $\sim 1.5 \times 10^{-10}$, **factor of 3 lower** than predicted.

possible solutions:
- **stellar diffusion**: lithium destroyed at stellar surfaces over Gyr.
- **cosmic-ray spallation**: extra production not accounted for.
- **new physics** beyond standard BBN: e.g. decaying particles, modified gravity.

active area of research. Fields et al. (2020, arXiv:1912.01132) find the problem persists and is sharper now that D/H is so precise. the stellar side is in [[07_Lithium Cosmological Problem]].

## the constraint on neutrino species

extra neutrino species would speed up the early-universe expansion, make n/p freeze out earlier and hotter, increase $^4$He. constraints:
$$N_\nu = 2.86 \pm 0.15\ \ (\text{BBN + CMB, Fields et al. 2020}), \qquad N_{\rm eff} = 2.99 \pm 0.17\ \ (\text{Planck 2018})$$

consistent with the standard 3 light neutrinos. rules out extra relativistic species at the $\sim 1$ unit level.

## where it goes wrong

- BBN makes no carbon or heavier elements, because there are no stable nuclei with mass 5 or 8.
- saying BBN starts at $kT \approx 2.2$ MeV. the photon-to-baryon ratio delays it to $\sim 10^9$ K ($\sim 0.1$ MeV).
- saying $Y_p$ measures $\Omega_b$. helium is a weak baryometer; D/H is the strong one.
- the notes' Fig. 5 value $Y = 0.238 \pm 0.005$ is from 2000; the vault's HII note gives the more recent $0.245 \pm 0.003$.

## what the professor stresses

- the steps: pair annihilation, hadronic and leptonic eras, n/p freeze-out at $10^{10}$ K, neutron decay, deuterium bottleneck at $10^9$ K ($\sim 3$ min), stop at helium (slides 35-42).
- "the nucleo-synthesis can be regarded as finished fifteen minutes after the Big Bang" (slide 43).
- $Y = 2X_n \simeq 0.24$ predicted vs $0.238$ observed, a test with no free parameter (slides 44-45).
- D and Li measure the baryon density, 10 times the baryons in stars (slides 46-47).

likely oral questions:
1. *why $Y \approx 0.24$?* n/p frozen at $\approx 0.2$ at $10^{10}$ K, decays for $\sim 200$ s to $X_n \approx 0.12$, all neutrons go into $^4$He, $Y = 2X_n$.
2. *what is the deuterium bottleneck?* D (2.2 MeV binding) is photodissociated by the Wien tail of $10^9$ photons per baryon until $T \sim 10^9$ K.
3. *why is D/H a baryometer?* the denser the plasma, the more completely D is burned to He, so D/H falls steeply with $\Omega_b h^2$.
4. *what is the lithium problem?* predicted $^7$Li/H at the CMB baryon density is about 3 times what metal-poor halo stars show.

## sources

- course notes, Section 5, pp. 5.18-5.25 (PDF pp. 205-212), eqs. [5.33]-[5.40], Figs. 4-6.
- Rodighiero slides, Chapter 5, slides 35-47.
- Wikipedia, [Big Bang nucleosynthesis](https://en.wikipedia.org/wiki/Big_Bang_nucleosynthesis).
- Fields, B. D., Olive, K. A., Yeh, T.-H. & Young, C. 2020, "Big-Bang Nucleosynthesis After Planck", JCAP 03, 010, arXiv:1912.01132, see [[Fields_Molaro_Sarkar_2020_BBN_After_Planck|literature note]].
- Cyburt, R. H., Fields, B. D., Olive, K. A. & Yeh, T.-H. 2016, "Big Bang Nucleosynthesis: 2015", arXiv:1505.01076.
- Cooke, R. J., Pettini, M. & Steidel, C. C. 2018, "One percent determination of the primordial deuterium abundance", arXiv:1710.11129.
- Planck Collaboration 2020, A&A 641, A6, arXiv:1807.06209, see [[Planck_Collaboration_2020_Cosmological_Parameters]].
- Wagoner, R. V. 1973, ApJ 179, 343 (Fig. 4).

## see also

- [[BBN_overview]]
- [[BBN_predictions]]
- [[BBN_three_steps]]
- [[BBN_baryon_to_photon_ratio]]
- [[BBN_concordance_with_CMB]]
- [[BBN_observations]]
- [[BBN_NSE_initial_conditions]]
- [[BBN_neutron_proton_ratio]]
- [[Brief thermal history]]
- [[Primordial helium abundance from HII regions]]
- [[Recombination]]
- [[07_Lithium Cosmological Problem]]
- [[Transition epochs]]
- [[Decoupling]]
- [[ΛCDM current parameters]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- fixed: $Y_p$ is set by n/p, not dominantly by $\eta$; $e^\pm$ annihilation is at a few s (notes 1-4 s), not 30 s; the unsourced $N_{\rm eff} = 2.99 \pm 0.34$ replaced by verified values (Fields et al. 2020 BBN+CMB, Planck 2018).


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Big Bang nucleosynthesis**. "In physical cosmology, Big Bang nucleosynthesis (also known as primordial nucleosynthesis, and abbreviated as BBN) is a model for the production of light nuclei (including, but not limited to, 2H, 3He, 4He, and 7Li) during the first ~20 minutes of the evolution of the universe." ([Wikipedia](https://en.wikipedia.org/wiki/Big_Bang_nucleosynthesis))
- **Big Bang Nucleosynthesis: 2015**. "Big-bang nucleosynthesis (BBN) describes the production of the lightest nuclides via a dynamic interplay among the four fundamental forces during the first seconds of cosmic time." ([arXiv:1505.01076](https://arxiv.org/abs/1505.01076))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Critical metallicity for fragmentation]]
- [[Helium spread in GCs]]
- [[Phase transitions]]
- [[Pop III nucleosynthesis signatures]]
- [[Pop III remnants in UFDGs]]
- [[Population III stars]]
- [[Observational_Cosmology_MOC]]

