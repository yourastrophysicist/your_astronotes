---
title: "Persistence in near-infrared detectors, latent images after a bright star"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - near-infrared
  - persistence
  - JWST
---

# Persistence in near-infrared detectors, latent images after a bright star

> *After a bright source, part of the charge stays in the pixels and leaks out slowly, so the star leaves a ghost in the exposures that follow, even when the telescope points at another field.*

---

## What happens
- A very bright star frees a huge number of electrons. The readout does not remove all of them, and some stay trapped in the pixel.
- The trapped charge is released during the next exposures. The pixels that were illuminated show an **anomalous accumulation rate**, high at the start and falling toward the dark current level with time.
- In the example of the lecture (NIRCam on JWST) the ghost is still visible after 40 minutes, one hour, two hours and three hours.
- The effect is typical of near-infrared detectors (HgCdTe arrays). Optical CCDs suffer much less.

## What it depends on
From the NIRCam documentation shown on the slide, the amount of persistence grows with
- the **flux** that stimulated the pixel,
- the **dwell time**, how long the bright source stayed on the pixel.

A simple description is a sum of decaying terms for the extra rate,

$$R_{\rm pers}(t) \simeq \sum_i A_i\,e^{-t/\tau_i}, \qquad R_{\rm pers} \to 0 \ \text{so that the rate returns to the dark current},$$

with amplitudes $A_i$ that scale with the earlier illumination.

## Why it matters for photometry
- The latent image is a **local background** that does not belong to the field being observed. It adds counts and noise to any star that falls on those pixels.
- It changes with time, so it cannot be removed with one constant.
- Practical answers are to avoid saturating bright stars before a faint target, to keep the star on the same pixels in a time series (so the effect becomes stable), and to model the decay in the pipeline.

## Three artefacts of bright stars, not to be confused
| artefact | cause | where it shows |
| :--- | :--- | :--- |
| CTE trail | electrons left behind during the transfer | same image, one side of the star, along the readout direction |
| bleeding | full well exceeded, charge spills to neighbours | same image, both sides of the star |
| persistence | charge trapped and released later | **later** images, at the position where the star was |

---

## Wikipedia definitions

- **Mercury cadmium telluride**. An alloy of cadmium telluride and mercury telluride with a tunable bandgap that spans the infrared. ([Wikipedia](https://en.wikipedia.org/wiki/Mercury_cadmium_telluride))
- **NIRCam**. The near-infrared camera of the James Webb Space Telescope. ([Wikipedia](https://en.wikipedia.org/wiki/NIRCam))
- **Dark current (physics)**. The small electric current that flows through a photosensitive device when no photons enter it. ([Wikipedia](https://en.wikipedia.org/wiki/Dark_current_(physics)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slide 6
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image]]
- [[CCD Dark Current and Thermal Generation]]
- [[Quantum Efficiency in Astronomical Detectors]]
- [[Charge transfer efficiency and radiation damage of CCDs in space]]
- **Verify**: the exponential sum is a standard description and was not on the slide. The slide text is from the JWST NIRCam persistence page (jwst-docs.stsci.edu). In the recording he says "CCD" for this detector, the NIRCam arrays are HgCdTe.
