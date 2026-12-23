---
title: "Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4"
type: zettel
created: 2026-12-07
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Gaia_DR4_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - gaia-dr4
  - astrometry
  - brown-dwarfs
---

# Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4

> *A high-probability astrometric or transit signal is still a candidate, not a confirmed planet. Confirmation requires dynamical mass verification below the deuterium-burning threshold near 13 Jupiter masses, whereas the Gaia DR4 catalogue extends to 30 Jupiter masses to span the empirical brown dwarf desert floor.*

---

## What defines a confirmed exoplanet (Prof. Piotto, 7 Dec 2026)
- **Astrometric or transit detections alone remain candidates**: Even when statistical vetting produces high-confidence samples such as the **~550 "as good as confirmed"** or **~2,300** high-probability Gaia DR4 candidates ($M_c < 13\,M_{\rm J}$), Prof. Piotto stressed **"I do not call them confirmed... almost all of them must be confirmed"** before entering the NASA or European Exoplanet Archives. He advised focusing follow-up first on the **~550** top candidates before working through the **~2,300** (`2,303` with $P_{\rm exo}, P_{\rm dark} > 0.5$ and $M_c < 13\,M_{\rm J}$ in `DPACP-292` Table 3), explicitly separating **statistical/demographic value** (where the candidate sample is already valuable) from **individual-object confirmation** (which still requires follow-up).
- **Role of radial velocity follow-up**:
  - Radial velocity alone yields only the minimum mass $M_p \sin i$.
  - Gaia astrometry supplies the orbital inclination $i$, so **combining a Gaia astrometric orbit with RV follow-up** breaks $\sin i$ and measures the **true companion mass $M_p$** (and rules out luminous twin binaries via SB2 lines or large velocity amplitudes; see [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]).
  - Once $M_p$ is confirmed below **$13\,M_{\rm J}$**, the object is an unambiguous confirmed planet. In DR4 itself, only **8 new Gaia planets** (`Gaia-7 b` to `Gaia-14 b`, via internal `AstroSpectroSB1`, external RVs, or `K2A0` + RVS) plus **PDS 70 e** (`DPACP-248`) have reached confirmation (`DPACP-292` Table 4, `DPACP-248`).

## The 13 $M_{\rm J}$ deuterium-burning limit versus DR4's 30 $M_{\rm J}$ cut
- **Physical boundary ($\sim 11\text{--}13\,M_{\rm J}$)**: Above roughly $11\text{--}13\,M_{\rm J}$ (depending on metallicity), core temperatures ignite **deuterium fusion** ($^2\mathrm{H} + p \to {}^3\mathrm{He} + \gamma$). Objects above this threshold are **brown dwarfs**, not planets (consistent with the IAU working definition; see [[IAU 2006 definition of a planet, dwarf planets and the Pluto reclassification]]). Piotto noted that if objects above $13\,M_{\rm J}$ counted as planets, earlier observers *"would have won the Nobel Prize with the discovery 10 years before Mayor and Queloz"* (alluding to pre-1995 high-mass claims such as HD 114762 b; see [[Pre-1995 exoplanet candidates from Campbell Walker Yang 1988 to PSR B1257+12]]).
- **Why Prof. Piotto rejected the headline 8,200 count**: Slide 10 of `lecture_EP_07_12_2026.pdf` ("An avalanche of new neighbors") reports **9,595 ASOI+TROI+RVOI** (**8,153 new ASOI**, **1,095 new TROI**, **51 new RVOI**), **550 as-good-as-confirmed**, **2,300 high-confidence candidates**, and **8 confirmed planets (`Gaia-7` – `14`)** from Gaia RVS and archival RVs. Presenting the **~8,200** DR4 `Gaia-ASOI` entries ($M_c < 30\,M_{\rm J}$; `8,230` in `DPACP-292` Table 3, of which only `3,654` have $M_c < 13\,M_{\rm J}$ and `566` are `< 13 MJ` gold-sample candidates in `DPACP-248` with `553` new) alongside confirmed exoplanet discoveries (slide 14) is **"absolutely unacceptable, absolutely creating confusion"**, because the $13\text{--}30\,M_{\rm J}$ interval mixes brown dwarfs and stars into planetary statistics.

![exo 2026-12-07 p11 dr4 candidate tiers](../../assets/images/exo_2026-12-07_p11_dr4_candidate_tiers.png)
*Gaia DR4 astrometric candidate tiers (~550 as good as confirmed $< 13\,M_{\rm J}$, ~2,300 high confidence $< 13\,M_{\rm J}$, ~8,200 $< 30\,M_{\rm J}$) critiqued by Prof. Piotto (p. 11 of lecture_EP_07_12_2026.pdf, ESA/Gaia/DPAC).*

![exo 2026-12-07 p14 cumulative dec2 2026](../../assets/images/exo_2026-12-07_p14_cumulative_dec2_2026.png)
*Annual and cumulative discovery jump on 2 December 2026 comparing NASA Exoplanet Archive confirmed planets (orange) with Gaia DR4 H-C and ASOI candidates (p. 14 of lecture_EP_07_12_2026.pdf, INAF/ESA).*
- **Why `DPACP-292` chose `m2_lower < 30 MJ` (DR4 sync)**: In [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]], the 1,800-companion gold sample shows that the empirical brown dwarf desert density minimum lies near **$20.2\,M_{\rm J}$** and the sharp host-metallicity drop from $+0.21$ dex (core accretion) to $+0.06$ dex (cloud fragmentation) occurs at **$23.1 \pm 1.2\,M_{\rm J}$**. Setting the catalogue cutoff at $30\,M_{\rm J}$ retains the full transition across the desert floor for demographic studies, even though objects above $13\,M_{\rm J}$ exceed the IAU deuterium-burning limit.

![gdr4 p292 pexo vs m2lower](../../assets/images/gdr4_p292_pexo_vs_m2lower.png)
*Fig. 1 of [[DPACP-292_The_Exoplanet_Candidate_Catalogue\|DPACP-292]], p. 4. `exoplanet_candidate_hrd_proba` ($P_{\rm exo}$) vs. `m2_lower`, marking the $13\,M_{\rm J}$ deuterium-burning line (dashed) inside the broader $30\,M_{\rm J}$ catalogue cut.*

---

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] | [[Gaia_DR4_MOC]]
- **Source lecture note**: 2026-12-07 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_07_12_2026.pdf, slides 10 to 14
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[How the Gaia DR4 exoplanet candidate catalogue is built and vetted]]
- [[Brown dwarf desert between the deuterium and hydrogen burning limits]]
- [[The brown dwarf desert and host metallicity transition at 23 Jupiter masses in Gaia DR4]]
- [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]
