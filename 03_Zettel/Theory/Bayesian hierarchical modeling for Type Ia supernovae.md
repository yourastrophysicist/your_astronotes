---
layout: "default"
title: "Bayesian hierarchical modeling for Type Ia supernovae"
---
# Bayesian hierarchical modeling for Type Ia supernovae

Type Ia Supernovae (SNIa) serve as standardizable candles across cosmological distances. While classical approaches fit empirical light-curve relations via ad-hoc $\chi^2$ minimization, rigorous cosmology requires Bayesian Hierarchical Modeling (BHM) to self-consistently account for heteroscedastic covariances, intrinsic dispersion, and Malmquist selection truncation.

## The Tripp Standardization Relation

Observed peak B-band apparent magnitude $m_B$ is standardized using light-curve stretch $x_1$ and color $c$ (Tripp 1998):

$$\mu_{\rm obs} = m_B - M_0 + \alpha x_1 - \beta c$$

where $M_0$ is the absolute magnitude, $\alpha$ is the stretch-luminosity slope, $\beta$ is the color-luminosity slope, and $\mu = 5\log_{10}(d_L / 10\text{pc})$ is the cosmological distance modulus.

### Failures of Classical Chi-Squared Fitting
1. **Measurement errors in independent variables**: Both $x_1$ and $c$ possess significant observational noise, violating standard regression assumptions.
2. **Correlated errors**: For each supernova, the photometric fitter (SALT2 / SALT3) outputs a $3 \times 3$ error covariance matrix $C_i$ between $(m_B, x_1, c)$.
3. **Malmquist bias**: Magnitude-limited surveys preferentially detect unusually bright supernovae near the flux limit, skewing the Hubble diagram toward acceleration.

## The Three-Level Hierarchical Model

A Bayesian Hierarchical Model decomposes the physical system into three coupled levels structured as a Directed Acyclic Graph (DAG). The graph of the model taught in the course is Fig. 1 of March et al. 2011:

![march2011 fig1 bhm graph](../../assets/images/march2011_fig1_bhm_graph.png)

