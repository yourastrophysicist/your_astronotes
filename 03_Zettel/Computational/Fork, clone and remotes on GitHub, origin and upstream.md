---
title: "Fork, clone and remotes on GitHub, origin and upstream"
type: zettel
created: 2026-10-09
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - git
  - github
  - fork
  - remote
---

# Fork, clone and remotes on GitHub, origin and upstream

> *The fork is your copy on GitHub, the clone is your copy on the laptop, and a remote is a named address that the clone can fetch from or push to.*

## Three copies of the course code

1. **His repository** on GitHub, the base code of the course. Everyone can read it, only he can push.
2. **Your fork** on GitHub, a copy under your account (or the account of one group member). Here you may change everything, rename it and invite collaborators.
3. **Your clone** on the laptop, made with `git clone <url of the fork>`. This is where the work happens.

In a group one person forks, invites the others in Settings under Collaborators (the invitation expires after seven days), and everybody clones that fork.

## Remotes

- A clone knows its source under the name **origin**, with one channel to fetch and one to push.
- Cloning his repository directly gives a clone that can fetch but cannot push. That is why you clone the fork.
- His repository can be added as a second remote, so that later updates of the base code reach you without a new clone.

```bash
git remote -v                          # list remotes and URLs
git remote add upstream <url>          # the name is free, upstream is the convention
git remote show origin                 # branches and tracking of one remote
git fetch upstream                     # download his new commits
git merge upstream/main                # bring them into the current branch
```

## Fetch, pull, push

- **fetch** downloads commits from a remote and changes nothing in your files.
- **pull** is fetch followed by a merge into the current branch.
- **push** uploads your local commits, and needs write permission on that remote.

## With Docker

Clone inside the shared folder of the container, so the repository lives on the host and survives when the container stops.

---

## Wikipedia definitions

- **Fork**. A copy of a repository that is developed independently of the original. On hosting services it also is the usual way to propose changes to a project you cannot write to. ([Wikipedia](https://en.wikipedia.org/wiki/Fork%20(software%20development)))
- **GitHub**. A platform that hosts Git repositories and adds collaboration tools such as forks, pull requests, issues and static pages. ([Wikipedia](https://en.wikipedia.org/wiki/GitHub))
- **Distributed version control**. A form of version control where every working copy is a full repository with the complete history, so most operations need no server. ([Wikipedia](https://en.wikipedia.org/wiki/Distributed%20version%20control))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-09 Computational Astrophysics, Lecture 03
- **Prof source**: POD_CA25_Laboratory_Git.pdf, slides 7 to 23 and 41 to 47
- [[Git three layers, working directory, staging area and repository]]
- [[Git branching strategy, stable main, development and feature branches]]
- [[Docker volumes, bind mounts and persistent data]]
- [[Distributed version control DAG and GitLab workflows]]
- **Verify**: the command he gives on the slide for bringing his updates into the fork was not audible, the fetch and merge form above is the standard one.
