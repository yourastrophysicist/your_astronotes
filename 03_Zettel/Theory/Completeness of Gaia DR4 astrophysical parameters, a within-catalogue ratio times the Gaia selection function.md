---
layout: "default"
title: "Completeness of Gaia DR4 astrophysical parameters, a within-catalogue ratio times the Gaia selection function"
---
# Completeness of Gaia DR4 astrophysical parameters, a within-catalogue ratio times the Gaia selection function

When doing population statistics with Gaia DR4 astrophysical parameters (such as planet occurrence rates, stellar mass functions or metallicity distributions), knowing how many stars in your sample received an Apsis parameter is not enough. A source can be missing an astrophysical parameter for two distinct reasons: either Gaia never included the source in the catalogue at all, or the source is in Gaia but failed the module's input or quality cuts (such as $G < 20$ for GSP-Phot, $G < 19$ for FLAME, or $\mathrm{S/N} \ge 5$ in RVS for GSP-Spec).

Section 16.1.5 of the DR4 documentation writes the total probability that a real sky object has published APs given background properties $I$ (such as sky position, magnitude and colour) as a product of two conditional probabilities:

$$P(\text{has APs}\,|\,I) = P(\text{has APs}\,|\,\text{in Gaia} \wedge I) \cdot P(\text{in Gaia}\,|\,I)$$

The two factors play different roles:

1. **$P(\text{has APs}\,\vert\,\text{in Gaia} \wedge I)$**: the within-catalogue completeness (or subsample selection function). You can measure this directly from the Gaia archive by taking the ratio of sources with valid APs (after your own quality cuts, such as `flags_gspspec` HQ or `flags_flame`) to all `gaia_source` entries in each bin of sky position, $G$ and colour.
2. **$P(\text{in Gaia}\,\vert\,I)$**: the overall Gaia catalogue selection function, which depends on the scanning law, crowding and on-board detection efficiency, and cannot be measured from Gaia alone without external deeper surveys.

Factorising the problem this way is essential: any custom quality cut you apply to Apsis flags modifies only the first factor, which you can re-compute empirically in minutes, and then multiply by the published Gaia selection function to obtain true sky completeness.

## Source
- doc p. 1069 (Section 16.1.5 completeness factorisation)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Gaia_DR4_MOC]]
