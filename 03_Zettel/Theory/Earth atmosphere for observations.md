---
layout: "default"
title: "Earth atmosphere for observations"
---
the atmosphere is the **last optical element** in any ground-based light path, and an actively bad one. before the photon hits the CCD it has spent its last microsecond inside 100 km of perturbed gas that does four annoying things. it absorbs at certain wavelengths (transparency), it dims the photon at all wavelengths (extinction), it twinkles its arrival time (scintillation), and it scrambles its arrival angle (seeing). this note collects all four into one picture, with the formulas I need on the board.

source: Lecture 2 ("Earth atmosphere") of the Obs Astrophysics course at U Padua, with reference text Lena et al., *Observational Astrophysics*. companion to [[Observational_Astrophysics_MOC]] Block 2.
Source 2026: [[2026_Earth_atmosphere]] (Deck 2 slides 1-60) / notes secs. 1-7. Related problems: [[2026_Earth_atmosphere_problems]].

schematically, the detected signal is $F_{\lambda,\mathrm{det}} = F_{\lambda,0}\,T_\lambda(X, t) + F_{\lambda,\mathrm{sky}}(t)$, separating **multiplicative** transmission/telluric attenuation from **additive** sky emission, while turbulence convolves the spatial PSF.

---

## the atmosphere as a stack of layers

| layer | altitude | composition / state | astronomical relevance |
|---|---|---|---|
| troposphere | 0 to 12 km | turbulent, $\sim 80\%$ of mass, weather | most seeing happens here, especially the boundary layer at $< 1$ km |
| stratosphere | 12 to 50 km | ozone layer at 20 to 30 km | UV opacity ($\lambda < 300$ nm fully blocked) |
| mesosphere | 50 to 85 km | thin, cold | airglow emission lines (OH, O, Na) at $\sim 90$ km |
| thermosphere | 85 to 600 km | hot, partially ionised | aurorae, ionosphere reflects long radio |
| exosphere | $> 600$ km | escape regime | not optically relevant |

the **scale height** $H = RT/(\mu g) = k_BT/(\mu_{\rm mol} m_u g) \approx 8.4$ km in the lower troposphere ($T \approx 288$ K, $\mu \approx 2.897 \times 10^{-2}\ \mathrm{kg\,mol^{-1}}$, $g \approx 9.81\ \mathrm{m\,s^{-2}}$) sets the exponential pressure decline, $P(z) = P_0 e^{-z/H}$, which controls how much air sits above an observatory.

a high-altitude observatory at $4200$ m (Mauna Kea) sits above $\sim 40\%$ of the atmosphere by mass (while Cerro Paranal at $2660$ m sits above $\sim 27\%$). the difference shows up in NIR transparency, sky brightness, and seeing simultaneously. that is why the world's premier optical sites are all on dry mountain tops near the trade-wind inversion.

---

## transparency, the wavelength windows

the atmosphere is opaque at most wavelengths. observing windows are the gaps:

- **visible** ($\sim 320$ nm to $1$ $\mu$m): mostly transparent, ozone cuts off the UV.
- **near-IR**: J ($1.25\,\mu$m), H ($1.65\,\mu$m), K ($2.2\,\mu$m), L ($3.5\,\mu$m), M ($4.8\,\mu$m). water vapour absorption between bands is sharp. that is why these letter bands have specific shapes.
- **mid-IR** ($\sim 8$ to $25\,\mu$m): partially open, dominated by thermal sky background.
- **far-IR** ($\sim 25$ to $300\,\mu$m): completely opaque from the ground (water vapour). only space (Herschel, JWST/MIRI partly), aircraft (SOFIA at $\sim 12$ km), or stratospheric balloons ($30$ to $40$ km) work here.
- **sub-mm** ($\sim 300\,\mu$m to $1$ mm): a few transparent windows in dry sites (ALMA at $5000$ m). water vapour again.
- **radio** ($> 1$ mm to $\sim 30$ m): almost fully transparent. ionosphere blocks $> 30$ m wavelengths.

