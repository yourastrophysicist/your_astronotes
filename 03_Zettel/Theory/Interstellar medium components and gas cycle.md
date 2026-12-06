---
layout: "default"
title: "Interstellar medium components and gas cycle"
---
the space between the stars in the Galactic disk is filled with gas and dust known collectively as the **Interstellar Medium (ISM)**. while comprising only $\sim 10-15\%$ of the baryonic mass of the Galactic disk, the ISM is the reservoir where stars are born and where dying stars deposit newly synthesized chemical elements.

![milkyway-14.png](../../assets/images/milkyway-14.png)

---

## the Star-Gas-Star cycle

star formation and stellar death establish a continuous cosmic recycling loop:
$$\text{Cold Molecular Clouds} \;\xrightarrow{\text{collapse}}\; \text{Protostars} \;\xrightarrow{\text{fusion}}\; \text{Main Sequence Stars}$$
$$\downarrow$$
$$\text{Enriched ISM} \;\xleftarrow{\text{SN, planetary nebulae, winds}}\; \text{Evolved Stars (RGB, AGB, SN)}$$

in each cycle, $\sim 70-80\%$ of the gas is locked up in long-lived low-mass stars or compact corpses (white dwarfs, neutron stars, black holes), while $\sim 20-30\%$ is returned to the ISM enriched in metals (C, N, O, Fe).

![milkyway-15.png](../../assets/images/milkyway-15.png)

---

## the four phases of the Interstellar Medium

the ISM is in rough thermal and mechanical pressure equilibrium ($P/k_B \sim 10^3 - 10^4 \text{ K cm}^{-3}$), partitioning into four distinct physical phases:

### 1. Cold Molecular Clouds (GMCs)
- **temperature**: $T \sim 10 - 30$ K.
- **density**: $n_H \sim 10^2 - 10^6 \text{ cm}^{-3}$.
- **composition**: molecular hydrogen ($H_2$), Helium, dust grains, and trace molecules (CO, HCN, $H_2O$, $NH_3$).
- **observational tracer**: $H_2$ lacks a permanent electric dipole moment, so it cannot emit at cold temperatures. molecular gas is mapped via the **carbon monoxide rotational transition** $^{12}\text{CO}(J=1\to 0)$ at $\lambda = 2.6$ mm ($115$ GHz) using millimetric radio telescopes (IRAM, ALMA).
- **astrophysical role**: the exclusive sites of active star formation.

![milkyway-16.png](../../assets/images/milkyway-16.png)

### 2. Cold Neutral Medium (CNM) and the 21 cm HI line
- **temperature**: $T \sim 50 - 100$ K.
- **density**: $n_H \sim 20 - 50 \text{ cm}^{-3}$.
- **composition**: neutral atomic hydrogen (HI).

![milkyway-17.png](../../assets/images/milkyway-17.png)

#### the 21 cm hyperfine spin-flip transition
in the ground state of neutral atomic hydrogen ($1s$), the electron and proton spins can be either parallel ($F=1$, triplet) or antiparallel ($F=0$, singlet). the energy difference between these states corresponds to a photon of:
$$\Delta E = 5.874 \times 10^{-6} \text{ eV} \implies \nu_0 = 1420.405751 \text{ MHz} \implies \boxed{\, \lambda_0 = 21.106 \text{ cm} \,}$$

the transition probability is extremely small: Einstein $A_{10} \approx 2.85 \times 10^{-15} \text{ s}^{-1}$ (spontaneous decay half-life $t_{1/2} \approx 11$ million years). 

**why it is revolutionary**: despite the tiny transition probability, the cosmic abundance of neutral hydrogen is colossal. 21 cm radio photons pass completely unattenuated through interstellar dust, allowing radio astronomers (using Arecibo, Effelsberg, VLA, FAST) to map the neutral gas spiral structure and kinematics across the entire Milky Way disk!

![milkyway-18.png](../../assets/images/milkyway-18.png)

### 3. Warm Neutral and Ionized Medium (WNM / WIM) & HII regions
- **temperature**: $T \sim 6000 - 10,000$ K.
- **density**: $n_H \sim 0.1 - 10^3 \text{ cm}^{-3}$.
- **HII regions (Stromgren spheres)**: photoionized plasma surrounding hot O and B stars ($T_{\text{eff}} > 30,000$ K) emitting Lyman continuum photons ($h\nu > 13.6$ eV). 
- **observational tracers**: luminous hydrogen recombination lines (**$H\alpha$ at $656.3$ nm**) and collisionally excited forbidden lines (**[O III] at $500.7$ nm**, [N II], [S II]).

