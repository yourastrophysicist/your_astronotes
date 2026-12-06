---
layout: "default"
title: "Type Ia supernovae as standard candles"
---
while Cepheid variable stars provide extraordinary accuracy, they cannot be resolved beyond $\sim 30-40$ Mpc. to map cosmological distances across billions of light-years and measure the expansion rate of the universe, astronomy relies on the premier secondary standard candle: **Type Ia Supernovae (SNe Ia)**.

![distancescale-15.png](../../assets/images/distancescale-15.png)

---

## the physical progenitor mechanism

a **Type Ia Supernova** is the catastrophic thermonuclear detonation of a **carbon-oxygen white dwarf** in a binary system:
1. the white dwarf accretes hydrogen-rich gas from an evolving companion star (single-degenerate channel) or merges with another white dwarf (double-degenerate channel).
2. as mass accumulates, the white dwarf approaches the **Chandrasekhar mass limit**:
   $$M_{\text{Ch}} \approx 1.44 M_\odot$$
3. electron degeneracy pressure cannot prevent central compression. central density climbs to $\rho_c \sim 2 \times 10^9$ g/cm$^3$ and temperature reaches $T_c \sim 7 \times 10^8$ K, igniting carbon fusion.
4. because the matter is completely electron-degenerate, temperature increases do not increase pressure: there is no thermal expansion to stabilize fusion. a runaway **thermonuclear flame front** sweeps through the entire star in seconds, incinerating the carbon and oxygen into radioactive nickel (${}^{56}\text{Ni}$).
5. the star is completely obliterated; no central remnant is left behind.

![distancescale-16.png](../../assets/images/distancescale-16.png)

---

## why Type Ia Supernovae are ideal standard candles

1. **uniform trigger mass**: because all progenitors detonate at essentially the identical critical mass ($M \approx 1.4 M_\odot$) and identical carbon-oxygen composition, the total energy release and radioactive ${}^{56}\text{Ni}$ mass synthesized are remarkably uniform:
   $$M({}^{56}\text{Ni}) \approx 0.6 M_\odot$$
   in Cassata slides 38-39, the single-degenerate binary evolution is traced via Roche-lobe overflow (Raghavan+10: 44% of solar-type stars are in multiple systems, 33% in pairs): star A ($<8\,M_\odot$) evolves onto the RGB, fills its Roche lobe, loses its envelope to become a C/O white dwarf, and later accretes mass when star B fills its Roche lobe until reaching $1.4\,M_\odot$.
2. **colossal luminosity**: at peak brightness, Cassata slides 36-37 quote:
   $$\boxed{\, M_{B,\max} = -19.3 \pm 0.3 \text{ mag}, \qquad M_{V,\max} = -19.6 \pm 0.3 \text{ mag} \,}$$
   radiating a peak luminosity of $L_{\rm peak} = 10^{43.25}\text{ erg/s} \approx 2 \times 10^{43}\text{ erg/s} \approx 5 \times 10^9\,L_\odot$ (as bright as an entire galaxy of billions of stars).
3. **vast cosmological reach**: at $m_{\rm lim} = 27$ with $M_B = -19.3$, $27 - (-19.3) = 5\log_{10} d[\text{pc}] - 5 \implies \log_{10} d[\text{pc}] = 51.3/5 = 10.26 \implies d \approx 18$ Gpc, reaching 14-16 mag deeper in distance modulus than Cepheids (slide 37).
4. **calibration and rates** (slides 40, 43): calibrated in hosts of known distance modulus (e.g. 27 Cepheids in IC 4182, Sandage+92). Cosmic rate is $\sim 2 \times 10^{11}\text{ galaxies} \times 3 \times 10^{-3}\text{ yr}^{-1} \sim 6 \times 10^8$ SN Ia/yr, though only hundreds (nearby), thousands ($0.1 < z < 1$), or dozens ($z > 1$) are observed per year.

Source 2026: [[2026_Distance_ladder]] (Deck 5 slides 36-44), 59

---

## the Phillips relation (luminosity-width relation)

uncalibrated Type Ia supernovae exhibit an intrinsic scatter of $\sim 0.3 - 0.5$ mag (too large for precision cosmology). in 1993, Mark Phillips discovered an empirical calibration: **the Phillips Relation**:
- the peak absolute magnitude correlates tightly with the **rate of decline** of its B-band light curve in the 15 days following maximum: $\Delta m_{15}(B)$.
- intrinsically brighter supernovae have broader, slower-declining light curves; fainter supernovae fade more quickly.

$$\boxed{\, M_{\text{max}}(B) = -21.726 + 2.698 \, \Delta m_{15}(B) \,}$$

applying the Phillips relation standardizes Type Ia supernovae to an extraordinary precision of **$\sigma_M \approx 0.12-0.15$ mag**, corresponding to distance uncertainties of only **$\sim 5-7\%$**!