the chief absorbers, in order: **water vapour** (NIR, mid-IR, sub-mm), **CO$_2$** (IR), **O$_2$** (red, microwave), **O$_3$** (UV), **H$_2$O** + others combined (the deep IR opacity). UV cutoff at 300 nm is a hard limit from ozone and is why we need space telescopes for FUV science.

---

## extinction (atmospheric, the Bouguer line)

at all transparent wavelengths the atmosphere still **dims** the photons by absorption + scattering. the path length depends on zenith distance $z$ via the **airmass** $X$:
$$X(z) \approx \sec z = 1/\cos z$$
(for $z \lesssim 60°$, and at higher $z$ a curved-Earth correction matters).

Beer-Lambert law: the observed magnitude in some band $\lambda$ at airmass $X$ is
$$m_{\rm obs}(\lambda) = m_0(\lambda) + k(\lambda)\, X$$
where $m_0$ is the magnitude above the atmosphere and $k(\lambda) = (2.5/\ln 10)\,\tau_0(\lambda) \approx 1.086\,\tau_0(\lambda)$ is the **extinction coefficient** (mag per airmass) for that band on that night. typical values at a good site: $k_U \sim 0.5$, $k_B \sim 0.25$, $k_V \sim 0.15$, $k_R \sim 0.1$, $k_I \sim 0.07$ (Cassata 2026 slide 32 quotes representative optical values $k_U \approx 0.60$, $k_B \approx 0.40$, $k_V \approx 0.20$, $k_R \approx 0.10$, $k_I \approx 0.08$).

physical breakdown of $k(\lambda)$:
1. **Rayleigh scattering** by molecules, $\propto \lambda^{-4}$, dominates blue. this is also why the daytime sky is blue and sunsets are red.
2. **Mie scattering** by aerosols (dust, salt), weaker $\lambda$ dependence, varies with weather.
3. **molecular absorption** in narrow bands (O$_3$, H$_2$O, O$_2$, CO$_2$), strong but localised.

the observational technique: observe a **photometric standard star** (Landolt, SDSS) at multiple airmasses through the night, fit $m_{\rm obs}$ vs $X$, the slope is $k(\lambda)$ and the intercept is the zeropoint. this is the **Bouguer line**. use it to correct your science target back to the top of the atmosphere.

a useful fact: for percent-level photometry you need $X \lesssim 1.5$ (zenith distance $\lesssim 50°$) and a stable night.

---

## scintillation, the temporal flicker

short-timescale ($\sim 1$ to $100$ ms) intensity fluctuations of point sources, caused by interference between light paths through density inhomogeneities in the atmosphere. the relevant rough scaling for a small telescope:
$$\frac{\sigma_I}{I} \propto X^{1.75}\, D^{-2/3}\, t^{-1/2}$$
with $D$ the telescope aperture and $t$ the exposure time. so:
- bigger telescopes scintillate less (the aperture averages over many independent atmospheric cells)
- longer exposures scintillate less (in the photon-counting limit)
- higher airmass scintillates more (more atmosphere)

scintillation matters mainly for high-precision time-series photometry (transits, asteroseismology). for typical broadband imaging the photon noise dominates.

---

## seeing, the spatial blurring

the same turbulent cells that cause scintillation also distort the **wavefront** of incoming light. a plane wave from a distant star arrives at the telescope as a wrinkled wave, and the focal-plane image is no longer a diffraction-limited Airy disk. instead it is a smeared blob of width $\theta_{\rm seeing}$.

the central scale is the **Fried parameter** $r_0$, the diameter of an atmospheric coherence patch over which the wavefront is roughly flat. for a Kolmogorov turbulent atmosphere:
$$r_0 \propto \lambda^{6/5}\, (\sec z)^{-3/5}$$

so $r_0$ grows with wavelength. seeing is **better in the IR**.

