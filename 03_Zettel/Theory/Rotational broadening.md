---
layout: "default"
title: "Rotational broadening"
---
a rotating star has its near limb moving toward the observer (blueshift) and far limb moving away (redshift). disk-integrated, this distributes the line over a velocity range, broadening it without changing equivalent width.

## the line profile

for a star rotating with surface equatorial velocity $V$ at inclination $i$, the maximum line-of-sight velocity is **$v\sin i$** at the limbs.

the rotational profile has a characteristic shape:

$$\phi_{\rm rot}(v) = \frac{2}{\pi v\sin i}\sqrt{1 - (v/v\sin i)^2} \cdot (1 - \beta) + \beta \cdot ...$$

(more carefully, with limb darkening $\beta$ included). without limb darkening, this is the famous **two-horned profile** with sharp edges at $\pm v\sin i$.

## why two-horned

at the limbs, the integrated line of sight has a full velocity span; at disk centre, much less. the cross-section through the disk produces a $1/\sqrt{1 - (v/v\sin i)^2}$ density of velocities at $\lvert v\rvert < v\sin i$, with sharp edges at $\pm v\sin i$.

with limb darkening, the horns are blunted and the profile looks more bell-like.

## measuring $v\sin i$

at high spectral resolution, the **edges of the rotational profile** are sharp and locate $\pm v\sin i$ directly. methods:
- **single-line fitting**: fit a rotational profile + macroturbulence to a clean line.
- **cross-correlation method** (Tonry-Davis): cross-correlate observed spectrum with a template; the width of the CCF gives $v\sin i$.
- **Fourier transform method** (Carroll 1933, Gray 2008): the rotational profile has zeros in Fourier space at predictable locations.

typical precision: $\sim 1$ km/s with $R \gtrsim 30\,000$.

## values

| spectral type | typical $v\sin i$ |
|---|---|
| O5 V | $\sim 100$ to $300$ km/s |
| B5 V | $\sim 100$ to $200$ km/s |
| F5 V | $\sim 10$ to $50$ km/s |
| Sun | $\sim 2$ km/s |
| K5 V | $\sim 1$ to $5$ km/s |
| M dwarf | $\sim 1$ to $10$ km/s, slowdown with age |

so massive stars rotate fast (up to break-up); main-sequence cool dwarfs lose angular momentum via magnetic braking and slow down over $\sim$Gyr.

## the $\sin i$ ambiguity

we measure only $v\sin i$, not $V$. the inclination $i$ is generally unknown for a single star. statistical de-projection (assuming random $i$, the population-averaged $\langle v\sin i\rangle = (\pi/4)\langle V\rangle$) gives ensemble values.

for known-inclination stars (eclipsing binaries, transiting exoplanet hosts via Rossiter-McLaughlin), $V$ is recovered.

## astronomical consequences

### stellar evolution

rotation rate evolves with age: young stars rotate fast, then magnetic braking slows them down. **gyrochronology** (Barnes 2003) uses rotation rate to age stars from $\sim 100$ Myr to several Gyr.

### Be stars and Wolf-Rayet stars

extreme rotators near break-up. material flung off into circumstellar disks gives the characteristic emission-line spectra (see [[Emission line stars]]).

### exoplanets via Rossiter-McLaughlin

a planet transiting in front of a rotating star occults different velocity components at different times. the apparent radial velocity shift during transit ("RM effect") measures the stellar spin axis vs orbital axis alignment.

<!-- spec-figures -->
## Figures

![spec notes fig4-03 p and q are the poles](../../assets/images/spec_notes_fig4-03_p_and_q_are_the_poles.png)
*Figure 4.3 of Ciroi's notes: P and Q are the poles, AB is the stellar diameter, $R_\star$ is the stellar radius, CD is the diameter of a parallel at latitude $\vartheta$ and X is a point over this parallel with circular velocity $\vec{v}_X$.* (notes p. 50)

![spec notes fig4-04 on the left the stellar disk](../../assets/images/spec_notes_fig4-04_on_the_left_the_stellar_disk.png)
*Figure 4.4 of Ciroi's notes: On the left: the stellar disk projected on the sky. On the right: the pole P view of the star.* (notes p. 50)
<!-- /spec-figures -->

## see also

- [[Line profile function phi nu]]
- [[Macroturbulence]]
- [[Microturbulence]]
- [[Voigt profile]]
- [[Stellar v sin i from line shape]]
- [[Echelle spectroscopy]]
- [[Stellar velocity from Doppler shift]]
- [[Emission line stars]]



## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 48, 49, 51, 52

## Linked References

- [[Emission line stars]]
- [[Line profile function phi nu]]
- [[Macroturbulence]]
- [[Stellar v sin i from line shape]]
- [[Stellar velocity from Doppler shift]]
- [[Velocity dispersion from line width]]
- [[Voigt profile]]
- [[Astronomical_Spectroscopy_MOC]]


