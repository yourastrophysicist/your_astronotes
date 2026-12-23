---
title: "Git three layers, working directory, staging area and repository"
type: zettel
created: 2026-10-09
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - git
  - staging-area
  - commit
---

# Git three layers, working directory, staging area and repository

> *A change travels through three places before anyone else sees it, the folder you edit, the staging area you choose, and the repository that keeps the snapshot.*

## The three layers

| layer | content | command that moves a file in |
| :--- | :--- | :--- |
| **working directory** | the files as they are on disk, new, modified or untouched | editing |
| **staging area** (index) | the exact set of changes chosen for the next snapshot | `git add <file>`, `git add -A` |
| **repository** (`.git`) | the committed snapshots, each identified by a hash | `git commit -m "message"` |

A fourth place, the **remote** (GitHub), receives the commits only with `git push`.

## Why the middle layer exists

- You rarely want every modified file in the same snapshot. Staging lets one commit hold one logical change.
- Files that are not staged stay in the working directory and the commit ignores them.
- You can stage one file, keep working on another and stage that one later.

## Reading the state

- `git status` shows each file as untracked, modified or staged, and how the local branch compares with the remote.
- After a commit and before a push the message is that the branch is *ahead of origin by N commits*. The work exists only on your machine.
- `git log` lists the snapshots with author, timestamp, message and hash. `git show <hash>` opens one of them.

## The commit

- A commit is a **snapshot of the whole project**, not a list of edits. Its hash is a hexadecimal string that identifies that state uniquely, which is what makes a numerical result reproducible.
- The message should say what changed and why, in enough detail that the history can be read without opening the files.
- Commit often. Each commit is a point you can return to.

## Minimal cycle

```bash
git status
git add transit.py
git commit -m "Add quadratic limb darkening to the transit model"
git push
```

---

## Wikipedia definitions

- **Git**. A distributed version control system created by Linus Torvalds in 2005 for the development of the Linux kernel. Every clone holds the full history. ([Wikipedia](https://en.wikipedia.org/wiki/Git))
- **Version control**. The practice of recording and managing changes to files over time, so that any earlier state can be recovered and compared. ([Wikipedia](https://en.wikipedia.org/wiki/Version%20control))
- **Commit**. The operation that records a set of changes permanently in the history of a repository. ([Wikipedia](https://en.wikipedia.org/wiki/Commit%20(version%20control)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-09 Computational Astrophysics, Lecture 03
- **Prof source**: POD_CA25_Laboratory_Git.pdf, slides 19 to 35
- [[Fork, clone and remotes on GitHub, origin and upstream]]
- [[Undoing in Git with amend, restore and stash]]
- [[Distributed version control DAG and GitLab workflows]]
- [[Docker volumes, bind mounts and persistent data]]
