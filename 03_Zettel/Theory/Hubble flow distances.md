---
layout: "default"
title: "Hubble flow distances"
---
at $z \gtrsim 0.01$, peculiar velocities are small compared to cosmic recession, and **Hubble's law** $v = H_0 d$ becomes the dominant relation between redshift and distance. this is the top rung of the distance ladder. answer to `obs2.pdf` part 3.

## the redshift definition

observed wavelength shift of a known emission/absorption line:
$$\boxed{\, z = \frac{\lambda_{\rm obs} - \lambda_{\rm rest}}{\lambda_{\rm rest}} \,}$$

from special relativity (Cassata slide 46), $1 + z = \sqrt{\frac{1 + v/c}{1 - v/c}}$, reducing to $v \approx cz$ for $v/c \ll 1$ ($z \ll 1$). example: $H\alpha$ rest at $656.3$ nm observed at $721.9$ nm gives $z = 0.10$, $v \approx 30\,000$ km/s.

## Hubble's law (low $z$)

$$v = H_0\, d \quad\Rightarrow\quad d[\text{Mpc}] \approx \frac{cz}{H_0}$$

in terms of distance modulus (Cassata slide 55, fixed in 2026 for $d$ in Mpc):
$$DM = 5\log_{10}(d[\text{pc}]) - 5 = 5\log_{10}\!\left(\frac{cz}{H_0}\right) + 25$$

![obs26_dist-55.png](../../assets/images/obs26_dist-55.png)
*Hubble law distance modulus $DM = 5\log(cz/H_0) + 25$ for $d$ in Mpc and high-z deviation from low-z extrapolation (Cassata, Observational Astrophysics 2026, slide 55).*

with current values $H_0 \approx 67.5$ to $73$ km/s/Mpc (Cassata slide 56; a 10% error on $H_0$ produces a 10% error on $d$ and a 20% error on $L$ via $\Delta L/L = 2\Delta d/d$). Hubble's 1929 estimate was $H_0 = 500$ km/s/Mpc due to underestimated distances (slide 51).

worked example: $z = 0.10$, $H_0 = 70$ km/s/Mpc:
$$d \approx \frac{(3 \times 10^5)(0.10)}{70} = 429\,\text{Mpc}$$

## age of the Universe from $H_0$ (Cassata slide 62)

order of magnitude (constant expansion rate): $t_H = 1/H_0 \approx 14.0$ Gyr for $H_0 = 70$ km/s/Mpc (or $9.78 \times 10^9\,h^{-1}$ yr, slide 65). exact age in FLRW cosmology:
$$t_0 = \frac{1}{H_0}\int_0^\infty \frac{dz}{(1+z)E(z)}$$

## the Hubble diagram

plot of recession velocity (or $cz$) vs distance:
- slope = $H_0$ in the low-$z$ linear regime.
- at higher $z$, deviations from linear give $\Omega_m, \Omega_\Lambda, w$.

historical: Hubble's original 1929 plot reached $\sim 2$ Mpc with very large scatter. modern Hubble diagrams reach $z \sim 1.5$ with SN Ia.

## the three regimes

### low-$z$ ($z \lesssim 0.01$, $\sim 50$ Mpc)
**peculiar velocities dominate**. typical galaxy peculiar velocity $\sim 300$ km/s, comparable to cosmic recession at $z = 0.001$. the simple $v = cz$ relation has $\gtrsim 30\%$ scatter from peculiar motion.
- workaround: **average over many galaxies** to beat down peculiar velocities.
- alternative: use Tully-Fisher, fundamental plane, or SN Ia for individual distances at $z < 0.05$.

### moderate $z$ ($0.01 \lesssim z \lesssim 0.1$)
**Hubble's law works directly**. $d \approx cz/H_0$ with $\sim$few-percent precision per galaxy. workhorse for measuring $H_0$.

### high $z$ ($z \gtrsim 0.1$)
**cosmology matters**. the simple Doppler $v = cz$ breaks. proper relation:
$$d_L(z) = (1+z)\,\frac{c}{H_0}\int_0^z \frac{dz'}{\sqrt{\Omega_m(1+z')^3 + \Omega_\Lambda}}\quad\text{(flat $\Lambda$CDM)}$$

so $d_L$ now depends on $\Omega_m, \Omega_\Lambda, w$, the very things we want to measure. SN Ia at $z \sim 1$ provide the cosmological constraints.

K-correction also kicks in: the observed band samples a different rest-frame wavelength. see [[K-correction]].

## the velocity-redshift confusion

at small $z$, "$v = cz$" is fine. at high $z$, the relation breaks. the observed redshift is no longer a Doppler velocity but the integrated effect of cosmic expansion along the photon path. *recession velocity* in cosmology is ambiguous. better to talk about scale factor: $1 + z = a_0/a_{\rm em}$.

at $z = 1$, naive $v = cz = c$ would suggest the source is moving at the speed of light. it isn't. the scale factor has just doubled since emission. the photon was redshifted by the expansion, no super-luminal motion required.

## peculiar velocities and the Hubble flow frame

the **Hubble flow** is the smooth expansion-only velocity field. observed velocities deviate by the **peculiar velocity**:
$$v_{\rm obs} = H_0 d + v_{\rm pec}$$

