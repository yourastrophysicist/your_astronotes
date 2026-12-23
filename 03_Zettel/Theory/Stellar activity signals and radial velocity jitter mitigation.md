---
layout: "default"
title: "Stellar activity signals and radial velocity jitter mitigation"
---
stellar activity poses the ultimate detection barrier in precision radial velocity surveys. magnetic phenomena on the stellar photosphere distort spectral absorption line profiles, mimicking or masking Keplerian planet signals with amplitudes of $1 - 10\text{ m s}^{-1}$.

## physical mechanisms of activity jitter

1. **convective blueshift suppression**: granules consist of hot rising plasma (blueshifted) and cooler sinking lanes (redshifted). because rising granules are hotter and brighter, disk-integrated light possesses a net convective blueshift ($\sim 300\text{ m s}^{-1}$). dark magnetic spots and bright faculae/plage suppress convection, causing a net redshift as they rotate across the stellar disk.
2. **starspot flux deficit**: a dark spot blocks a portion of the rotating stellar disk, breaking the symmetry of the rotational broadening profile and shifting the centroid of the cross-correlation function (CCF).
3. **p-mode oscillations**: acoustic oscillations with periods of $5 - 15\text{ min}$ produce velocity fluctuations of $\sim 1\text{ m s}^{-1}$, mitigated by exposing longer than the oscillation timescale ($> 15\text{ min}$).

## diagnostic indicators

activity signals can be distinguished from planetary signals because they alter the line shape (asymmetry) and correlate with magnetic indicators:
- **CCF bisector inverse slope (BIS)**: measures the difference between upper and lower halves of the CCF profile.
- **CCF full width at half maximum (FWHM)**.
- **chromospheric emission indices**: Mount Wilson $\log R'_{HK}$ (Ca II H & K lines), H$\alpha$ index, and Na I D lines.

## mitigation algorithms

1. **Gaussian Process (GP) regression**: modeling activity using quasi-periodic covariance kernels:

   $$k(t_i, t_j) = A^2 \exp\left( -\frac{(t_i - t_j)^2}{2 \lambda_e^2} - \frac{2 \sin^2[\pi (t_i - t_j) / P_{\text{rot}}]}{\lambda_p^2} \right)$$

   where $P_{\text{rot}}$ is stellar rotation period, $\lambda_e$ is active region lifetime, and $\lambda_p$ is harmonic complexity.
