---
title: "Single-aperture high-contrast imaging against interferometry, an image versus a fitted model"
type: zettel
created: 2026-11-03
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - direct-imaging
---

# Single-aperture high-contrast imaging against interferometry, an image versus a fitted model
> *One big mirror with adaptive optics and a coronagraph gives a picture. Two mirrors combined give more resolution but only data to fit.*

---

## Single aperture
Adaptive optics corrects the wavefront down to the diffraction limit, a coronagraph blocks the starlight. Resolution

$$\theta \simeq 1.22\,\frac{\lambda}{D}.$$

You get an image of the field and can look at it. Examples named in class: instruments on the VLT, HST, the JWST coronagraphs, and the Roman coronagraph, also a technology demonstrator for future space imaging missions.

## Interferometry
Mirrors combined coherently, as on the LBT (two 8.4 m mirrors on one mount, 14.4 m centre to centre, 22.8 m edge to edge, my check). The resolution scales as

$$\theta \sim \frac{\lambda}{B},$$

with $B$ the baseline, not the mirror size. The aperture of size $B$ is only sparsely covered, so there is no image, only samples of it. A model (for example star plus orbiting planet) is fitted to recover the parameters.

## The trade
Interferometry separates planets closer to the star, or in more distant systems. The single aperture gives a direct picture. Studies exist to fly interferometers.

## As written on the slides (2026-11-03 deck)
- **Single pupil** (p. 12): large telescopes close to the diffraction limit, $\vartheta \sim \lambda/D$.
- **Multiple pupil** (p. 14): the light of separate telescopes combined coherently, with the slide's $\vartheta = \lambda/2B$ (VLTI, Keck I and II, LBT). Class said $\lambda/B$. The factor 2 is a convention for the smallest resolvable separation, the scaling with $B$ is what matters.
- **Single pupil instruments** (p. 13). Wavelength in $\mu$m, resolution in mas, coronagraph:
  - HST ACS 0.2-1.1, 20-100, Lyot. HST STIS 0.2-0.8, 20-60, Lyot.
  - VLT NACO 1.1-3.5, 30-90, Lyot/FQPM. VLT VISIR 8.5-20, 200-500, none. VLT SINFONI 1.1-2.45, 28-62, none.
  - **VLT SPHERE 0.95-2.32, 24-62, Lyot/APLC/FQPM** (highlighted).
  - CFHT PUEO, Subaru CIAO, Keck OSIRIS and NIRC2, Gemini North NIRI, Hale PHARO, Shane IRCAL.
  - **Gemini South GPI 0.9-2.4, 24-62, Lyot/APLC** and **Hale Project 1640 1.06-1.76, 43-71, APLC** (highlighted).
- **Multiple pupil instruments** (p. 15). VLTI AMBER (J, H, K), MIDI (N) and PIONIER (H, K) on 16-200 m baselines. Keck V2 and the Keck Nuller (N) on 85 m, Keck aperture masking on 1-10 m. CHARA (Classic, FLUOR, MIRC) on 34-330 m, down to 0.4-7 mas. MMT BLINC on 4 m. LBTI LMIRCam (L, M, 27-72 mas) and NOMIC (N, 72-200 mas) on 14-23 m.
- **SPHERE** (p. 44): extreme adaptive optics and coronagraphs at the UT3 Nasmyth focus of the VLT, for imaging, low resolution spectroscopy and polarimetry of planetary systems in a narrow field around bright targets, visible and near infrared. See [[High-contrast direct imaging and extreme adaptive optics]].

## Figures from the slides

![exo 2026-11-03 p13 single pupil instruments](../../assets/images/exo_2026-11-03_p13_single_pupil_instruments.png)
*High-contrast imagers on single telescopes, with SPHERE, GPI and Project 1640 highlighted* (p. 13 of lecture_EP_03_11_2026.pdf)

![exo 2026-11-03 p15 multi pupil instruments](../../assets/images/exo_2026-11-03_p15_multi_pupil_instruments.png)
*Interferometric instruments, baselines, bands and resolution* (p. 15 of lecture_EP_03_11_2026.pdf)

---

## Wikipedia definitions

- **Large Binocular Telescope**. A telescope on Mount Graham, Arizona, with two 8.4 m mirrors on a common mount, which can work as an interferometer. ([Wikipedia](https://en.wikipedia.org/wiki/Large_Binocular_Telescope))
- **Astronomical interferometer**. An array of telescopes or mirror segments acting together to reach the resolution of one telescope as large as their separation. ([Wikipedia](https://en.wikipedia.org/wiki/Astronomical_interferometer))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-03 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_03_11_2026.pdf, slides 12, 13, 14, 15, 44
- [[Coronagraphy and angular differential imaging]]
- [[High-contrast direct imaging and extreme adaptive optics]]
- [[Nulling interferometry]]
- [[Why interferometry]]