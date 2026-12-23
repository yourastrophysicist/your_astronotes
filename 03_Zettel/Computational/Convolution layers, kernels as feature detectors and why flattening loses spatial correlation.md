---
title: "Convolution layers, kernels as feature detectors and why flattening loses spatial correlation"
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

# Convolution layers, kernels as feature detectors and why flattening loses spatial correlation

> *Flattening an image puts neighbouring pixels far apart. A convolution slides a small kernel over the image and records how well each patch matches it, so local structure survives and the same feature is found wherever it appears.*

## Why not just flatten (slide 41)
- Flattening a 2D image to a vector separates pixels that are close and strongly correlated. An eye above a nose, the strokes of a digit, are lost as structure.
- "When we see a digit we recognise lines and curves. We need to zoom out slowly from the picture."
- **Transit example (Zingales).** A light curve with a planet of period 1 day. In 1D the transits are far apart in the array. Cut the time series every period and stack the pieces in 2D, and all the transits fall on top of each other. A small mask then catches them with little effort. This is phase folding written as an image, and it is the idea behind 2D or "global and local view" inputs for transit vetting (my link).

## The convolution (slides 33 to 36)
CNNs are networks for data on a grid, 1D for time series, 2D for images. In at least one layer the matrix product is replaced by a convolution. With an image $I$ and a kernel $K$ of size $k \times k$, the operation used in practice (no kernel flipping, so strictly a cross-correlation, slide 34) is

$$S(i, j) = \sum_{m=0}^{k-1}\sum_{n=0}^{k-1} I(i+m,\, j+n)\, K(m, n)$$

- Element-wise product of the kernel with the patch under it, then the sum. Slide the kernel by one (the **stride**) and repeat.
- **"Valid" output size** for an $N \times N$ input, $(N - k)/s + 1$ per side.
- **Worked example (slide 35, checked).** Input rows $(0,1,2), (3,4,5), (6,7,8)$, kernel rows $(0,1), (2,3)$.

  $$0\cdot0 + 1\cdot1 + 3\cdot2 + 4\cdot3 = 19, \quad 1\cdot0 + 2\cdot1 + 4\cdot2 + 5\cdot3 = 25, \quad 37, \quad 43$$

- For RGB images the kernel has one slice per channel and the products are summed over channels (slide 36).
- In the network the kernel entries are **weights learned in training**. The same kernel is used at every position (weight sharing), so a convolution layer has far fewer parameters than a fully connected one.

## Kernels as feature detectors, the X and O example (slides 42 to 74)
- Task, classify a picture as X or O, even when shifted, scaled, rotated or drawn badly. "We would never classify this as an O, unless we have problems."
- Pixels are $+1$ (stroke) and $-1$ (background). Three $3 \times 3$ features, the two diagonals and the centre cross.
- **Matching.** Line up feature and patch, multiply pixel by pixel, add, divide by the number of pixels (9). A perfect match gives 1. Elsewhere one gets smaller values such as 0.55, 0.33 or negative ones.
- Doing this at every position gives a **feature map** that peaks where the feature is. $n$ kernels give a stack of $n$ filtered images, "one image becomes a stack of filtered images".
- On the board Zingales described the kernels as "extracted from the image" during training. In a CNN they are not cut out of an image, they start random and are learned by backpropagation like any other weight (my clarification).

## Figures

![comp 2026-10-27 p034 convolution 2d](../../assets/images/comp_2026-10-27_p034_convolution_2d.png)
*2D convolution without kernel flipping, "valid" positions only* (slide 34 of POD_CA26 Lecture 3, after Goodfellow et al. 2016)

![comp 2026-10-27 p035 kernel example](../../assets/images/comp_2026-10-27_p035_kernel_example.png)
*The numerical example, output 19, 25, 37, 43* (slide 35)

![comp 2026-10-27 p071 convolution x feature](../../assets/images/comp_2026-10-27_p071_convolution_x_feature.png)
*One feature slid over the X, the map peaks at 1 where it matches* (slide 71)

![Worked example of a convolution|600](https://commons.wikimedia.org/wiki/Special:FilePath/Convolutional_neural_network,_convolution_worked_example.png?width=700)
*A worked convolution, kernel times patch summed into one output pixel* ([Commons file page](https://commons.wikimedia.org/wiki/File:Convolutional_neural_network,_convolution_worked_example.png), Daniel Voigt Godoy, CC BY 4.0, as used on the Wikipedia article [Convolutional neural network](https://en.wikipedia.org/wiki/Convolutional_neural_network))

---

## Wikipedia definitions

- **Convolutional neural network**. A feed-forward network that learns features through filters (kernels) applied by convolution, mainly for grid data such as images. ([Wikipedia](https://en.wikipedia.org/wiki/Convolutional_neural_network))
- **Kernel (image processing)**. A small matrix used for blurring, sharpening, edge detection and similar operations by convolution with an image. ([Wikipedia](https://en.wikipedia.org/wiki/Kernel_(image_processing)))
- **Cross-correlation**. A measure of similarity of two series as a function of the displacement of one relative to the other. ([Wikipedia](https://en.wikipedia.org/wiki/Cross-correlation))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-27 Computational Astrophysics, Lecture 07
- **Prof source**: POD_CA26_Lecture3_Deep Learning.pdf, slides 33, 34, 35, 36, 41, 42, 71
- [[Pooling, ReLU and fully connected layers, stacking a CNN from pixels to votes]]
- [[MNIST digits with a feed-forward network, flattening, one-hot labels, softmax and cross-entropy]]
- [[Deep neural networks and backpropagation for astronomical spectra]] (CNN vetting of Kepler candidates, Shallue and Vanderburg 2018)
- [[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]] (convolution in the probability sense)
