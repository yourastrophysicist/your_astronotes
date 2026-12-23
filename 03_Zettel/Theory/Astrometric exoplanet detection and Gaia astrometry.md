---
layout: "default"
title: "Astrometric exoplanet detection and Gaia astrometry"
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Gaia_DR4_MOC]]"
---
astrometry measures the 2D positional wobble of a star across the plane of the sky induced by the gravitational pull of an orbiting exoplanet around the system barycenter.

## the astrometric signature amplitude

the semi-major axis of the stellar reflex orbit in physical units is $a_\star = a (M_p / M_\star)$. projected on the sky at distance $d$, the angular semi-amplitude $\alpha$ is:

$$\alpha = \frac{a_\star}{d} = \frac{M_p}{M_\star} \frac{a}{d}$$

in astronomical units:

$$\alpha \approx 0.30 \,\mu\text{as} \left( \frac{M_p}{M_\oplus} \right) \left( \frac{a}{1\text{ AU}} \right) \left( \frac{M_\star}{M_\odot} \right)^{-1} \left( \frac{d}{10\text{ pc}} \right)^{-1}$$

(exact coefficient $3.00 \times 10^{-6} \times 0.1'' = 0.30\,\mu{\rm as}$, matching the $0.3\,\mu{\rm as}$ Earth signal in the table below; slides print $0.33\,\mu{\rm as}$).

for Jupiter around the Sun at $10\text{ pc}$, $\alpha_{\text{Jup}} \approx 500\,\mu\text{as}$.
*favorable scaling: astrometry sensitivity scales as $\alpha \propto a$, making it most sensitive to wide-separation planets ($a \sim 1 - 5\text{ AU}$), complementing radial velocity ($K \propto a^{-1/2}$) and transits ($\mathcal{P}_{\text{tr}} \propto a^{-1}$).*

## celestial mechanics and thiele-innes constants

the observed apparent angular position $(\Delta\alpha^\ast, \Delta\delta)$ in right ascension and declination is:

$$\Delta\alpha^*(t) = B X(t) + G Y(t)$$
$$\Delta\delta(t) = A X(t) + F Y(t)$$

where $(X(t), Y(t))$ are normalized orbital coordinates in the orbital plane ($X = \cos E - e, Y = \sqrt{1 - e^2} \sin E$), and $A, B, F, G$ are the **Thiele-Innes constants**:

$$A = a_\star (\cos\omega \cos\Omega - \sin\omega \sin\Omega \cos i)$$
$$B = a_\star (\cos\omega \sin\Omega + \sin\omega \cos\Omega \cos i)$$
$$F = a_\star (-\sin\omega \cos\Omega - \cos\omega \sin\Omega \cos i)$$
$$G = a_\star (-\sin\omega \sin\Omega + \cos\omega \cos\Omega \cos i)$$

fitting this 2D ellipse determines the orbital inclination $i$ and ascending node $\Omega$ directly, measuring the **true mass** $M_p$ without any $\sin i$ ambiguity.

## the gaia revolution

ESA's Gaia space astrometry mission measures positions of $> 1.8$ billion stars with single-epoch precisions down to $20 - 50\,\mu\text{as}$:
- **Gaia DR4**: scheduled to deliver orbital solutions for tens of thousands of giant exoplanets out to several AU (released 2 December 2026; see `## Gaia DR4 update` below).
- **proper motion anomaly (PMa)**: comparing Gaia proper motions with historical Hipparcos catalogs over a 25-year baseline reveals reflex accelerations ($d\mathbf{v}/dt$) that guide direct imaging target selection.

## in class, 9 nov 2026 (Piotto)

