---
title: "Training a neural network, forward pass, loss, backpropagation and the weight update"
type: zettel
created: 2026-10-27
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - deep-learning
  - backpropagation
  - optimisation
---

# Training a neural network, forward pass, loss, backpropagation and the weight update

> *Initialise the weights, push the data forward, measure the distance from the right answer, send the error back to get the gradient, step the weights downhill, repeat over many epochs.*

## The loop (slides 24 to 31)
1. **Initialise** the weights, usually at random (all zeros would make every hidden unit identical, my addition). PyTorch and TensorFlow do this automatically.
2. **Forward pass.** For each layer multiply the inputs by the weights, add the biases, apply the activation. At the output, the softmax for MNIST.
3. **Loss.** The distance between the prediction (for an untrained network something like 0.1, 0.02, ... for every class) and the one-hot target.
4. **Backward pass.** Compute $\partial E/\partial \mathbf{w}$ for every weight by the chain rule, from the output back to the input. This is backpropagation.
5. **Update** the weights, then go back to step 2. One pass over the whole training set is an **epoch**.

Over the iterations the output vector moves toward the target, as in the sequence of slides 27 to 31, where the probability of the true class grows to 0.9.

## The update rule

$$\mathbf{w}^{(\tau)} = \mathbf{w}^{(\tau-1)} - \eta\, \frac{\partial E}{\partial \mathbf{w}}\bigg|_{\mathbf{w}^{(\tau-1)}}$$

- $\eta$ is the learning rate. The **minus** sign moves the weights against the gradient, downhill. On the board it was written with a plus, which would climb the loss. The last slide of the deck (Goodfellow et al. 2014 GAN updates) and [[Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter]] have the minus.
- In practice the gradient is estimated on a mini-batch (stochastic gradient descent), or with an adaptive optimiser such as Adam.

## What backpropagation computes (my summary)
For one layer, with $a_j = \sum_i w_{ji} z_i$ and $z_j = h(a_j)$, define the error $\delta_j \equiv \partial E/\partial a_j$. Then

$$\frac{\partial E}{\partial w_{ji}} = \delta_j\, z_i, \qquad \delta_j = h'(a_j) \sum_k w_{kj}\, \delta_k$$

- At the output, for softmax with cross-entropy, $\delta_k = y_k - t_k$ ([[MNIST digits with a feed-forward network, flattening, one-hot labels, softmax and cross-entropy]]).
- The errors are propagated backwards with the same weights used forwards. The cost of one gradient is of the order of one forward pass, $\mathcal{O}(N_{\rm weights})$, instead of one forward pass per weight for finite differences.
- Matrix form in [[Deep neural networks and backpropagation for astronomical spectra]].

## Figures

![comp 2026-10-27 p024 sgd](../../assets/images/comp_2026-10-27_p024_sgd.png)
*Minimising the error with stochastic gradient descent* (slide 24 of POD_CA26 Lecture 3)

![comp 2026-10-27 p026 backprop cycle](../../assets/images/comp_2026-10-27_p026_backprop_cycle.png)
*The training cycle, input, multiply by weights and add biases, activation, distance from the correct result, optimisation* (slide 26)

![comp 2026-10-27 p031 backprop trained](../../assets/images/comp_2026-10-27_p031_backprop_trained.png)
*After many iterations the output peaks on the correct class* (slide 31)

---

## Wikipedia definitions

- **Backpropagation**. A method to compute the gradient of the loss with respect to all weights of a network by the chain rule, layer by layer from the output. ([Wikipedia](https://en.wikipedia.org/wiki/Backpropagation))
- **Epoch**. One complete pass of the training data through the learning algorithm. ([Wikipedia](https://en.wikipedia.org/wiki/Epoch_(computing)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Computational Astrophysics, Lecture 07
- **Prof source**: POD_CA26_Lecture3_Deep Learning.pdf, slides 24, 26, 27, 31
- [[Linear regression in PyTorch, module, loss, optimiser and training loop]] (the same loop for a linear model)
- [[Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation]]
