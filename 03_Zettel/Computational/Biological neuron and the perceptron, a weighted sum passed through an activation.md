---
title: "Biological neuron and the perceptron, a weighted sum passed through an activation"
type: zettel
created: 2026-10-27
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - deep-learning
  - perceptron
---

# Biological neuron and the perceptron, a weighted sum passed through an activation

> *A neuron fires when the sum of its incoming impulses passes a threshold. The artificial neuron copies only that rule, a weighted sum of the inputs plus a bias, passed through an activation function.*

## The biological picture (slides 3 to 8)
- A neuron has a body (**soma**), short **dendrites** that connect it to nearby neurons, and a long **axon** that can reach far regions of the brain and the body.
- Incoming signals are **excitatory** or **inhibitory**. If their sum reaches a threshold the neuron fires, and the impulse runs along the axon to other neurons.
- Numbers on the slides. About 86 billion neurons, each connected to at least 10,000 others, about $10^{14}$ to $10^{15}$ connections in total, and an unborn baby makes about 250,000 neurons a minute. Zingales stressed that the power of the brain is in the **number of connections**, not of neurons.
- The slide says neurons are about 10% of the brain cells, the rest glial cells. Recent counts give a glia to neuron ratio closer to 1 to 1 (my check, see the Wikipedia definition of glia below), so treat the 10% as the old textbook value.
- A BBC Horizon documentary (2012, "How big is our unconscious?") was shown to make the point that most brain activity is unconscious.

## The artificial neuron (slide 9)

$$y(\mathbf{x}) = \phi\!\left(\sum_{i=1}^{D} w_i x_i + b\right)$$

| biology | perceptron |
| :--- | :--- |
| dendrites bringing signals | inputs $x_1, \dots, x_D$ |
| strength of each connection | weights $w_i$ |
| soma summing the impulses | the sum $\sum_i w_i x_i + b$ |
| threshold for firing | bias $b$ and activation $\phi$ |
| axon carrying the output | output $y$ |

- The argument of $\phi$ is linear, so it is easy to control. The activation $\phi$ is what breaks the linearity ([[Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity]]).
- Without $\phi$ this is the linear model of the machine learning lectures ([[Linear basis function models, linear in the weights and not in the input]]).
- The input $\mathbf{x}$ can be anything that can be written as numbers, a table row, an image, a time series.

## History, with a correction
- Zingales said the structure dates from the 1940s and solved the XOR problem. The neuron model is McCulloch and Pitts (1943) and the trainable perceptron is Rosenblatt (1958). A **single** perceptron cannot solve XOR, since XOR is not linearly separable (Minsky and Papert 1969). A network with one hidden layer can. See [[AI winters and the milestones from McCulloch and Pitts to deep networks]].
- He also said "more than 90 years old". From 1943 it is about 83 years.

## Figures

![comp 2026-10-27 p009 perceptron](../../assets/images/comp_2026-10-27_p009_perceptron.png)
*The perceptron, inputs, weights, sum and activation* (slide 9 of POD_CA26 Lecture 3)

![Rosenblatt's organisation of a biological brain and a perceptron|600](https://commons.wikimedia.org/wiki/Special:FilePath/Organization_of_a_biological_brain_and_a_perceptron.png?width=700)
*Rosenblatt (1958), the organisation of a biological brain and of a perceptron* ([Commons file page](https://commons.wikimedia.org/wiki/File:Organization_of_a_biological_brain_and_a_perceptron.png), public domain, as used on the Wikipedia article [Perceptron](https://en.wikipedia.org/wiki/Perceptron))

---

## Wikipedia definitions

- **Perceptron**. An algorithm for supervised learning of binary classifiers, a linear threshold unit. ([Wikipedia](https://en.wikipedia.org/wiki/Perceptron))
- **Artificial neuron**. A mathematical function modelled on biological neurons, a weighted sum of inputs passed through a non-linear function. ([Wikipedia](https://en.wikipedia.org/wiki/Artificial_neuron))
- **Glia**. Non-neuronal cells of the nervous system. Their ratio to neurons is now estimated at about one to one in the human brain. ([Wikipedia](https://en.wikipedia.org/wiki/Glia))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Computational Astrophysics, Lecture 07
- **Prof source**: POD_CA26_Lecture3_Deep Learning.pdf, slides 3, 9
- [[Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation]]
