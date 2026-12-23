---
layout: "default"
title: "Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table"
---
# Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table

Because Gaia's rectangular pixels and asymmetric line-spread function rotate with the scanning law, extended objects (galaxies) and close unresolved binaries exhibit artificial brightness and centroid variations locked to the scan position angle. In periodograms, these artefacts concentrate along a discrete **scan-angle frequency comb**.

Among 252 327 141 GVD `VARIABLE` sources with $\ge 10$ transits, 40.9 million (16.2%) have their dominant $G$-band period sitting on this comb; for sources with significant periods (`phot_g_freq_fap < -2`, i.e. $\mathrm{FAP} < 1\%$), the excess reaches **30%** (19.6% for primary photometry, 13% for secondary).

To diagnose both photometric and astrometric artefacts, Gaia DR4 replaces DR3's `vari_spurious_signals` with the all-sky `spurious_signal` table (~1.98 billion sources). Four diagnostic fields are especially effective: `phot_g_corr_exf` (correlation with BP/RP flux excess), `phot_g_corr_ipd` (correlation with IPD GoF), `phot_g_scanangle_sig24` (significance of 2nd+4th scan-angle harmonics in $G$), and `astro_scanangle_sig35` (significance of 3rd+5th scan-angle harmonics in AL astrometry).

For primary-photometry variables, Table 15.11 flags the dominant frequency as scan-angle spurious when:
- median $G \le 15$: `phot_g_scanangle_sig24 > 7.984`, or ($5.469 < \text{sig24} \le 7.984$ and `astro_scanangle_sig35 > 3.715`);
- median $G > 15$: `phot_g_scanangle_sig24 > 7.206`.

Note that a comb peak alone does not prove a source is constant: genuinely aperiodic variables (YSOs, AGNs) can still have a scan-angle artefact as their strongest periodogram peak.

![gdr4 doc10 scanangle comb](../../assets/images/gdr4_doc10_scanangle_comb.png)
*Fig. 15.81 of the DR4 documentation, p. 1058. Dominant $G$-band frequency histogram for GVD variables showing sharp excess spikes at the scan-angle comb periods.*

## Source
- Gaia DR4 documentation, release 1.0: section 15.19 (doc p. 1050 to doc p. 1060).

## See Also
- [[10_Variability_Processing]]
- [[Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude]]
- [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]
- [[Gaia_DR4_MOC]]