2. **multi-dimensional GPs**: jointly fitting RVs alongside activity time series (FWHM, $\log R'_{HK}$) sharing common latent Gaussian processes.

## In class, 16 Nov 2026 (16 Nov lecture)
- Dark starspots block part of the rotating stellar disk and remove blueshifted or redshifted light as they traverse the visible hemisphere, while bright spots add flux on one side. Both deform the line profile and shift the measured line centre without any orbiting planet.
- In class Piotto stated that early-type stars are more active and partly also M dwarfs. The 2026 deck (p. 36) says something different: the spot effect grows with spot contrast, surface coverage and $v\sin i$, "both of which are worse for **younger** stars". A bright spot on the approaching limb gives a blueshifted centroid, a dark spot a redshifted one. The hot-star problem on the slides is few lines and fast rotation (p. 35), not activity.

![exo 2026-11-16 p36 starspot line distortion](../../assets/images/exo_2026-11-16_p36_starspot_line_distortion.png)
*Starspots distort the line and move its centroid* (p. 36 of lecture_EP_16_11_2026.pdf).

## In class, 17 Nov 2026 (17 Nov lecture)
- Once instrumental calibration, [[Instrumental profile stability in radial velocity spectrographs\|profile stability]] and [[Barycentric velocity correction and flux-weighted exposure time in radial velocity surveys\|barycentric corrections]] reach the $10\text{ cm s}^{-1}$ floor, the unavoidable barrier is that the measurement is made on the host star rather than the planet.
- At the launch of Kepler, astronomers expected the Sun to be photometrically quiet at roughly $10\text{ ppm}$ compared with the $\sim 80\text{ ppm}$ transit of an Earth-sized planet. Solar activity instead averages $20\text{ ppm}$ or higher.
- Acoustic oscillations (p-modes, analogous to earthquakes) propagate as sound waves through the stellar interior and perturb both radius and temperature ($L = 4\pi R^2\sigma T^4$). While these photometric oscillations allow asteroseismology to map stellar interiors, in radial velocity they introduce $0.3$ to $0.5\text{ m s}^{-1}$ jitter on $5$ to $10\text{ min}$ timescales, exceeding the $10\text{ cm s}^{-1}$ goal for Earth analogues.
- Reference slide 35 (p. 35) summarizes the intrinsic stellar noise floor for solar-like stars: acoustic oscillations ($5\text{--}10\text{ min}$, $0.3\text{--}0.5\text{ m s}^{-1}$), spots and magnetic activity ($1\text{--}50\text{ days}$, $1\text{--}100\text{ m s}^{-1}$), and convection cycles ($0.1\text{--}20\text{ yr}$, $\sim 10\text{ m s}^{-1}$), leaving even the quietest stars stable to no better than $0.5\text{--}1\text{ m s}^{-1}$ (illustrated by the HARPS-N Solar Telescope observations of the Sun, p. 40).

## In class, 23 Nov 2026 (23 Nov lecture)
- Jitter does two kinds of damage. It hides planets with $K$ near or below it, and it creates false positives that later papers refute.
- A constant line asymmetry can be modelled and is harmless. A time-variable asymmetry, as produced by activity, is what shifts the measured centre by metres per second.
- Granulation is nearly white and averages down with many spectra. Spots with rotation, faculae, supergranulation and giant cells are correlated in time and must be modelled, $\sigma_{\rm RV}^2 = \sigma_{\rm phot}^2 + \sigma_{\rm instr}^2 + \sigma_\star^2$ with only the first term falling as $N^{-1/2}$.
- Two strategies. **Avoidance**, choose bright, unevolved, old, late G and K dwarfs. **Mitigation**, correlate the RVs with activity indicators (Ca II H and K, Na I D, H$\alpha$), photometry and line shapes. Any RV period at the rotation period or its harmonics is suspicious.
- The worked example is [[HD 166435, an activity signal that mimics a planet, and the checks with Ca II, photometry, colour and bisectors]]. The state of the art is in [[Blind stellar activity challenges, injected planets in real solar spectra and the comparison of mitigation methods]] and [[The Sun as a star with the HARPS-N solar telescope, a decade of activity radial velocities against the Earth signal]].
- Piotto's verdict. Instrumental noise is under control for ESPRESSO and the ELT, the real challenge for Earth-mass planets is the noise of the star.

## Figures

![exo 2025-11-24 p35 intrinsic variability](../../assets/images/exo_2025-11-24_p35_intrinsic_variability.png)
*Major sources of intrinsic radial-velocity noise in solar-like stars by timescale and amplitude* (p. 35 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p39 stellar activity](../../assets/images/exo_2025-11-24_p39_stellar_activity.png)
*Rotational flux imbalance from spots ($\sim 0.1\text{ m s}^{-1}$) versus suppression of convective blueshift ($\sim\text{few m s}^{-1}$) in magnetic regions (credits R. Haywood)* (p. 39 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p40 sun quiet star](../../assets/images/exo_2025-11-24_p40_sun_quiet_star.png)
*The Sun observed as a star with the HARPS-N Solar Telescope showing $\sim 2\text{ m s}^{-1}$ variability even near solar minimum* (p. 40 of lecture_EP_24_11_2025.pdf).

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- 2026-11-16 Exoplanetary Astrophysics
- 2026-11-17 Exoplanetary Astrophysics
- 2026-11-23 Exoplanetary Astrophysics
- [[14_Stellar_Activity_and_Radial_Velocity_Jitter]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Gaussian Process Regression in Light Curve Detrending]]



## Vault Connections

- **Prof source**: lecture_EP_24_11_2025.pdf, slides 34 to 40 and lecture_EP_25_11_2025.pdf, slides 7 to 8 (2025/2026 decks), and this year lecture_EP_16_11_2026.pdf, slides 35 to 36 and lecture_EP_17_11_2026.pdf, slides 34 to 35

## Linked References

- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Exoplanetary_Astrophysics_MOC]]


