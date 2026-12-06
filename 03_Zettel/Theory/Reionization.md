---
layout: "default"
title: "Reionization"
---
**cosmic reionisation** is the phase transition between $z \sim 20$ and $z \sim 6$ during which ultraviolet photons from the first stars and galaxies ionised the neutral intergalactic hydrogen left over from recombination, ending the cosmic Dark Ages.

## definition

Wikipedia ([Reionization](https://en.wikipedia.org/wiki/Reionization)): reionization is the process that caused the matter in the universe to reionize after the lapse of the dark ages, representing the second of two major phase transitions of gas in the universe.

the professor (course notes, Section 9, Sections 9.1-9.2, pp. 9.3-9.16): reionisation is constrained jointly by the Gunn-Peterson trough in $z > 6$ quasar spectra (marking completion at $z \approx 6$), the CMB Thomson optical depth $\tau$ (fixing the midpoint at $z_{\rm reion} \approx 7.7$), and the upcoming 21 cm hyperfine line of neutral hydrogen.

## the Gunn-Peterson optical depth (notes pp. 9.8-9.11)

a photon emitted blueward of rest-frame Ly$\alpha$ ($\lambda_\alpha = 1215.67\,\text{Å}$) redshifts into resonance along the line of sight. In the narrow-resonance approximation ($\sigma_\alpha(\nu) = \frac{\pi e^2}{m_e c} f_{12}\,\delta(\nu - \nu_\alpha)$, $f_{12} = 0.4162$) with $dl = c\,dt = c\,dz/[(1+z)H(z)]$ and $d\nu/\nu = dz/(1+z)$:
$$\tau_{\rm GP}(z) = \frac{\pi e^2 f_{12}\lambda_\alpha}{m_e c}\,\frac{n_{\rm HI}(z)}{H(z)} \approx 4.9\times 10^5\,x_{\rm HI}\left(\frac{\Omega_b h^2}{0.022}\right)\left(\frac{\Omega_m h^2}{0.14}\right)^{-1/2}\left(\frac{1+z}{7}\right)^{3/2}$$
because the prefactor is $\sim 5\times 10^5$, even a tiny neutral fraction $x_{\rm HI} \sim 10^{-4}$ yields $\tau_{\rm GP} \approx 50$ and complete flux blackout ($e^{-\tau} \approx 0$). Conversely, transmitted flux at $z < 5.5$ proves $x_{\rm HI} < 10^{-5}$.

![becker_GP_trough.png](../../assets/images/becker_GP_trough.png)
*Keck/ESI spectrum of the $z = 6.28$ quasar SDSS J1030+0524 showing complete absorption (the Gunn-Peterson trough) immediately blueward of Ly$\alpha$ emission (Becker et al. 2001, arXiv:astro-ph/0108097).*

![fan_optical_depth.png](../../assets/images/fan_optical_depth.png)
*Effective Ly$\alpha$ optical depth $\tau_{\rm eff}$ vs redshift from 19 SDSS quasars (course notes Fig. 9.4, p. 9.10), rising sharply above $z \approx 5.7$ as reionisation finishes (Fan et al. 2006, arXiv:astro-ph/0512082).*

## CMB optical depth $\tau$ and 21 cm cosmology

- **CMB Thomson optical depth:** $\tau = \int n_e \sigma_T c\,dt$. Planck 2018 measures $\tau = 0.054 \pm 0.007$ (from the low-$\ell$ EE bump), corresponding to an instantaneous reionisation midpoint at $z_{\rm reion} = 7.7 \pm 0.7$.
- **21 cm hyperfine line ($\lambda = 21.1$ cm, $\nu = 1420.4$ MHz, notes Section 9.1, pp. 9.3-9.6):** differential brightness temperature against the CMB is
  $$\delta T_b(z) \approx 27\,x_{\rm HI}(1 + \delta_b)\left(1 - \frac{T_\gamma}{T_S}\right)\left(\frac{1+z}{10}\right)^{1/2}\,\text{mK}$$
  where spin temperature $T_S$ is coupled to gas kinetic temperature $T_K$ via collisions ($x_c$, Dark Ages $z \sim 30-200$) and resonant Ly$\alpha$ scattering ($x_\alpha$, Wouthuysen-Field effect at Cosmic Dawn $z \sim 15-25$), before X-ray heating drives $\delta T_b > 0$ (emission) and UV reionisation drives $x_{\rm HI} \to 0$.
- **sources and He II reionisation:** faint, young star-forming galaxies at $z = 6-15$ provide the bulk of H I ionising photons (requiring escape fraction $f_{\rm esc} \sim 10\%-20\%$); harder quasar UV later drives He II reionisation ($\text{He}^+ \to \text{He}^{2+}$) around $z \sim 3$.

![pritchard_loeb_21cm_fig1.png](../../assets/images/pritchard_loeb_21cm_fig1.png)
*Global 21 cm differential brightness temperature $\delta T_b$ across the Dark Ages, Cosmic Dawn (Wouthuysen-Field trough), X-ray heating, and Reionisation (Pritchard & Loeb 2012, arXiv:1109.6012).*

## what the professor stresses

- why $\tau_{\rm GP}$ saturates at $x_{\rm HI} \sim 10^{-4}$, making quasar spectra sensitive only to the tail end ($z \approx 6$) of reionisation (notes pp. 9.9-9.12).
- the complementarity of Gunn-Peterson ($z_{\rm end} \approx 6$), Planck $\tau$ ($z_{\rm mid} \approx 7.7$), and 21 cm tomography ($z = 6-30$, notes pp. 9.3-9.12).
- the ionising-photon budget and escape fraction $f_{\rm esc}$ from early star-forming galaxies vs quasars (notes pp. 9.13-9.16, 9.27-9.29).

## likely oral questions

- *why does $x_{\rm HI} = 10^{-4}$ produce total blackout in a $z = 6$ quasar spectrum?* because the resonant Ly$\alpha$ cross-section is enormous, giving a prefactor $\approx 5\times 10^5$ in $\tau_{\rm GP} \approx 5\times 10^5 x_{\rm HI}$, so $x_{\rm HI} = 10^{-4}$ already gives $\tau \approx 50$.
- *what physical mechanism creates the deep 21 cm absorption trough at Cosmic Dawn ($z \sim 15-20$)?* the Wouthuysen-Field effect: Ly$\alpha$ photons from the first stars recouple the spin temperature $T_S$ to the adiabatically cooled gas temperature $T_K \ll T_\gamma$, producing strong absorption against the CMB.

## where it goes wrong

- claiming that seeing a Gunn-Peterson trough at $z = 6.3$ proves the IGM is $100\%$ neutral there; it only proves $x_{\rm HI} \gtrsim 10^{-4}-10^{-3}$.

## sources

- course notes, Section 9, Sections 9.1-9.2, pp. 9.3-9.16, Figs. 9.3-9.4
- Wikipedia, [Reionization](https://en.wikipedia.org/wiki/Reionization)
- Becker et al. 2001, AJ 122, 2850, [arXiv:astro-ph/0108097](https://arxiv.org/abs/astro-ph/0108097)
- Fan et al. 2006, AJ 132, 117, [arXiv:astro-ph/0512082](https://arxiv.org/abs/astro-ph/0512082)
- Pritchard & Loeb 2012, Rep. Prog. Phys. 75, 086901, [arXiv:1109.6012](https://arxiv.org/abs/1109.6012)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## changes 2026-11-29

- enriched from Section 9 course notes, added Gunn-Peterson optical depth derivation and 21 cm spin-temperature coupling, Wikipedia definition, verified Becker 2001, Fan 2006, and Pritchard & Loeb 2012 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Lyman-alpha forest]]
- [[Missing baryons]]
- [[Recombination]]
- [[Polarization E and B modes]]
- [[Cosmic dawn and high-redshift galaxies with JWST]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Reionization**. "In the fields of Big Bang theory and cosmology, reionization is the process that caused electrically neutral atoms in the primordial universe to reionize after the lapse of the "dark ages". Detecting and studying the reionization process is challenging but multiple avenues have been pursued. This reionization was driven by the formation of the first stars and galaxies." ([Wikipedia](https://en.wikipedia.org/wiki/Reionization))
- **Observational constraints on Cosmic Reionization**. "Recent observations have set the first constraints on the epoch of reionization (EoR), corresponding to the formation epoch of the first luminous objects." ([arXiv:astro-ph/0602375](https://arxiv.org/abs/astro-ph/0602375))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Brief thermal history]]
- [[Intergalactic medium]]
- [[Lyman alpha SFR tracer]]
- [[Lyman-alpha forest]]
- [[Missing baryons]]
- [[Polarization E and B modes]]
- [[Recombination]]
- [[Transition epochs]]
- [[Observational_Cosmology_MOC]]
