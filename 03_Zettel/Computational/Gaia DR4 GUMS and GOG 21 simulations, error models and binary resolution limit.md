---
layout: "default"
title: "Gaia DR4 GUMS and GOG 21 simulations, error models and binary resolution limit"
---
# Gaia DR4 GUMS and GOG 21 simulations, error models and binary resolution limit

Gaia DR4 publishes version 21 of the **Gaia Universe Model Snapshot (GUMS)** (intrinsic, error-free sky properties) and the **Gaia Object Generator (GOG)** (simulated catalogue observations scaled to the 66-month DR4 baseline) across five archive tables: `gum_mw`, `gum_galaxy`, `gum_qso`, `gum_sn`, and `gaia_source_simulation` (doc p. 166, p. 182).

## Core GOG 21 error models
- **Parallax uncertainty** (eq. 2.10, p. 183):
$$\sigma_\varpi = m\,g_\varpi\sqrt{\frac{\sigma_\eta^2}{N_{\mathrm{eff}}} + \frac{\sigma_{\mathrm{cal}}^2}{N_{\mathrm{transit}}}}, \qquad g_\varpi = \frac{1.47}{\sin 45^\circ}, \quad m = 1.2,$$
where $\sigma_\eta$ is the single-CCD Cramer-Rao centroid error, $N_{\mathrm{eff}} = N_{\mathrm{strip}} N_{\mathrm{transit}}$, and $\sigma_{\mathrm{cal}} = \sigma_{\mathrm{cal,CCD}}/\sqrt{9}$. Sky-averaged ratios: $\sigma_\alpha = 0.787\sigma_\varpi$, $\sigma_\delta = 0.699\sigma_\varpi$, $\sigma_{\mu_\alpha} = 0.556\sigma_\varpi$, $\sigma_{\mu_\delta} = 0.496\sigma_\varpi$.
- **Photometric uncertainty** (eqs. 2.11-2.15, p. 184): Combines single-CCD error $\sigma_{p,j}(G, V-I_C)$ with $\sigma_{\mathrm{cal}} = 4\ \mathrm{mmag}$ across $N_{\mathrm{transit}}$ transits ($m=1.2$ for $G$, $1.0$ for BP/RP).
- **Radial velocity uncertainty** (eq. 2.16, p. 184): $\sigma_{V_{\mathrm{rad}}}[\mathrm{km\ s}^{-1}] = 1 + b\,e^{a(V-12.7)}$ for $G_{\mathrm{RVS}} \le 16$, with spectral-type constants $(a, b)$ in Table 2.9.
- **Binary angular resolution threshold** (eq. 2.18, p. 185): Pairs are resolved if separation exceeds $\rho$ (mas):
$$\log(\rho/0.71) = 2.24 + 0.56\log\sigma_F + 0.076\,\Delta G + 0.018\,\Delta G^2, \qquad \sigma_F = \sqrt{10^{2(0.209 G - 4.899)} + 0.027^2}.$$

## Known limitations
GOG 21 runs source-by-source (no crowding or window-overlap effects), sets astrophysical parameter errors to zero, and v21.0.1 has more outliers than expected (p. 182, p. 185). Use it for quick selection-function and detectability checks, then validate against real DR4 error distributions.

## Source
- Gaia DR4 documentation, release 1.0, Chapter 2, Sections 2.1-2.4 (doc pp. 166-185).

## See Also
- [[02_Simulated_Data_and_Pre-processing]]
- [[Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons]]
- [[Gaia_DR4_MOC]]
