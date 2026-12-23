---
title: "Gaia DR4 exoplanet candidates, why the release waited and what to expect"
type: zettel
created: 2026-11-10
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Gaia_DR4_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - astrometry
  - Gaia
  - PLATO
---

# Gaia DR4 exoplanet candidates, why the release waited and what to expect
> *Gaia was always expected to find thousands of giant planets. DR3 only showed a few, because the astrometric solution has to be built from the reference frame up. DR4, due on 2 December 2026, is the first real catalogue.*

---

## In class (10 Nov 2026)

### What was predicted
- From the start, even before launch, the expectation was **many thousands of giant planets** on wide orbits.
- **Perryman et al.** estimated about "1,000" (my check, Perryman et al. 2014 give about 21,000 for the 5-year mission) astrometric planets of 1 to 15 $M_J$, at 1 to 4 AU, out to about 500 pc.
- Gaia should detect more or less everything that moves its star by more than about **20 $\mu$as**. Below about **10 $\mu$as** is out of reach for now. Even from the planets already known, many sit above that line, and many more new ones are expected.

### Why it took so long
- DR3 had only a few astrometric planets, more to show it can be done than to publish planets.
- The consortium is very closed, but there is a real reason. Solving Gaia astrometry means
  1. building the absolute reference frame from very distant, non-moving sources (quasars), using all the observations,
  2. then the positions of billions of stars, observation after observation,
  3. then, for stars with a companion, solving the orbit.
- This is a huge amount of computation, and they wanted the results to be as credible as possible.

### DR4 and after
- **DR4 on 2 December 2026**, from the first about 5.5 years of data (66 months, my check).
- Expected **about 8,700 candidate planets**. Many will be contaminated by brown dwarfs and other companions, and the real work starts with confirming them.
- Typical candidates, up to about 13 $M_J$, semi-major axes 1 to 3 AU, periods mostly below 4 years, so a bit more limited than Perryman's prediction.
- DR5 will use the full mission (more than 10 years of observations), with smaller errors and longer periods. (Heard "in 2013", my reading is DR5 around 2030.)
- He promised an extra lecture on what DR4 really contains, in the second half of December.

### Multiple planets (question from a student)
- A big signature does not automatically mean a big planet, it can be several planets. He is sure the DR4 solutions include multi-planet fits, which are much harder.

### The secrecy
- One of his PhD students spent a year in Geneva preparing the DR4 planet catalogue (a paper is already submitted) and cannot tell him anything, because of the consortium non-disclosure agreement.
- Piotto is responsible for the target list PLATO observes from next year. PLATO asked, up to the highest level in ESA, for just the names and coordinates of the Gaia planet hosts to put in the PLATO input catalogue. Gaia and PLATO did not reach an agreement, so the Gaia candidates will be added just before the observations start.
- He gives a talk on the DR4 results at the Interstellar Symposium in Venice, because astrometry is the best way to find the planets closest to us, the targets of the interstellar probe idea. Date heard as "December 4" and "February 4th", so check.

---

## In class (7 Dec 2026)
- Prof. Piotto delivered the promised post-release Gaia DR4 lecture on **7 December 2026** (five days after the 2 Dec release):
  - **66 months out of ~10.3–10.5 yr** were released first because constructing the absolute QSO/AGN celestial reference frame across thousands of terabytes takes massive computation (`all_source_astrometry` / ASA holds ~2.8 billion working sources alongside 2.0 billion curated in `gaia_source`); **DR5 is expected around 2030**.
  - **Headline slide counts (slide 10)**: **9,595 ASOI+TROI+RVOI** (**8,153 new ASOI**, **1,095 new TROI** — Piotto rounded to "1,000" in speech — and **51 new RVOI**), plus **8 confirmed planets (`Gaia-7` – `14`)** from Gaia RVS and archival RVs (compared with published `DPACP-292` Table 3 totals of **8,230** `Gaia-ASOI` including 72 DR3, **1,007** `Gaia-TROI`, and **60** `Gaia-RVOI` including 10 DR3). Slide 12 showcases the 550 "as good as confirmed" temperate giant harvest peaking near **~2 AU**.
  - **Strong warning on candidates vs. confirmed planets**: **"It is impressive in a sense, but you should not be so impressed."** Even the **~550 "as good as confirmed"** and **~2,300** high-confidence objects below $13\,M_{\rm J}$ remain **candidates** until confirmed by radial velocity follow-up (where Gaia supplies $i$ and RV gives true $M_p$). Piotto separated **statistical/demographic value** from **individual-object confirmation**, advising RV follow-up first on the ~550 top candidates and then the ~2,300.
  - **Strong critique of $30\,M_{\rm J}$**: Calling **~8,200** objects up to $30\,M_{\rm J}$ "exoplanets" is **"absolutely unacceptable, absolutely creating confusion"** because deuterium burning above **$13\,M_{\rm J}$** separates planets from brown dwarfs (see [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]).
  - **PLATO overlap**: **"Many hundreds of Gaia candidate planets"** sit inside the PLATO field, and Piotto is actively pushing to extract low-inclination-to-LOS ($i \approx 90^\circ$) Gaia giants for inner-planet transit searches.
  - **Nearby systems within 20 pc (slides 15–17)**: Slide 15 reports **37 new main-sequence candidates within 20 pc**, recovering **$\beta$ Pictoris c** ($d = 19.4$ pc, in `*_supp`), leaving **Proxima Centauri c unconfirmed** (even jointly with RVs), and highlighting the two closest lower-mass Neptune-like candidates: **GJ 65 A b** ($d = 2.70$ pc, $P = 1312 \pm 100$ d) and **LP 368-128** ($d = 6.36$ pc, $P = 1985 \pm 659$ d). Slides 16–17 demonstrate joint 3D astrometry + RV fits (Sozzetti et al. 2026) on **$\epsilon$ Eridani b** ($3.20$ pc) and the two-planet **2:1 resonant system HD 82943** (F9 V, mutual inclination $8^\circ$; see [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]).

