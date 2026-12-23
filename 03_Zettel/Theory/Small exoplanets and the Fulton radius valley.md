---
layout: "default"
title: "Small exoplanets and the Fulton radius valley"
---
the California-Kepler Survey (CKS, Fulton et al. 2017) revealed that close-in exoplanets ($P < 100\text{ days}$) are not uniformly distributed in size, but exhibit a sharp bimodal distribution with an empty valley at:

$$R_p \approx 1.75 R_\oplus$$

## the two distinct populations

1. **super-Earths ($R_p \approx 1.0 - 1.5 R_\oplus$)**: rocky, bare terrestrial cores with bulk densities consistent with iron-silicate Earth-like compositions.
2. **sub-Neptunes ($R_p \approx 2.0 - 3.5 R_\oplus$)**: rocky cores enveloped by a primordial hydrogen/helium gas envelope comprising $\sim 1 - 3\%$ of the total planet mass, which doubles the apparent optical radius.

planets of intermediate size ($1.5 - 2.0 R_\oplus$) are virtually non-existent at short orbital periods.

## physical mechanisms driving envelope loss

two primary physical models explain the radius valley:

### 1. photoevaporation (external XUV radiation)
during the first $100\text{ Myr}$, stellar EUV and X-ray radiation photoionizes the upper envelope, launching a hydrodynamic Parker-like planetary wind:

$$\dot{M}_{\text{photo}} = \frac{\epsilon \pi R_p R_{\text{XUV}}^2 F_{\text{XUV}}}{G M_p}$$

for planets with envelope masses $\lesssim 1\%$, the envelope is stripped entirely down to the bare rocky core, shifting the planet into the super-Earth peak.

### 2. core-powered mass loss (internal geothermal heat)
Ginzburg et al. (2018) showed that residual heat from the cooling core after formation ($L_{\text{core}} \sim E_{\text{thermal}} / t_{\text{cool}}$) can blow away low-mass envelopes spontaneously on gigayear timescales without requiring high stellar XUV fluxes.

both mechanisms predict a negative slope in the period-radius plane ($R_{\text{valley}} \propto P^{-0.11}$), matching observational measurements from CKS and Gaia DR2/DR3.

## from the lecture of 19 October 2026 (Piotto)

- sample shown. planets with $R < 5\,R_\oplus$ and $P < 100$ d, almost all from Kepler. double peak with the dip between **1.5 and 1.8 $R_\oplus$**. first shown around 2013, updated in 2017 by the same group.
- three families of explanation.
  1. **photoevaporation**. close-in planets are hit by the strong wind and radiation of the star. a small H/He envelope puffs the radius, so removing it shrinks the planet. he called it surely one of the most important effects.
  2. **cooling of the core**. the heat lost by the cooling planet evaporates the outer H/He (core-powered mass loss). must contribute too.
  3. **formation**. in the first million years gas may be blown out of the inner nebula, so inner planets accrete less gas and stay small, while beyond the snow line planets grow larger.
- **update of early 2026**. the valley is still there, a little filled. it depends on the **age** of the planets and on the **period** (towards formation). probably a combination.

### the slides (deck of 19 October 2026)

![exo 2026-10-19 p10 fulton radius valley](../../assets/images/exo_2026-10-19_p10_fulton_radius_valley.png)

- Fulton et al. (2017), Kepler, $P < 100$ d. planets **per star**, so already corrected for completeness. peaks near 1.3 $R_\oplus$ (about 0.08 per star) and 2.4 $R_\oplus$ (about 0.10), dip near 1.8 $R_\oplus$ (about 0.035).
- slide text. deficit between **1.5 and 1.8 $R_\oplus$** (caption 1.5 to 2). super-Earths rocky with $R \lesssim 1.9\,R_\oplus$, sub-Neptunes with volatile envelopes and $R \gtrsim 2\,R_\oplus$. the location varies with period and host star.

![exo 2026-10-19 p11 valley explanations](../../assets/images/exo_2026-10-19_p11_valley_explanations.png)

| explanation | physical origin | status on the slide |
|---|---|---|
| photoevaporation | stellar X-ray and EUV heat drive H/He escape | leading evolutionary mechanism |
| core-powered loss | interior cooling and stellar heating drive escape | efficiency disputed |
| early boil-off | disk dispersal removes the pressure confining the atmosphere | sets the initial gas content |
| primordial gas accretion | core growth and cooling give different gas inventories | valley may arise at formation |
| water-rich formation | migrated water-rich planets develop steam layers | composition can also split sizes |

references on the slide. Owen and Schlichting (2024), Tang et al. (2024), Nielsen et al. (2025), Chakrabarty et al. (2026).

![exo 2026-10-19 p12 kamulali valley age](../../assets/images/exo_2026-10-19_p12_kamulali_valley_age.png)

- **Kamulali et al. 2026, A&A 707, A41.** revised radii with median relative error 0.05 instead of 0.10 from the archive, which sharpens the valley.
- valley slope in the radius-period plane $\alpha_{\rm rv} = -0.12^{+0.02}_{-0.01}$, i.e. $R_{\rm valley} \propto P^{-0.12}$, the same sign and size as the $P^{-0.11}$ quoted above.
- super-Earth to sub-Neptune ratio rises with age, $0.51^{+0.11}_{-0.08}$ below 3 Gyr to $0.64^{+0.11}_{-0.11}$ above. the valley becomes shallower and shifts to larger radii.
- their reading. change over **gigayears** means prolonged atmospheric loss, consistent with **core-powered mass loss** (photoevaporation is mostly over after ~100 Myr). in voice Piotto linked the age trend to photoevaporation, so give the slide's version at the exam and say why.
- why it is not yet decisive (my note). the two ratios differ by $0.13$ with errors of about $0.1$ each, so the change is about one sigma. the shift of the valley is the stronger part of the argument.
- consequence. the radius, and maybe the mass, evolve in time, so planet ages matter for the basic parameters and not only for atmospheres. PLATO ages from asteroseismology ([[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]]).
- source. 2026-10-19 Exoplanetary Astrophysics, see also [[Observed exoplanet distributions in radius, mass, distance and eccentricity, and their biases]].

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[04_Small_Planets_and_Host_Star_Correlations]]
- [[Exoplanet demographic distributions and survey completeness]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]



## Vault Connections

- **Prof source**: lecture_19_10_2026.pdf, slides 10 to 11 and lecture_EP_20_10_2025.pdf, slide 5

## Linked References

- [[Exoplanet demographic distributions and survey completeness]]
- [[Exoplanetary_Astrophysics_MOC]]