the resulting image FWHM is
$$\theta_{\rm seeing} \approx 0.98\,\frac{\lambda}{r_0} \propto \lambda^{-1/5}$$

so the seeing FWHM has only a weak wavelength dependence. typical values: $r_0 \approx 10$ cm in the visible at a median site, giving $\theta_{\rm seeing} \approx 1''$. at Mauna Kea on a good night, $r_0 \approx 20$ cm and $\theta_{\rm seeing} \approx 0.5''$. this is the practical resolution of a ground-based optical telescope without correction, no matter how big the mirror.

key consequence: a $4$ m and a $10$ m telescope both deliver $\sim 0.5''$ images in the visible at the same site. the bigger telescope wins on photon collection, not resolution. only adaptive optics breaks this.

### the two seeing regimes

- **$D < r_0$**: telescope is "small," diffraction-limited, FWHM $\approx 1.22 \lambda/D$. typical for amateur scopes in the visible.
- **$D > r_0$**: telescope is "big," seeing-limited, FWHM $\approx \lambda/r_0$. typical for professional telescopes in the visible.

the crossover $D = r_0 \sim 10$ cm is *very* small. effectively all professional optical telescopes are in the seeing-limited regime, and that is what motivates AO.

---

## adaptive optics, the workaround

AO measures the wavefront in real time and corrects it with a **deformable mirror** before the science detector sees it. components:
- **wavefront sensor** (Shack-Hartmann or curvature) to measure the local tilt across many subapertures
- **deformable mirror** with $\sim 100$ to $10^4$ actuators
- **control loop** at $\sim 1$ kHz, since the atmosphere evolves on $\sim 10$ ms timescales

the headline metric is the **Strehl ratio** $S = I_{\rm peak}^{\rm obs}/I_{\rm peak}^{\rm diffraction-limited}$, between $0$ and $1$. a well-running AO system delivers $S > 0.5$ in the K-band (where $r_0$ is large), much less in the V-band.

key limits:
- **isoplanatic angle** $\theta_0 \sim \lambda^{6/5}$, typically $\sim 30''$ in the K-band. AO works only over patches this size. far from the guide star, correction degrades.
- **need a bright reference**. natural guide stars are scarce. the workaround is **laser guide stars**, sodium lasers exciting the mesospheric Na layer at $\sim 90$ km to create an artificial point source. tip-tilt still requires a natural star nearby.
- **AO is naturally NIR-friendly**. higher Strehl in K than in V, both because $r_0$ is larger and because the same wavefront error is a smaller fraction of $\lambda$.

modern AO (MCAO, GLAO, MOAO) extends correction to wider fields by using multiple guide stars and tomographic reconstruction.

---

## sky brightness

the sky is not black. its surface brightness has several components, and the dominant one depends on band and lunar phase:

| component | dominant band | notes |
|---|---|---|
| moonlight | optical | scales with phase, dominates at full moon, blue side worst |
| airglow | NIR + visible | atmospheric chemiluminescence (OH bands $1$ to $2.5\,\mu$m, sodium D, $[\mathrm{O}\,{\scriptstyle\mathrm{I}}]$) |
| zodiacal light | visible + NIR | sunlight scattered by interplanetary dust, ecliptic-pole minimum |
| thermal sky | mid-IR + sub-mm | blackbody at $\sim 270$ K, dominant for $\lambda \gtrsim 2.5\,\mu$m |
| diffuse Galactic light | UV + visible | starlight scattered by ISM dust, weak |

typical values at a dark site, no moon, in $V$: $\mu_V \approx 21.7$ mag/arcsec$^2$. moonlit nights drop this by $\sim 4$ mag. light-polluted urban sky is $\sim 18$ mag/arcsec$^2$ ($\sim 30\times$ brighter, since $\Delta m = 3.7$ mag), the reason astronomy migrated to mountain tops.

practical consequence: faint-source imaging is **sky-noise-limited**, so the noise per pixel is $\propto \sqrt{N_{\rm sky}}$. a small telescope at a dark site can outperform a big one in a city, for surface-brightness-limited science.

