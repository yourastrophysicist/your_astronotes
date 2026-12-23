---
title: "Microlensing parallax, the Einstein crossing time and how the lens mass is obtained"
type: zettel
created: 2026-10-27
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - microlensing
---

# Microlensing parallax, the Einstein crossing time and how the lens mass is obtained

> *A microlensing light curve gives the mass ratio $q$ and the separation in Einstein radii, not masses. To turn them into solar masses and AU one needs the angular Einstein radius and the microlensing parallax, or a picture of the lens years later.*

## What the light curve gives directly
- The **mass ratio** $q = M_p/M_L$ and the projected separation $s$ in units of the Einstein radius, from the planetary perturbation (Piotto, 2026-10-27).
- The **Einstein crossing time** $t_E = \theta_E/\mu_{\rm rel}$, the time the source takes to cross the Einstein radius in the frame of the lens.
- Before the event nothing is known about the lens. It must sit almost exactly on the line of sight to the source, so the two are blended.

## Mass and distance from $\theta_E$ and $\pi_E$ (my derivation)
Start from the Einstein radius and write $D_{LS}/(D_L D_S) = 1/D_L - 1/D_S$,

$$\theta_E^2 = \frac{4GM_L}{c^2}\left(\frac{1}{D_L} - \frac{1}{D_S}\right) = \kappa\, M_L\, \pi_{\rm rel}, \qquad \pi_{\rm rel} = {\rm AU}\left(\frac{1}{D_L} - \frac{1}{D_S}\right)$$

with

$$\kappa = \frac{4G}{c^2\,{\rm AU}} \approx 8.14\ \frac{\rm mas}{M_\odot}$$

($4GM_\odot/(c^2\,{\rm AU}) = 3.95 \times 10^{-8}$ rad $= 8.14$ mas.) The **microlensing parallax** is the relative parallax in units of the Einstein radius, $\pi_E = \pi_{\rm rel}/\theta_E$. Then

$$M_L = \frac{\theta_E}{\kappa\, \pi_E}, \qquad \pi_{\rm rel} = \theta_E\, \pi_E$$

and with the source distance (in the bulge, about 8 kpc) $D_L$ follows. This is the "very simple relation with a constant" on the slide. Check: $M_L = 0.3\,M_\odot$, $D_L = 4$ kpc, $D_S = 8$ kpc give $\pi_{\rm rel} = 0.125$ mas and $\theta_E = \sqrt{8.14 \times 0.3 \times 0.125} = 0.55$ mas, as in [[Gravitational microlensing of planetary systems]].

- $\theta_E$ is usually measured from **finite-source effects**. When the source crosses a caustic the curve gives $\rho = \theta_\star/\theta_E$, and $\theta_\star$ comes from the colour and brightness of the source (my addition, not said in class).
- Then $M_p = q M_L$ and the projected separation is $s\,\theta_E D_L$.

## How the parallax is measured (Piotto)
All variants use the same idea, seeing the event from two positions, which changes the alignment and so the shape of the light curve.
1. **Orbital parallax.** Events last days to weeks, so the Earth moves along its orbit during the event. With precise photometry the curve departs from the symmetric Paczynski shape.
2. **Terrestrial parallax.** Two observatories far apart on Earth. Small baseline, so it needs very precise photometry and a very magnified event.
3. **Satellite parallax.** One telescope on Earth and one in space, at about 1 AU (Spitzer, my example) or at L2 (1.5 million km). The larger the baseline, the smaller the parallax error. The alignment differs, so the source crosses a different part of the **caustic**, the curve on which the deformed Einstein ring makes the magnification diverge. The caustic itself is never seen, only its effect on the light curve.

## The other route, wait
- Wait years until lens and source separate on the sky by their relative proper motion, then take high-resolution images (HST, Keck adaptive optics) to measure the lens light, hence its mass with a mass-luminosity relation.
- Archive images from before the event would do the same, but high-resolution images of crowded bulge fields are rarely available beforehand.

