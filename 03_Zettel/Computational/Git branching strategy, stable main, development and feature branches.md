---
title: "Git branching strategy, stable main, development and feature branches"
type: zettel
created: 2026-10-09
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - git
  - branches
  - merge
  - teamwork
---

# Git branching strategy, stable main, development and feature branches

> *Keep in main only code that works, and do every experiment on a branch that can be merged when it is ready or thrown away when it is not.*

## What a branch is

A branch is a **movable pointer** to a commit. Creating one copies nothing, it only gives a name to a line of development. The default branch is `main` (older repositories say `master`).

```bash
git branch             # local branches
git branch -a          # local and remote branches
git branch kepler      # create
git checkout kepler    # move to it, or git switch kepler
```

## The strategy from the lecture

```text
main      o-----------------------o      clean, stable, working code only
           \                     /
develop     o----o---------o----o        integration of the group work
                  \       /
kepler             o--o--o               one person, one file or one class
```

- **main** holds a stable version. No data, no personal details, no experiments.
- **develop** starts from a stable commit and collects the work of the group.
- **personal or feature branches** start from develop. In the working group each person owns a file or a class of objects and works on a separate branch, so it stays clear who did what.

## Merging back

Stand on the branch that receives, name the branch that gives.

```bash
git checkout main
git merge kepler
```

After the merge the commits of `kepler` are part of `main`, and the branch can be deleted with `git branch -d kepler`.

## Why it matters

Experiments cannot break the working version, parallel work stays separated until it is ready, and the history shows which line each change came from.

---

## Wikipedia definitions

- **Branching**. The duplication of a line of development under version control, so that changes can happen in parallel along several lines. ([Wikipedia](https://en.wikipedia.org/wiki/Branching%20(version%20control)))
- **Merge**. The operation that reconciles changes made on separate lines of development into one version. ([Wikipedia](https://en.wikipedia.org/wiki/Merge%20(version%20control)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-09 Computational Astrophysics, Lecture 03
- **Prof source**: POD_CA25_Laboratory_Git.pdf, slides 48 to 52 and 79 to 80
- [[Cherry-pick, rebase and merge conflicts in Git]]
- [[Fork, clone and remotes on GitHub, origin and upstream]]
- [[Distributed version control DAG and GitLab workflows]]
- [[Modular Python packaging and scientific software architecture]]
- **Verify**: the branch names develop and kepler follow his board sketch as heard in the recording.
