---
layout: "default"
title: "Telescope mounts tracking and active optics"
---
knowing where a star sits at one instant is not enough for a multi-minute or multi-hour exposure. the telescope must follow the diurnal motion of the sky, keep the field orientation stable on the detector, and hold its own optical figure under changing gravity and temperature.

Source 2026: [[2026_Spherical_astronomy_notes]] (Spherical notes PDF) sec 3; 1.1 slides 26-32.

---

## pointing, tracking, guiding, de-rotation, and active optics

these five operations are distinct even when they use the same reference star:

- **pointing**: slewing the telescope to bring the target into the field of view.
- **tracking**: moving the mount axes along the predicted trajectory of the source.
- **guiding**: closed-loop feedback using an autoguider on a guide star (in the science field or an offset guiding field) to correct residual position errors from mechanical flexure, wind, encoder errors, or pointing-model inaccuracies.
- **field de-rotation**: rotating the instrument or image about the optical axis during the exposure to keep sky orientation fixed on the detector.
- **active optics**: slowly adjusting mirror supports and mirror alignment to compensate for gravity and thermal deformations of the telescope optics.

---

## equatorial mount

an **equatorial mount** aligns its primary **polar axis** (hour or right ascension axis) parallel to Earth's rotation axis, tilted at altitude $\lvert\phi\rvert$ above the visible pole horizon. the perpendicular second axis sets the declination $\delta$. (it is the polar axis, not the optical tube, that points at the celestial pole.)

for a star with constant $(\alpha, \delta)$ during an exposure, $h(t) = \Theta(t) - \alpha$ increases uniformly. ideal tracking requires driving only the polar axis at constant angular speed:
$$\frac{dh}{dt} = \omega_{\rm sid} = \frac{2\pi}{T_{\rm sid}}, \qquad T_{\rm sid} \approx 23^{\rm h}56^{\rm m}4^{\rm s}$$
which equals $15^\circ$ per sidereal hour, or $\approx 15.04^\circ$ per mean solar hour.

- **advantages**: single-axis constant-speed tracking; field orientation on a rigidly mounted detector stays fixed automatically (no field rotation).
- **disadvantages**: the inclined polar axis requires bulky supports, counterweights, and off-axis loads, making very large apertures heavy and expensive.
- **examples**: OGLE equatorial fork mount (Las Campanas; note that a fork can be inclined to form an equatorial mount); Galileo telescope off-axis equatorial mount (Asiago, 1942).

real equatorial observations still require guiding for imperfect polar alignment, flexure, and atmospheric refraction, plus non-sidereal tracking rates for Solar-System targets.

---

## altitude-azimuth mount

an **alt-azimuth mount** has a vertical azimuth axis and a horizontal altitude axis, directly matching the horizontal coordinates $(A, a)$. at each instant, the control system computes:
$$h(t) = \Theta(t) - \alpha \longrightarrow A(t),\, a(t)$$
using the equatorial-to-horizontal transformation ([[Alt-azimuth ↔ equatorial transformations]]).

- **advantages**: compact, symmetric, mechanically balanced for large 4 m to 39 m class telescopes. a **Nasmyth focus** redirects the beam along the horizontal altitude axis onto an instrument platform that follows the azimuth rotation, so heavy spectrographs do not tilt with the tube.
- **disadvantages**: both axes must be driven simultaneously at continuously varying speeds; near the zenith, the required azimuth speed becomes very large and at the zenith itself $A$ is undefined (zenith blind spot / coordinate singularity); the sky field rotates on the detector.
- **examples**: Telescopio Nazionale Galileo (TNG, Roque de los Muchachos), Very Large Telescope (VLT, Paranal).

![obs26_sph1-30.png](../../assets/images/obs26_sph1-30.png)
*Guiding an alt-azimuth telescope: the control system continuously computes $(\alpha, \delta) \to (A, a)$ for nominal tracking while a guide star corrects residual tracking and pointing errors (Cassata, Observational Astrophysics 2026, Deck 1.1 slide 30).*

---

## field rotation and the field de-rotator

on an alt-azimuth mount, keeping one star centered with tracking and guiding does not stop the surrounding stars from rotating around it. geometrically, the angle between the local vertical through the target and its hour circle is the **parallactic angle** $q$, which changes continuously with hour angle $h$.

a **field de-rotator** compensates by rotating the instrument or image about the optical axis during the exposure (so the telescope controls two pointing axes plus one rotator angle). the mechanical rotator law depends on the optical path and focal station (e.g. Cassegrain vs Nasmyth), not just $q$ alone.

de-rotation must run **during** the exposure: rotating a recorded image afterward cannot remove star trails already accumulated on the detector.

---

## active optics vs adaptive optics

as a large telescope tilts and cools, gravity and thermal gradients deform the primary mirror and shift the secondary mirror alignment. **active optics** measures the resulting slow wavefront errors with a wavefront sensor and drives actuators behind the primary mirror plus secondary alignment corrections.

- thin monolithic mirrors (such as each 8.2 m VLT Unit Telescope primary) use many controlled support actuators without being segmented; segmented mirrors are a separate engineering solution.
- **active optics != adaptive optics**: active optics corrects slow deformations of the telescope optics (seconds to minutes); [[Adaptive optics overview\|adaptive optics]] runs rapidly (up to kHz) to cancel atmospheric turbulence.

---

## where it goes wrong

- assuming a fork mount is always alt-azimuth: an inclined fork is an equatorial mount.
- thinking autoguiding removes field rotation: guiding locks one reference position, while field rotation twists the rest of the field around it.
- confusing active optics (slow mirror figure and alignment) with adaptive optics (fast atmospheric wavefront correction).
- thinking a Nasmyth platform is fixed to the ground: it is fixed in elevation but rotates in azimuth with the telescope.

---

## see also

- [[2026_Spherical_astronomy_notes]]
- [[Horizontal alt-azimuth system]]
- [[Equatorial system]]
- [[Alt-azimuth ↔ equatorial transformations]]
- [[Adaptive optics overview]]
- [[Observational_Astrophysics_MOC]]
