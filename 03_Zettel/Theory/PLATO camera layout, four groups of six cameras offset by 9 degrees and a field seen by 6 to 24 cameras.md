---
title: "PLATO camera layout, four groups of six cameras offset by 9 degrees and a field seen by 6 to 24 cameras"
type: zettel
created: 2026-12-21
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - PLATO
  - missions
  - optics
---

# PLATO camera layout, four groups of six cameras offset by 9 degrees and a field seen by 6 to 24 cameras

> *PLATO slices one large aperture into 26 small refractive cameras and points them in four tilted groups, so the field is larger than one camera's and the noise depends on where a star falls.*

---

## Segmentation
- Piotto's image. The 90 cm Kepler mirror "sliced" into many small telescopes. A wide field and bright stars need small optics, and enough photons need many of them.
- **24 normal cameras** (25 s cadence) and **2 fast cameras** (2.5 s, frame-transfer CCDs, for stars brighter than about magnitude 8, one red and one blue band on the slide).
- Each camera is refractive with **six lenses**, 20 cm class lenses for a 12 cm equivalent aperture (slide). The first lens is aspherical, the hard part to manufacture. Cameras were built by Leonardo (formerly Officine Galileo, Florence), optical design by Ragazzoni's group in Padova.

## Pointing
- The 24 normal cameras form **four groups of six**. All cameras in a group point the same way, and the four group axes are tilted by about **9°** (9.2° on the slide) from the payload axis.
- The overlap pattern means a star is seen by **24, 18, 12 or 6** cameras depending on its position (the recording says 16 for one level, the slide says 12). The centre is seen by all 24.
- Total field about **2,132 deg$^2$** for the first long pointing, about 49° across (slide).

## Why it matters
- Photometric noise per hour scales roughly as $N_{\rm cam}^{-1/2}$ for photon-limited stars, so at fixed magnitude a star in the 6-camera ring is noisier by about $\sqrt{24/6} = 2$ than one at the centre (my estimate). This gives the structured noise against magnitude plot shown in class.
- The field is chosen to be invariant under the 90° rotation every three months, so the same stars stay on the same camera sets.

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-21 Exoplanetary Astrophysics, Lecture 23 (`58:16 to 65:02`, `73:47 to 76:28`)
- **Prof source**: lecture_22_12_2025.pdf, pp. 38 to 39 and 46
- Jessica's live-note link: [ESA, PLATO's cameras](https://www.esa.int/articles/about-us/directorates/science/plato/plato-s-cameras)
- [[PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry]]
- [[PLATO mission strategy, input catalogue and ground-based follow-up]]
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- **Verify**: "16" against 12 cameras for the second overlap level. The recording mentions 38 telescopes in the first proposal.
