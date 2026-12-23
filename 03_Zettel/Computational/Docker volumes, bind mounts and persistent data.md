---
title: "Docker volumes, bind mounts and persistent data"
type: zettel
created: 2026-10-02
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - docker
  - data-management
---

# Docker volumes, bind mounts and persistent data

> *Keep software in the image and data in a volume, so the container stays small and the data survives it.*

## Why a volume

- A container has limited internal storage.
- Like a VM shared folder (a "USB plug"), a mounted host folder is visible from both sides, independent of its size.
- It is the main way to move files between host and container.

## Syntax

`-v <host_path>:<container_path>` in `docker run`, or the **host path** and **container path** fields in Docker Desktop. Check both paths carefully. In the course image the default software directory is `CA25` (becomes `CA26` this year).

## What goes where

| kind | where | pushed to Docker Hub? |
| :--- | :--- | :--- |
| code, installed packages (persistent, part of the image) | inside the image | yes, after committing |
| spectra, datasets, even terabytes (non-persistent) | external volume | never |

Large data inside the image makes it heavy and slow to push and pull.

---

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-02 Computational Astrophysics, Lecture 01
- **Prof source**: POD_CA25_Laboratory_Docker.pdf, slides 38 to 43
- **Related**: [[Linux containers and Docker architecture in astrophysics]]