![exo 2026-12-07 p10 avalanche new neighbors](../../assets/images/exo_2026-12-07_p10_avalanche_new_neighbors.png)
*Gaia DR4 Disclosure Day overview slide: 9,595 total entries, 550 as-good-as-confirmed, 2,300 high-confidence, and 8 confirmed planets `Gaia-7` – `14` (p. 10 of lecture_EP_07_12_2026.pdf).*

![exo 2026-12-07 p12 temperate giants harvest](../../assets/images/exo_2026-12-07_p12_temperate_giants_harvest.png)
*Orbital-distance distribution of the 550 "as good as confirmed" temperate giant exoplanets peaking around 2 AU (p. 12 of lecture_EP_07_12_2026.pdf, ESA/Gaia/DPAC).*

## Gaia DR4 update
- **Actual DR4 catalogue (`gaia_exoplanet_candidates`)**: Built from 66 months of data, Gaia DR4 delivers **8 230** astrometric exoplanet candidates (`Gaia-ASOI-*`, $M_c < 30\,M_{\rm J}$, including 7 535 single-companion TBO and 474 multiple-companion MAO/multi-channel solutions), **60** spectroscopic entries (`Gaia-RVOI-*`, 40 new), and **1 007** transit entries (`Gaia-TROI-*`, 362 new vetted candidates) (DPACP-292, p. 46).
- **Mass and confidence breakdown**: Of the 8 230 astrometric candidates, **3 654** have $M_c < 13\,M_{\rm J}$, **2 829** have high planetary/dark probability ($P_{\rm exo}$ or $P_{\rm dark} > 0.5$), and **922** have $P_{\rm exo} = 1.0$ (median $M_c = 6.1\,M_{\rm J}$, median $a_0 = 106\,\mu{\rm as}$, median $P = 1511$ d) (DPACP-292, pp. 6-7, 46).
- **Multiple systems**: The DR4 exoplanet pipeline (`OrbitalAlternativeMultiple`) does fit two-Keplerian models (1 088 triples total, 22 containing one companion $< 30\,M_{\rm J}$ plus one stellar/BD companion), but no two-planet Keplerian fit yet; 390 MAO candidates pair a single planet candidate with an acceleration or jerk term (DPACP-292, pp. 10-11; DPACP-223, p. 8).
- **New confirmed planets**: Eight new Gaia planets (`Gaia-7 b` through `Gaia-14 b`) are confirmed via internal `AstroSpectroSB1` or archival RVs, plus **PDS 70 e** ($9.2^{+1.4}_{-1.1}\,M_{\rm J}$, $P = 865 \pm 26$ d) in [[DPACP-248_Brown_Dwarfs_and_Giant_Planets\|DPACP-248]] (DPACP-292, p. 46, Table 4; DPACP-248, p. 27).

---

## Wikipedia definitions
- **Gaia (spacecraft)**. An ESA space observatory launched in 2013 that measured positions, distances and motions of about two billion objects. ([Wikipedia](https://en.wikipedia.org/wiki/Gaia_(spacecraft)))
- **International Celestial Reference Frame**. The realisation of the celestial reference system from the positions of distant quasars and other extragalactic radio sources. ([Wikipedia](https://en.wikipedia.org/wiki/International_Celestial_Reference_Frame))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] | [[Gaia_DR4_MOC]]
- **Source lecture note**: 2026-11-10 Exoplanetary Astrophysics, Prof. Piotto and 2026-12-07 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_10_11_2026.pdf, slides 16 to 18 and lecture_EP_07_12_2026.pdf, slides 3 to 17
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]
- [[Gaia astrometric planets on edge-on orbits as PLATO targets for inner transiting planets]]
- [[PLATO mission strategy, input catalogue and ground-based follow-up]]
- [[Proper motion anomaly, a reflex acceleration that picks direct imaging targets]]
- [[DPACP-297_Content_and_Properties]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-256_Transiting_Planets]]
- [[DPACP-226_High-Accuracy_Dynamics]]
- [[How the Gaia DR4 exoplanet candidate catalogue is built and vetted]]
- [[Gaia DR4 astrometric exoplanet detection limits in period and mass]]
- **Verify**. Pre-release numbers settled against `lecture_EP_10_11_2026.pdf` (Perryman et al. 2014: $21{,}000 \pm 6{,}000$; Lammers & Winn 2026: $\approx 8{,}700$); actual DR4 release counts are in `## Gaia DR4 update` above, and slide 10–17 numbers were synced on 2026-12-13 against `lecture_EP_07_12_2026.pdf` (`8,153` new ASOI, `1,095` new TROI, `51` new RVOI; `LP 368-128` at $6.36$ pc; `HD 82943` F9 V two-planet 2:1 system).