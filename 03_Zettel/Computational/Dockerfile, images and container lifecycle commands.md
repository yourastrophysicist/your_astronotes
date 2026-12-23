---
title: "Dockerfile, images and container lifecycle commands"
type: zettel
created: 2026-10-02
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - docker
---

# Dockerfile, images and container lifecycle commands

> *A Dockerfile is the blueprint, an image is the built blueprint, a container is a running instance of it.*

## Blueprint to running container

1. Write a **Dockerfile**: base image (`FROM ubuntu:latest`), environment variables and paths, packages (Git, CMake, a C++ compiler), the right Anaconda build per architecture (AMD64 or ARM64), Python libraries, and extra software such as TauREx.
2. **Build** it into an **image**, or **pull** a ready image from Docker Hub.
3. **Run** a container from the image.
4. **Tag** and **push** a modified version to a repository so teammates can pull it, the same idea as Git.

## Keeping a container alive

A container stops when its main process ends. The course image ends with a command that starts a **Jupyter server** in the background (port 8888), so the Ubuntu environment stays open and can be reached from the browser.

## Commands

| goal | command |
| :--- | :--- |
| list local images | `docker images` |
| search Docker Hub | `docker search <name>` |
| inspect an image | `docker image inspect <image>` |
| remove an image | `docker image rm <image>` |
| start a container | `docker run -d --name <name> -p <host>:<container> -v <host_dir>:<container_dir> <image>` |
| list all containers | `docker ps -a` |
| open a shell inside | `docker exec -it <name> /bin/bash` |
| stop / remove | `docker stop <name>`, `docker rm <name>` |

## Points to remember

- **Image** is read-only, **container** is the running instance. Without `--name`, Docker gives a random name.
- Each running container needs its own host **port**.
- No need to run `apt update` inside the course image.
- The ARM64 and AMD64 images differ, pick the one for your processor.

---

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-02 Computational Astrophysics, Lecture 01
- **Prof source**: POD_CA25_Laboratory_Docker.pdf, slides 17 to 37
- **Related**: [[Linux containers and Docker architecture in astrophysics]]
