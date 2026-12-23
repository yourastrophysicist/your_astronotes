---
layout: "default"
title: "Gaia DR4 acceleration solutions, a 10-parameter model with orthogonalised acceleration and jerk terms"
---
# Gaia DR4 acceleration solutions, a 10-parameter model with orthogonalised acceleration and jerk terms

When a star has a companion whose orbital period is much longer than the 5.5-year DR4 baseline, the photocentre traces a gently curved arc rather than a closed ellipse. To detect such long-period systems across the entire sky, AGIS computes a 10-parameter acceleration model (5 standard astrometric parameters, 2 acceleration terms, 2 jerk terms, plus pseudocolour).

Inside the brackets of the standard Gaia-centric coordinate direction equation, four extra kinematic terms are added:

$$+\tfrac{1}{2}\big[(t_B - t_\mathrm{ep})^2 - T_A^2\big](\mathbf p\dot\mu_{\alpha*} + \mathbf q\dot\mu_\delta + \mathbf r\dot\mu_r) + \tfrac{1}{6}\big[(t_B - t_\mathrm{ep})^2 - T_B^2\big](t_B - t_\mathrm{ep})(\mathbf p\ddot\mu_{\alpha*} + \mathbf q\ddot\mu_\delta + \mathbf r\ddot\mu_r),$$

where $\dot\mu$ is the proper-motion acceleration (mas yr$^{-2}$), $\ddot\mu$ is the jerk or derivative of acceleration (mas yr$^{-3}$), and $t_B$ is the barycentric epoch relative to the reference epoch $t_\mathrm{ep} = \text{J2017.5}$.

The constants $T_A$ and $T_B$ are chosen to orthogonalise the quadratic and cubic polynomials against the constant position and linear proper-motion terms for uniform time sampling over a span $T$:

$$T_A^2 = \frac{T^2}{12}, \qquad T_B^2 = \frac{3T^2}{20}.$$

For the DR4 span $T = 1928$ days, the exact optimum is $T_A = 1.52$ yr and $T_B = 2.044$ yr; DR4 adopts the exact round values $T_A = 1.5$ and $T_B = 2.0$ Julian years. Because of this orthogonalisation, the tabulated position at J2017.5 is the mid-point of the fitted positions at J2016.0 and J2019.0, and the tabulated proper motion is the mean motion between J2015.5 and J2019.5.

In DR4, these 10-parameter solutions (`astrometric_params = 2015`) were computed at TU Dresden for 2.793 billion sources, yielding 1.716 billion valid solutions. A high-quality subset of 14 253 041 sources (p. 373; p. 374 prints 14.23 million, check) was delivered to the NSS pipeline as candidates, selected with $\varpi > 0.5$ mas, $G < 18$, a 3-sigma acceleration or jerk, `visibility_periods_used > 11`, maximum semi-axis of the 9D error ellipsoid $< 100$ mas, and $\varpi/\sigma_\varpi > 20$. Running accelerations across the full catalogue reduced the loss of genuine long-period binaries in NSS from 7% to 2.4%.

## Source
- DR4 documentation, chapter 4: acceleration model and $T_A, T_B$ definitions p. 317, full-catalogue processing and NSS delivery pp. 371 to 374.
- DR4 documentation, chapter 11: NSS input list and JerkColour p. 592, p. 594.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration]]
- [[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]
- [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]
- [[Gaia_DR4_MOC]]
