---
title: "Linear basis function models, linear in the weights and not in the input"
type: zettel
created: 2026-10-13
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - regression
  - basis-functions
---

# Linear basis function models, linear in the weights and not in the input

> *A regression model is called linear when it is a linear function of its weights. The dependence on the input can be any fixed non-linear function, chosen through the basis.*

## From the line to the general model

The simplest model for an input $\mathbf{x} \in \mathbb{R}^D$ is linear in both the weights and the input.

$$y(\mathbf{x}, \mathbf{w}) = w_0 + w_1 x_1 + \dots + w_D x_D$$

This is too restrictive. Replace the components of $\mathbf{x}$ with $M$ fixed functions of $\mathbf{x}$, the **basis functions**.

$$y(\mathbf{x}, \mathbf{w}) = w_0 + \sum_{j=1}^{M-1} w_j\, \phi_j(\mathbf{x})$$

With the convention $\phi_0(\mathbf{x}) = 1$ the bias $w_0$ enters the sum.

$$y(\mathbf{x}, \mathbf{w}) = \sum_{j=0}^{M-1} w_j\, \phi_j(\mathbf{x}) = \mathbf{w}^T \boldsymbol{\phi}(\mathbf{x})$$

- $\mathbf{w} = (w_0, \dots, w_{M-1})^T$ is the weight vector and $\boldsymbol{\phi} = (\phi_0, \dots, \phi_{M-1})^T$.
- Each $\phi_j$ takes the whole vector $\mathbf{x}$ as argument (question asked in class).

## Three numbers not to confuse

| symbol | meaning |
| :--- | :--- |
| $D$ | dimension of the input $\mathbf{x}$ |
| $M$ | number of basis functions, which is the number of weights |
| $N$ | number of data points |

## Common bases

| basis | form | use |
| :--- | :--- | :--- |
| polynomial | $\phi_j(x) = x^j$ | smooth global trends |
| Gaussian | $\phi_j(x) = \exp\\!\left[-\dfrac{(x-\mu_j)^2}{2s^2}\right]$ | local features |
| sigmoidal | $\phi_j(x) = \sigma\\!\left(\dfrac{x-\mu_j}{s}\right)$, $\ \sigma(a) = \dfrac{1}{1+e^{-a}}$ | steps, and later the activation for binary problems |
| hyperbolic tangent | $\tanh(a) = 2\sigma(2a) - 1$ | same family as the sigmoid |
| Fourier | sines and cosines | periodic signals |
| wavelets | functions localised in time and in frequency | signals whose frequency content changes |

- The Fourier basis is behind the **cocktail party problem**. In a crowded bar every voice has its own frequencies and amplitude, and decomposing the sound of one microphone into components lets you, in principle, isolate one speaker.

## Why this matters

- The model stays linear in $\mathbf{w}$ whatever the basis, so the best weights have a closed form ([[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]]).
- Linear models are predictable and controllable. The advice from the lecture is to try them before anything more complex.
- The limit. The basis is fixed before seeing the data. A neural network can be read as a model that also learns its basis functions, which makes it non-linear in the weights ([[Deep neural networks and backpropagation for astronomical spectra]]).

---

## Wikipedia definitions

- **Linear regression**. A model of the relation between a response and explanatory variables that is linear in the unknown parameters. ([Wikipedia](https://en.wikipedia.org/wiki/Linear_regression))
- **Basis function**. An element of a basis of a function space, so that functions in the space are linear combinations of basis functions. ([Wikipedia](https://en.wikipedia.org/wiki/Basis_function))
- **Sigmoid function**. A function with an S-shaped curve, such as the logistic function. ([Wikipedia](https://en.wikipedia.org/wiki/Sigmoid_function))
- **Wavelet**. A wave-like oscillation localised in time, used to analyse signals at different scales. ([Wikipedia](https://en.wikipedia.org/wiki/Wavelet))
- **Cocktail party effect**. The ability to focus on one auditory source while filtering out others. The matching computational task is blind source separation. ([Wikipedia](https://en.wikipedia.org/wiki/Cocktail_party_effect))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Computational Astrophysics, Lecture 04
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 16 to 24
- [[Supervised regression basis models and regularization]]
- [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]
- [[Principal component analysis PCA]]
- Older summary of the same topic, [[05_Machine_Learning_Foundations_and_Regression_Models]]
- **Verify**. The explicit forms of the Gaussian and sigmoidal bases on the slides. The ones above are the standard forms.
