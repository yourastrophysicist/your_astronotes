---
title: "Third light in a transit, CROWDSAP and the M-dwarf pair of WASP-12"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - photometry
  - dilution
  - tess
  - wasp-12
---

# Third light in a transit, CROWDSAP and the M-dwarf pair of WASP-12

> *Light from another star inside the aperture does not transit. It fills in the dip and makes the planet look smaller.*

---

## Equation
With target flux $F_\star$ and constant extra flux $F_c$, the measured depth is

$$\delta_{\rm obs} = \frac{\delta\,F_\star}{F_\star+F_c} = \frac{\delta}{1+f}, \qquad f = \frac{F_c}{F_\star}, \qquad k_{\rm true} = k_{\rm obs}\sqrt{1+f}.$$

The effect on $k$ is half the effect on the depth.

## Two different contaminants
**Field stars in the TESS pixels** (21 arcsec per pixel). The keyword `CROWDSAP` is the fraction of the aperture flux that belongs to the target, 0.9898 for WASP-12 in Sector 20. The correction is

$$F_{\rm corr} = \frac{F - (1-C)\,\mathrm{median}(F)}{C\,\mathrm{median}(F)}, \qquad k \to k/\sqrt{0.9898} = 1.005\,k .$$

In the joint fit $k$ rises from 0.11826 to $0.11883^{+0.00055}_{-0.00060}$. PDCSAP already contains this correction, SAP does not.

**The M-dwarf pair** at 1 arcsec, physically bound to WASP-12 (Bergfors et al. 2013, Bechter et al. 2014), $\Delta i' = 4.03$ mag. It contributes $10^{-0.4\times4.03} = 2.4\%$ of the light of the primary. No aperture excludes it, either in our 1.04 arcsec pixels or in TESS. Collins et al. (2017) estimate that $k$ is too low by about 1.2%.

## Choice in the report
We quote the uncorrected $k$ and list both effects as limits. Collins et al. do not correct for the pair either, so the comparison with them is like with like. The true ratio is about 1% larger than our number.

## Trap
CROWDSAP comes from a star catalogue. It does not include a companion at 1 arcsec unless the catalogue lists it separately, so the two corrections are independent.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Collins_2017_Transit_Timing_WASP-12b_Qatar-1b]]
- [[Background eclipsing binary dilution, pixel scale and the magnitude contrast equation]]
- [[TESS SAP vs PDCSAP Flux and Cotrending Basis Vectors]]
- [[Transit Depth and Ingress-Egress Timescales]]
- [[Own biweight detrending of TESS SAP flux against PDCSAP, the window and the effect on the depth]]
