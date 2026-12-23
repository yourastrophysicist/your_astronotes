---
layout: "default"
title: "Chance alignment probability for wide binaries from a shifted comparison catalogue"
---
# Chance alignment probability for wide binaries from a shifted comparison catalogue

A wide binary search pairs stars with similar parallax and proper motion. At large separations, most such pairs are unrelated stars that happen to line up. To measure how many, build a fake catalogue in which real pairs cannot exist but chance pairs keep their statistics. Then compare the two pair densities.

Recipe used in DPACP-211, following Lépine & Bongiorno (2007) and El-Badry et al. (2021) (p. 15):
1. Shift every primary by a small angle in right ascension (DPACP-211 uses 1, 0.7 and 0.5 deg). The local source density hardly changes, but a true companion is no longer next to its primary.
2. Run the same pair selection on real and shifted catalogues.
3. Describe each pair by a vector $x$ of 7 quantities: angular separation, distance, parallax difference uncertainty, local sky density, tangential velocity, parallax difference over error, proper motion difference over error. Rescale each to an order-unity range.
4. Fit Gaussian KDEs to both sets and take
$$R(x) = N_\mathrm{chance}(x)/N_\mathrm{candidates}(x).$$
5. Average the shifted realisations (DPACP-211 divides the combined density by three) to cut noise.

$R(x)$ is a local contamination fraction. DPACP-211 calls $R < 0.1$ "high confidence". This leaves 426,179 of 2,115,396 GBMS binary candidates within 500 pc. Stricter limits, down to $10^{-10}$, give clean samples out to wide separations.

Limits:
- The shift keeps chance-pair statistics only if the density is smooth on the scale of the shift. Near clusters or the Galactic centre it is not.
- $R$ removes chance alignments but not unbound comoving pairs, such as moving group members or dissolved cluster pairs. A loose proper motion cut (DPACP-211 uses $\Delta\mu < 0.2\mu$, $\Delta\psi < 18^\circ$) lets those in, which inflates wide binary fractions.
- Unresolved inner pairs make triples look like binaries.

In DPACP-211 the separation cut $\theta\,[\mathrm{arcsec}] \le 100\,\varpi\,[\mathrm{mas}]$ is a fixed projected separation $s \le 10^5$ au (my step: $s = \theta \cdot 1000/\varpi$).

## Source
- DPACP-211, Sect. 6.1-6.3, pp. 14-16

## See Also
- [[DPACP-211_Bottom_of_the_Main_Sequence]]
- [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]]
- [[Gaia DR4 bottom of the main sequence catalogue gbms, M dwarfs and ultracool dwarfs for planet searches]]
