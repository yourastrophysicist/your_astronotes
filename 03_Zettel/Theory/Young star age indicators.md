---
layout: "default"
title: "Young star age indicators"
---
main-sequence turnoff dating fails for very young star-forming regions ($\lesssim 50\text{ Myr}$) because high-mass stars have barely left the MS while low-mass stars are still contracting onto it (violating the Vogt-Russell theorem). seven observational clocks are used instead for young stellar populations.

Source 2026: [[2026_Stars_and_stellar_populations]] (Deck 6 slides 74 to 109).

## 1. pre-MS isochrones and the NIR JHK two-color diagram

- young stars live in dusty clouds, so optical CMDs are heavily obscured; **near-infrared $(J-H)$ vs $(H-K)$** two-color diagrams and $K$ vs $(J-K)$ CMDs are used instead.
- from Fitzpatrick (1999) NIR extinction ratios ($A_J/E(B-V)=0.88$, $A_H/E(B-V)=0.53$, $A_K/E(B-V)=0.36$), the NIR reddening line has slope:

$$\boxed{\, \frac{E(J-H)}{E(H-K)} = \frac{0.88 - 0.53}{0.53 - 0.36} = \frac{0.33}{0.17} \simeq 1.94 \,}$$

- separates the **forbidden region**, the **permitted reddening band** (reddened MS and giants), and the **IR-excess / disks region** (Classical T Tauri and Herbig Ae/Be stars).

## 2. circumstellar disk fraction (IR excess)

- inner dust rims ($0.1\text{--}1\text{ AU}$) produce NIR excess ($K, L$), planet-forming zones ($\sim 10\text{ AU}$) produce mid-IR excess ($N$), and outer disks ($\sim 100\text{ AU}$) emit at $60\,\mu\text{m}$ / sub-mm.
- classically, the fraction of stars with IR disk excess drops from $\sim 80\%$ at $1\text{ Myr}$ to nearly zero by $\sim 10\text{ Myr}$ (Haisch, Meyer & Beckwith).
- **caveat (Pfalzner, Dehghani & Michel 2022)**: dense clusters with massive O/B stars photoevaporate disks rapidly, biasing classic curves; in lower-density regions disks can survive $>5\text{--}10\text{ Myr}$.

## 3. lithium abundance ($6708\text{ Å}$)

- $^{6}\text{Li}$ and $^{7}\text{Li}$ burn via proton capture at $T \sim 2.5 \times 10^6\text{ K}$ and cannot be replenished. surface Li depletes whenever convective zones reach that depth:
  - **$M < 0.4\text{--}0.5\,M_\odot$** (M dwarfs, nearly fully convective): rapid depletion in $< 100\text{ Myr}$ (starts $10\text{--}50\text{ Myr}$).
  - **$\sim 1\,M_\odot$** (solar-type): slow depletion at base of convective envelope.
  - **$M > 1.4\,M_\odot$**: shallow convection preserves Li, so not useful as Li clocks.
- calibrated empirically via Li I $6708\text{ Å}$ equivalent width vs $(V-I)_0$ across ONC ($2\text{--}5\text{ Myr}$), $\gamma$ Vel ($10\text{ Myr}$), IC 2391 ($50\text{ Myr}$), Pleiades ($125\text{ Myr}$) (Soderblom et al. 2013).

## 4. stellar rotation (gyrochronology)

- magnetized stellar winds spin down stars over time.
- large scatter/bimodality at ages **$< 500\text{ Myr}$** (initial disk-locking spread), becoming a tight chronometer at **$>500\text{ Myr}$** (Gallet & Bouvier 2013; Brun & Browning 2017), though dependent on spectral type and $[\text{Fe/H}]$ (Ye+24).

## 5. chromospheric magnetic activity

- magnetic heating produces emission in Ca II H&K ($\log R'_{HK}$), $\text{H}\alpha$, Mg II h&k, and UV lines, which decays with age (Rocha Pinto+00; Ye+24), albeit with substantial intrinsic scatter.

## 6. asteroseismology

- global oscillation frequencies probe the internal density profile. in the $\delta\nu$ (small frequency separation) vs $\Delta\nu$ (large frequency separation) diagram, tracks trace **core hydrogen abundance $X_c$** directly as an age indicator (metallicity-dependent).

## 7. radiometric dating (the Sun)

- Pb-isotope dating of Ca-Al-rich inclusions (CAIs) in primitive carbonaceous chondrites fixes the Solar System age at **$4.567\text{ Gyr}$** (Connelley et al. 2012).

## course figures

![obs26 stars-87](../../assets/images/obs26_stars-87.png)
*Near-infrared JHK two-color diagram with Fitzpatrick (1999) reddening slope 1.94 and disk excess zone (Observational Astrophysics 2026, slide 87).*

![obs26 stars-103](../../assets/images/obs26_stars-103.png)
*Empirical Li I 6708 Å equivalent width vs color across young clusters (Soderblom et al. 2013; Observational Astrophysics 2026, slide 103).*

![obs26 stars-108](../../assets/images/obs26_stars-108.png)
*Asteroseismic delta-nu vs Delta-nu diagram tracing core hydrogen fraction X_c (Observational Astrophysics 2026, slide 108).*

## see also

- [[Pre-main sequence evolution and protostars]]
- [[Cluster ages from CMD turnoff]]
- [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]]