- astrometry is the oldest technique there is. it began by measuring planets wandering among the fixed stars (the Maya had Venus's synodic period to near modern accuracy). now we measure the star's reflex motion around the star and planet barycentre to learn about planets we cannot see.
- signal table at 10 pc around a Sun-like star: **Jupiter 495 $\mu$as** (0.5 mas, doable thanks to Gaia), **Earth in the habitable zone 0.3 $\mu$as** ("forget it", nearly two orders of magnitude below any technology, post-Gaia proposals not accepted). a super-Earth even at 2.5 pc gives about 1 $\mu$as, out of reach. other columns (young Jupiter, hot Jupiter, Earth around an M star) not read out.
- so the method works for Jupiter-like planets, not for small ones. build your own tables or plots from the formula.
- the signal comes only after many corrections, see [[Astrometric reduction, the corrections between a measured position and a planet signal]]. first success on a binary: [[Sirius B, Bessel 1844 and the first companion found by astrometry]]. today's use for imaging: [[Proper motion anomaly, a reflex acceleration that picks direct imaging targets]].
- source: 2026-11-09 lecture. derivation promised for 10 nov.

## in class, 10 nov 2026 (Piotto)

- the derivation he promised: the signature follows from Kepler's third law, "just a consequence of the gravitational law". the slide uses other normalisations but it is the same equation.
- the dependencies, one by one. $\alpha \propto 1/d$ is plain geometry. $\alpha \propto 1/M_\star$, a heavier star moves less around the barycentre. $\alpha \propto M_p$, intuitive. $\alpha \propto a$ is the one he called "not exactly intuitive" and the most important: by Newton and Kepler alone, astrometry is the method for planets **far** from their star.
- Jupiter wins twice, 5 AU and about 300 Earth masses (317.8, my check), so Jupiter-like planets around Sun-like stars are easy. He expects Gaia DR4 to bring many planets of a Jupiter mass or more at 5 to 10 AU or beyond.
- plot of the estimated signal of known planets (up to 15 Feb 2018), all put at 10 pc. the Earth line is 0.3 $\mu$as. "everything below 10 $\mu$as is absolutely unreachable for the moment". many known planets give more than 10 to 20 $\mu$as, the region where the Gaia DR4 candidates should be. a second plot, mass against period, adds a line for a hypothetical 0.3 $\mu$as space mission. ideas for 0.1 $\mu$as satellites exist, none approved.
- first claimed astrometric planet: a ground-based detection of about 6.7 $M_J$ with a 30% error, which he does not quite trust from the points. the 10 Nov deck names it **GJ 676A b** (Sahlmann et al. 2016, FORS2 at the VLT), see the slide section below. my earlier guess of VB 10 b was wrong. then HST astrometry of GJ 876 b (Benedict et al. 2002, 1.9 $M_J$, my check).
- history of the precision: [[Astrometric precision from Hipparchus to Gaia, two thousand years of measuring star positions]]. what the fit gives: [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]. DR4: [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]].
- source: 2026-11-10 lecture.

## in class, 7 dec 2026 (Piotto)

- **DR4 achieved precision**: Astrometric uncertainties (Brown et al. 2026, arXiv:2612.06191, p. 7) reach **$\sigma_\varpi \sim 7\text{--}10\,\mu{\rm as}$** and **$\sigma_{\rm pm,max} \sim 4\text{--}5\,\mu{\rm as\,yr}^{-1}$ across $G \approx 6\text{--}12$ mag**, though per-transit systematics limit planet claims below $a_0 \approx 50\,\mu{\rm as}$ (`DPACP-292`). Piotto emphasized comparing the precision-vs-$G$ curves directly with the $\alpha$ equation above, and reassured students not to confuse the unfiltered 2.8B `all_source_astrometry` (ASA) table with the curated 2.0B `gaia_source` table.
- **Full 3D velocity and multi-planet solvability**: Combining Gaia's two sky-plane components $(\Delta\alpha^\star, \Delta\delta)$ with ground-based RV ($v_r$) gives the **3D reflex motion of the host star around the barycenter**, demonstrated via Sozzetti et al. (2026, A&A, subm.) on **$\epsilon$ Eridani b** ($d = 3.20$ pc, K2 V, $a \approx 3.5$ au, $a_0 = 1.62 \pm 0.12$ mas, $P = 2,645 \pm 17$ d, $i = 32^\circ \pm 3^\circ$) and on the two-planet **2:1 resonant system HD 82943 b & c** (F9 V, $d = 27.59$ pc, $\sim 4.8\,M_{\rm J}$ companions, mutual inclination $8^\circ$), proving multi-planet astrometric wobbles are solvable (see [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]] and [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]).
- **Nearest systems**: Within 20 pc (slide 15), Gaia DR4 finds **37 new main-sequence candidates**, recovers **$\beta$ Pictoris c** ($d = 19.4$ pc, $G \approx 3.8$ mag, in `nss_two_body_orbit_supp`), leaves **Proxima Centauri c unconfirmed** (even jointly with RV), and flags the two closest Neptune-like candidates **GJ 65 A b** ($d = 2.70$ pc, $P = 1312 \pm 100$ d) and **LP 368-128** ($d = 6.36$ pc, $P = 1985 \pm 659$ d).
- source: 2026-12-07 lecture and lecture_EP_07_12_2026.pdf (slides 3–17).


