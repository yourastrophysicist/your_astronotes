---
title: "argparse command line interface of daneel, flags, store_true and required input"
type: zettel
created: 2026-10-16
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - python
  - argparse
  - cli
---

# argparse command line interface of daneel, flags, store_true and required input

> *`argparse` turns what you type after `daneel` into variables, and the flags decide which branch of the code runs.*

## The course code

As read from `src/daneel/__main__.py` on 2026-10-16:

```python
parser = argparse.ArgumentParser(description="Model and analyse exoplanet transits.")
parser.add_argument("-i", "--input", dest="input_file", type=str, required=True)

actions = parser.add_mutually_exclusive_group(required=True)
actions.add_argument("-t", "--transit", action="store_true")
actions.add_argument("-d", "--detect", action="store_true")
actions.add_argument("-a", "--atmosphere", action="store_true")
parser.add_argument("-o", "--output", default="lc.png")

args = parser.parse_args()
input_pars = Parameters(args.input_file).params
if args.transit:
    TransitModel(input_pars["transit"]).plot_light_curve(args.output)
```

## What each piece does

| piece | meaning |
| :--- | :--- |
| `"-t", "--transit"` | short and long name of the same flag |
| `action="store_true"` | a switch, `args.transit` is `True` if typed, `False` if not, it takes no value |
| `required=True` | `daneel -t` without `-i` stops with an error |
| `dest="input_file"` | the attribute name, `args.input_file` |
| mutually exclusive group | exactly one of `-t`, `-d`, `-a` |
| `default="lc.png"` | used when `-o` is not given |
| `-h` | added automatically, prints the help texts |

## Calls

```bash
daneel -i params.yaml -t                 # light curve to lc.png
daneel -i params.yaml -t -o wasp12b.png  # to another file
daneel -t                                # error, -i is required
daneel -i params.yaml -t -d              # error, only one action
```

`-d` and `-a` exist but are not implemented yet in the course code.

---

## Wikipedia definitions

- **Command-line interface**. A way of using a program by typing lines of text, a command followed by options and arguments. ([Wikipedia](https://en.wikipedia.org/wiki/Command-line_interface))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-16 Computational Astrophysics, Lecture 05
- **Prof source**: POD_CA25_Laboratory_PyModule.pdf, slide 14
- [[pyproject.toml with hatchling, dependencies and the project.scripts entry point]]
- [[Reading a YAML input file into a Python dictionary]]
