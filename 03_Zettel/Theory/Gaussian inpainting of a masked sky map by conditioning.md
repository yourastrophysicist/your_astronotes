---
layout: "default"
title: "Gaussian inpainting of a masked sky map by conditioning"
---
# Gaussian inpainting of a masked sky map by conditioning

A sky map with a region cut out can be filled with a statistically reasonable guess by treating all pixels as one multivariate Gaussian and conditioning the missing pixels on the measured ones. The conditional mean is the most probable fill. Prof. Liguori gave it on 2026-10-14 as the first application of conditioning, under the name Gaussian inpainting.

## Why there is a hole

- In the CMB, or in radio intensity mapping, the target is a faint signal from the early universe. The Milky Way is far brighter and sits in front of it. Because the unwanted emission is in front, cosmologists call it the **foreground**, the opposite of the usual "signal on top of a background noise".
- Component separation methods remove much of it, but near the galactic plane the emission is too bright for any of them. The only option is not to use that part of the sky, so the final map has an irregular cut along the plane, the mask.

## The procedure

Split the pixels into $\boldsymbol{x}_a$, measured outside the mask, and $\boldsymbol{x}_b$, inside the mask. The CMB signal is a Gaussian field, so $(\boldsymbol{x}_a, \boldsymbol{x}_b)$ is a multivariate Gaussian with zero mean and a covariance fixed by the power spectrum, with every pixel correlated with the others. Conditioning ([[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]]) gives

$$\boldsymbol{x}_b \mid \boldsymbol{x}_a \sim \mathcal{N}\left(C_{ba}C_{aa}^{-1}\boldsymbol{x}_a,\ C_{bb} - C_{ba}C_{aa}^{-1}C_{ab}\right).$$

The simplest inpainting puts in each masked pixel its maximum posterior value, the conditional mean $C_{ba}C_{aa}^{-1}\boldsymbol{x}_a$. Continuity conditions can be added on top.

## Points to keep

- The fill is a prediction, not a measurement. Its uncertainty is the conditional covariance, which does not depend on the measured values.
- The conditional mean is smoother than a real sky. A single random draw from the conditional distribution (a constrained realisation) has the right fluctuations, the mean does not.
- He gave the "nice full-sky picture for the newspapers" as the least interesting use and said there are more serious ones, without going into them.
- The same idea fills gaps in any network of correlated Gaussian variables, which is the point of the city temperature example in [[Conditioning shifts the mean, marginalising does not]].

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Gaussian process regression as conditioning of a multivariate Gaussian]]
- [[Cosmological fluctuations as a Gaussian random field, data as signal plus noise]]
- [[CMB power spectrum]]
- [[CMB angular power spectrum estimator and cosmic variance]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology - Part 1
- **Verify**. "Constrained realisation" and the remark that the mean is too smooth are standard terms added here, not said in class. Which real analyses (for example Planck) use inpainting and for what was not discussed.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 45 to 48
