---
title: "A list file of the frames, ls star fits into bias list, and commenting out bad frames instead of deleting them"
type: zettel
created: 2026-10-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - bash
  - numpy
  - reproducibility
---

# A list file of the frames, ls star fits into bias list, and commenting out bad frames instead of deleting them

> *Keep the data folder untouched and choose the frames in a text list. A bad frame gets a `#`, not a delete.*

---

## Making the list
```bash
cd group00_.../bias      # the bias folder of the group data
ls *.fits > bias.list    # > writes the output of ls into a file
```

## Reading it in Python
```python
bias_list = np.genfromtxt(path + 'bias.list', dtype=str)
fits.open(path + bias_list[0])     # path and name are joined with +
```
- Without `dtype=str`, `genfromtxt` tries to read numbers.
- `genfromtxt` skips lines starting with `#` (its default `comments='#'`).
- *File not found* means either the list was not created, or the path string has a typo or a space.

## Why not delete
- Some frames are bad, sky too bright at the start, pointing not yet settled, clouds.
- Deleting them loses the data, and later nobody remembers how many were removed, or when, or why.
- Commenting them out leaves the files in the folder. The selection is written in one place, can be read by anybody, and can be undone by removing the `#`.
- The number of frames used is then `len(bias_list)`, not 30 by hand.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-21 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, pp. 4 to 5
- [[Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate]]
- [[Using scientific code responsibly - documentation, versions and notebook state]]
- [[Lesson 01 - Linux Environment and Scientific Python Setup]]
- **Verify**: the default `comments='#'` of `np.genfromtxt` is from the numpy documentation, not said in class.