*March et al. 2011, MNRAS 418, 2308, Fig. 1 ([arXiv:1102.3237](https://arxiv.org/abs/1102.3237), local PDF p. 6). Red, the parameters and hyperparameters ($\mathscr C$ is the cosmology, $\Omega_m$, $\Omega_\Lambda$ or $w$). Blue, the latent true values of each supernova. Green, the observed data (hats). Solid arrows are probabilistic links, dashed arrows deterministic ones: $m_{Bi}^\ast = \mu_i(z_i, \mathscr C) + M_i - \alpha x_{1i} + \beta c_i$ exactly.*

- **Top level (red).** Cosmology $\mathscr C$, the calibration $\alpha, \beta$, and the population hyperparameters $(M_0, \sigma_\mu^{\rm int})$, $(x_\star, R_x)$, $(c_\star, R_c)$.
- **Middle level (blue).** For each SN the true $z_i$, $x_{1i}$, $c_i$, $M_i$, each drawn from its Gaussian population (solid arrows), and the true $\mu_i$ and $m_{Bi}^\ast$, fixed by them (dashed arrows).
- **Bottom level (green).** The measured $\hat z_i$, $\hat x_{1i}$, $\hat c_i$, $\hat m_{Bi}^\ast$, Gaussian around the true values with the SALT2 covariance $\hat C_i$.
- Note that $z_i$ has no hyperparameter above it. The redshift prior is implicitly flat ([[Observed against true redshift in a hierarchical model, when the Gaussian swap is allowed]]), and there is no selection node, so this model has no Malmquist correction.
- **Notation warning.** In the subsections below hats mark the *true* values. In the course and in March et al. hats mark the *observed* ones.

### Level 3: Observational Likelihood
Conditioned on the latent true properties $\hat{v}_i = (M_i^t, x_{1, i}^t, c_i^t)$, the observed data $v_i = (m_{B, i}, x_{1, i}, c_i)$ follows a multivariate Gaussian:

$$p(v_i \mid \hat{v}_i, C_i) = \frac{1}{(2\pi)^{3/2} \lvert C_i\rvert^{1/2}} \exp\left[ -\frac{1}{2} (v_i - \hat{v}_i)^T C_i^{-1} (v_i - \hat{v}_i) \right]$$

### Level 2: Latent Population Prior
The true properties are drawn from an underlying parent population:

$$x_{1, i}^t \sim \mathcal{N}(\bar{x}_1, \sigma_{x_1}^2), \quad c_i^t \sim \mathcal{N}(\bar{c}, \sigma_c^2)$$

$$M_i^t \sim \mathcal{N}\left( M_0 - \alpha x_{1, i}^t + \beta c_i^t, \sigma_{\rm int}^2 \right)$$

where $\sigma_{\rm int}$ is the fundamental intrinsic scatter of Type Ia supernovae.

### Level 1: Selection Effects (Malmquist Correction)
The probability that a supernova enters the survey catalog depends on a selection probability function $S(m_B)$. The normalized likelihood is:

$$p(v_i \mid \hat{v}_i, \text{detected}) = \frac{p(v_i \mid \hat{v}_i) S(m_{B, i})}{\int p(v' \mid \hat{v}_i) S(m_B') \, dv'}$$

## Analytical Marginalization over Latent Variables

Because all conditional distributions are Gaussian, the high-dimensional latent variables $\hat{v}_i$ can be integrated out analytically using Schur complement Gaussian identities.

The marginalized distance modulus $\mu_i = m_{B, i} - M_0 + \alpha x_{1, i} - \beta c_i$ follows an effective 1D Gaussian likelihood:

$$-2\ln \mathcal{L} = \sum_{i=1}^{N_{\rm SN}} \left[ \frac{\left( \mu_i - \mu_{\rm cosmo}(z_i; \Omega_m, w) \right)^2}{\sigma_{i, \rm tot}^2} + \ln \sigma_{i, \rm tot}^2 \right]$$

where the total propagated variance is:

$$\sigma_{i, \rm tot}^2 = \sigma_{\rm int}^2 + \sigma_{\mu, \rm cosmo}^2 + w^T C_i w$$

with projection vector $w = (1, \alpha, -\beta)^T$.

This model delivers completely debiased, robust cosmological constraints from modern datasets (Pantheon+, DES-SN5YR).

## Course version, March et al. 2011 (lectures of 23 and 25 Nov 2026)

The model taught in class differs from the generic form above in three ways.

- **Population priors.** $M_i \sim \mathcal N(M_0, (\sigma_\mu^{\rm int})^2)$, $x_{1i} \sim \mathcal N(x_\star, R_x^2)$, $c_i \sim \mathcal N(c_\star, R_c^2)$, independent. Stretch and colour enter through the theory delta $m_{Bi}^\ast = \mu_i + M_i - \alpha x_{1i} + \beta c_i$, not through the mean of $M_i$. Locations flat, widths flat in log (Jeffreys).
- **No selection effects.** March et al. 2011 do not model Malmquist bias. Selection was added in later BHMs (e.g. Rubin et al. 2015, UNITY).
- **$H_0$ absorbed.** Only $\mathcal M$ is constrained ([[Degeneracy between H0 and the SN Ia absolute magnitude]]). Latent redshifts carry $\mathcal N(z \mid \hat z, \sigma_z)$, which hides a flat redshift prior ([[Observed against true redshift in a hierarchical model, when the Gaussian swap is allowed]]).

Dimension count. $4N$ latent variables ($M_i$, $c_i$, $x_{1i}$, $z_i$) plus 5 hyperparameters ($M_0$, $x_\star$, $c_\star$, $R_x$, $R_c$), so a $4N + 5$ dimensional integral. After the Gaussian integrals the MCMC runs over 7 parameters, $\Omega_m$, $\Omega_\Lambda$, $\alpha$, $\beta$, $\sigma_\mu^{\rm int}$, $R_x$, $R_c$.

![march2011 fig4 chi2 vs bhm](../../assets/images/march2011_fig4_chi2_vs_bhm.png)

*March et al. 2011, Fig. 4 (local PDF p. 12). One simulated set of 288 SNe Ia, truth as the yellow star. Filled blue, BHM marginal posterior (68% and 95%). Red lines, $\chi^2$ profile likelihood. Left $\Omega_m$ against $\Omega_\Lambda$ ($w = -1$), right $\Omega_m$ against $w$ (flat).*

Results on mock catalogues (slide 183). The BHM reduces the mean squared error of every parameter by 1.4 to 2.9 and the bias of $\alpha$, $\beta$, $\sigma_\mu^{\rm int}$ by about 2.5 to 3, but the bias on $\Omega_\Lambda$ ($\Lambda$CDM) and on $w$ ($w$CDM) is larger than with $\chi^2$. So "completely debiased" above overstates it.

Toy version of the same structure: [[Straight line through the origin with errors on both axes, the toy Bayesian hierarchical model]]. Lecture notes: 2026-11-25, 2026-11-23.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[09_Bayesian_Hierarchical_Models_for_Type_Ia_Supernovae]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Generalized least squares and correlated measurement errors]]



## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 158 to 183

## Linked References

- [[Astro-Statistics_and_Cosmology_MOC]]


