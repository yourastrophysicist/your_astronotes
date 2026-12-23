---
title: "HD 166435, an activity signal that mimics a planet, and the checks with Ca II, photometry, colour and bisectors"
type: zettel
created: 2026-11-23
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - stellar-activity
  - false-positives
---

# HD 166435, an activity signal that mimics a planet, and the checks with Ca II, photometry, colour and bisectors

> *A clean sinusoid of about 100 m/s looked like a giant planet, but the chromospheric emission, the brightness, the colour and the line bisectors all varied with the same period, so it was a spotted star.*

---

## The signal
- HD 166435 shows a periodic radial velocity curve of about $\pm 100$ m/s that folds cleanly in phase, the classic look of a massive planet on a circular orbit (Queloz et al. 2001).

## The four checks
1. **Period.** Is it the expected rotation period or a harmonic, or a pulsation period? A match is suspicious.
2. **Chromospheric emission.** Magnetic heating makes the chromosphere emit in the cores of strong resonance lines, mainly **Ca II H and K** (3968 and 3934 Å), also Na I D and H$\alpha$. An active star shows an emission core inside the absorption line. The $S$ index (and $\log R'_{HK}$) measures it.
3. **Photometry and colour.** Spots are cooler than the photosphere, so a spotted rotating star changes brightness and colour $(b-y)$ with the rotation period. A planet does not change the stellar light outside transits.
4. **Line bisectors.** Join the midpoints of the line at several depths. A planet shifts the whole line rigidly and the bisector stays the same. Spots, pulsations and convection change the shape. Define the span

   $$\text{BIS} = \bar v_{\rm top} - \bar v_{\rm bottom}.$$

   A dark spot on the approaching limb removes blueshifted light, shifts the centroid to the red and tilts the bisector. As the spot crosses, centroid and span move in opposite directions, so spots give an **anti-correlation** between BIS and $v_r$.

## The verdict
- In HD 166435 the $S$ index, the $y$ brightness and the $(b-y)$ colour vary with the radial velocity period, and the bisector span is strongly anti-correlated with $v_r$. Not a planet.
- For rotationally modulated spots the Doppler signal is out of phase with the activity index by half a cycle (as the slide puts it), because spots are most prominent at disk centre where their radial velocity is zero, while photometry can be in phase with it (p. 6 of the 2025 deck). A lack of direct correlation therefore does not clear a signal.
- The same correlations are used the other way round to **model and subtract** activity.

## The positive case, 51 Peg b
- $K \approx 56$ m/s at $P = 4.23$ d against an expected rotation of about 30 d, and no 4 d pulsations known in solar-type stars, so it passed. Last year's checklist (p. 16) adds a fifth test, measure the RV in the infrared, where spot contrast is lower and a planet signal keeps its amplitude. See [[51 Pegasi b and the Hot Jupiter Paradigm]].

---

## Wikipedia definitions

- **Fraunhofer lines**. The dark absorption lines of the solar spectrum, including the H and K lines of ionised calcium. ([Wikipedia](https://en.wikipedia.org/wiki/Fraunhofer_lines))
- **Starspot**. A cooler, darker region on a star's surface caused by magnetic activity. ([Wikipedia](https://en.wikipedia.org/wiki/Starspot))

> Definitions paraphrased from Wikipedia (CC BY-SA).

## Vault Connections

- **Parent MOC**. [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**. 2026-11-23 Exoplanetary Astrophysics (sections 6 and 7)
- **Prof source**. lecture_EP_25_11_2025.pdf, pp. 9 to 16 (2025/2026 deck, this year's pending)
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Starspots, the solar activity cycle, and false positives in planet searches]]
- [[Stellar activity timescales, the R prime HK index, and choice of target stars]]
- [[Blind stellar activity challenges, injected planets in real solar spectra and the comparison of mitigation methods]]
- **Note**. The transcript has "166.43" and "the Gaussian tour, the AK Gaussian lines", both settled by the slides. The phase-lag statement is from the slide, not the audio. The infrared test is on the slide and was not discussed in the recording.
