---
layout: "default"
title: "Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude"
---
# Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude

Gaia's attitude is the time-dependent rotation from the Centre-of-Mass Reference System (CoMRS, aligned with ICRS) to the Scanning Reference System (SRS, fixed to the spacecraft optics and rotating at about 60 arcsec/s). Star-tracker telemetry gives the attitude to a few arcsec, whereas astrometry requires accuracy at the level of a few tens of microarcseconds.

The attitude is built in stages across daily and cyclic processing. In the daily chain, telemetry passes through IOGA (spline fit), OGA1 (a Kalman filter on Attitude Star Catalogue stars, reaching about 50 mas), and OGA2 (the One-Day Astrometric Solution, roughly an order of magnitude better). In the cyclic chain, a spline fit to the commanded attitude (which stays within 60 arcsec of the true attitude, mostly within 20 arcsec) seeds both IDU's SDMOGA (accurate to about 5 mas, sub-mas precise along scan, covering 98.45% of the time) and AGIS, which produces the final attitude OGA3.

![gdr4 doc02 oga chain](../../assets/images/gdr4_doc02_oga_chain.png)
*Fig. 3.26 of the DR4 documentation, p. 228. Daily chain (IOGA, OGA1, OGA2) and cyclic chain (commanded attitude seeding IDU SDMOGA/SDMAC and AGIS OGA3).*

Inside AGIS, the primary attitude $q_p(t)$ is represented by a unit quaternion parameterised with cubic B-splines using 30 s knot intervals (about 20 million parameters in the DR4 primary solution). Smooth splines cannot capture abrupt rate changes or small jumps ("micro-clanks") on timescales of roughly 30 s or less, which are flagged during rate analysis. To absorb these fast disturbances without adding knots everywhere, AGIS defines an effective attitude per gate $g$:

$$q_e(t,g) = q_p(t)\,q_c(t,g),$$

where the corrective attitude $q_c(t,g)$ combines detected micro-clanks with medium-frequency attitude fluctuations (about 30 million corrective-attitude parameters in DR4).

In DR4, the old attitude excess noise used in earlier releases is replaced by a calibration excess noise $\epsilon_c(t)$ that depends on CCD, FoV, magnitude, and 60-day time bins. This absorbs residual unmodelled attitude and instrument scatter directly into the observation weights.

## Source
- DR4 documentation, chapter 3: attitude chain pp. 227 to 229, SDMOGA coverage p. 271.
- DR4 documentation, chapter 4: CoMRS to SRS rotation and rate analysis p. 307, quaternion B-splines, corrective attitude, and calibration excess noise pp. 350 to 355, parameter counts p. 360.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[AGIS, the Gaia astrometric global iterative solution as block-iterative least squares]]
- [[Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas]]
- [[Gaia_DR4_MOC]]
