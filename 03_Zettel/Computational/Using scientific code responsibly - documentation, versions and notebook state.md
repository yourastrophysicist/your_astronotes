---
title: "Using scientific code responsibly - documentation, versions and notebook state"
type: zettel
created: 2026-09-29
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational
  - python
  - reproducibility
  - lab
---

# Using Scientific Code Responsibly: Documentation, Versions and Notebook State

> *A library call is a convenience, not an explanation. In a lab report or oral exam you must be able to state what the quantity is, which assumptions the function makes, and which exact version produced the number.*

---

## Principle: Code Does Not Replace Knowledge

Order of work stressed in Astrophysics Laboratory 2:

1. Know **what you want to compute** (definition and formula).
2. Check that the **code does exactly that** (read the documentation).
3. Only then **use** it, to save time.

Example: for the standard deviation, state the estimator and the degrees of freedom,

$$\sigma_{\text{pop}} = \sqrt{\frac{1}{N}\sum_i (x_i-\bar{x})^2}, \qquad s = \sqrt{\frac{1}{N-1}\sum_i (x_i-\bar{x})^2},$$

which correspond to `np.std(x)` (`ddof=0`) and `np.std(x, ddof=1)`. The same applies to percentiles, the median and weighted averages.

## Version Discipline

- Install the **course environment file** so every package version matches (the lecturer pinned NumPy to the 1.26 series).
- A different major version can change function behaviour or defaults.
- Read the documentation page of the **same version** you run, not the latest one.

## Notebook Hidden State

A Jupyter kernel keeps all variables in memory. Running cells **out of order**, especially going backwards, can overwrite a variable and silently change results. Before trusting a result, **restart the kernel and run all cells from the top**.

## Reading Errors and Asking for Help

- Python tracebacks show the whole call chain, and the root cause is often **not** in the last line.
- Try to fix typos yourself first, and when asking someone for help, send the **complete traceback**.

## Sources and Provenance

- Prefer the **published version** of a paper over the arXiv preprint, since corrections from refereeing may be missing in the latter.
- When stellar parameters come from several papers, understand **how each was derived** before choosing one.

## Related Practices

- Keep a synchronised working copy between laptop and lab machine with incremental transfer (for example `rsync`), so only the differences are copied.
- Keep a **Python script that reproduces every number in the report**, since it is compared with the report at the exam.

---

## Vault Connections

- **Parent MOCs**: [[Astrophysics_Laboratory_2_MOC]], [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-09-29 Astrophysics Laboratory 2, Lecture 00
- **Prof source**: Lesson 01 - Linux and Python Introduction.pdf and lecture01_bias_analysis.pdf
- **Related**: [[Python Class Architecture for Astronomical Pipelines]], [[Modular Python packaging and scientific software architecture]], [[Distributed version control DAG and GitLab workflows]]
