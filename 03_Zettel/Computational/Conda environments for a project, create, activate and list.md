---
title: "Conda environments for a project, create, activate and list"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - python
  - conda
  - reproducibility
---

# Conda environments for a project, create, activate and list

> *One project, one environment, so that every library version is known and the setup can move to another machine.*

## Commands

```bash
conda create -n comp_astro python=3.10 scipy pandas matplotlib   # -n = --name
conda activate comp_astro       # the prompt now starts with (comp_astro)
conda deactivate                # back to (base)
conda list                      # each package with version, build and channel
conda env list                  # all environments on this machine
```

## What the course asks

- For the exoplanet edition Zingales recommends **Python 3.10**, which he calls stable with batman. Newer Pythons work with more effort (mine is 3.12 with batman built from source, Assignment 1 task E).
- Assignment 1 task E saves the output of `conda list` in the repository.
- The prompt shows the active environment in brackets. `(base)` is the default one of the Anaconda install, and his Docker container opens on it.

## Anaconda or Miniconda

| | Anaconda | Miniconda |
| :--- | :--- | :--- |
| size | large, many libraries already in | minimal, only conda and Python |
| when | enough disk, fewer missing packages | small disk, install what you need |

## Why it matters

The commit hash fixes the code, `conda list` fixes the environment and the input file fixes the parameters. All three are needed to reproduce a figure.

---

## Wikipedia definitions

- **Conda**. An open-source, cross-platform package and environment manager that installs packages and their dependencies and keeps separate environments side by side. ([Wikipedia](https://en.wikipedia.org/wiki/Conda_(package_manager)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slides 18 to 19
- [[pip install and the editable install, site-packages and which python]]
- [[Using scientific code responsibly - documentation, versions and notebook state]]
- [[Linux containers and Docker architecture in astrophysics]]
