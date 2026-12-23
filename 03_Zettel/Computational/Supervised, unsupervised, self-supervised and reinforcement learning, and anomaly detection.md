---
title: "Supervised, unsupervised, self-supervised and reinforcement learning, and anomaly detection"
type: zettel
created: 2026-10-13
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - supervised-learning
  - reinforcement-learning
---

# Supervised, unsupervised, self-supervised and reinforcement learning, and anomaly detection

> *The kind of learning is decided by the data and by the task. What changes from one to the other is where the target of the optimisation comes from.*

## The families

| family | data | where the target comes from | example from the lecture |
| :--- | :--- | :--- | :--- |
| supervised | labelled by a human | the labels | recognise people or objects in images |
| unsupervised | unlabelled, unstructured | none, the structure is found in the data | blind web scraping, a pile of images |
| self-supervised | unlabelled | labels that the machine builds from the data | a model that assigns its own labels and trains on them |
| reinforcement | actions in an environment | a reward function | a robot learning to reach the door in the shortest time |
| anomaly detection | mostly normal cases | distance from the bulk of the data | odd astrophysical objects, fraud on a card |

## Two classes of problem

- **Regression**. The output is a continuous quantity.
- **Classification**. The output is a class.
- Any of the algorithms can be used for one or the other.

## Notes on each

- **Reinforcement learning.** You give the degrees of freedom and the rules (a joint cannot rotate beyond a given angle), and a function that rewards good actions and penalises bad ones. The machine finds the behaviour that optimises it.
- **Anomaly detection.** The algorithm groups the data by features and flags what does not fit. What counts as an anomaly depends on the history. A transfer to Bitcoin is an anomaly for a tennis player and normal for a trader.
- **Self-supervised.** The standard meaning is that part of the data is hidden and predicted from the rest, as in language models that predict the next word (my addition). The case with a few human labels and structure found inside them is usually called semi-supervised.

## In the course

- Detecting exoplanets in TESS light curves is **supervised classification**, with light curves labelled planet or not planet. The suggested tools are a random forest and a neural network.
- Fitting a line or a transit model is **supervised regression** ([[Linear basis function models, linear in the weights and not in the input]]).

---

## Wikipedia definitions

- **Supervised learning**. Learning a function from input and output pairs labelled by a supervisor. ([Wikipedia](https://en.wikipedia.org/wiki/Supervised_learning))
- **Unsupervised learning**. Learning patterns from data that carry no labels. ([Wikipedia](https://en.wikipedia.org/wiki/Unsupervised_learning))
- **Self-supervised learning**. Learning in which the supervisory signal is generated from the data themselves. ([Wikipedia](https://en.wikipedia.org/wiki/Self-supervised_learning))
- **Reinforcement learning**. Learning by an agent that takes actions in an environment to maximise a cumulative reward. ([Wikipedia](https://en.wikipedia.org/wiki/Reinforcement_learning))
- **Anomaly detection**. The identification of items or events that deviate significantly from the majority of the data. ([Wikipedia](https://en.wikipedia.org/wiki/Anomaly_detection))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Computational Astrophysics, Lecture 04
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 12 to 14
- [[Weak AI, strong AI and the nesting of artificial intelligence, machine learning and deep learning]]
- [[Supervised regression basis models and regularization]]
- [[Principal component analysis PCA]]
- [[Transit false positive vetting and blending validation]]
