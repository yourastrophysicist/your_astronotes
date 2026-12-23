---
layout: "default"
title: "Gaia DR4 bottom of the main sequence catalogue gbms, M dwarfs and ultracool dwarfs for planet searches"
---
# Gaia DR4 bottom of the main sequence catalogue gbms, M dwarfs and ultracool dwarfs for planet searches

The Gaia Bottom of the Main Sequence (`gbms`) catalogue in Gaia DR4 collects every non-white-dwarf source with $M_G > 9.5$ mag, spanning M dwarfs from just above the fully convective boundary down into L and T brown dwarfs. The full `gbms` table contains 89 284 316 sources (plus 89 872 NSS sources flagged in `from_nss` whose astrometry was missing from `gaia_source`), and an abridged high-quality subset contains approximately 38 million sources.

To build `gbms`, DPAC starts from ~530 million `gaia_source` entries with $G + 5\log_{10}(\varpi/1000) + 5 > 8$ mag, infers Bailer-Jones-style geometric distance posteriors using `tentative_parallax_bias`-corrected parallaxes, computes $Q_G \equiv M_G + A_G \approx G - 5\log_{10}(r_\mathrm{med}) + 5$ (ignoring extinction), and removes white dwarfs with a 21-component Gaussian mixture model. The abridged subset applies a random forest quality score $p > 0.05$ trained on 14 astrometric quality indicators (`ruwe`, `astrometric_excess_noise`, `ipd_frac_multi_peak`, etc.), requires at least 10 BP or RP observations, `unreliable_astrometry` false or null, and `astrometry_origin != 'gaia_source_environment'`. For the coolest dwarfs, $G - G_\mathrm{RP}$ stays narrow down to $M_G \approx 20$ where $G_\mathrm{BP}$ becomes too faint.

For astrometric exoplanet searches, M dwarfs and ultracool dwarfs are prime targets because their small masses and nearby distances maximise the astrometric wobble $\alpha \propto (M_p/M_\star)(a/d)$. The companion table `gbms_multiples` searches 13 082 495 abridged sources within 500 pc and identifies 426 179 high-confidence binaries and 240 818 higher-order multiples (chance alignment probability $R(x) < 0.1$), including 79 single-companion and 19 multiple-companion DR4 exoplanet candidates sitting in wide binaries. Even ultracool dwarfs missing a 5-parameter solution in `gaia_source` can be recovered by combining `all_source_astrometry` epoch scans with 10-year unWISE positions (326 L0+ dwarfs recovered, 61 given new 5-parameter solutions).

![gdr4 p211 camd](../../assets/images/gdr4_p211_camd.png)
*Fig. 2 of DPACP-211, p. 5. Abridged GBMS colour-absolute magnitude diagrams in $G_\mathrm{BP}-G_\mathrm{RP}$ (left) and $G-G_\mathrm{RP}$ (right).*

## Source
- DPACP-211, pp. 2-3, 16, 23-24

## See Also
- [[DPACP-211_Bottom_of_the_Main_Sequence]]
- [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[Gaia_DR4_MOC]]
