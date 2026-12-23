---
layout: "default"
title: "Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut"
---
# Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut

Searching every one of about two billion sources for periodic motion is too expensive, so the orbit search runs on an input list. What goes in that list sets the selection function of every DR4 astrometric orbit.

**DR3** used mostly RUWE > 1.4. That found many binaries, but it missed weak signals (small wobbles do not raise RUWE enough) and it preferred large spurious signals from partially resolved or contaminated sources.

**DR4** drops the RUWE cut and builds the list from samples that follow how astrometric sensitivity falls with distance and magnitude:

- distance-limited: $\varpi + 2\sigma_\varpi > 2$ mas, $\varpi > 3\sigma_\varpi$, `visibility_periods_used` > 12, `astrometric_params` = 95 (56 235 757 sources);
- magnitude-limited: $G < 16.5$, $\varpi > 0.1$ mas (63 483 560, of which 58 403 893 new);
- AGIS acceleration detections across the whole sky: $G < 18$, $\varpi/\sigma_\varpi > 20$, 2D acceleration or jerk significance > 3 (14 253 041);
- accelerations found by the resolved-pair pipeline (539 348);
- faint distant sources with `ruwe` > 1.15, 16.5 < G < 19 and clean IPD indicators (1 733 501);
- black hole companion candidates from Müller-Horn et al. (2025) (40 692).

In total 118 530 288 unique sources. The horizon is 500 pc, not 200 pc, because many systems with mass function $f(M) < 10^{-6}$ are detected beyond 200 pc. Moving from $G < 18$ to $G < 16.5$ cut the magnitude list by about four and lost 7 % of faint binaries; adding the all-sky acceleration list brought the loss down to 2.4 %.

The exoplanet pipeline has its own list (5 798 902 sources, mostly within 200 pc plus known hosts), see [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]].

## Source
- p. 591 to p. 592.

## See Also
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]
- [[07_Non-Single_Stars]]
- [[Gaia_DR4_MOC]]
