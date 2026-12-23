---
title: "Python modules, packages and the import statement"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - python
  - modules
  - packages
---

# Python modules, packages and the import statement

> *A module is one file that does one job, a package is a folder of modules, and `import` decides which names you can call.*

## Definitions

- **module**. One file with the `.py` extension.
- **package**. A folder of modules that Python can import as one name, for example `daneel` inside `src/` in the course repository.
- The point of the split is maintenance. A solid module stays untouched, and an update goes into one module without touching the rest.

## Forms of import

```python
import numpy                         # call as numpy.arange(...)
import numpy as np                   # renamed, call as np.arange(...)
from pandas import Series, DataFrame # only these objects, called by their own names
```

| form | what you write later | when to use it |
| :--- | :--- | :--- |
| `import numpy` | `numpy.mean(x)` | short library names |
| `import pandas as pd` | `pd.read_csv(...)` | the usual alias of a big library |
| `from pandas import DataFrame` | `DataFrame(...)` | a few objects used often |

## Rules that follow

- The alias is a convention (`np`, `pd`, `plt`), not a rule, but everyone reads code written with it.
- `from x import *` hides where a name comes from. Avoid it in a package.
- In Python everything is an object, so an imported module is itself an object with attributes.

---

## Wikipedia definitions

- **Modular programming**. A design technique that splits a program into independent, interchangeable modules, each holding what one aspect of the functionality needs. ([Wikipedia](https://en.wikipedia.org/wiki/Modular_programming))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slides 4 to 10
- [[Modular Python packaging and scientific software architecture]]
- [[pyproject.toml with hatchling, dependencies and the project.scripts entry point]]
- [[Positional and keyword arguments in Python functions, defaults and order]]