peculiar velocities reflect the gravitational potential of the local universe (large-scale structure pulling galaxies). the Local Group, in particular, falls toward the Virgo cluster (and the Great Attractor) at $\sim 600$ km/s.

corrections: published catalogues (Tully-Fisher, EDD, Cosmicflows-3) provide peculiar-velocity field maps to subtract from observed redshifts before computing Hubble distances.

## what about $H_0$?

the Hubble constant is itself the slope of the Hubble flow. measuring it requires:
1. local-ladder distances calibrated by Cepheids/TRGB to galaxies in the Hubble flow ($z = 0.005$ to $0.05$).
2. Hubble diagram of SN Ia in those galaxies.
3. fit $cz = H_0 d$ to the bridge.

CMB-derived $H_0$ comes from a totally different chain: sound horizon at recombination + angular size of acoustic peaks $\to$ $H_0$ assuming $\Lambda$CDM. the two should agree if standard cosmology is right. They don't, by $\sim 5\sigma$.

## where it goes wrong

- peculiar velocities of $200-500$ km/s give a $\sim 10\%$ error at $z = 0.01$ ($cz \approx 3000$ km/s) and a $\sim 1\%$ error at $30\,000$ km/s. Cassata slide 57 therefore warns to use Hubble-law distances only at $z > 0.1$ (while acknowledging that beyond $z \sim 0.1$ cosmology enters via $E(z)$).
- the redshift must be corrected to the CMB frame.
- at $z > 0.1$ the linear law is not enough, and $q_0$ (or $\Omega_M, \Omega_\Lambda$) enters.

Source 2026: [[2026_Distance_ladder]] (Deck 5 slides 45-62)

## see also

- [[Distance ladder derivations]]
- [[Hubble's law and cosmological redshift]]
- [[Hubble law derivation low-z]]
- [[Hubble law exact form]]
- [[Hubble constant and deceleration parameter]]
- [[Cosmological redshift]]
- [[Luminosity distance]]
- [[K-correction]]
- [[Type Ia supernovae as standard candles]]
- [[Cepheid period-luminosity relation]]

---

## observational astrophysics course slides (Prof. Paolo Cassata)

![obs_dist-57.png](../../assets/images/obs_dist-57.png)
*Edwin Hubble 1929: linear velocity-distance relation v = H_0 * d.*

![obs_dist-58.png](../../assets/images/obs_dist-58.png)
*Hubble constant H_0: expansion rate of the local universe in km/s/Mpc.*

![obs_dist-59.png](../../assets/images/obs_dist-59.png)
*Cosmological redshift z = (lambda_obs - lambda_rest) / lambda_rest.*

![obs_dist-60.png](../../assets/images/obs_dist-60.png)
*Linear Hubble law regime: d = c * z / H_0 for z << 1.*

![obs_dist-61.png](../../assets/images/obs_dist-61.png)
*Peculiar velocity v_pec contamination at low redshifts (z < 0.02).*

![obs_dist-62.png](../../assets/images/obs_dist-62.png)
*Virgo-centric infall and Great Attractor bulk flow corrections.*

![obs_dist-63.png](../../assets/images/obs_dist-63.png)
*Cosmological luminosity distance d_L(z) in FLRW metric.*

![obs_dist-64.png](../../assets/images/obs_dist-64.png)
*Modern Hubble tension: SH0ES distance ladder (H_0 = 73.04 km/s/Mpc) vs Planck CMB (H_0 = 67.4 km/s/Mpc).*

![obs_dist-65.png](../../assets/images/obs_dist-65.png)
*Obs2 exam question: Detailed model answer on Hubble flow and cosmological distance determination.*

![obs_dist-66.png](../../assets/images/obs_dist-66.png)
*Lookback time and cosmic expansion history.*

![obs_dist-67.png](../../assets/images/obs_dist-67.png)
*Angular diameter distance d_A(z) = d_L(z) / (1 + z)^2.*

![obs_dist-68.png](../../assets/images/obs_dist-68.png)
*Distance measures summary across cosmological epochs.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Hubble's law|500](https://commons.wikimedia.org/wiki/Special:FilePath/Raisinbread.gif?width=600)
*raisin bread model of the universe* ([Commons file page](https://commons.wikimedia.org/wiki/File:Raisinbread.gif), w:en:User:ScienceApologist, Public domain, as used on the Wikipedia article [Hubble's law](https://en.wikipedia.org/wiki/Hubble%27s_law))

- **Hubble's law**. "Hubble's law, officially the Hubble–Lemaître law, is the observation in physical cosmology that galaxies are moving away from Earth at speeds proportional to their distance. Thus, the farther a galaxy is from the Earth, the faster it moves away. A galaxy's recessional velocity is typically determined by measuring its redshift, a shift in the frequency of light emitted by the galaxy." ([Wikipedia](https://en.wikipedia.org/wiki/Hubble%27s_law))
- **The Hubble Constant**. "Considerable progress has been made in determining the Hubble constant over the past two decades." ([arXiv:1004.1856](https://arxiv.org/abs/1004.1856))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cepheid period-luminosity relation]]
- [[Hubble law]]
- [[Peculiar velocities of galaxies and structures]]
- [[Supernova Hubble diagram]]
- [[Surface brightness dimming]]
- [[TRGB tip of the red giant branch]]
- [[Observational_Astrophysics_MOC]]