## The three routes, as on the 2026-10-27 deck
- **Parallax** (deck pp. 4 to 5). Orbital parallax, an asymmetry of events with $t_E > 1\,{\rm yr}/2\pi$. Terrestrial parallax from simultaneous high-cadence observations at different longitudes, for high-magnification events (Gould et al. 2009). Space parallax from a satellite about 1 AU away, the most precise (Dong et al. 2007, Udalski et al. 2015b). Hard and degenerate, so measured for few events.
- **$\theta_E$** (deck p. 3). Finite-source smearing at high magnification or caustic crossings, imaging the separated lens and source years later, or astrometric microlensing.
- **Lens flux** from high-resolution imaging can replace the parallax, a flux-distance relation crossed with the mass-distance relation.

## Lecture examples (2026-10-27 deck)
- **OGLE-2005-BLG-390** (p. 6). Lens a $0.22^{+0.21}_{-0.11}\,M_\odot$ M dwarf at 6.6 kpc toward the Galactic centre, peak magnification about 2.9, planetary deviation on 10 to 11 August 2005. In class called a Jupiter-like planet. The published planet is a cold super-Earth of about 5.5 $M_\oplus$ at about 2.6 AU (Beaulieu et al. 2006, my check). Piotto gave the Galactic centre at 7.5 kpc (current value about 8.2 kpc, my check).
- **OGLE-2003-BLG-235/MOA-2003-BLG-53** (p. 7). The light curve alone gave no absolute values. **Hubble images 1.78 yr after the peak** separated lens and source (Bennett et al. 2006): host $0.63^{+0.07}_{-0.09}\,M_\odot$, planet $2.8^{+0.8}_{-0.6}\,M_J$, $a = 4.3^{+2.5}_{-0.8}$ AU. The wait-and-image route.
- **OGLE-2012-BLG-0026**, two planets (p. 10). Lens flux from high-resolution images gave a 4 to 9 Gyr star of $1.06\pm0.05\,M_\odot$ at $4.0\pm0.3$ kpc, and with the orbital parallax the planets are $0.145\pm0.008\,M_J$ at $4.0\pm0.5$ AU and $0.86\pm0.06\,M_J$ at $4.8\pm0.7$ AU. Lens flux plus parallax.

## Figures

![exo 2026-10-27 p06 ogle2005blg390](../../assets/images/exo_2026-10-27_p06_ogle2005blg390.png)
*OGLE-2005-BLG-390, lens $0.22\,M_\odot$ at 6.6 kpc, the planetary deviation in the inset* (p. 6 of lecture_EP_27_10_2026.pdf)

![exo 2026-10-27 p07 ogle2003blg235](../../assets/images/exo_2026-10-27_p07_ogle2003blg235.png)
*OGLE-2003-BLG-235, the double spike, the caustic map, and masses from Hubble imaging 1.78 yr later* (p. 7 of lecture_EP_27_10_2026.pdf)

![Geometry of the Einstein ring|600](https://commons.wikimedia.org/wiki/Special:FilePath/Einstein_ring_geometry.svg?width=700)
*Source, lens and observer, with the distances $D_L$, $D_S$ and $D_{LS}$ that enter $\theta_E$ and $\pi_{\rm rel}$* ([Commons file page](https://commons.wikimedia.org/wiki/File:Einstein_ring_geometry.svg), Amitchell125, CC BY-SA 4.0, as used on the Wikipedia article [Einstein ring](https://en.wikipedia.org/wiki/Einstein_ring))

No slide yet for the parallax configurations.

---

## Wikipedia definitions

- **Gravitational microlensing**. Lensing in which the images are unresolved and only the brightening of the source is seen. ([Wikipedia](https://en.wikipedia.org/wiki/Gravitational_microlensing))
- **Caustic (optics)**. The envelope of light rays, where the magnification of a point source formally diverges. ([Wikipedia](https://en.wikipedia.org/wiki/Caustic_(optics)))
- **Parallax**. The apparent displacement of an object seen from two different positions. ([Wikipedia](https://en.wikipedia.org/wiki/Parallax))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Exoplanetary Astrophysics
- **Prof source**: lecture_EP_27_10_2026.pdf, slides 4, 6, 7, 10
- [[Gravitational microlensing of planetary systems]]
- [[Annual stellar parallax]]
- [[Strengths and limits of microlensing, unrepeatable events, distant faint hosts and a statistical method]]
