---
title: "PlanetNet, a spatial and spectral convolutional network that maps clouds on Saturn"
type: zettel
created: 2026-11-24
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - deep-learning
  - planetary-science
  - spectral-mapping
---

# PlanetNet, a spatial and spectral convolutional network that maps clouds on Saturn

> *Each pixel of a spectral cube is classified by looking at both its spectrum and its neighbours, the same trick used to map crops from aircraft.*

## Data and idea (slides 31 to 34)
- A spectral cube has two spatial axes and one wavelength axis. Storms on Saturn (Baines et al. 2009) are the test case.
- The method is borrowed from Earth remote sensing, hyperspectral land-use classification into corn, soybean, woods, roads and buildings (Wu & Prasad 2017).

## Architecture (slides 35 and 36, Waldmann & Griffith 2018)
- Two streams. The **spatial** stream sees a patch of pixels, the **spectral** stream sees the spectrum of the pixel.
- Each goes through convolution, ReLU and pooling (twice), then the streams merge into fully connected layers and a **softmax** over the class labels.
- Output, a map of classes such as CH$_4$ clouds, ammonia ice and hazes (slide 37).

## Why two streams (mine)
A spectrum alone is noisy and degenerate, and neighbouring pixels on a planet are correlated. Combining both is the same reason a CNN keeps spatial structure instead of flattening ([[Convolution layers, kernels as feature detectors and why flattening loses spatial correlation]]).

## In the lab
PlanetNet is on GitHub (`ucl-exoplanets/PlanetNet_public`) and needs TensorFlow 1.18 in a separate environment (slide 50).

## Figures

![comp 2026-11-24 p35 planetnet architecture](../../assets/images/comp_2026-11-24_p35_planetnet_architecture.png)
*Spatial and spectral streams* (slide 35 of POD_CA26 Lecture 5)

![comp 2026-11-24 p37 planetnet maps](../../assets/images/comp_2026-11-24_p37_planetnet_maps.png)
*PlanetNet maps of cloud and haze classes* (slide 37)

## Wikipedia definitions

- **Convolutional neural network**. A feed-forward network that learns features through filters, used for images and other grid data. ([Wikipedia](https://en.wikipedia.org/wiki/Convolutional_neural_network))
- **Hyperspectral imaging**. Collecting the spectrum of every pixel of an image. ([Wikipedia](https://en.wikipedia.org/wiki/Hyperspectral_imaging))

> Paraphrased from Wikipedia (CC BY-SA).

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-24 Computational Astrophysics, Lecture 11
- **Prof source**: POD_CA26_Lecture5_Retrieval_frameworks.pdf, slides 31 to 38
- [[Pooling, ReLU and fully connected layers, stacking a CNN from pixels to votes]]
- [[Convolution layers, kernels as feature detectors and why flattening loses spatial correlation]]
- [[Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity]]
