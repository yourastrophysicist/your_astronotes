---
layout: "default"
title: "Transit false positive vetting and blending validation"
---
in wide-field photometric surveys (Kepler, K2, TESS), astrophysical false positives outnumber true planetary transits. confirming exoplanets requires systematic vetting protocols.

## astrophysical false positive topologies

1. **eclipsing binary (EB)**: two stars in an edge-on orbit produce eclipses. if grazing ($b > 1 - k$), the eclipse depth is shallow ($\sim 1\%$), mimicking a giant planet.
2. **blended background eclipsing binary (BEB)**: an unresolved distant EB falls inside the photometric aperture of a bright foreground target. its deep eclipse ($50\%$) is diluted by the target's flux:

   $$\delta_{\text{apparent}} = \frac{\Delta F_{\text{EB}}}{F_{\text{target}} + F_{\text{EB}}} \approx \frac{\Delta F_{\text{EB}}}{F_{\text{target}}} \ll 1$$

   producing transit-like depths of $0.01 - 1\%$.
3. **hierarchical triple systems**: a stellar binary orbiting the target star.
4. **white dwarf or brown dwarf transits**: an object with planetary radius ($R \sim R_\oplus - R_{\text{Jup}}$) but stellar/substellar mass.

## vetting diagnostic tests

- **odd-even depth comparison**: comparing depths of alternating transits. eclipsing binaries with slight temperature differences exhibit secondary eclipses of different depths.
- **in/out centroid pixel shifts**: measuring the flux-weighted center-of-light during transit versus out of transit. a significant pixel shift indicates the eclipse source is offset from the target star (a blended background star).
- **multi-band transit depth consistency**: planetary transits are achromatic (depth is identical across optical filters), whereas blended EBs exhibit chromatic depths due to temperature differences between foreground and background stars.
- **high-resolution speckle / AO imaging**: searching for close stellar companions within $0.1'' - 2''$.

## probabilistic validation frameworks

when RV confirmation is unfeasible (e.g. faint stars), tools like `VESPA`, `PASTIS`, and `TRICERATOPS` compute the Bayesian False Positive Probability (FPP):

$$\text{FPP} = 1 - P(\text{Planet} \mid D) = \frac{\sum P(\text{FP}_i) \mathcal{L}(\text{FP}_i)}{\sum P(\text{FP}_i) \mathcal{L}(\text{FP}_i) + P(\text{Planet}) \mathcal{L}(\text{Planet})}$$

a candidate is statistically validated when $\text{FPP} < 10^{-3}$ ($< 0.1\%$).

## in class, 14 dec 2026 (2026-12-14 lecture)

- **five false-positive and unconfirmable topologies (`lecture_09_12_2025.pdf pp. 2 to 20`)**:
  1. **grazing eclipsing binary** (`KIC 10661783`, `p. 7`), caught via V-shape, chromatic multi-band depths, secondary eclipse, ellipsoidal modulation, and 2 to 3 low-resolution RVs ($\sim 10\text{ km s}^{-1}$).
  2. **main-sequence dwarf eclipsing a giant star** (`CoRoT ID 102783901`, `LRa02_E2_2249`, `pp. 8 to 12`), caught via long duration ($\tau \approx 1.3\text{ d}$ for $10\,R_\odot$ at $P=10\text{ d}$), a single low-resolution spectrum + Gaia parallax, and 2 RVs showing $\pm 15\text{ km s}^{-1}$.
  3. **blended background eclipsing binary (BEB)** inside wide survey pixels (CoRoT $2.32''$, Kepler $4''$, TESS $21''$, PLATO $15''$, `pp. 13 to 15`), mitigated with Gaia DR3 contaminant lists in the PLATO Input Catalogue and high-resolution imaging (see [[Background eclipsing binary dilution, pixel scale and the magnitude contrast equation]]).
  4. **hierarchical triple system** (`CoRoT LRa02_E2_0121`, Tal-Or et al. 2011, `pp. 16 to 17`), where the bright primary shows a linear RV trend while the secondary CCF peak moves by $\pm 40\text{ km s}^{-1}$.
  5. **early-type rapid rotators** earlier than $\sim$F3 (`LRa02_E1_4129`, `pp. 18 to 19`) and **faint hosts** (`CoRoT-22` at $V=13.9$, `p. 20`, inconclusive even after 31 RVs).
- **CoRoT Initial Run yield (`p. 21`)**: out of 26 candidates from 12,000 stars, 9 were grazing EBs, 8 BEBs, 3 unsuitable hosts, 4 unclear, and only 2 confirmed planets ($\sim 10\%$).
- **validation against confirmation**: see [[Statistical validation versus radial velocity confirmation of transiting exoplanets]] for `BLENDER`, `PASTIS`, `VESPA`, Mantovan et al. (2022), Morton et al. (2016), and Beleznay & Kunimoto (2022).

![exo 2025-12-09 p12 corot giant rv](../../assets/images/exo_2025-12-09_p12_corot_giant_rv.png)
*CoRoT `LRa02_E2_2249` K0 III giant false positive exposed with spectroscopy and two RV epochs* (lecture_09_12_2025.pdf, p. 12).

![exo 2025-12-09 p17 corot triple](../../assets/images/exo_2025-12-09_p17_corot_triple.png)
*CoRoT `LRa02_E2_0121` hierarchical triple system (Tal-Or et al. 2011)* (lecture_09_12_2025.pdf, p. 17).

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[17_Transit_False_Positives_and_Vetting_Protocols]]
- [[Mandel-Agol analytical transit light curve model]]
- [[Space transit observatories and CHEOPS-PLATO missions]]
- [[Background eclipsing binary dilution, pixel scale and the magnitude contrast equation]]
- [[Statistical validation versus radial velocity confirmation of transiting exoplanets]]



## Vault Connections

- **Prof source**: lecture_09_12_2025.pdf, slides 2 to 23 (2025/2026 deck)
- **Source lecture note**: 2026-12-14 Exoplanetary Astrophysics, Lecture 21

## Linked References

- [[Mean stellar density determination from transit observables]]
- [[Space transit observatories and CHEOPS-PLATO missions]]
- [[Exoplanetary_Astrophysics_MOC]]


