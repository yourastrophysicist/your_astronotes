---
title: "Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate"
type: zettel
created: 2026-10-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - numpy
  - astropy
  - bias
---

# Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate

> *Put all frames in one array of shape (frames, rows, columns), then every per-pixel statistic is one numpy call along axis 0.*

---

## The code of the lecture
```python
n_images = len(bias_list)
n_rows, n_cols = bias00_data.shape            # numpy gives rows first
stack = np.empty([n_images, n_rows, n_cols])  # allocated, not filled

for i_bias, bias_name in enumerate(bias_list):
    bias_temp = fits.open(path + bias_name)
    stack[i_bias, :, :] = bias_temp[0].data * bias00_gain   # to electrons
    bias_temp.close()                                        # free the memory

median_bias = np.median(stack, axis=0)         # one value per pixel
```

## Points
- `np.empty` creates the array without setting the values, it holds whatever was in memory until filled.
- `enumerate` returns the index and the element together, `(0, name0), (1, name1), ...`. If unsure of the order, print both in a test loop.
- Multiply by the gain while filling, so the stack is in electrons. The gain is a property of the CCD and is the same for all frames of the night.
- `.close()` releases the memory of each file. With thousands of science frames this matters.
- `axis=0` is the frame axis. Without it `np.median` returns one number for the whole stack. Check the result with `.shape`.
- `uint16` data become `float64` when multiplied by the gain, so later subtractions do not wrap around.

## Our frames
`stack.shape = (30, 225, 534)` for the WASP-12 bias of our group.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-21 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, pp. 10 to 11
- [[A list file of the frames, ls star fits into bias list, and commenting out bad frames instead of deleting them]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[FITS axis order against numpy shape, NAXIS1 counts the columns]]
- [[Numpy arrays vs Python lists]]
- **Verify**: variable names as heard in the recording. The float conversion remark is not from the lecture.
