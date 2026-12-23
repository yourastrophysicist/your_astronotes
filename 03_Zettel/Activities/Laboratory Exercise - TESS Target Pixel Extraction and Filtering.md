---
layout: "default"
title: "Laboratory Exercise - TESS Target Pixel Extraction and Filtering"
---
# Laboratory Exercise — TESS Target Pixel Extraction and Filtering

Protocol for querying TESS Target Pixel Files from MAST, processing light curves, and flattening stellar variability.

## Protocol

### 1. MAST Query and Ingestion
```python
from astroquery.mast import Observations
from astropy.io import fits
import numpy as np

obs = Observations.query_criteria(target_name='HAT-P-44', obs_collection='TESS')
# Download TPF and LCF files
tpf_path = 'HATP44_sector023_tp.fits'
lcf_path = 'HATP44_sector023_lc.fits'
```

### 2. Quality Flag Cleaning
```python
with fits.open(lcf_path) as hdu:
    t = hdu[1].data['TIME']
    pdc_f = hdu[1].data['PDCSAP_FLUX']
    pdc_e = hdu[1].data['PDCSAP_FLUX_ERR']
    qual = hdu[1].data['QUALITY']

# Mask corrupted cadences (momentum dumps, attitude tweaks, stray light)
critical_flags = (1 << 0) | (1 << 2) | (1 << 3) | (1 << 4) | (1 << 5) | (1 << 7)
clean = (qual & critical_flags) == 0
clean &= ~np.isnan(pdc_f) & ~np.isnan(pdc_e)

time_clean = t[clean]
flux_clean = pdc_f[clean]
err_clean = pdc_e[clean]
```

### 3. Out-of-Transit Filtering with Transit Masking
```python
from astropy.stats import biweight_location

# Mask transits based on known ephemeris (T0, Period, Duration)
t0 = 2459688.443452 - 2457000.0 # convert to BTJD
period = 4.3012
dur = 0.15 # days

phase = ((time_clean - t0 + 0.5 * period) % period) - 0.5 * period
in_transit = np.abs(phase) < (dur / 2.0 + 0.03)

# Running biweight filter across 1.5-day window on out-of-transit cadences
window = 1.5 # days
trend = np.zeros_like(time_clean)

for i, ti in enumerate(time_clean):
    pts = (np.abs(time_clean - ti) < window / 2.0) & (~in_transit)
    if np.sum(pts) > 10:
        trend[i] = biweight_location(flux_clean[pts])
    else:
        trend[i] = np.median(flux_clean[~in_transit])

flat_flux = flux_clean / trend
flat_err = err_clean / trend
```

### 4. Course version (2026 notebook)
The code above is a generic sketch on the 2025 example (HAT-P-44). The 2026 notebook uses GJ 3470 b, sector 44 ($T_c = 2459500.53574$, $P = 3.3367$ d, $T_{14} = 1.858$ h) and `wotan`:

```python
from wotan import transit_mask, flatten
mask = transit_mask(time=time, period=Period, duration=Transit_duration*1.10, T0=Transit_time)
flat, trend = flatten(time, sap_flux, method='biweight', window_length=0.5,
                      break_tolerance=0.5, return_trend=True, mask=mask)
std_selection = (np.abs(phase_folded_time) < Transit_duration) & (~mask)
# compare np.std(flat[std_selection]) with np.median(sap_flux_error[std_selection]/trend[std_selection])
```

Our target is WASP-12 b, TESS sector 20 (see `05_Projects/Astrolab/TESS/`). Check: [[Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test]].

## Related Notes
- [[Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test]]
- [[TESS Target Pixel Files and Custom Aperture Masks]]
- [[TESS SAP vs PDCSAP Flux and Cotrending Basis Vectors]]
- [[Running Median and Biweight Light Curve Filters]]



## Vault Connections

- **Prof source**: lecture01_TESS_target_pixel_files.pdf, lecture02_TESS_lightcurve_file.pdf, and lecture03_TESS_filtering.pdf (2025); 2026 versions lecture01_TESS_target_pixel_files.pdf and lecture03_TESS_lightcurve_filtering.pdf

## Linked References

- [[Astrophysics_Laboratory_2_MOC]]