![distancescale-17.png](../../assets/images/distancescale-17.png)

---

## the discovery of Cosmic Acceleration and Dark Energy (1998)

in 1998, two independent teams—the **High-Z Supernova Search Team** (led by Brian Schmidt and Adam Riess) and the **Supernova Cosmology Project** (led by Saul Perlmutter)—used Type Ia supernovae at $z \sim 0.5-1.0$ to measure the cosmic deceleration parameter $q_0$.

**the shocking discovery**: distant supernovae were systematically **$\sim 0.25$ magnitudes fainter** (and thus farther away) than predicted by any matter-dominated decelerating universe! 
consequence: the expansion of the universe is not slowing down under gravity, but is currently **accelerating**, driven by an unknown repulsive component: **Dark Energy ($\Lambda$)**. 

this monumental discovery earned Perlmutter, Schmidt, and Riess the **2011 Nobel Prize in Physics**.

![distancescale-18.png](../../assets/images/distancescale-18.png)

---

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Parallax and standard candles]]
- [[Cepheids and supernovae]]
- [[Hubble's law and cosmological redshift]]
- [[Cosmic_inventory_dark_energy]]
- [[Supernovae and compact remnants]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_dist-45.png](../../assets/images/obs_dist-45.png)
*Type Ia Supernovae: thermonuclear explosion of carbon-oxygen white dwarf accreting towards Chandrasekhar mass.*

![obs_dist-46.png](../../assets/images/obs_dist-46.png)
*Peak luminosity M_B ~ -19.3 mag (bolometric luminosity L ~ 10^43 erg/s, competing with host galaxy).*

![obs_dist-47.png](../../assets/images/obs_dist-47.png)
*Light curve decline rate: Delta m_15(B) parameter.*

![obs_dist-48.png](../../assets/images/obs_dist-48.png)
*Mark Phillips 1993 relation: broader/slower light curves are intrinsically brighter.*

![obs_dist-49.png](../../assets/images/obs_dist-49.png)
*Light curve stretch factor s and modern standardization light curve fitters (SALT2, MLCS2k2).*

![obs_dist-50.png](../../assets/images/obs_dist-50.png)
*Standardized candle precision: residual scatter sigma_mag ~ 0.12-0.15 mag (~6-7% distance error).*

![obs_dist-51.png](../../assets/images/obs_dist-51.png)
*High-Z Supernova Search Team and Supernova Cosmology Project (1998).*

![obs_dist-52.png](../../assets/images/obs_dist-52.png)
*Discovery of cosmic acceleration and dark energy (Nobel Prize 2011).*

![obs_dist-53.png](../../assets/images/obs_dist-53.png)
*Hubble diagram of Type Ia SNe out to z > 1.*

![obs_dist-54.png](../../assets/images/obs_dist-54.png)
*Systematic uncertainties: dust extinction, host galaxy mass step, progenitor metallicity.*

![obs_dist-55.png](../../assets/images/obs_dist-55.png)
*Single-degenerate vs double-degenerate progenitor channels.*

![obs_dist-56.png](../../assets/images/obs_dist-56.png)
*Type Ia SNe as anchor for cosmological parameter estimation (Omega_m, Omega_Lambda, w).*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Type Ia supernova**. "A Type Ia supernova (read: "type one-A") is a supernova that occurs in binary systems (two stars orbiting one another) in which one of the stars is a white dwarf. The other star can be anything from a giant star to an even smaller white dwarf. Physically, carbon–oxygen white dwarfs with a low rate of rotation are limited to below 1.44 solar masses (M☉)." ([Wikipedia](https://en.wikipedia.org/wiki/Type_Ia_supernova))
- **Observational clues to the progenitors of Type-Ia supernovae**. "Type-Ia supernovae (SNe Ia) are important distance indicators, element factories, cosmic-ray accelerators, kinetic-energy sources in galaxy evolution, and endpoints of stellar binary evolution. It has long been clear that a SN Ia must be the runaway thermonuclear explosion of a degenerate carbon-oxygen stellar core, most likely a white dwarf (WD)." ([arXiv:1312.0628](https://arxiv.org/abs/1312.0628))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cepheid period-luminosity relation]]
- [[Cepheids and supernovae]]
- [[Cosmological constant]]
- [[Deceleration parameter]]
- [[Distance ladder derivations]]
- [[Galactic novae spectroscopy]]
- [[Hubble flow distances]]
- [[Hubble law]]
- [[Hubble's law and cosmological redshift]]
- [[Limb darkening]]
- [[Luminosity distance]]
- [[Parallax and standard candles]]
- [[Supernova Hubble diagram]]
- [[Supernova spectroscopy]]
- [[Supernovae and compact remnants]]
- [[Surface brightness fluctuations]]
- [[Symbiotic star spectroscopy]]
- [[TRGB tip of the red giant branch]]
- [[Variable stars as standard candles]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Astrophysics_MOC]]

