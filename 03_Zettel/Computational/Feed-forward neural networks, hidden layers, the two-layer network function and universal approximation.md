---
title: "Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation"
type: zettel
created: 2026-10-27
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - deep-learning
  - neural-networks
---

# Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation

> *Neurons arranged in layers, every unit of one layer connected to every unit of the next, information flowing only from input to output. With non-linear activations and enough hidden units this family can approximate any continuous function.*

## Layers (slides 10 to 12)
- **Input layer**, the vector $\mathbf{x}$. **Hidden layer(s)**, each unit a perceptron. **Output layer**, shaped for the task (one unit per class, or one value per regression target).
- Fully connected. Every input goes to every hidden unit, every hidden unit to every output, each link with its own weight.
- **Deep** network means more than one hidden layer. With one hidden layer Zingales called it simply an artificial neural network.
- **Feed-forward** means the graph has no loops. Data enter at the input and leave at the output, with no path back. Any acyclic topology is allowed (slide 18), but "you don't go back".

## The two-layer network (slides 13 to 17, Bishop's notation)
First layer, $M$ linear combinations of the $D$ inputs, the **activations**

$$a_j = \sum_{i=1}^{D} w^{(1)}_{ji}\, x_i + w^{(1)}_{j0}, \qquad j = 1, \dots, M$$

Each passes through a differentiable non-linear function $h$, giving the **hidden units**

$$z_j = h(a_j)$$

Second layer, $K$ output activations, then the output function $\sigma$

$$a_k = \sum_{j=1}^{M} w^{(2)}_{kj}\, z_j + w^{(2)}_{k0}, \qquad y_k = \sigma(a_k)$$

Together, with the biases absorbed by setting $x_0 = z_0 = 1$,

$$y_k(\mathbf{x}, \mathbf{w}) = \sigma\!\left(\sum_{j=0}^{M} w^{(2)}_{kj}\; h\!\left(\sum_{i=0}^{D} w^{(1)}_{ji}\, x_i\right)\right)$$

- The superscript is the layer. $w^{(1)}_{ji}$ goes from input $i$ to hidden unit $j$.
- All the weights of one layer form a matrix, $M \times (D+1)$ for the first and $K \times (M+1)$ for the second. They are square only if the layers have the same size, in general rectangular.
- Number of parameters, $M(D+1) + K(M+1)$.
- This network is the **multilayer perceptron** (MLP). The hidden units play the role of the basis functions $\phi_j$ of the linear models, but now the basis is learned from the data ([[Linear basis function models, linear in the weights and not in the input]]).

## Universal approximation
- Zingales: "rigorously demonstrated" that this structure can catch the complexity of any data set, if the complexity of the network matches it.
- The precise statement (Cybenko 1989 for sigmoids, Hornik 1991 in general, my addition). A feed-forward network with **one** hidden layer and enough units can approximate any continuous function on a compact domain as closely as wanted.
- What it does not say. How many units are needed, whether training will find the weights, or how well the network generalises from finite data. Depth helps in practice because some functions need far fewer units when built in layers.

## Figures

![comp 2026-10-27 p012 ann layers](../../assets/images/comp_2026-10-27_p012_ann_layers.png)
*Input, hidden and output layers, then a deep network* (slide 12 of POD_CA26 Lecture 3)

![comp 2026-10-27 p015 two layer network](../../assets/images/comp_2026-10-27_p015_two_layer_network.png)
*Network diagram of the two-layer network, the bias as an extra unit $x_0$, $z_0$* (slide 15, after Bishop 2006)

---

## Wikipedia definitions

- **Feedforward neural network**. A network in which information flows in one direction, from input through hidden layers to output, with no cycles. ([Wikipedia](https://en.wikipedia.org/wiki/Feedforward_neural_network))
- **Multilayer perceptron**. A fully connected feed-forward network with at least one hidden layer and non-linear activations. ([Wikipedia](https://en.wikipedia.org/wiki/Multilayer_perceptron))
- **Universal approximation theorem**. Results stating that networks of a given architecture can approximate any continuous function on a compact set to arbitrary accuracy. ([Wikipedia](https://en.wikipedia.org/wiki/Universal_approximation_theorem))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Computational Astrophysics, Lecture 07
- **Prof source**: POD_CA26_Lecture3_Deep Learning.pdf, slides 10, 12, 13, 15, 18
- [[Biological neuron and the perceptron, a weighted sum passed through an activation]]
- [[Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity]]
- [[Training a neural network, forward pass, loss, backpropagation and the weight update]]
- [[Deep neural networks and backpropagation for astronomical spectra]] (older summary, same notation in matrix form)
