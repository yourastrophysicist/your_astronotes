---
layout: "default"
title: "Iterative scene modelling and global PSF fitting for crowded Gaia images"
---
# Iterative scene modelling and global PSF fitting for crowded Gaia images

In crowded Sky Mapper SIF images, stellar point spread functions (PSFs) overlap so heavily that fitting each star in isolation fails: the wings of bright neighbours bias both the centroid and the flux, and faint stars hidden in those wings go undetected. The DR4 crowded-field pipeline solves this with iterative scene modelling and global PSF fitting.

Before detection starts, bad samples are masked (saturation, hot columns, cosmic rays, below-bias pixels and bright-star PSF diffraction spikes). The sky background is estimated on a grid spaced every $200\times 60$ samples and interpolated across the frame with splines.

Source extraction then runs through **three cycles of detection**, each followed by **four global PSF fit runs**:

1. **Detection**: candidate peaks are identified above a significance threshold of 3 on the residual image (after subtracting the current model scene).
2. **Global PSF fit**: all detected sources in the image are fitted sequentially from brightest to faintest using a simulated fit window of 6 samples AC by 6 to 9 samples AL. Before fitting a given star, the "scene" of all other already-fitted PSFs is subtracted from the image, leaving only the target star's signal and noise.
3. **Iteration**: updating the brighter stars improves the residual wings around fainter neighbours, so repeating the pass four times per cycle lets blended pairs converge simultaneously onto their true positions and fluxes.

![gdr4 doc06 global psf fit](../../assets/images/gdr4_doc06_global_psf_fit.png)
*Fig. 9.3 of the DR4 documentation, p. 548. A 1D toy example of two blended sources (black). Red shows the current single-source fit and blue the subtracted scene. By the second global run (panels e to h), both fits converge to the data.*

After fitting, individual detections are filtered out if their flux is below $50\ \mathrm{e^- s^{-1}}$, position error exceeds 1 pixel, AL offset exceeds 1.2 pixels, they have fewer than 25 samples, they lie near the image border, or they fall at known PSF-artefact locations around a much brighter star. At the source level, a star must have at least 10 detections and $N_\mathrm{det} > 0.5\,N_\mathrm{scans}$. A further 235 333 sources are flagged `is_spurious`, for instance when

$$\chi^2_{AL} > \max\left(500,\ 500\,e^{17-G}\right)$$

(Eq. 9.1).

## Source
- doc p. 546 to p. 548 (masking, background, iterative detection and global PSF fitting, Fig. 9.3)
- doc p. 551 (source filter and Eq. 9.1 spurious flag)

## See Also
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]]
- [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]]
- [[Gaia_DR4_MOC]]
