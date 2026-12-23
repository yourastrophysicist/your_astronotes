---
title: "Positional and keyword arguments in Python functions, defaults and order"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - python
  - functions
---

# Positional and keyword arguments in Python functions, defaults and order

> *Without an equal sign the order of the definition decides, with an equal sign the name decides.*

## The demo from the lab

```python
import numpy as np

def rand_var(n, x0=0.0, std=1.0):
    """Draw n values from a Gaussian centred on x0 with standard deviation std."""
    return np.random.normal(loc=x0, scale=std, size=n)
```

`np.random.normal` itself has the defaults `loc = 0` (the centre) and `scale = 1` (the standard deviation), so with no arguments it samples the standard normal $\mathcal{N}(0, 1)$.

## The rules

| call | `n` | `x0` | `std` | result |
| :--- | :--- | :--- | :--- | :--- |
| `rand_var(1000)` | 1000 | 0 | 1 | $\mathcal{N}(0,1)$ |
| `rand_var(1000, 5, 2)` | 1000 | 5 | 2 | by position, $\mathcal{N}(5,2^2)$ |
| `rand_var(1000, std=2)` | 1000 | 0 | 2 | `x0` keeps its default |
| `rand_var(std=2, n=1000)` | 1000 | 0 | 2 | keywords in any order |
| `rand_var(std=2, 1000)` | | | | `SyntaxError`, positional after keyword |

- Positional arguments are matched left to right with the definition.
- Keyword arguments are matched by name and can be skipped if they have a default.
- A positional argument cannot follow a keyword argument in a call.

## Why it matters

The keyword form documents itself. `normal(loc=x0, scale=std)` cannot be misread, `normal(x0, std)` can.

---

## Wikipedia definitions

- **Named parameter**. A language feature where each argument of a function call is identified by the name of the parameter, so the order of the arguments no longer matters. ([Wikipedia](https://en.wikipedia.org/wiki/Named_parameter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slides 2 to 5
- [[Python modules, packages and the import statement]]
- [[Comments and docstrings as the source of Sphinx documentation]]