![milkyway-19.png](../../assets/images/milkyway-19.png)

![milkyway-20.png](../../assets/images/milkyway-20.png)

### 4. Hot Ionized Coronal Medium (HIM)
- **temperature**: $T \sim 10^6$ K.
- **density**: $n_H \sim 10^{-3} - 10^{-2} \text{ cm}^{-3}$ (extremely rarefied).
- **origin**: shock waves driven by core-collapse supernova explosions and high-velocity stellar winds from OB associations.
- **observational tracers**: diffuse soft X-ray emission and UV absorption lines from highly stripped ions (O VI, C IV, N V).

![milkyway-21.png](../../assets/images/milkyway-21.png)

---

## superbubbles, galactic chimneys, and the galactic fountain

when multiple supernovae detonate within a young OB association, their individual shock waves merge into an expanding **superbubble** with diameters of hundreds of parsecs:
1. the bubble expands until its radius exceeds the scale height of the gas disk ($R > h_z \sim 300$ pc).
2. the superbubble bursts through the disk into the lower-density halo, blowing a **galactic chimney**.
3. hot, metal-enriched gas vents upward into the Galactic halo at hundreds of km/s.
4. in the halo, the gas cools radiatively over $\sim 10^7-10^8$ years, condenses into neutral clouds, and rains back gravitationally onto the disk: the **Galactic Fountain**. this process homogenizes chemical enrichment across the Galactic disk.

![milkyway-22.png](../../assets/images/milkyway-22.png)

![milkyway-23.png](../../assets/images/milkyway-23.png)

![milkyway-24.png](../../assets/images/milkyway-24.png)

---

## worked example

the phases are close to pressure balance. with $P/k_B = nT$:

| phase | $n$ (cm$^{-3}$) | $T$ (K) | $nT$ (K cm$^{-3}$) |
|---|---|---|---|
| cold neutral | 30 | 100 | 3000 |
| warm neutral | 0.5 | 8000 | 4000 |
| warm ionized | 0.3 | 8000 | 2400 |
| hot ionized | 0.003 | $10^6$ | 3000 |

molecular clouds are the exception, held by their own gravity at $nT \sim 10^5$.

## where it goes wrong

- the hot phase fills about half of the volume but holds very little of the mass. most of the mass is in the cold clouds.
- H$_2$ has no dipole moment and cannot be seen directly in cold gas. it is traced through CO with a conversion factor that is uncertain by a factor of two.
- the gas cycle is not closed. galaxies accrete fresh gas and lose some to winds.

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Milky Way structure]]
- [[Stellar populations I II III]]
- [[Spiral arm kinematics]]
- [[Jeans theory and protostellar formation]]
- [[Interstellar absorption]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Interstellar medium|500](https://commons.wikimedia.org/wiki/Special:FilePath/WHAM_survey.png?width=600)
*Lead figure of the Wikipedia article Interstellar medium* ([Commons file page](https://commons.wikimedia.org/wiki/File:WHAM_survey.png), Haffner, L. M.; Reynolds, R. J.; Tufte, S. L.; Madsen, G. J.; Jaehnig, K. P.; Percival, J. W. (December 2003). "The Wisc, Attribution, as used on the Wikipedia article [Interstellar medium](https://en.wikipedia.org/wiki/Interstellar_medium))

- **Interstellar medium**. "The interstellar medium (ISM) is the matter and radiation that exists in the space between the star systems in a galaxy. This matter includes gas in ionic, atomic, and molecular form, as well as dust and cosmic rays. It fills interstellar space and blends smoothly into the surrounding intergalactic medium." ([Wikipedia](https://en.wikipedia.org/wiki/Interstellar_medium))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Galactic coordinate system]]
- [[Galaxies across wavelengths]]
- [[Interstellar absorption]]
- [[Milky Way structure]]
- [[Molecular clouds]]
- [[Multi-phase structure of the interstellar medium]]
- [[Spiral arm kinematics]]
- [[Stellar populations I II III]]
- [[Astrophysics_of_the_Interstellar_Medium_MOC]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]

