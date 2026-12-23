---
layout: "default"
title: "Local Group galaxy kinematics in Gaia DR4, from Magellanic Clouds to M31 and M33"
---
# Local Group galaxy kinematics in Gaia DR4, from Magellanic Clouds to M31 and M33

DPACP-203 benchmarks Gaia DR4 astrometry, RVS radial velocities, crowded-field SIF imaging, and astrophysical parameters across four Local Group galaxies spanning 50 to 840 kpc: the LMC (49.6 kpc), SMC (62.8 kpc), M31 (785 kpc), and M33 (840 kpc) (p. 1, p. 2).

### Clean membership tables and local reference-frame calibration
To separate distant galaxy members ($G < 20.5$) from Milky Way foreground stars, DPACP-203 trains neural-network classifiers (using GOG simulations for the Magellanic Clouds and 2D UMAP positive sets for M31/M33) and publishes two dedicated archive tables:
- `gaiadr4.lmc_smc_members`: **14 013 185** LMC stars (209 766 with $V_{\mathrm{los}}$, a 7x jump over DR3's ~31k) and **2 356 728** SMC stars (31 659 with $V_{\mathrm{los}}$), with ~95% RR Lyrae completeness and ~2% lower-limit MW contamination (p. 3, p. 4).
- `gaiadr4.m31_m33_members`: **52 190** M31 stars (33 $V_{\mathrm{los}}$) and **28 236** M33 stars (22 $V_{\mathrm{los}}$), with upper-limit MW contamination of ~15% and ~18% (p. 3, p. 4).

At M31 and M33 distances, bulk proper motions sit at tens of $\mu\mathrm{as\ yr}^{-1}$, so DPACP-203 maps local proper-motion zero points using `gaiadr4.gaia_crf4` quasars over $\pm 5^\circ$, cutting local zero-point fluctuations by a factor of ~3 compared to DR3 (p. 11, p. 12).

### Kinematic results
- **LMC:** Suppressing the DR3 scanning-law sawtooth cuts characteristic in-plane velocity errors from ~70 to **~25 km s$^{-1}$**. Joint proper-motion plus $V_{\mathrm{los}}$ disc fits yield $i = 28.5^{+5.7}_{-2.8}{}^\circ$, $\Omega = 318^{+7}_{-7}{}^\circ$, and $v_0 = 76^{+7}_{-3}\ \mathrm{km\ s}^{-1}$, while radial ring fits trace a disc warp ($i$ rising from ~15$^\circ$ near 1 kpc to ~33$^\circ$ in the outer disc) (Table 4, p. 8 to p. 10).
- **SMC:** After removing bulk motion $(0.663, -1.243)\ \mathrm{mas\ yr}^{-1}$ and perspective contraction, the proper-motion field shows coherent radial expansion at **~50 $\mu\mathrm{as\ yr}^{-1}\ \mathrm{deg}^{-1}$** (**~14 km s$^{-1}$ kpc$^{-1}$**) (p. 13, p. 14).
- **M31 and M33:** Bulk proper motions are $(19, -68)\ \mu\mathrm{as\ yr}^{-1}$ (M31, anti-clockwise rotation $v_0 = 221^{+210}_{-21}\ \mathrm{km\ s}^{-1}$) and $(67, 9)\ \mu\mathrm{as\ yr}^{-1}$ (M33, clockwise rotation $v_0 = 108^{+21}_{-27}\ \mathrm{km\ s}^{-1}$) (Table 4, p. 8).

![gdr4 p203 dr3 dr4 clouds](../../assets/images/gdr4_p203_dr3_dr4_clouds.png)
*Fig. 1 of DPACP-203, p. 5. DR3 vs DR4 density, parallax, proper motion, and $V_{\mathrm{los}}$ maps of the LMC and SMC.*

### Extragalactic caveats
Standard `ap_xp` GSP-Phot fails on extragalactic stars because its Milky Way distance prior forces foreground dwarf solutions; use the galaxy-distance reprocessed GSP-Phot values stored in `lmc_smc_members` and `m31_m33_members` instead (p. 15). XP-based XGBoost metallicities fail at Magellanic Cloud magnitudes, calibrated GSP-Spec `[M/H]` carries a ~0.15 dex offset vs APOGEE in the LMC, and M31 blue vs red subsamples yield different systemic $\mu_{\delta,0}$ ($-25$ vs $-56\ \mu\mathrm{as\ yr}^{-1}$) (p. 12, p. 16, p. 17).

## Source
- DPACP-203: membership classification, local Gaia-CRF4 calibration, kinematic fits, and AP caveats pp. 1 to 18.

## See Also
- [[DPACP-203_XMC_M3X]]
- [[DPACP-204_Crowded_Field_Image_Analysis]]
- [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[Gaia_DR4_MOC]]
