---
title: "pyproject.toml with hatchling, dependencies and the project.scripts entry point"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - python
  - packaging
  - pyproject
---

# pyproject.toml with hatchling, dependencies and the project.scripts entry point

> *`pyproject.toml` is what turns a folder of code into something `pip` can install and the terminal can call by name.*

## The course file, by section

As read from `tiziano1590/comp_astro_26` on 2026-10-16:

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "daneel"
version = "0.1.0"
authors = [{ name = "Tiziano Zingales", email = "" }]
requires-python = ">=3.10"
dependencies = ["PyYAML>=6.0", "batman-package>=2.4", "numpy>=1.24", "..."]

[project.scripts]
daneel = "daneel.__main__:main"
```

| section | what it says |
| :--- | :--- |
| `[build-system]` | which tool builds the package, here hatchling (from the Hatch project), setuptools is the older choice |
| `[project]` | name, version, authors (the working group), description, Python version, dependencies |
| `[project.optional-dependencies]` | extra sets, here `dev` (pytest, ruff) and `docs` (Sphinx) |
| `[project.scripts]` | the command line name and the function it runs |
| `[project.urls]` | home page and issues, change them to your fork |

## Reading the entry point

`daneel = "daneel.__main__:main"` means: package `daneel` (the folder `src/daneel`), module `__main__` (the file `__main__.py`), function `main`. Typing `daneel` in the terminal calls `main()`.

## Strict or loose versions

- Zingales advises being strict, because the newest version of a library is often untested with your code.
- `numpy>=1.24` is a lower bound and accepts any newer version. `numpy==1.26.4` is an exact pin.
- The course file uses lower bounds. An exact record of what you ran is `conda list`, see [[Conda environments for a project, create, activate and list]].

---

## Wikipedia definitions

- **TOML**. A configuration file format meant to be easy to read because of its plain semantics, with keys, values and tables in square brackets. ([Wikipedia](https://en.wikipedia.org/wiki/TOML))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slides 11 to 14
- [[Modular Python packaging and scientific software architecture]]
- [[pip install and the editable install, site-packages and which python]]
- [[argparse command line interface of daneel, flags, store_true and required input]]
