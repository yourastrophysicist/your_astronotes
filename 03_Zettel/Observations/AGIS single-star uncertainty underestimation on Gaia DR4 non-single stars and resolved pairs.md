---
layout: "default"
title: "AGIS single-star uncertainty underestimation on Gaia DR4 non-single stars and resolved pairs"
---
# AGIS single-star uncertainty underestimation on Gaia DR4 non-single stars and resolved pairs

Single-star AGIS uncertainties in `all_source_astrometry` and joint NSS uncertainties in `nss_two_body_orbit`, `nss_acceleration_astro`, and `nss_resolved_pair` are **not on the same error scale** and must never be compared at face value.

## Unresolved astrometric binaries (DPACP-216)

For unresolved binaries (`Orbital` + `AstroSpectroSB1`), the variance of the difference $\Delta = \varpi_{\rm NSS} - \varpi_{\rm AGIS}$ is $\sigma_\Delta^2 = \sigma_{\rm NSS}^2 + \sigma_{\rm AGIS}^2 - 2\rho\,\sigma_{\rm NSS}\sigma_{\rm AGIS}$. Calibrating the correlation on tiny orbits ($a_0 < 0.05$ mas, 2 515 sources) yields $\rho \approx 0.51$ ($\varpi$), $0.21$ ($\mu_{\alpha^\star}$), and $0.41$ ($\mu_\delta$). With $\rho$ included, the running MAD of $\Delta/\sigma_\Delta$ climbs with brightness, RUWE, and $a_0$, showing that **AGIS underestimates true uncertainties on NSS stars by a factor of $\sim 3$ for bright stars and $> 5$ on proper motions at long periods**. The cause is AGIS's joint determination of observation weighting and excess noise under a single-star assumption.

![gdr4 p216 nss vs agis](../../assets/images/gdr4_p216_nss_vs_agis.png)
*Fig. E.1 of DPACP-216, p. 17. Correlation-scaled NSS-minus-AGIS parallax and RA proper-motion differences vs $G$, pseudocolour, and RUWE; the blue running MAD reaches $\sim 3$ to $> 5$, showing AGIS error underestimation.*

## Resolved pairs (DPACP-299)

In `nss_resolved_pair`, astrometric jitter is re-derived from the joint two-star fit rather than inherited from AGIS. Consequently, pair parallax uncertainties are **1.25x (`FX`) to 1.61x (`JK`/`DJ`) larger** than the primary's AGIS uncertainty (while 0.16-0.85x smaller than the secondary's, whose AGIS fit loses transits to window truncation). Because the resolved-pair eligibility cut $\varpi/\sigma_\varpi \ge 20$ for acceleration and jerk models was calibrated on AGIS errors, evaluating it on the more conservative pair errors demotes genuine accelerating pairs into `FX` (37 545 of which match `Orbital`/`OrbitalPoorlyConstrained` in `nss_two_body_orbit`) or `LN`.

## Source
- DPACP-216, Sect. 3.4, p. 9 and Fig. E.1, p. 17
- DPACP-299, Sect. 5.1, pp. 6-8, Sect. 6.2, p. 10, and Appendix B, p. 24

## See Also
- [[DPACP-216_Astrometric_Binaries]]
- [[DPACP-299_Astrometry_of_Resolved_Pairs]]
- [[07_Non-Single_Stars]]
- [[Gaia_DR4_MOC]]
- [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]]
