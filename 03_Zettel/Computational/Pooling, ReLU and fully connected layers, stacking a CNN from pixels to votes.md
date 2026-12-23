---
title: "Pooling, ReLU and fully connected layers, stacking a CNN from pixels to votes"
type: zettel
created: 2026-10-27
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - deep-learning
  - cnn
---

# Pooling, ReLU and fully connected layers, stacking a CNN from pixels to votes

> *Convolution, then ReLU, then pooling, repeated. Each block keeps the strongest feature responses on a smaller grid. At the end the small stack is flattened without losing what matters, and a fully connected network votes for the class.*

## Pooling (slides 37, 38, 75 to 84)
1. Pick a window, usually 2 or 3. 2. Pick a stride, usually 2. 3. Walk the window across each filtered image. 4. Keep the **maximum** (max pooling) or the **mean** (average pooling) of each window.
- A $2 \times 2$ window with stride 2 halves each side. "A stack of images becomes a stack of smaller images."
- The exact position of a feature matters less after pooling, which gives some tolerance to small shifts (my addition). Pooling has no weights to learn.

## ReLU layer (slides 85 to 90)
- Applied element by element. Negative values become 0, positive ones are kept (0.77 stays 0.77). "A stack of images becomes a stack of images with no negative values."
- It is the non-linearity of the block ([[Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity]]).
- The usual order is **convolution, ReLU, pooling**. The slides show pooling before ReLU. For max pooling the two orders give the same result, since ReLU is monotonic, $\max(0, \max_i x_i) = \max_i \max(0, x_i)$ (my check). In PyTorch the activation is usually applied right after the convolution.

## Deep stacking (slides 91, 92)
- The output of one block is the input of the next, repeated several or many times. The more blocks, the more compressed and the more general the representation.
- In a face classifier (the George Washington example) the first layer responds to **edges**, the second to combinations of edges, the third to parts of a face, and the last ones to whole objects. From specific to universal features.
- A typical shape, $512 \times 512$ input, then $256 \times 256$, $128 \times 128$, $64 \times 64$, $32 \times 32$, then fully connected layers (slide 40).

## Fully connected layer and the vote (slides 93 to 97)
- After the last block the small stack is **flattened**. Now flattening is harmless, since the spatial information has already been turned into feature responses.
- A fully connected network maps the vector to the outputs. "Every value gets a vote", weighted by how strongly it predicts X or O.
- For X against O one sigmoid output is enough (Zingales first said two neurons, then corrected to one). For $K$ classes, $K$ outputs and a softmax.
- The whole network, convolution kernels included, is trained by backpropagation on the loss ([[Training a neural network, forward pass, loss, backpropagation and the weight update]]). CNNs serve regression as well as classification, with the losses listed in [[MNIST digits with a feed-forward network, flattening, one-hot labels, softmax and cross-entropy]].
- To see the activations change with the input, the CNN Explainer (poloclub.github.io/cnn-explainer, slide 102), for example a ladybird against a pizza.

## Figures

![comp 2026-10-27 p038 max average pooling](../../assets/images/comp_2026-10-27_p038_max_average_pooling.png)
*Max and average pooling with a $2 \times 2$ kernel and stride 2* (slide 38 of POD_CA26 Lecture 3)

![comp 2026-10-27 p040 cnn architecture](../../assets/images/comp_2026-10-27_p040_cnn_architecture.png)
*Convolution layers shrinking a 512 by 512 image, then fully connected layers* (slide 40)

![comp 2026-10-27 p097 putting together](../../assets/images/comp_2026-10-27_p097_putting_together.png)
*Putting it all together, convolution, ReLU, pooling twice, then the fully connected vote for X or O* (slide 97)

![Typical CNN architecture|600](https://commons.wikimedia.org/wiki/Special:FilePath/Typical_cnn.png?width=700)
*Typical CNN, convolutions and subsampling, then fully connected layers* ([Commons file page](https://commons.wikimedia.org/wiki/File:Typical_cnn.png), Aphex34, CC BY-SA 4.0, as used on the Wikipedia article [Convolutional neural network](https://en.wikipedia.org/wiki/Convolutional_neural_network))

![Max pooling with a 2 by 2 filter and stride 2|400](https://commons.wikimedia.org/wiki/Special:FilePath/Max_pooling.png?width=500)
*Max pooling, $2 \times 2$ filter, stride 2* ([Commons file page](https://commons.wikimedia.org/wiki/File:Max_pooling.png), Aphex34, CC BY-SA 4.0)

---

## Wikipedia definitions

- **Pooling layer**. A layer that downsamples a feature map by summarising each window, for example by its maximum or average. ([Wikipedia](https://en.wikipedia.org/wiki/Pooling_layer))
- **Feature learning**. Techniques by which a system discovers the representations needed for a task from raw data. ([Wikipedia](https://en.wikipedia.org/wiki/Feature_learning))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Computational Astrophysics, Lecture 07
- **Prof source**: POD_CA26_Lecture3_Deep Learning.pdf, slides 37, 38, 40, 85, 91, 93, 97, 102
- [[Convolution layers, kernels as feature detectors and why flattening loses spatial correlation]]
- [[Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation]]
