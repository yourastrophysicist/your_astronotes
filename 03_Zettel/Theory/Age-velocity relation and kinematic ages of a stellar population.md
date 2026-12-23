---
layout: "default"
title: "Age-velocity relation and kinematic ages of a stellar population"
---
# Age-velocity relation and kinematic ages of a stellar population

Disc stars are born on nearly circular orbits with a small velocity dispersion. Over time, encounters with molecular clouds, spiral arms and other structures heat them. The total velocity dispersion of a population therefore grows with its age. This "kinematic heating" is called the age-velocity relation (AVR). You cannot date one star this way, but you can date a group of stars.

DPACP-211 uses the Aumer & Binney (2009) form (Eq. 6, p. 17):
$$\sigma_\mathrm{tot} = \nu_{1,0}\left(\frac{\tau+\tau_1}{10+\tau_1}\right)^\beta,\qquad \sigma_\mathrm{tot} = (\sigma_U^2+\sigma_V^2+\sigma_W^2)^{1/2},$$
with $55.179 < \nu_{1,0} < 57.975$ km s$^{-1}$, $0.148 < \tau_1 < 0.261$ Gyr and $0.349 < \beta < 0.385$ (ranges quoted from Aumer & Binney's Table 2). $\tau$ is in Gyr.

Inverting it (my step):
$$\tau = (10+\tau_1)\left(\sigma_\mathrm{tot}/\nu_{1,0}\right)^{1/\beta} - \tau_1 .$$
Since $d\ln\tau/d\ln\sigma \approx 1/\beta \approx 2.7$, a 10% error in the dispersion becomes about a 27% error in age. In practice the model parameters, mainly $\beta$, dominate the error, not the measurement noise. In DPACP-211, $\beta$ was varied from 0.25 to 0.50, and this was the largest error term.

Points to keep in mind:
- The relation is for the thin disc only. Thick disc and halo stars must be removed first. DPACP-211 uses a thin disc probability (Kordopatis et al. 2013) and drops BANYAN moving-group members.
- The dispersion needs full 3-D velocities, so the sample is limited to stars with radial velocities.
- Very precise astrometry makes the Monte Carlo error on $\sigma_\mathrm{tot}$ unrealistically small. Add model errors in quadrature.
- A weighted dispersion (weights $\lvert W_i\rvert$, half weight on the $W$ term, Eq. 8 of DPACP-211) is a common variant. The difference between the two gives another error term.

DR4 result: for GBMS M dwarfs the kinematic age is about constant over 3000-3600 K, with an insignificant inflection near 3300 K. It rises below 3000 K, with large errors (p. 17). In the low-α sample the age increases with [α/Fe] (p. 18).

## Source
- DPACP-211, Sect. 7.1-7.2, pp. 17-18

## See Also
- [[DPACP-211_Bottom_of_the_Main_Sequence]]
- [[Proper motion and stellar kinematics]]
- [[Stellar kinematics measurements]]
