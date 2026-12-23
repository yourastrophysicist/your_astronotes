---
layout: "default"
title: "Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares"
---
# Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares

Using the 1 866-day Gaia DR4 multi-band ($G, G_\mathrm{BP}, G_\mathrm{RP}$) epoch photometry and RVS radial velocities, CU7 delivers a Galactic-scale magnetic-variability census of 18 295 881 late-type and pre-main-sequence stars in `gaiadr4.vari_rotation_modulation` and `gaiadr4.vari_flaring_star` (DPACP-305). The catalogue contains 17 018 280 photometric rotation periods ($0.28 \lesssim P_\mathrm{rot} \le 60$ d), 3 118 934 candidate magnetic activity cycles ($200\;\mathrm{d}$ to $0.75\,T \approx 1400\;\mathrm{d}$, $\mathrm{FAP} < 10^{-4}$), 89 355 flaring stars (brightening plus simultaneous blueing outliers; amplitudes are lower limits due to sparse sampling) and 52 840 RVS radial-velocity periods (peaking at $P_\mathrm{RV}/P_\mathrm{rot} \approx 1$ and $2$).

Rotation periods fall into three reconstructable confidence tiers: **Gold** (7.47M stars, confirmed within 20% in $\ge 2$ 140-day segments; 69% direct/harmonic agreement with TESS/ZTF/Kepler), **Silver** (3.99M, 1 segment; 56% agreement) and **Published Bronze** (5.56M, full time series only, cleaned with $\lvert\mathrm{phot\_g\_corr\_ipd}\rvert < 0.42$ to remove ~90% of scanning-law aliases at 30.9, 41.5 and 53.7 d; 50% agreement). To suppress eclipsing-binary contamination in clean rotational analyses, filter on `Abbe < 0.74`, $\chi_\mathrm{min} < 5.37$ and $\lvert\mathrm{corripd}\rvert, \lvert\mathrm{correxf}\rvert < 0.7$.

The expanded sample transforms the period-amplitude diagram from three separate DR3 islands into a continuous distribution structured by two characteristic transition amplitudes. Simultaneous $G$ vs $G_\mathrm{BP}-G_\mathrm{RP}$ correlations (`segments_correlation_coefficient`, $r_0$) show spot-dominated variability (positive $r_0$, redder when fainter) at high amplitudes transitioning toward weaker $r_0$ (greater facular contribution) at low amplitudes, alongside a confirmed ~15% population of "blueing" variables ($\mathrm{med}[r_0] < -0.3$). For exoplanet studies, the catalogue includes 2.60 million M dwarfs ($M < 0.6\,M_\odot$; 422k below $0.35\,M_\odot$) and 2 391 confirmed exoplanet hosts (91 M dwarfs), providing rotation periods, candidate cycles (e.g. GJ 1151 at 933 d) and flare flags needed to model RV jitter and planetary irradiation.

![gdr4 p305 pa colour corr](../../assets/images/gdr4_p305_pa_colour_corr.png)
*Fig. 15 of DPACP-305, p. 16. DR4 period-amplitude diagram colour-coded by median colour-brightness correlation $r_0(G, G_\mathrm{BP}-G_\mathrm{RP})$ (left) and density (right).*

## Source
- DPACP-305, pp. 1, 3-7, 10, 13-19

## See Also
- [[DPACP-305_Magnetic_Activity]]
- [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]]
- [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]
- [[DPACP-211_Bottom_of_the_Main_Sequence]]
- [[Gaia_DR4_MOC]]
