---
title: "Reading a YAML input file into a Python dictionary"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - python
  - yaml
  - input-files
---

# Reading a YAML input file into a Python dictionary

> *The physics goes in a text file, the code reads it as a dictionary, so changing planet never means changing Python.*

## The idea

`daneel` reads its parameters from a YAML file through a class `Parameters`. The YAML library turns the file into nested Python dictionaries, one per section, for example `transit` and `classifier`.

## Example

```yaml
transit:
  per: 1.091419179     # orbital period [d]
  rp: 0.1178           # Rp / R_star
  a: 3.040             # a / R_star
  inc: 83.40           # inclination [deg]
  u: [0.272, 0.257]    # quadratic limb darkening
```

```python
import yaml

with open("params.yaml") as f:
    pars = yaml.safe_load(f)      # a dict

pars["transit"]["per"]            # 1.091419179, a float
```

(WASP-12 b values from my Assignment 1, task F)

## Rules

- Indentation sets the nesting, as in Python. Tabs are not allowed.
- `key: value` gives a dictionary entry, `[a, b]` or lines starting with `-` give a list.
- Numbers, `true`/`false` and strings are converted to Python types on reading.
- Use `yaml.safe_load`, not `yaml.load` without a loader, so the file cannot build arbitrary Python objects.
- How the dictionary is used depends on the application. In `daneel`, `__main__.py` hands `pars["transit"]` to the transit code.

---

## Wikipedia definitions

- **YAML**. A human-readable data serialisation language, often used for configuration files, in which indentation shows the structure. ([Wikipedia](https://en.wikipedia.org/wiki/YAML))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slide 14
- [[argparse command line interface of daneel, flags, store_true and required input]]
- [[Transit Modeling with batman]]
