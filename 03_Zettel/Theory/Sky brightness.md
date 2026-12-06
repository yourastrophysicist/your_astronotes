---
layout: "default"
title: "Sky brightness"
---
the night sky is **not black**. several physical sources contribute background photons that show up in every astronomical exposure. understanding sky brightness sets exposure-time calculations and decides whether faint-source science is feasible.

Source 2026: [[2026_Earth_atmosphere]] (Deck 2 slides 42, 57-59) / notes secs. 5, 7. Related problems: [[2026_Earth_atmosphere_problems]] (Problems 15, 19, 21).

## the components

| source | dominant band | character |
|---|---|---|
| **moonlight** | optical (especially blue) | scaled with lunar phase, scattered by atmosphere |
| **airglow** | NIR + visible | atmospheric chemiluminescence |
| **zodiacal light** | visible + NIR | sunlight scattered by interplanetary dust |
| **thermal sky** | mid-IR + sub-mm | $\sim 270$ K ambient atmosphere |
| **diffuse Galactic light** | UV + visible | starlight scattered by ISM dust |
| **light pollution** | optical | urban Hg, Na, LED lamps; site-specific |

## moonlight

the Moon's reflected sunlight is scattered by the atmosphere into the sight line, brightening the entire night sky. depends on:
- **phase**: full moon $\Delta V \sim 4$ mag/arcsec$^2$ brighter than dark sky; new moon negligible.
- **angular separation** from target: closer = brighter contamination.
- **wavelength**: scattering is bluer; moonlight fattens U and B bands more than R, I.

practical rule: schedule deep imaging of faint targets near new moon, bright targets like $z < 0.3$ galaxies near full moon if needed.

## airglow

upper-atmosphere natural emission (even in the absence of Moon and city lights), driven by three mechanisms:
- **chemiluminescence**: **OH Meinel bands** at $0.7$ to $2.5\,\mu$m (the dominant NIR sky line forest in $J, H, K_s$).
- **recombination after daytime solar UV photoionization**: $\mathrm{[O\,I]}$ green line at $557.7$ nm.
- **resonant and atomic emission**: **sodium D doublet** ($589.0$-$589.6$ nm) from the mesospheric Na layer at $\sim 90$ km, and $\mathrm{[O\,I]}$ red line at $630.0$ nm.
- N$_2$ first-positive bands.

emitted from the upper atmosphere and varies spatially and temporally (on timescales comparable to an exposure). because airglow and thermal continuum are **additive** backgrounds ($F_{\lambda,\mathrm{det}} = F_{\lambda,0}\,T_\lambda + F_{\lambda,\mathrm{sky}}$), they require **sky subtraction** (nodding, dedicated sky frames, or simultaneous sky fibres), distinct from multiplicative telluric correction. for NIR ground-based work, OH lines are the **dominant noise source** between filters. inter-OH "windows" are exploited for high-precision NIR spectroscopy.

## zodiacal light

sunlight scattered by interplanetary dust ($\sim 0.1$ to $100\,\mu$m grains) lying near the ecliptic plane. surface brightness $\sim 22$ to $24$ mag/arcsec$^2$ at the ecliptic, decreasing with ecliptic latitude.
- minimum at ecliptic poles: best fields for deep imaging.
- thermal emission from the same dust dominates mid-IR $\sim 10$ to $30\,\mu$m sky background.

## thermal sky

at $\lambda > 2.5\,\mu$m the atmosphere itself glows like a blackbody at $\sim 270$ K. by Wien, the peak is around $11\,\mu$m; in the K-band $(2.2\,\mu$m$)$ this is already significant. consequences:
- **K-band noise floor** is set by thermal emission of the telescope + atmosphere. cold telescopes (cooled mirrors, cold instruments) help.
- **mid-IR** is hopeless from the ground without cryogenic instruments.
- **far-IR** is hopeless from anywhere except space.

## typical numbers

dark site, no moon, in V band: $\mu_V \approx 21.7$ mag/arcsec$^2$. in B: $\mu_B \approx 22.7$. in K: $\mu_K \approx 13.5$ mag/arcsec$^2$ (thermal!).

light-polluted urban: $\mu_V \approx 18$ mag/arcsec$^2$, **about $30\times$ brighter** than dark.

at Mauna Kea, Cerro Paranal, La Palma: $\mu_V \approx 21.7$ to $22.0$ mag/arcsec$^2$, dark moonless conditions. the global artificial sky-brightness atlas (Falchi et al. 2016) shows that in the Mediterranean region no site is more than $100$ km from artificial light sources, whereas northern Chile combines dark skies with dry high-altitude terrain. even with zero artificial light, natural backgrounds remain and vary with wavelength, direction, and time, so sky brightness must always be monitored directly.

## practical consequence: sky-limited regime

for faint sources, photon noise from sky pixels dominates the noise budget (see [[CCD detectors and SNR]] and [[The CCD equation]]). the signal-to-noise ratio is then
$${\rm SNR} \approx \frac{N_*}{\sqrt{n_{\rm pix} N_{\rm sky}}}$$
which says:
- a darker sky (fewer $N_{\rm sky}$ photons per pixel per second) gives higher SNR at fixed $t$.
- a smaller PSF (fewer $n_{\rm pix}$ in the aperture) gives higher SNR.

so at faint magnitudes a small telescope at a dark site can outperform a big one in a city, especially for surface-brightness-limited science (low-surface-brightness galaxies, integrated cluster flux).

## see also

- [[Earth atmosphere for observations]]
- [[CCD detectors and SNR]]
- [[The CCD equation]]
- [[Atmospheric layers]]
- [[Atmospheric transparency windows]]
- [[Filter systems and bandpasses]]
- [[Ecliptic system]] - zodiacal light
- [[Astronomical site selection]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_atm-49.png](../../assets/images/obs_atm-49.png)
*Sky transparency: Monte Rosa seen from Milan, 118 km away (2025 deck, slide 49; 2026 slide 55).*

![obs_atm-50.png](../../assets/images/obs_atm-50.png)
*Sky transparency: Pale di San Martino, 95 km away (2025 deck, slide 50; 2026 slide 56).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Sky brightness|500](https://commons.wikimedia.org/wiki/Special:FilePath/Orion1_big.jpg?width=600)
*Lead figure of the Wikipedia article Sky brightness* ([Commons file page](https://commons.wikimedia.org/wiki/File:Orion1_big.jpg), The original uploader was Albester at English Wikipedia., Public domain, as used on the Wikipedia article [Sky brightness](https://en.wikipedia.org/wiki/Sky_brightness))

- **Sky brightness**. "Sky brightness refers to the visual perception of the sky and how it scatters and diffuses light. The fact that the sky is not completely dark at night is easily visible. If light sources (e.g." ([Wikipedia](https://en.wikipedia.org/wiki/Sky_brightness))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Aperture photometry]]
- [[Atmospheric layers]]
- [[Atmospheric scintillation]]
- [[Atmospheric transparency windows]]
- [[CCD noise sources]]
- [[Earth atmosphere for observations]]
- [[Spectrum reduction pipeline]]
- [[The CCD equation]]
- [[Observational_Astrophysics_MOC]]