## As written on the slides (2026-11-09 and 2026-11-10 decks)
- **The signature** (9 Nov p. 37 = 10 Nov p. 2). The slide writes
$$\Delta\alpha = 0.33 \left(\frac{a_p}{1\,{\rm AU}}\right)\left(\frac{M_p}{1\,M_\oplus}\right)\left(\frac{M_\star}{1\,M_\odot}\right)^{-1}\left(\frac{d}{10\,{\rm pc}}\right)^{-1}\ \mu{\rm as}.$$
  The exact coefficient is $3.00\times10^{-6} \times 0.1'' = 0.30\ \mu$as (my check). The table uses 0.33 with $M_p = 300\,M_\oplus$ for Jupiter, which is why Jupiter comes out at 495 instead of about 497 $\mu$as.
- **The table** (all values from the slide):

| | Classical Jupiter | Young Jupiter | Hot Jupiter | Hot super-Earth | Earth in HZ | Earth in HZ |
| :-- | --: | --: | --: | --: | --: | --: |
| Star | G2 | G2 | G2 | M | G2 | M |
| $M_p$ ($M_\oplus$) | 300 | 300 | 300 | 5 | 1 | 1 |
| $a$ (AU) | 5 | 5 | 0.1 | 0.1 | 1 | 0.28 |
| $P$ (d) | 4084 | 4084 | 12 | 17 | 365 | 82 |
| $M_\star$ ($M_\odot$) | 1 | 1 | 1 | 0.45 | 1 | 0.45 |
| $d$ (pc) | 10 | 150 | 10 | 2.5 | 10 | 10 |
| **signal ($\mu$as)** | **495** | **33** | **10** | **1** | **0.3** | **0.2** |

  The young Jupiter is the same planet put at 150 pc, the distance of young associations.
- **Known planets** (10 Nov p. 3). Estimated signature of the 1160 planets known on 15 Feb 2018, all put at 10 pc, against period. Almost four orders of magnitude separate a Jupiter at 10 pc (about 500 $\mu$as) from a habitable-zone Earth (0.3 $\mu$as). Only a small fraction have more than 1 mas with $P < 20$ yr and $M \gtrsim 1\,M_J$, which is why astrometry found so few planets in the last 20 years, until Gaia DR4.
- **Mass against period** (p. 4), with detection lines for a 0.33 $\mu$as instrument at 2.5 pc around an M star and at 10 pc around a solar star.
- **The wobble formula** (p. 11, slide by Tristan Röll). $\rho = \frac{m_p}{m_\star + m_p}\,\frac{a}{D}$, then Kepler's third law for $a$. For a circular orbit the peak-to-peak signal is
$$\Theta\,[{\rm mas}] = 2\,a_{\rm wobble} = 1.91 \times \frac{a_{\rm comp}\,[{\rm AU}]}{d\,[{\rm pc}]}\,\frac{M_{\rm comp}\,[M_J]}{M_\star\,[M_\odot]}.$$
  Jupiter and Sun seen from 5 pc give 2 mas, from 100 pc 0.1 mas. Earth and Sun from 5 pc give 1.2 $\mu$as. Note the factor 2: $\Theta$ is the full width of the wobble, $\Delta\alpha$ above is its semi-major axis.
