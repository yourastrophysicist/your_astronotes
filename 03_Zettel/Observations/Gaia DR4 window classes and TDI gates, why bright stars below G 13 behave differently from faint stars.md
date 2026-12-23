---
layout: "default"
title: "Gaia DR4 window classes and TDI gates, why bright stars below G 13 behave differently from faint stars"
---
# Gaia DR4 window classes and TDI gates, why bright stars below G 13 behave differently from faint stars

Gaia does not read out full focal-plane images for science targets. Instead, the seven Video-Processing Units (VPUs) assign each confirmed source a **sampling (window) class** (`g_class`) based on its on-board magnitude and, for bright stars, activate **Time-Delayed Integration (TDI) blocking gates** to shorten the exposure time and prevent CCD saturation (doc pp. 101-105).

## Window-class transitions
- **AF2-AF9:** Stars with $G < 13.0$ (`g_class` 0A/0B) receive **2D** single-pixel windows ($18 \times 12$ AL $\times$ AC pixels). Stars with $G > 13.0$ (`g_class` 1/2) are binned on-chip across scan into **1D** AL profiles ($18 \times 1$ for $13 < G \le 16$, $12 \times 1$ for $G > 16$).
- **BP/RP:** Switch from 2D ($60 \times 12$) to 1D ($60 \times 1$) at $G = 11.5$.
- **RVS:** Switch from 2D ($1296 \times 10$) to 1D ($1296 \times 1$) at $G_{\mathrm{RVS}} = 7.0$.

![gdr4 doc01 window classes](../../assets/images/gdr4_doc01_window_classes.png)
*Fig. 1.3 of the DR4 documentation, p. 102. Sampling classes and 2D-to-1D transitions across SM, AF, BP/RP, and RVS.*

## TDI gates
An ungated CCD transit ($g=0$) integrates over 4494 TDI lines ($\approx 4.42\ \mathrm{s}$, at $0.9828\ \mathrm{ms}$ per TDI line). Twelve blocking gates shorten this down to 16 TDI lines ($\approx 15.7\ \mathrm{ms}$, gate $g=4$ in AF) (Table 1.3, p. 105). SM runs permanently on $g=12$ (2900 lines); RVS uses no gates.

## Consequences for calibration and exoplanet hosts
Because each CCD + gate + window-class combination behaves as a distinct instrument (1268 independent PLSF units in DR4, p. 238), discontinuities in parallax zero point, excess noise, and photometric precision appear at $G \approx 13$ and $G \approx 10.5\text{-}11.5$. Nearby exoplanet host stars are overwhelmingly bright ($G < 13$) gated 2D sources: they enjoy 0% on-board PDHU deletion, but saturated cores are masked and fitted on PSF wings, and overlapping 2D windows in close bright pairs can produce duplicate `used_by_agis_al = true` peaks in `epoch_astrometry`.

## Source
- Gaia DR4 documentation, release 1.0, Chapter 1, Sections 1.1.3.5, Tables 1.2-1.3 (doc pp. 101-105), and Chapter 3, Sections 3.3.3, 3.4.11 (p. 195, p. 238).

## See Also
- [[01_Introduction_to_Gaia_DR4]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[DPACP-215_Catalogue_Validation]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Gaia_DR4_MOC]]
