---
layout: "default"
title: "Recombination"
---
**cosmological recombination** at $z \sim 1100$ ($T \sim 0.26$ eV) is the moment when free electrons combined with protons to form neutral hydrogen. **the universe became transparent** + the **CMB was released**. one of the three pillars of the Hot Big Bang.

(companion: [[Saha equation and recombination]] for the detailed Saha analysis + Case B physics; [[Photon decoupling and CMB]] for the CMB perspective.)

## definition

Wikipedia: "recombination refers to the epoch during which charged electrons and protons first became bound" to form electrically neutral hydrogen atoms; "Recombination occurred about 378000 years after the Big Bang (at a redshift of z = 1100)" ([Recombination (cosmology)](https://en.wikipedia.org/wiki/Recombination_(cosmology))).

the professor (course notes, Section 5, pp. 5.7-5.8, 5.12-5.13; Rodighiero slides, Chapter 5, slides 10, 15, 25-27): running the film backwards, each atom sits in an ever denser and hotter photon bath; once the photons exceed $\sim 3000$ K hydrogen is ionized, free electrons appear, the cross section jumps to Thomson and the universe turns from fully transparent to fully opaque. the transition, seen forward, is recombination (or decoupling), at $z \simeq 1100$. it acts as a **last scattering surface**, like a stellar photosphere, and an effective horizon for direct vision.

## the setup

before recombination, the universe was a **plasma** of free electrons + protons + photons. photons scattered constantly off free electrons via Thomson scattering. mean free path was tiny; **opaque**.

as the universe expanded, $T$ dropped. eventually, electrons + protons combined to form **neutral H**:
$$e^- + p^+ \to H + \gamma$$

once enough electrons are bound up in atoms, photons stop scattering frequently; mean free path becomes longer than the Hubble radius. **transparent**.

## the temperature: $T \sim 0.26$ eV, not $13.6$

naive expectation: H ionises at $\chi_H = 13.6$ eV, so recombines around $T \sim$ that. but observations + Saha calculations give $T_{\rm rec} \sim 0.26$ eV ($T \sim 3000$ K, $z \sim 1100$).

**why much lower**: there are $\eta^{-1} \sim 10^9$ photons per baryon. even a small fraction in the Wien tail above $13.6$ eV is enough to keep H ionised. you need $T$ to drop until the **Wien tail population is below $\sim n_b$**. that gives $T \sim 0.26$ eV.

quantitative: Saha equation 
$$\frac{n_p n_e}{n_H} = \left(\frac{m_e k_BT}{2\pi\hbar^2}\right)^{3/2}\,e^{-\chi_H/k_BT}$$

solving for ionisation fraction $X_e = n_e/n_b$:
- $T \sim 0.5$ eV: $X_e \sim 0.99$ (still ionised).
- $T \sim 0.30$ eV: $X_e \sim 0.5$.
- $T \sim 0.25$ eV: $X_e \sim 0.1$.
- $T \sim 0.20$ eV: $X_e \sim 0.001$.

so recombination is **rapid** but not instantaneous. happens over $\Delta z \sim 100$ around $z = 1100$.

## the professor's two-step estimate

**step 1, the naive answer** [5.19]. set $kT$ equal to the ionization energy:
$$T = \frac{h\nu}{k} = \frac{13.6\,{\rm eV}}{k} = \frac{13.6\times1.6\times10^{-12}}{1.38\times10^{-16}} \simeq 157\,000\ {\rm K}$$
which with $T_0 = 2.728$ K would mean $z \sim 58\,000$ ($a \sim 1.7\times10^{-5}$). wrong, because it ignores that there are $\sim 10^9$ photons per baryon [5.18] and only one energetic photon per atom is needed.

**step 2, the Wien tail** [5.20]. the fraction of blackbody photons above energy $E$, in the Wien limit, is
$$\frac{n(\varepsilon_\gamma > E)}{n(\varepsilon_\gamma > 0)} = \frac{8\pi (kT/hc)^3 e^{-x}(2+2x+x^2)}{16\pi (kT/hc)^3} = e^{-x}\left(1 + x + \frac{x^2}{2}\right), \qquad x = \frac{E}{kT}$$
(the denominator uses $\int_0^\infty x^2/(e^x - 1)\,dx \approx 2$, the notes' approximation of $2\zeta(3) = 2.40$). set this equal to the number of atoms per photon, $10^{-9}$, with $E = 13.6$ eV: $x \simeq 26.68$, so
$$T \simeq \frac{157\,000\ {\rm K}}{26.68} \simeq 5900\ {\rm K}$$
above which the universe is fully ionized. check (my check): $e^{-26.68}(1 + 26.68 + 355.9) \approx 9.9\times10^{-10}$.

**step 3, the detailed calculation** (Saha plus kinetics, Section 6 of the notes) moves the peak of neutral-hydrogen production lower, to $T \simeq 3000$ K:
$$z_{\rm rec} \simeq 3000/2.728 \simeq 1100 \quad (a \sim 9\times10^{-4}) \qquad [5.21]$$
the ionized fraction drops over $\Delta z \sim 200$ around $z \sim 1080$. the age follows from the full $H(z)$ with $\Lambda$: $t_{\rm rec} \simeq 380\,000$ yr [5.30].

the factor $\sim 27$ between 13.6 eV and the real ionization temperature is the "photon-to-baryon lever"; the notes reuse the same argument for the deuterium bottleneck in [[Big Bang nucleosynthesis]].

![obscos_deck_ch5_s21.png](../../assets/images/obscos_deck_ch5_s21.png)
*Figure 3(B) of the course: radiation and gas temperature against scale factor, with recombination at $z \sim 1080$, 380 000 yr after the Big Bang, where the gas leaves $T_\gamma \propto a^{-1}$ (Rodighiero slides, Chapter 5, slide 21).*

## the redshift + age

with $T(z) = T_0(1 + z)$ + $T_0 = 2.725$ K $= 2.35 \times 10^{-4}$ eV:
$$z_{\rm rec} = T_{\rm rec}/T_0 - 1 \approx 1100$$

corresponding cosmic age:
$$t_{\rm rec} \approx 380\,000\,\text{yr}$$

(in $\Lambda$CDM).

## the consequences

after recombination:
- **photons free-stream**: their distribution is **frozen** at recombination. observed today as the **CMB** with anisotropies $\Delta T/T \sim 10^{-5}$.
- **baryons fall into dark-matter potentials**: gas can collapse + form structures.
- **the Dark Ages begin**: no luminous sources for $\sim 100$ Myr, until first stars form.

## the last scattering surface

photons we see in the CMB had their **last scattering** at recombination. this defines a 2D **last scattering surface** (LSS) at $z = 1100$.

LSS thickness $\sim 100$ in $z$ units. corresponds to a comoving thickness of $\sim 10$ Mpc.

CMB anisotropies are signs of density perturbations on the LSS: hotter spots = denser regions; colder = under-dense. directly observable.

## the late ionisation history

after recombination at $z = 1100$, the universe stays largely **neutral** until **reionisation** at $z \sim 6$ to $10$, when first stars + AGN reionise the IGM.

so the **electron density** has a U-shape: high before recombination, low between $z = 1100$ + $\sim 10$, then high again after reionisation.

## where it goes wrong

- answering "13.6 eV" or "157 000 K". the photon-to-baryon ratio pushes it to $\sim 3000$ K.
- treating recombination as instantaneous: $\Delta z \sim 200$ in the notes, which is why the last scattering surface has a thickness.
- the Saha equation alone overestimates the speed of recombination. Lyman-alpha photons re-excite atoms and the real process goes through the slow two-photon $2s \to 1s$ decay (Peebles 1968, ApJ 153, 1).

## what the professor stresses

- the transparent-to-opaque transition and the change of cross section to $\sigma_T$ (slide 15).
- the naive 157 000 K / $z \sim 58\,000$ against the real 3000 K / $z \sim 1100$, and the reason: $10^9$ photons per baryon (slides 25-27).
- the CMB was released here and has travelled mostly undisturbed for the Hubble time (notes p. 5.8).

likely oral questions:
1. *why does hydrogen recombine at 0.26 eV and not 13.6 eV?* $\eta^{-1} \sim 10^9$; the Wien tail above 13.6 eV holds one photon per atom until $kT \approx 13.6\,{\rm eV}/27$, and the full Saha calculation gives $\sim 3000$ K.
2. *what is the last scattering surface?* the shell at $z \simeq 1100$ where the Thomson optical depth drops below one, the cosmic photosphere.
3. *at what $z$ and age?* $z \simeq 1100$, $t \simeq 380\,000$ yr.

## sources

- course notes, Section 5, pp. 5.7-5.8, 5.12-5.13, eqs. [5.18]-[5.21], [5.30].
- Rodighiero slides, Chapter 5, slides 10, 15, 21, 25-27.
- Wikipedia, [Recombination (cosmology)](https://en.wikipedia.org/wiki/Recombination_(cosmology)).
- Peebles, P. J. E. 1968, ApJ 153, 1 (pre-arXiv), see [[Peebles_1968_Recombination_of_the_Primeval_Plasma]].

## see also

- [[Saha equation and recombination]]
- [[Decoupling]]
- [[Photon decoupling and CMB]]
- [[CMB - discovery and blackbody spectrum]]
- [[Adiabatic cooling of radiation and matter]]
- [[BBN_baryon_to_photon_ratio]]
- [[Peebles_1968_Recombination_of_the_Primeval_Plasma]]
- [[CMB anisotropies]]
- [[Reionization]]
- [[Brief thermal history]]
- [[Transition epochs]]
- [[Case A vs Case B recombination]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Recombination (cosmology)**. "In cosmology, recombination refers to the epoch during which charged electrons and protons first became bound to form electrically neutral hydrogen atoms. Recombination occurred about 378000 years after the Big Bang (at a redshift of z = 1100)." ([Wikipedia](https://en.wikipedia.org/wiki/Recombination_%28cosmology%29))
- **Cosmic Microwave Background Anisotropies**. "Cosmic microwave background (CMB) temperature anisotropies have and will continue to revolutionize our understanding of cosmology." ([arXiv:astro-ph/0110414](https://arxiv.org/abs/astro-ph/0110414))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Decoupling]]
- [[Observational_Cosmology_MOC]]

