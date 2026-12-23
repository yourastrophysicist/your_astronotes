---
title: "Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity"
type: zettel
created: 2026-10-27
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - deep-learning
  - activation-functions
---

# Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity

> *Without an activation, a stack of layers collapses into one linear map. ReLU is the usual choice inside the network, the sigmoid (or tanh) closes a binary classifier, and the softmax closes a multi-class one.*

## Why non-linearity
Two linear layers are one linear layer,

$$\mathbf{W}_2(\mathbf{W}_1\mathbf{x} + \mathbf{b}_1) + \mathbf{b}_2 = (\mathbf{W}_2\mathbf{W}_1)\,\mathbf{x} + (\mathbf{W}_2\mathbf{b}_1 + \mathbf{b}_2)$$

so depth adds nothing unless a non-linear $h$ sits between them. "This is the part where we break the linearity", needed to follow non-linear data.

## The functions

| name | formula | range | where (lecture) |
| :--- | :--- | :--- | :--- |
| ReLU | $\max(0, a)$ | $[0, \infty)$ | hidden layers, most common |
| logistic sigmoid | $\sigma(a) = \dfrac{1}{1 + e^{-a}}$ | $(0, 1)$ | output of a binary classifier |
| hyperbolic tangent | $\tanh a = 2\sigma(2a) - 1$ | $(-1, 1)$ | output, similar to the sigmoid |
| softmax | $y_k = \dfrac{e^{a_k}}{\sum_{j=1}^{K} e^{a_j}}$ | $(0,1)$, $\sum_k y_k = 1$ | output of a multi-class classifier |
| identity | $a$ | $\mathbb{R}$ | output of a regression (slide 16) |

- ReLU, written on the board as $x$ for $x > 0$ and $0$ for $x \le 0$.
- Useful derivatives (my addition). $\sigma'(a) = \sigma(a)\,[1 - \sigma(a)]$, $\tanh' a = 1 - \tanh^2 a$, ReLU' is 1 for $a > 0$ and 0 below. The sigmoid derivative is at most 1/4, which is one reason deep sigmoid networks train slowly (vanishing gradient), and ReLU does not shrink the gradient where it is active.
- The tanh is the sigmoid stretched and shifted, $\tanh a = 2\sigma(2a) - 1$, so the two give equivalent networks.

## Softmax as a partition function
- Zingales: "if you studied statistical mechanics, the softmax is a partition function for your system". With $a_k = -E_k/k_BT$ it is the Boltzmann probability $p_k = e^{-E_k/k_BT}/Z$.
- The outputs are positive and sum to 1, so they can be read as class probabilities (0.77 for "this is a zero" in the MNIST demo). They are only as calibrated as the training makes them.
- Adding the same constant to all $a_k$ does not change $y_k$, which is how libraries avoid overflow (subtract $\max_k a_k$, my addition).
- With $K = 2$ the softmax reduces to the sigmoid of $a_1 - a_2$.

## Figures

![comp 2026-10-27 p086 relu](../../assets/images/comp_2026-10-27_p086_relu.png)
*ReLU applied element by element to a feature map, negatives become zero* (slide 86 of POD_CA26 Lecture 3)

![Rectified linear activation|300](https://commons.wikimedia.org/wiki/Special:FilePath/Activation_rectified_linear.svg?width=350) ![Logistic activation|300](https://commons.wikimedia.org/wiki/Special:FilePath/Activation_logistic.svg?width=350) ![Tanh activation|300](https://commons.wikimedia.org/wiki/Special:FilePath/Activation_tanh.svg?width=350)
*ReLU, logistic sigmoid and tanh* (Commons file pages [ReLU](https://commons.wikimedia.org/wiki/File:Activation_rectified_linear.svg), [logistic](https://commons.wikimedia.org/wiki/File:Activation_logistic.svg), [tanh](https://commons.wikimedia.org/wiki/File:Activation_tanh.svg), Laughsinthestocks, CC BY-SA 4.0, as used on the Wikipedia article [Activation function](https://en.wikipedia.org/wiki/Activation_function))

---

## Wikipedia definitions

- **Activation function**. The function of a node that computes its output from the weighted sum of its inputs. ([Wikipedia](https://en.wikipedia.org/wiki/Activation_function))
- **Rectifier (ReLU)**. The activation $\max(0, x)$, the positive part of its argument. ([Wikipedia](https://en.wikipedia.org/wiki/Rectifier_(neural_networks)))
- **Softmax function**. Converts a vector of $K$ real numbers into a probability distribution over $K$ outcomes. ([Wikipedia](https://en.wikipedia.org/wiki/Softmax_function))
- **Vanishing gradient problem**. Gradients shrink as they are propagated back through many layers, slowing the training of early layers. ([Wikipedia](https://en.wikipedia.org/wiki/Vanishing_gradient_problem))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Computational Astrophysics, Lecture 07
- **Prof source**: POD_CA26_Lecture3_Deep Learning.pdf, slides 16, 86
- [[Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation]]
- [[MNIST digits with a feed-forward network, flattening, one-hot labels, softmax and cross-entropy]]
- [[Pooling, ReLU and fully connected layers, stacking a CNN from pixels to votes]]
