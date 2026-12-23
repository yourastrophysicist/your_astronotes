---
title: "Overscan strips, trimming the frames against excluding the edge columns from statistics"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - CCD
  - overscan
  - numpy
---

# Overscan strips, trimming the frames against excluding the edge columns from statistics

> *The overscan holds no science but ruins every automatic colour scale and every full-frame statistic. Keep it in the file and leave it out of the numbers.*

---

## What the flat shows
- Plotted with the automatic colour bar, the first flat shows two strips at the sides with far fewer counts. The column profile `np.average(flat, axis=0)` drops at both ends.
- These columns are the **overscan**, a part of the sensor covered so that it never receives light. It acts as a local bias.
- It can follow small frame-to-frame changes of the bias, or replace the bias when no bias frames exist. It can replace the master bias **only if the bias does not vary along the horizontal axis**. Otherwise the master bias is better.

## Two ways to deal with it
| | method | cost |
| :--- | :--- | :--- |
| 1 | trim the outer columns and save new frames | software must carry the header over, the same cut must be applied to every new frame, extra disk space |
| 2 | exclude the columns when computing statistics and limits | only some care in every call |

The course uses method 2,
```python
vmin = np.amin(flat00_data[:, 12:-12])
vmax = np.amax(flat00_data[:, 12:-12])
im = ax.imshow(flat00_data, origin='lower', vmin=vmin, vmax=vmax)
ax_profile.set_ylim(vmin, vmax)
```
`[:, 12:-12]` keeps all rows and drops 12 columns on each side. On the notebook flat this gives 54 888 to 61 592 e. The science frames use 15 columns, `[:, 15:-15]`.

## Side effects later
- Zero or negative values in the overscan give `RuntimeWarning` in `np.sqrt` and divide by zero when dividing by the flat. They can be ignored because no star sits there.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture02_flat_analysis.pdf, pp. 3 to 5 (Prof. Malavolta)
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]]
- [[A gradient in the bias frame, and why a constant overscan level cannot replace the master bias]]
- [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]]
- [[Testing a reduction on a subset of frames, and warnings against errors]]
- **Verify**: how many overscan columns our WASP-12 frames have. The 12 and 15 are for the GJ 3470 frames of the notebook (521 by 64).