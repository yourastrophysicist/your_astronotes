---
layout: "default"
title: "Atmospheric transparency windows"
---
the atmosphere is **opaque** at most wavelengths. observing windows are the gaps between absorption features, set mainly by H$_2$O, O$_2$, CO$_2$, and O$_3$. understanding which wavelengths get through tells me whether I can do science from the ground or need a satellite.

Source 2026: [[2026_Earth_atmosphere]] (Deck 2 slides 35-41) / notes sec. 5. Related problems: [[2026_Earth_atmosphere_problems]] (Problems 15, 16, 19).

## the windows

| band | transparency | dominant absorber where it fails |
|---|---|---|
| UV ($\lambda < 300$ nm) | **opaque** | O$_3$ (Hartley + Huggins bands), O$_2$ |
| near-UV ($300$ to $400$ nm) | partial | Rayleigh + ozone tail |
| visible ($400$ to $700$ nm) | excellent | minor: O$_2$ A-band at $760$ nm, B-band at $690$ nm |
| near-IR Y, J, H, K, L, M ($1$ to $5\,\mu$m) | windows separated by H$_2$O bands | water vapour at $1.4$, $1.9$, $2.7$, $\dots\,\mu$m |
| mid-IR ($5$ to $25\,\mu$m) | partial | ozone $9.6\,\mu$m, CO$_2$ $15\,\mu$m, water |
| far-IR ($25$ to $300\,\mu$m) | **opaque** | water vapour, must use space (Herschel) |
| sub-mm ($300\,\mu$m to $1$ mm) | windows in dry sites | water vapour again |
| mm-wave ($1$ to $10$ mm) | mostly open | O$_2$ at $60$ and $118$ GHz, H$_2$O at $22$ and $183$ GHz |
| cm radio ($1$ cm to $1$ m) | excellent | minimal |
| long radio ($> 30$ m) | **opaque** | ionosphere reflects |

## the named NIR bands

these come from the spaces between water absorption bands, each named with a single letter:
- **Y** $\sim 1.0\,\mu$m
- **J** $\sim 1.25\,\mu$m
- **H** $\sim 1.65\,\mu$m
- **K** $\sim 2.2\,\mu$m
- **L** $\sim 3.5\,\mu$m
- **M** $\sim 4.8\,\mu$m
- **N** $\sim 10\,\mu$m
- **Q** $\sim 20\,\mu$m

each band's filter shape is constrained by the surrounding water bands, not by an arbitrary choice. atmospheric transmission is the reason JHK exist as separate bands and not one continuous IR channel.

## the absorbers

- **H$_2$O**: dominant in NIR and sub-mm. concentrated in the troposphere. precipitable water vapour (PWV, mm of condensed water in the vertical column) is the standard metric, and cannot be replaced by local relative humidity (cold air can have high relative humidity yet very low PWV). representative mean PWV (Cassata 2026 notes Table 2): $< 0.5$ mm at Chajnantor (ALMA, $5100$ m), $< 1.0$ mm at South Pole (summer, $3000$ m), $2.2$ mm at Mauna Kea ($4200$ m), $2.3$ mm at Cerro Paranal ($2660$ m), $3.9$ mm at La Silla ($2440$ m), $7.1$ mm at Kitt Peak ($2130$ m).
- **O$_3$**: ozone in the stratosphere. cuts off UV at $\lambda < 320$ nm hard, with a weaker absorption at $\sim 9.6\,\mu$m.
- **O$_2$**: oxygen. discrete bands in the red (A, B, $\gamma$) and at $60$, $118$ GHz.
- **CO$_2$**: bands at $\sim 2$, $4.3$, $15\,\mu$m.

## practical consequences

- **UV science** ($\lambda < 300$ nm) requires space telescopes (HST/COS, GALEX, FUSE).
- **far-IR and most of mid-IR** require space (Spitzer, Herschel, JWST/MIRI), high-altitude aircraft (SOFIA at $\sim 12$ km), or stratospheric balloons ($30$-$40$ km).
- **sub-mm science** lives at the driest, highest sites: ALMA at $5000$ m, IRAM, JCMT.
- **NIR ground-based** is rich but band-limited: photometric pipelines must respect the JHK shapes.
- **VHF and below** distorted/blocked by the ionosphere. LOFAR/SKA-Low sit just above the cutoff.

## the practical "atmospheric transmission" curve

a transmission curve $T(\lambda)$ is the input to any exposure-time calculator. tools like ATRAN, TAPAS, or the ESO SkyCalc model the column transmission given site, airmass, PWV, and date. exposure planning at a real observatory always starts from one of these.

## telluric correction vs sky subtraction

schematically, $F_{\lambda,\mathrm{det}} = F_{\lambda,0}\,T_\lambda(X, t) + F_{\lambda,\mathrm{sky}}(t)$. telluric molecular absorption ($\mathrm{H_2O, CO_2, O_2}$) is **multiplicative** and must be removed by dividing by a telluric standard star (close in time and airmass) or fitting an atmospheric transmission model. saturated bands ($T_\lambda \to 0$) cannot be recovered by division because the source photons are physically gone and noise is amplified. by contrast, OH airglow and thermal continuum are **additive** and require sky subtraction.

![obs26_atm-40.png](../../assets/images/obs26_atm-40.png)
*Near-infrared spectrum of $\gamma$ Cas illustrating multiplicative telluric absorption versus additive atmospheric emission (Cassata, Observational Astrophysics 2026, slide 40).*

## see also

- [[Earth atmosphere for observations]]
- [[Atmospheric extinction]]
- [[Atmospheric layers]]
- [[Sky brightness]]
- [[Atmospheric transmission]] - a related deeper note
- [[Filter systems and bandpasses]]
