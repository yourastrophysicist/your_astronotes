---
title: "Normalise each flat before the median, a lamp that varies more than photon noise allows"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - flat-field
  - calibration
  - statistics
---

# Normalise each flat before the median, a lamp that varies more than photon noise allows

> *If the lamp were stable, the order would not matter. It is not stable, so each frame is brought to the same level first and the median comes after.*

---

## The observation
- A fixed lamp and a fixed exposure time should give the same flux in every flat. The 30 factors of the notebook do not. They go from 56 563 to 56 958 e.
- The cause was a fluctuation in the lamp voltage, found only some time after the lamp was installed. Data from other dates may not show it.

## Why the order matters
- Median first, then normalise, mixes frames taken at different illumination. A pixel's median then depends on which frames were bright.
- Normalise first removes the change of illumination with time, then the median combines frames that describe the same relative response.
- The normalisation is needed anyway, because the flat must be a relative efficiency.

## How the notebook shows it
1. Histogram of the counts of a 5 by 5 box `stack[:, 40:45, 250:255]` before normalisation, and after normalisation rescaled by the mean factor. With a constant lamp the two would be almost identical. They are not.
2. Histogram of the 30 factors against a Gaussian of mean $\bar f$ and $\sigma = \sqrt{\bar f}$. The factors do not follow it.

## A check on the printed factors
Computed from the 30 values printed in the notebook (not in the notebook itself),
- mean 56 743 e, sample standard deviation 119 e;
- the factors alternate. The 15 odd frames average 56 843 e and the 15 even ones 56 642 e, and every odd frame is 74 to 286 e above the even frame before it.

The fair comparison for a median over 2500 pixels is the error of that median, about 6 e (the rough error of the box), not $\sqrt{\bar f} \simeq 238$ e, which is the photon noise of **one pixel**. Against 6 e, a scatter of 119 e and a two level pattern are far beyond photon noise. The conclusion holds even more strongly than the notebook plot suggests.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture02_flat_analysis.pdf, pp. 9 and 13 to 15 (Prof. Malavolta)
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]]
- [[Normalisation factor of each flat, the median of a central box with np.median over axis (1,2)]]
- [[Poisson distribution and its normal limit, and the course rule on the normal distribution]]
- [[Error of the master flat, readout, bias error and lamp photon noise, divided by the factor and combined as a mean]]
- **Verify**: whether our WASP-12 flats (2013) show the same flicker. Check by plotting our factors against frame number.