---

## atmospheric refraction and dispersion

**refraction**: the apparent zenith distance $z'$ is smaller than the true $z$ because atmospheric refractive index $> 1$ bends rays toward the vertical. for moderate altitudes:
$$R \equiv z - z' \approx 60''\,\tan z$$
diverges at the horizon (where standard formulas fail. the actual horizon refraction is $\sim 35'$ at sea level, which is why you see the Sun for a couple of minutes after it has geometrically set).

refraction matters for absolute astrometry and for telescope tracking on short timescales.

**dispersion**: the refractive index depends on $\lambda$, so the refraction angle does too. a star observed at $z > 0$ in white light forms a small **spectrum** elongated radially, with blue light displaced more than red. for high-resolution imaging or spectroscopy at $z > 30°$ you need an **atmospheric dispersion corrector** (ADC), a counter-rotating prism pair that cancels the chromatic shift.

---

## what this block buys me on the exam

the spine of any oral question on the atmosphere is:
1. **identify the four problems**: transparency, extinction, scintillation, seeing.
2. **give one quantitative formula per problem**: Beer-Lambert with airmass for extinction, $r_0 \propto \lambda^{6/5}$ for seeing, $\theta_{\rm seeing} \approx \lambda/r_0$ for image FWHM, $\sigma_I/I \propto X^{1.75} D^{-2/3} t^{-1/2}$ for scintillation.
3. **explain why we go to high altitude**: dry, above the inversion layer, less air column means better transparency, less extinction, less seeing, less sky brightness. all four problems get better simultaneously.
4. **explain what AO does**: real-time wavefront measurement and correction, breaks the seeing limit, only really works in NIR, needs a guide star. the Strehl ratio is the figure of merit.
5. **finish with where space wins**: UV ($< 300$ nm), far-IR ($25$ to $300\,\mu$m), and any science where stability or photometric precision beats raw aperture.

## worked example

a star observed at $z = 60^\circ$ in the V band. the airmass is $X = \sec 60^\circ = 2$, and with $k_V = 0.15$ mag per airmass it is dimmer by $0.30$ mag than above the atmosphere, a loss of 24% of the flux. at the zenith the loss is $0.15$ mag, or 13%.

## where it goes wrong

- seeing and transparency are independent. a night can be sharp and hazy, or clear and turbulent.
- $X = \sec z$ is good to 1% only up to $z \approx 70^\circ$.
- the atmosphere is not only an absorber. it also emits, and in the infrared its emission is the main source of noise.

## see also

- [[Observational_Astrophysics_MOC]] - Block 2 lives here
- [[Adaptive optics overview]]
- [[Atmospheric extinction]]
- [[Atmospheric seeing]]
- [[CCD detectors and SNR]] - the next stop in the photon's journey
- [[Magnitudes and photometric systems]] - what we do with the photometric standards
- [[Sky brightness]]
- [[Planetary atmospheric escape and evolution]]
- [[Greenhouse effect one-layer and multi-layer models]]
- [[Astronomical site selection]]
- [[2026_Earth_atmosphere]]
- [[2026_Earth_atmosphere_problems]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Lab_High-Energy_MOC]] - the X-ray analogue of "the atmosphere as a barrier"

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_atm-01.png](../../assets/images/obs_atm-01.png)
*Title slide, Topic 2 "The Earth atmosphere" (2025 deck, slide 1; same as 2026 slide 1).*

![obs_atm-02.png](../../assets/images/obs_atm-02.png)
*Motivation: what the atmosphere decides for ground-based astronomy (2025 deck, slide 2; 2026 slide 2).*

![obs_atm-03.png](../../assets/images/obs_atm-03.png)
*Vertical structure: ideal gas plus hydrostatic equilibrium give the barometric law $P = P_0 e^{-h/H}$, $H = RT/(\mu g)$ (2025 deck, slide 3; 2026 slide 3).*

