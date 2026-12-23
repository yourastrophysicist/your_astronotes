---
layout: "default"
title: "Integrated extragalactic tables in Gaia DR4, qso_candidates and galaxy_candidates and how to filter purer samples"
---
# Integrated extragalactic tables in Gaia DR4, qso_candidates and galaxy_candidates and how to filter purer samples

Gaia DR4 gathers extragalactic outputs from Apsis (DSC, QSOC, UGC, OA, UCA), CU7 variability, CU4 surface-brightness fitting, and Gaia-CRF4 into two integrated tables: `qso_candidates` (5 370 820 rows) and `galaxy_candidates` (8 120 093 rows), with 475 489 sources in common.

Both tables use a **completeness-driven** two-step rule: any source passing *any* eligible module enters the table, and *all* available parameters from every module are then copied in, even when the source failed that module's own cut. Because the full DSC classifier accepts any source with quasar or galaxy probability $> 0.5$ across six sub-classifiers, both unfiltered tables contain millions of Milky Way stars (concentrated along the Galactic plane, in the Magellanic Clouds, and down to $G \approx 1.5$ to $1.9$ mag). Use `source_selection_flags` or explicit module cuts rather than checking whether a column is non-null.

To obtain clean samples, take the union of the purity-oriented modules (dropping full DSC and QSOC):
- **Purer QSOs** (2 919 816 rows, 54% of `qso_candidates`): `gaia_crf_source = 'true' OR host_galaxy_flag != 4 OR classlabel_dsc_joint = 'quasar' OR vari_best_class_name = 'AGN' OR fractional_variability_g IS NOT NULL`. For astrometric zero-point work, restrict further to `gaia_crf_source = 'true'` (2 827 696 rows).
- **Purer Galaxies** (6 967 282 rows, 86% of `galaxy_candidates`): `vari_best_class_name = 'GALAXY' OR MOD(source_selection_flags, 2) != 0 OR classlabel_dsc_joint = 'galaxy' OR redshift_ugc IS NOT NULL`.

![gdr4 doc12 purer samples](../../assets/images/gdr4_doc12_purer_samples.png)
*Fig. 17.21 of the DR4 documentation, p. 1331. Galactic sky density of the full extragalactic tables (top) versus the purer filtered samples (bottom), where Galactic-plane and Magellanic Cloud stellar contaminants disappear.*

## Source
- Gaia DR4 documentation, release 1.0: chapter 17 (doc p. 1293 to doc p. 1332).

## See Also
- [[12_Integrated_Extragalactic_Tables]]
- [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]]
- [[Gaia_DR4_MOC]]
