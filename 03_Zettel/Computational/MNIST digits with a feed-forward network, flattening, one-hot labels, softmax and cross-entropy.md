---
title: "MNIST digits with a feed-forward network, flattening, one-hot labels, softmax and cross-entropy"
type: zettel
created: 2026-10-27
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - deep-learning
  - classification
  - loss-functions
---

# MNIST digits with a feed-forward network, flattening, one-hot labels, softmax and cross-entropy

> *The standard first example. A 28 by 28 grey image is flattened to 784 numbers, a network maps them to 10 outputs, the softmax turns these into probabilities, and the cross-entropy against a one-hot label is the loss.*

## The data (slides 19 to 21)
- **MNIST**, a subset of the handwritten digits of NIST (US National Institute of Standards and Technology). 28 by 28 pixel grey-scale images of the digits 0 to 9. Considered a solved problem.
- Each pixel is an integer from 0 to 255 (heard "0 to 256", but 8 bits give 256 values from 0 to 255).
- **Flattening.** The image becomes a vector of $28 \times 28 = 784$ elements, the input $\mathbf{x}$. A single layer from 784 inputs to 10 outputs already has $784 \times 10 = 7840$ weights (slide 21), plus 10 biases.
- Ten output neurons, one per digit, the labels.
- An online demo let Zingales draw digits. A clear zero came out with probability 0.77, a scribble gave 9 at 50%. Do not expect 100% accuracy, since some handwriting is hard for people too, unless the network is trained on one person.

## Labels as one-hot vectors (slide 23)
- A label like "4", "dog" or "planet" is encoded as a vector of length $K$ with a 1 in its class and 0 elsewhere. For the digit 4,

  $$\mathbf{t} = (0,0,0,0,1,0,0,0,0,0)$$

- The encoding matters, not the name of the label. Any string can be mapped this way.

## Softmax output and cross-entropy loss (slides 22 and 23)

$$y_k = \frac{e^{a_k}}{\sum_{j} e^{a_j}}, \qquad E(\mathbf{w}) = -\sum_{n}\sum_{k=1}^{K} t_{nk}\,\ln y_k(\mathbf{x}_n, \mathbf{w})$$

- With a one-hot target only the true class contributes, so the loss of one image is $-\ln y_{\text{true}}$. It is 0 when the network gives the true class probability 1 and grows without bound as that probability goes to 0.
- **Gradient (my derivation).** Using $\partial y_k/\partial a_j = y_k(\delta_{kj} - y_j)$ and $\sum_k t_k = 1$,

  $$\frac{\partial E}{\partial a_j} = -\sum_k t_k\,(\delta_{kj} - y_j) = y_j - t_j$$

  the prediction minus the target. The same simple form appears for the sigmoid with binary cross-entropy and for the identity with the sum of squares, which is why these output and loss pairs are used together.
- In class Zingales mentioned "binary cross-entropy" and the mean squared error as options. For 10 classes the slide uses the categorical cross-entropy written above.

## Choosing the loss (slides 98 to 100)

| task | losses on the slides |
| :--- | :--- |
| regression | mean squared error (L2), mean absolute error (L1), Huber |
| binary classification | hinge, sigmoid cross-entropy, weighted cross-entropy |
| multi-class classification | softmax cross-entropy, among others |

The general recipe does not change from the machine learning lectures: data set, model, prediction, loss, minimise the loss to get the weights ([[Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter]]).

## Figures

![comp 2026-10-27 p021 mnist network](../../assets/images/comp_2026-10-27_p021_mnist_network.png)
*A 28 by 28 digit flattened to 784 inputs, 7840 weights to 10 output nodes* (slide 21 of POD_CA26 Lecture 3)

![comp 2026-10-27 p023 cross entropy](../../assets/images/comp_2026-10-27_p023_cross_entropy.png)
*Computed probabilities against the one-hot target, and the cross-entropy* (slide 23)

![Sample of MNIST test digits|500](https://commons.wikimedia.org/wiki/Special:FilePath/MNIST_dataset_example.png?width=600)
*Digits 0 to 9 from the MNIST test set, 28 by 28 pixels each* ([Commons file page](https://commons.wikimedia.org/wiki/File:MNIST_dataset_example.png), Suvanjanprasai, CC BY-SA 4.0, as used on the Wikipedia article [MNIST database](https://en.wikipedia.org/wiki/MNIST_database))

---

## Wikipedia definitions

- **MNIST database**. A large database of handwritten digits used to train and test image classifiers. ([Wikipedia](https://en.wikipedia.org/wiki/MNIST_database))
- **One-hot**. A group of bits where only one is 1 and all others 0, used to encode categories. ([Wikipedia](https://en.wikipedia.org/wiki/One-hot))
- **Cross-entropy**. The expected number of bits needed to code events from one distribution using a code optimised for another, used as a classification loss. ([Wikipedia](https://en.wikipedia.org/wiki/Cross-entropy))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Computational Astrophysics, Lecture 07
- **Prof source**: POD_CA26_Lecture3_Deep Learning.pdf, slides 19, 21, 22, 23, 98
- [[Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity]]
- [[Training a neural network, forward pass, loss, backpropagation and the weight update]]
- [[Convolution layers, kernels as feature detectors and why flattening loses spatial correlation]] (what flattening throws away)