![obs_atm-04.png](../../assets/images/obs_atm-04.png)
*Jupiter occultation: measured $H = 23.5$ km with $g = 24.79$ m s$^{-2}$ gives $\mu = 2.35\,m_p$, an H$_2$ + He mix (2025 deck, slide 4; 2026 slide 4).*

![obs_atm-05.png](../../assets/images/obs_atm-05.png)
*Barometric law for the Earth atmosphere, valid up to about 90 km (2025 deck, slide 5; 2026 slide 5).*

![obs_atm-06.png](../../assets/images/obs_atm-06.png)
*Barometric law: $H \propto T$, so the atmosphere is thinner at the poles (2025 deck, slide 6; 2026 slide 6).*

![obs_atm-07.png](../../assets/images/obs_atm-07.png)
*Planetary atmospheres: surface pressures of the terrestrial planets, gas giants, Titan (2025 deck, slide 7; 2026 slide 7).*

![obs_atm-08.png](../../assets/images/obs_atm-08.png)
*Why are the atmospheres of planets so different? Atmosphere evolution (2025 deck, slide 8; 2026 slide 8).*

![obs_atm-09.png](../../assets/images/obs_atm-09.png)
*Atmosphere losses: Jeans thermal escape, chemical sequestration (Urey), solar wind and UV (2025 deck, slide 9; 2026 slide 9).*

![obs_atm-10.png](../../assets/images/obs_atm-10.png)
*Thermal loss: Maxwell-Boltzmann speeds vs escape velocity, $v_{\rm rms}(\mathrm{N_2}) \approx 0.5$ km/s against 11 km/s (2025 deck, slide 10; 2026 slide 10).*

![obs_atm-45.png](../../assets/images/obs_atm-45.png)
*Asiago climate chart compared with Atacama (2025 deck, slide 45; 2026 slide 51).*

![obs_atm-46.png](../../assets/images/obs_atm-46.png)
*Cold ocean: the Humboldt current off Chile (2025 deck, slide 46; 2026 slide 52).*

![obs_atm-47.png](../../assets/images/obs_atm-47.png)
*A desert at 2000 m, above the clouds (2025 deck, slide 47; 2026 slide 53).*

![obs_atm-48.png](../../assets/images/obs_atm-48.png)
*Sky transparency: Volcan Llullaillaco seen from Cerro Paranal, 188 km away (2025 deck, slide 48; 2026 slide 54).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Atmosphere of Earth|500](https://commons.wikimedia.org/wiki/Special:FilePath/Top_of_Atmosphere.jpg?width=600)
*Lead figure of the Wikipedia article Atmosphere of Earth* ([Commons file page](https://commons.wikimedia.org/wiki/File:Top_of_Atmosphere.jpg), NASA Earth Observatory, Public domain, as used on the Wikipedia article [Atmosphere of Earth](https://en.wikipedia.org/wiki/Atmosphere_of_Earth))

- **Atmosphere of Earth**. "The atmosphere of Earth consists of a multi-layered gas mixture (commonly referred to as air) surrounding the Earth's planetary surface, which is retained by gravity. Like the atmospheres of other planets, Earth's atmosphere also contains variable quantities of suspended aerosols and particulates that create weather features such as clouds and hazes." ([Wikipedia](https://en.wikipedia.org/wiki/Atmosphere_of_Earth))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Adaptive optics overview]]
- [[Atmospheric dispersion]]
- [[Atmospheric extinction]]
- [[Atmospheric layers]]
- [[Atmospheric scintillation]]
- [[Atmospheric seeing]]
- [[Atmospheric transparency windows]]
- [[CCD detectors and SNR]]
- [[Distance ladder derivations]]
- [[Electromagnetic radiation basics]]
- [[Obs_astro_course_intro]]
- [[Sky brightness]]
- [[Atmospheric refraction]]
- [[Observational_Astrophysics_MOC]]

