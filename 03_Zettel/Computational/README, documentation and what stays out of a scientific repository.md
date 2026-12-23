---
title: "README, documentation and what stays out of a scientific repository"
type: zettel
created: 2026-10-09
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - git
  - documentation
  - readme
  - github-pages
---

# README, documentation and what stays out of a scientific repository

> *A repository is read by people before it is run by machines, so it needs a front page, a manual, and a clear line between code and everything that must not be published.*

## README

- The README is the front page of the repository on GitHub. It can be written in Markdown (`.md`) or in reStructuredText (`.rst`).
- It should say what the code does, how to install it and how to run it.
- The course repository gives the install steps there.

```bash
git clone <url>
cd <repository>
pip install .        # user
pip install -e .     # developer, editable install, changes are active at once
daneel ...           # the package then offers a command line interface that takes an input file
```

## Documentation

- Without documentation a user has to read the source code to learn what a function does.
- A documentation generator collects docstrings, module structure and class lists into one consistent site.
- **GitHub Pages** serves that site for free. In Settings, under Pages, you choose the branch and folder that hold it.
- For the course it is optional, but it is the cheapest way to make a package usable by others.

## What stays out

- **Secrets.** Passwords, tokens, email addresses and private notes. A public repository is public in every commit of its history, and deleting the file later does not remove it.
- **Data sets.** Large files do not belong in Git. Keep them in the shared volume and list them in `.gitignore`.
- **Generated files.** Caches, checkpoints and outputs can be rebuilt from the code.

```text
# .gitignore
__pycache__/
.ipynb_checkpoints/
*.fits
*.h5
output/
```

## Releases

A tagged release marks a stable version (and a beta if needed), which is the version to cite in a report or a paper.

---

## Wikipedia definitions

- **README**. A file that contains information about the other files in a directory or archive of software, usually the first thing a user reads. ([Wikipedia](https://en.wikipedia.org/wiki/README))
- **Software documentation**. Written text or illustration that accompanies software or is embedded in the source code, explaining how it operates or how to use it. ([Wikipedia](https://en.wikipedia.org/wiki/Software%20documentation))
- **Markdown**. A lightweight markup language for creating formatted text with a plain-text editor. ([Wikipedia](https://en.wikipedia.org/wiki/Markdown))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-09 Computational Astrophysics, Lecture 03
- **Prof source**: POD_CA25_Laboratory_Git.pdf, slides 79 to 80 and POD_CA25_Laboratory_PyModule.pdf, slides 15 to 17
- [[Git three layers, working directory, staging area and repository]]
- [[Fork, clone and remotes on GitHub, origin and upstream]]
- [[Modular Python packaging and scientific software architecture]]
- [[Using scientific code responsibly - documentation, versions and notebook state]]
- **Verify**: the exact options of the daneel command were not audible, read them in the README of the course repository.
