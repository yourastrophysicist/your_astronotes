---
layout: "default"
title: "ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion"
---
# ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion

The ESP-CS module of Gaia DR4 Apsis fits BP/RP spectra with a magnetospheric accretion model and returns, for 2 947 118 sources, the photospheric Teff, log g, [Fe/H], $A_0$, a mass accretion rate `massaccrrate_espcs` and a filling factor `accrfillfactor_espcs`. The model spectrum is
$$F_\lambda = (1-f)F_{\text{quiet},\lambda} + fF_{\text{acc},\lambda},$$
where the accretion column adds a heated photosphere at $T_{hp} = (3F_\text{acc}/4\sigma)^{1/4}$ plus post-shock and pre-shock emission. Infall from $R_M \approx 5.5R$ gives $L_\text{acc} = \zeta G\dot MM/R$ with $\zeta = 1 - R/R_M$.

The catch: the fit returns non-zero accretion for many stars that are not classical T Tauri stars (CTTS). The documentation does not fully explain why (training data, degeneracies, contaminants).

The fix uses two temperatures. GSP-Phot has no accretion component, so it reads the UV excess from the hot spots as a hotter photosphere. ESP-CS models the excess and returns the quiet-photosphere Teff. For a real accretor the two disagree; for a normal star they agree. Kernel densities of known CTTS (CASPAR) and non-CTTS in the (Teff ESP-CS, Teff GSP-Phot) plane give a probability, approximated by four Gaussians:
$$p(x,y) = \sum_{k=1}^{4}A_k e^{Q_k(x,y)},\quad x = \frac{T^\text{ESP-CS}_\text{eff} - 2600}{2400},\quad y = \frac{T^\text{GSP-Phot}_\text{eff} - 2000}{12400},$$
$Q_k = a_k(x-x_k)^2 + b_k(x-x_k)(y-y_k) + c_k(y-y_k)^2$, coefficients in Table 16.23 of the documentation.

$p_\text{CTTS}$ is not stored in the archive. It has to be computed (CU8 notebook on the DR4 tools page). No threshold is recommended. Only 20 992 of the 2 947 118 sources have $p_\text{CTTS} \ge 0.1$, which shows how many raw accretion rates are not accretion.

General lesson: when a model has a component the data cannot exclude, a second model without that component is a cheap test of whether the component is needed.

For exoplanet work this matters when selecting young hosts: an accretion rate alone is not evidence of a disc.

## Source
- Gaia DR4 documentation, Sect. 16.3.8: model pp. 1120 to 1126, CTTS probability and Table 16.23 pp. 1127 to 1128, results p. 1239.

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[DPACP-239_Emission-Line_Stars]]
- [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]]
- [[Protoplanetary disk evolution and core accretion paradigm]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[Gaia_DR4_MOC]]
