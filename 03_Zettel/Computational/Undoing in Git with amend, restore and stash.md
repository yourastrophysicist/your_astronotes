---
title: "Undoing in Git with amend, restore and stash"
type: zettel
created: 2026-10-09
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - git
  - undo
  - stash
---

# Undoing in Git with amend, restore and stash

> *Each layer of Git has its own way back, and the right command depends on how far the mistake has travelled.*

## Which command for which mistake

| where the mistake is | command | effect |
| :--- | :--- | :--- |
| working directory, file edited badly | `git restore <file>` | the file returns to its last committed version, the edits are lost |
| staging area, file added too early | `git restore --staged <file>` | the file leaves the staging area, the edits stay |
| last commit, wrong content or message | `git commit --amend` | the last commit is replaced by a corrected one |
| unfinished work in the way | `git stash` | the changes are put aside and the working directory returns to the last commit |

`git stash pop` brings the stashed changes back.

## Rules that follow

- **restore discards, stash keeps.** Use stash when the work may still be wanted.
- **amend rewrites history.** The amended commit has a new hash, so use it only before the push.
- **Commit often.** The undo tools return to commits, so the density of commits sets how precisely you can go back.
- With a hash from `git log` any earlier snapshot can be reached again.

---

## Wikipedia definitions

- **Git**. A distributed version control system in which every commit is kept in the history, so that earlier states remain recoverable. ([Wikipedia](https://en.wikipedia.org/wiki/Git))
- **Undo**. An operation that reverses the last change made to a document or a system state. ([Wikipedia](https://en.wikipedia.org/wiki/Undo))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-09 Computational Astrophysics, Lecture 03
- **Prof source**: POD_CA25_Laboratory_Git.pdf, slides 36 to 40
- [[Git three layers, working directory, staging area and repository]]
- [[Cherry-pick, rebase and merge conflicts in Git]]
- [[Distributed version control DAG and GitLab workflows]]
