---
title: "Testing a reduction on a subset of frames, and warnings against errors"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - python
  - workflow
---

# Testing a reduction on a subset of frames, and warnings against errors

> *Run the pipeline on ten frames first. Read every warning, decide if it matters, and only then run the night.*

---

## A subset
```python
science_list = np.genfromtxt('./group00_GJ3470_20220328/science/science.list', dtype=str)   # 1996 frames
science_test_list = science_list[1100:1110]
print(len(science_test_list))   # must be > 0
```
- Reducing and saving all frames at once can take more disk space than the machine has.
- Check that the slice lies inside the list. A slice beyond the end does not raise an error, it silently returns an empty array.
- Before starting, write `science.list` and make the output folder `correct` (`mkdir correct`) in the folder where Jupyter was launched.

## Warning or error
| | what happens | what to do |
| :--- | :--- | :--- |
| warning | something did not work as it should, the code keeps running | find the source and decide if it is relevant |
| error | something serious went wrong, the code stops | fix it |

In the science reduction, `RuntimeWarning: divide by zero` and `invalid value` come from zero values in the overscan of the flat. They can be ignored. For thousands of frames they can be silenced, temporarily with the `warnings` module (`warnings.catch_warnings()`) or entirely, as in the Python documentation.

## Installing a package from inside the notebook
```python
import sys
!{sys.executable} -m pip install jplephem
```
`sys.executable` is the Python of the running kernel, so the package goes into the right environment.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture03_science_analysis.pdf, pp. 1 to 4 (Prof. Malavolta)
- [[Malavolta 03 - Science Frame Correction and Error Propagation]]
- [[Saving calibrated frames with pickle, the name built from the original, and no header inside]]
- [[A list file of the frames, ls star fits into bias list, and commenting out bad frames instead of deleting them]]
- [[Overscan strips, trimming the frames against excluding the edge columns from statistics]]
- [[Jupyter sees only the folder it is launched from, and the matplotlib backends]]