---
layout: "default"
title: "Stellar mass determination methods"
---
stellar mass is the fundamental parameter governing a star's structure, luminosity ($L \propto M^{3.5}$), and main-sequence lifetime ($t_{\rm MS} \propto M^{-2.5}$), yet for single stars mass cannot be read directly from photometry alone. four main observational routes recover stellar masses with sharply different precision.

Source 2026: [[2026_Stars_and_stellar_populations]] (Deck 6 slides 26 to 36).

## 1. eclipsing double-lined binaries (1% precision)

the gold standard (spatially unresolved spectroscopic + photometric binaries):
- radial-velocity semi-amplitudes give the mass ratio $q = K_1/K_2 = M_2/M_1$ and $a_i \sin i = \frac{K_i P}{2\pi}\sqrt{1 - e^2}$.
- eclipses constrain the orbital inclination ($i \approx 90^\circ$, $\sin i \approx 1$), breaking the $\sin^3 i$ degeneracy.
- Kepler's third law yields $M_{\rm tot} = a^3/P^2$ (in $M_\odot$, AU, yr) and exact individual masses $M_1, M_2$ down to **$\sim 1\%$** precision.

## 2. resolved visual / astrometric binaries (1 to 10% precision)

- multi-epoch imaging measures the angular semi-major axis $\alpha$, period $P$, and (with parallax/distance) physical $a$.
- Kepler's third law directly gives total mass $M_1 + M_2 = a^3/P^2$; barycentric motion or RVs separate $M_1$ and $M_2$ to **1 to 10%**.
- binary calibrations (Svechnikov & Bessonova 1998; Eker+18) underpin the empirical mass-luminosity relation $L/L_\odot \approx (M/M_\odot)^{3.5}$.

## 3. HR diagram / isochrone fitting (5 to 15% precision)

- measure color ($\to T_{\rm eff}$), metallicity $[\text{Fe/H}]$, and apparent magnitude + distance ($\to L$).
- project onto stellar evolutionary tracks or isochrones; achieves **5 to 15%** precision, but remains **model-dependent** (sensitive to mixing length, overshooting, opacities, and $[\text{Fe/H}]$).

## 4. spectroscopy via surface gravity (20 to 40% precision)

- hydrostatic equilibrium links surface gravity $g = GM/R^2$ to photospheric gas pressure, producing Lorentzian pressure-broadened wings alongside Gaussian thermal Doppler cores (**Voigt profile** $V(x;\sigma,\gamma) = \int_{-\infty}^{+\infty} G(x';\sigma) L(x-x';\gamma)\,dx'$).
- fitting synthetic model grids (Kurucz/ATLAS, MARCS, PHOENIX) returns $T_{\rm eff}$, $\log g$, and $[\text{Fe/H}]$.
- combining $g = GM/R^2$ with Stefan-Boltzmann $L = 4\pi R^2 \sigma T_{\rm eff}^4$ eliminates radius $R$:

$$\boxed{\, M = \frac{L\,g}{4\pi G \sigma T_{\rm eff}^4}, \qquad \frac{\sigma_M}{M} = \sqrt{\left(\frac{\sigma_g}{g}\right)^2 + \left(\frac{\sigma_L}{L}\right)^2 + \left(4\frac{\sigma_T}{T_{\rm eff}}\right)^2} \,}$$

- because $\log g$ uncertainties are typically $0.1\text{--}0.3\text{ dex}$ ($\sim 25\text{--}100\%$ in $g$) and temperature errors enter with factor $4$, spectroscopic masses suffer **20 to 40%** errors. (Other complementary routes include gravitational microlensing and asteroseismology.)

## course figure

![obs26 stars-35](../../assets/images/obs26_stars-35.png)
*Comparison of the four primary stellar mass determination methods (Observational Astrophysics 2026, slide 35).*

## see also

- [[Mass-luminosity relation]]
- [[Dynamic parallax and eclipsing binaries]]
- [[HR diagram]]
- [[Stellar scaling relations]]
