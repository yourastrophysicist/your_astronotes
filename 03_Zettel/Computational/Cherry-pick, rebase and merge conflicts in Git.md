---
title: "Cherry-pick, rebase and merge conflicts in Git"
type: zettel
created: 2026-10-09
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - git
  - cherry-pick
  - rebase
  - conflicts
---

# Cherry-pick, rebase and merge conflicts in Git

> *Merge brings a whole branch, cherry-pick brings one commit, rebase moves a line of work onto a new base, and a conflict is Git asking a person to choose.*

## Three ways to integrate

| tool | what it moves | when the lecture suggests it |
| :--- | :--- | :--- |
| `git merge <branch>` | all commits of a branch | the branch has done its job |
| `git cherry-pick <hash>` | one chosen commit, copied onto the current branch | one small change is useful elsewhere |
| `git rebase <base>` | the commits of the current branch, replayed on top of another base | a long development line should become the main line, with a linear history |

- For cherry-pick the hash can be abbreviated. The first characters are enough as long as they are unique in the repository (he says at least five, `git log --oneline` prints seven).
- For very small changes cherry-pick is better than rebase. The choice is made case by case.
- Rebase and cherry-pick create **new commits with new hashes**. Do not rebase commits that teammates already have.

## Merge conflicts

A conflict appears when two lines of development changed the **same lines of the same file** in different ways. Git stops the merge and marks the place in the file.

```text
<<<<<<< HEAD
n_live = 300
=======
n_live = 1000
>>>>>>> kepler
```

Resolution in four steps.

1. Open the file and decide which version stays, or write a combination.
2. Remove the markers.
3. `git add <file>` to mark it as resolved.
4. `git commit`, then `git push`.

Visual Studio Code shows the two versions (current and incoming) with buttons to accept either one. Simple conflicts can also be solved in the GitHub web interface.

## How to get fewer conflicts

One person per file or per class, short-lived branches, and frequent pulls from the shared branch.

---

## Wikipedia definitions

- **Merge**. The reconciliation of changes from separate lines of development. When both sides changed the same region, the tool reports a conflict that a person must resolve. ([Wikipedia](https://en.wikipedia.org/wiki/Merge%20(version%20control)))
- **Rebasing**. The act of moving changesets to a different branch or base when using a revision control system. ([Wikipedia](https://en.wikipedia.org/wiki/Rebasing))
- **Edit conflict**. The situation where two edits to the same document cannot be combined automatically. ([Wikipedia](https://en.wikipedia.org/wiki/Edit%20conflict))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-09 Computational Astrophysics, Lecture 03
- **Prof source**: POD_CA25_Laboratory_Git.pdf, slides 53 to 70
- [[Git branching strategy, stable main, development and feature branches]]
- [[Undoing in Git with amend, restore and stash]]
- [[Distributed version control DAG and GitLab workflows]]
- **Verify**: his own description of rebase (the experiment branch becomes the main branch) was only partly audible, check the slide for the exact commands.
