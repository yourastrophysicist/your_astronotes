---
title: "AI winters and the milestones from McCulloch and Pitts to deep networks"
type: zettel
created: 2026-10-13
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - history
---

# AI winters and the milestones from McCulloch and Pitts to deep networks

> *The history of AI is a sequence of rises and falls. Each rise came from a new algorithm, each fall from hardware that could not run it on real problems.*

## Milestones

| year | step |
| :--- | :--- |
| 1943 | McCulloch and Pitts, a mathematical neuron with adjustable weights |
| 1957 | Rosenblatt, the perceptron |
| 1969 | Minsky and Papert, a single perceptron cannot solve XOR, which needs a non-linear separation |
| 1986 | Rumelhart, Hinton and Williams, backpropagation for multi-layer perceptrons |
| 1995 | Cortes and Vapnik, support vector machines |
| 2006 | Hinton and Salakhutdinov, deep neural networks that can be trained |

## The winters

- An **AI winter** is a period in which the interest, the funds and the number of papers go down.
- **First winter**, early 1970s. The algorithms existed, the computers could not apply them to real problems.
- **Second winter**, after the multi-layer perceptrons of the 1980s, for the same reason.
- **Present rise**, since the 2000s. Driven by hardware, the graphics processors first of all ([[CPU, GPU and TPU as hardware for machine learning]]). The models now solve real problems, so the curve is at its highest.

## The next wall, as Prof. Zingales sees it

- **Resources.** Data centres need energy and water at a scale that is becoming a limit. Training one large language model takes months of continuous power and costs billions of dollars.
- **Concentration.** Governments cannot afford it, so the ability to train these models sits with a few private companies.
- **Dependence.** The models are too large to run on a personal device, so the data go to the servers of those companies, with privacy problems for anyone handling sensitive data.
- His forecast, the models work and will keep being used, and the price will be paid in the next decades.

---

## Wikipedia definitions

- **AI winter**. A period of reduced funding and interest in artificial intelligence research. ([Wikipedia](https://en.wikipedia.org/wiki/AI_winter))
- **Perceptron**. An algorithm for supervised learning of binary classifiers, the simplest artificial neuron, introduced by Frank Rosenblatt. ([Wikipedia](https://en.wikipedia.org/wiki/Perceptron))
- **Backpropagation**. A method to compute the gradient of the loss of a neural network with respect to its weights by the chain rule. ([Wikipedia](https://en.wikipedia.org/wiki/Backpropagation))
- **Support vector machine**. A supervised model that separates classes with the hyperplane of maximum margin. ([Wikipedia](https://en.wikipedia.org/wiki/Support_vector_machine))
- **History of artificial intelligence**. The development of the field from the 1940s to the present. ([Wikipedia](https://en.wikipedia.org/wiki/History_of_artificial_intelligence))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Computational Astrophysics, Lecture 04
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 6 to 9
- [[Weak AI, strong AI and the nesting of artificial intelligence, machine learning and deep learning]]
- [[Deep neural networks and backpropagation for astronomical spectra]]
- [[Linear basis function models, linear in the weights and not in the input]]
- **Verify**. The names and years in the table are the standard ones. In the recording the XOR result sounds like "a perceptron could solve it" and support vector machines are dated 1996. The power figure he gave for training a model (hundreds of gigawatts) needs a source before it is repeated.