- **First astrometric planets.** The 6.7 $M_J$ ground-based planet is **GJ 676A b** (p. 14), from FORS2 at the VLT (Sahlmann et al. 2016), $M_b = 6.7^{+1.8}_{-1.5}\,M_J$ in a 1052-day orbit, 40% above the radial velocity minimum mass. So not VB 10 b, my earlier reading was wrong. GJ 676A b and c are targets for the Roman coronagraph.
- **HST** (p. 15). The only telescope that had delivered astrometric exoplanet results: Gl 876 b (Benedict et al. 2002), 55 Cnc d (McArthur et al. 2004), Epsilon Eridani b (Benedict et al. 2006).
- **Gaia DR3** (p. 17). Super-Jupiters around the solar-type stars HIP 66074 and HIP 28193 and the young star HD 3221, "first sample from astrometry ever".

![exo 2026-11-09 p37 signal table](../../assets/images/exo_2026-11-09_p37_signal_table.png)
*Expected astrometric signal for six kinds of planetary systems* (p. 37 of lecture_EP_09_11_2026.pdf)

![exo 2026-11-10 p03 signature vs period](../../assets/images/exo_2026-11-10_p03_signature_vs_period.png)
*Estimated astrometric signature of 1160 known planets at 10 pc against period* (p. 3 of lecture_EP_10_11_2026.pdf)

![exo 2026-11-10 p04 mass period limits](../../assets/images/exo_2026-11-10_p04_mass_period_limits.png)
*Mass against period with the 0.33 microarcsecond detection lines* (p. 4 of lecture_EP_10_11_2026.pdf)

![exo 2026-11-10 p11 wobble formula](../../assets/images/exo_2026-11-10_p11_wobble_formula.png)
*Astrometric wobble, peak-to-peak signal for a circular orbit* (p. 11 of lecture_EP_10_11_2026.pdf)

![exo 2026-11-10 p14 gj676a](../../assets/images/exo_2026-11-10_p14_gj676a.png)
*GJ 676A, reflex orbit from FORS2 astrometry (Sahlmann et al. 2016)* (p. 14 of lecture_EP_10_11_2026.pdf)

![exo 2026-11-10 p15 hst astrometry](../../assets/images/exo_2026-11-10_p15_hst_astrometry.png)
*HST astrometry of Gl 876 b, 55 Cnc d and Epsilon Eridani b* (p. 15 of lecture_EP_10_11_2026.pdf)

## see also

- [[Exoplanetary_Astrophysics_MOC]]
- [[09_Astrometric_Detection_and_Gaia_Capabilities]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[High-contrast direct imaging and extreme adaptive optics]]



## Vault Connections

- **Prof source**: lecture_EP_09_11_2026.pdf, slide 37, lecture_EP_10_11_2026.pdf, slides 2, 3, 11, 14, 15, and lecture_EP_07_12_2026.pdf, slides 3 to 17

## Linked References

- [[Coronagraphy and angular differential imaging]]
- [[High-contrast direct imaging and extreme adaptive optics]]
- [[Exoplanetary_Astrophysics_MOC]]

## Gaia DR4 update
- **Achieved DR4 astrometric precision and floor**: Across the 7 535 single-companion astrometric candidates in `gaia_exoplanet_candidates`, the smallest detected photocentric semi-major axis is $a_0 = 25\,\mu{\rm as}$ (median $163\,\mu{\rm as}$ overall, $106\,\mu{\rm as}$ for $P_{\rm exo} = 1.0$). In `RvConstrained` fits of 662 known RV planets, fitted $a_0$ values pile up near a $\sim 30\,\mu{\rm as}$ per-transit systematic floor for expected signals $< 50\,\mu{\rm as}$ (DPACP-292, pp. 6, 23; DPACP-223, pp. 9-10).
- **Realised yield vs. forecasts**: DR4 delivers 8 230 astrometric candidates ($M_c < 30\,M_{\rm J}$; 3 654 below $13\,M_{\rm J}$; 922 at $P_{\rm exo} = 1.0$) mostly at $P \sim 300-2500$ d ($a \sim 0.5-3.5$ au), plus 19 single-star planet candidates within 10 pc down to $5.2 \pm 3.9\,M_\oplus$ around Proxima Centauri (DPACP-292, p. 46; DPACP-226, pp. 16-19).
- **See also**: [[Gaia_DR4_MOC]], [[07_Non-Single_Stars]], [[DPACP-292_The_Exoplanet_Candidate_Catalogue]], [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]], [[Gaia DR4 astrometric exoplanet detection limits in period and mass]], [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]].


