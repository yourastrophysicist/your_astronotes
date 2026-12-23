---
title: "Saving calibrated frames with pickle, the name built from the original, and no header inside"
type: zettel
created: 2026-11-02
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - python
  - pickle
---

# Saving calibrated frames with pickle, the name built from the original, and no header inside

> *A pickle stores the array and nothing else, so the original FITS stays the source of every header value.*

---

## The pattern
```python
new_name = 'correct/' + science_name[:-5] + '_corr.p'
pickle.dump(science_corrected, open(new_name, 'wb'))
science_corrected = pickle.load(open(new_name, 'rb'))
```
`[:-5]` removes `.fits`. The mode is binary, `wb` to write and `rb` to read.

## The files of the three course notebooks
| notebook | file | content |
| :--- | :--- | :--- |
| bias | `median_bias.p` | master bias, e |
| | `median_bias_error.p` | per-pixel error map, `np.std(stack, axis=0)/np.sqrt(n)` |
| | `median_bias_error_value.p` | its median, one number |
| | `stack_bias.p` | the 30 frames |
| flat | `median_normalized_flat.p`, `median_normalized_flat_errors.p` | master flat and its error |
| | `flat_normalized_stack.p`, `flat_normalization_factors.p`, `flat_stack.p` | intermediate products |
| science | `correct/<name>_corr.p`, `correct/<name>_corr_errors.p` | each calibrated frame and its error |

Pickle stores arrays, objects and dictionaries. For TESS light curves, storing `time`, `sap_flux`, `sap_flux_error`, `pdcsap_flux` and `pdcsap_flux_error` (or multiple flattened versions) in a Python dictionary lets heterogeneous arrays, scalars and text keys live in a single `.p` file without defining custom FITS extensions. Source lecture01, p. 16, lecture02, pp. 10 to 13, lecture03, pp. 4 to 5, lecture02_TESS_lightcurve_file, pp. 9 to 10.

## What to remember
- No header is saved. Read exposure time, Julian Date and airmass from the original FITS.
- Test on a small subset of frames before running the whole night.
- Wrongly named output can go with an `rm` wildcard, after checking that the pattern cannot match the FITS files or the calibration pickles.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-02 Astrophysics Laboratory 2, Prof. Malavolta and 2026-11-25 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture03_science_analysis.pdf, p. 4 and lecture01_bias_analysis.pdf, p. 17
- [[Observation metadata from a FITS header, time scale, site, target, and keywords missing in old data]]
- [[A list file of the frames, ls star fits into bias list, and commenting out bad frames instead of deleting them]]
