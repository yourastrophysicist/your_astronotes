---
layout: "default"
title: "Malavolta 09 - TESS Light Curve Processing and Systematic Correction"
---
# Malavolta 09 — TESS Light Curve Processing and Systematic Correction


*Astrophysics Laboratory 2, Prof. Luca Malavolta*  
*Index: [[Astrophysics_Laboratory_2_MOC]]*

> **Source check (2026-10-27).** Course material: lecture02_TESS_lightcurve_file.pdf (reading SAP and PDCSAP from the LC file, the QUALITY column, the conservative and selective selections, the GJ 3470 sectors 44, 45 and 46). The quality-flag section was rewritten on this date to match the lecture. The CBV fit formula and the "penalized maximum likelihood" remark are background on PDC (Smith et al. 2012; Stumpe et al. 2012), not from the lecture, which says only that the CBVs come from a PCA.

---

## TESS Light Curve Files (LCFs)


The Science Processing Operations Center (SPOC; Jenkins et al. 2016) pipeline generates standardized Light Curve Files (LCFs) from the Target Pixel Files.

An LCF contains two primary photometric flux columns:
1. **Simple Aperture Photometry (`SAP_FLUX`)**:
	- Direct sum of calibrated pixel intensities within the optimal aperture mask, with local background subtracted.
	- Contains all physical stellar signals alongside raw instrumental systematics (spacecraft pointing jitter, thermal breathing, momentum dumps, scattered light from Earth and Moon).
2. **Pre-search Data Conditioning SAP (`PDCSAP_FLUX`)**:
	- Systematic error correction algorithm that removes instrumental signatures while preserving astrophysical transit and occultation signals.
	- Uses Cotrending Basis Vectors (CBVs).

---

## Cotrending Basis Vectors (CBVs)


Instrumental trends in space telescopes are strongly correlated across adjacent stars located on the same CCD detector. The SPOC pipeline extracts orthogonal trend components across hundreds of quiet reference stars using Principal Component Analysis (the lecture's wording):

$$\text{CBV}_k(t), \quad k = 1, \dots, K$$

The corrected stellar flux is modeled as:

$$F_{\text{PDC}}(t) = F_{\text{SAP}}(t) - \sum_{k=1}^K a_k \, \text{CBV}_k(t)$$

where the coefficients $a_k$ are determined via penalized maximum likelihood to prevent over-fitting astrophysical stellar variability.

---

## Spacecraft Quality Bitmask Flags


Every cadence has an associated integer bitmask (`QUALITY`) recording spacecraft and instrument status. Corrupted cadences must be filtered out prior to analysis.

The lecture (lecture02_TESS_lightcurve_file.pdf) gives two options.

1. **Conservative** (recommended for the lab, since there are many sectors and transits): drop every cadence with any flag set,
   `conservative_selection = ~(quality_bitmask > 0) & finite_selection`.
2. **Selective**: drop only cadences with chosen flags. Following the MAST Cadence Quality Flags page, the lecture checks flags 1, 2, 3, 4, 5, 6, 8, 10, 13 and 15 (counting from 1). That is the reference bitmask $\sum 2^{v-1} = 21183$, binary `101001010111111`:

```python
flags_to_be_checked = np.array([1, 2, 3, 4, 5, 6, 8, 10, 13, 15])
reference_bitmask_in_decimal_system = np.sum(2**(flags_to_be_checked - 1))   # 21183
selective_selection = ~(np.bitwise_and(quality_bitmask, reference_bitmask_in_decimal_system) > 0) & finite_selection
```

For orientation, the first flags are attitude tweak (1), safe mode (2), coarse point (3), Earth point (4), Argabrightening (5), reaction wheel desaturation (6), manual exclude (8) and impulsive outlier (10). See the MAST page for the full list. An earlier version of this note had these meanings shifted by one bit.

---
## Multi-Sector Analysis and Normalization


When a star is observed across multiple TESS sectors (e.g., GJ 3470 observed in Sectors 44, 45, 46):
1. Each sector must be processed independently because changes in spacecraft roll angle and aperture mask produce distinct baseline flux levels.
2. Each sector flux is normalized by its robust out-of-transit median:

   $$F_{\text{norm, sector}}(t) = \frac{F_{\text{PDC}}(t)}{\text{median}(F_{\text{PDC, out}})}$$

3. Sectors are stitched into a continuous multi-year time-series for joint planetary transit modeling.

---

## Related Notes


- [[TESS SAP vs PDCSAP Flux and Cotrending Basis Vectors]]
- [[Malavolta 08 - TESS Mission Architecture and Target Pixel Files]]
- [[Malavolta 10 - Light Curve Filtering and Detrending Techniques]]

## Laboratory Visuals & TESS Light Curve Processing


![lab2 lightcurve p02](../../../assets/images/lab2_lightcurve_p02.png)
*Transit geometry. Duration $T$, depth $\delta$, ingress and egress $\tau$, impact parameter $b$, and how a long exposure time smears the light curve (Kipping 2010). Source: Light curve modelling.pdf, p. 2.*

## Linked References


- [[TESS SAP vs PDCSAP Flux and Cotrending Basis Vectors]]
- [[Astrophysics_Laboratory_2_MOC]]
