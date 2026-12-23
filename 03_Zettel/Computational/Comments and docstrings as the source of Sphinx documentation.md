---
title: "Comments and docstrings as the source of Sphinx documentation"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - python
  - documentation
  - sphinx
---

# Comments and docstrings as the source of Sphinx documentation

> *Write what every function does, for the team and for yourself in two months, and the documentation builds itself from it.*

## Two kinds of comment

```python
def rand_var(n, x0=0.0, std=1.0):
    """Draw n values from a Gaussian distribution.

    Parameters
    ----------
    n : int
        Number of values.
    x0 : float
        Centre of the Gaussian.
    std : float
        Standard deviation.
    """
    # loc and scale are the numpy names for x0 and std
    return np.random.normal(loc=x0, scale=std, size=n)
```

| | syntax | read by |
| :--- | :--- | :--- |
| docstring | triple quotes, first thing in a function, class or module | `help()`, the editor, Sphinx |
| comment | `#` to the end of the line | only people |

## From docstrings to a web page

1. Follow one standard docstring layout (the example above is the NumPy style).
2. **Sphinx** walks the package, reads the structure and the docstrings, and writes the documentation into `docs/`.
3. GitHub Pages serves it as a live site.

The course `pyproject.toml` lists the tools under the optional set `docs` (`sphinx`, `sphinx-rtd-theme`, `myst-parser`).

## For the exam

Documentation is **not scored**, but undocumented code is hard to defend in an oral where any line can be asked about.

---

## Wikipedia definitions

- **Docstring**. A string literal in the source code that documents a specific part of the code and, unlike a comment, is kept at run time. ([Wikipedia](https://en.wikipedia.org/wiki/Docstring))
- **Sphinx**. A documentation generator written in Python that builds HTML and other formats from reStructuredText or Markdown sources and from docstrings. ([Wikipedia](https://en.wikipedia.org/wiki/Sphinx_(documentation_generator)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slides 15 to 17
- [[README, documentation and what stays out of a scientific repository]]
- [[Positional and keyword arguments in Python functions, defaults and order]]
