---
title: "Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems"
type: zettel
created: 2026-12-08
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Gaia_DR4_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - astrometry
  - radial-velocity
  - gaia-dr4
---

# Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems

> *Astrometry measures the two sky-plane components of the stellar reflex wobble, while radial velocity measures the orthogonal line-of-sight component. Together they reconstruct the full 3D velocity around the barycentre, break both the RV inclination degeneracy and the astrometric node and twin-binary degeneracies, and allow multi-planet systems to be solved.*

---

## Why 3D astrometry plus radial velocity is complementary

- **Orthogonal velocity components**:
  - **Sky-plane astrometry** tracks $(\Delta\alpha^\star(t), \Delta\delta(t))$ perpendicular to the line of sight, fixing orbital inclination $i$, photocentric semi-major axis $a_0$, and the eccentricity vector on the sky.
  - **Radial velocity (RV)** measures $v_r(t)$ parallel to the line of sight, tracking the same Keplerian motion with semi-amplitude $K \propto M_p \sin i$.
- **Three degeneracies broken simultaneously**:
  1. **RV $\sin i$ degeneracy**: RV alone yields only $M_p \sin i$. Astrometry supplies $i$, immediately giving the **true companion mass $M_p$**.
  2. **Astrometric $\pi$ node ambiguity**: Because astrometric projection depends only on $(\omega, \Omega)$ modulo $\pi$ (switching $(\omega, \Omega) \leftrightarrow (\omega + \pi, \Omega + \pi)$ flips the radial direction while leaving the sky-plane ellipse unchanged), astrometry alone leaves a two-fold orientation ambiguity (and a two-fold ambiguity in triple-system mutual inclination $J$). Adding RV fixes the sign of $v_r(t)$ and uniquely selects the true $(\Omega, \omega)$.
  3. **Twin-binary flux cancellation**: In astrometry alone, a near-equal-mass luminous binary ($B \approx \beta$) cancels $a_0 = a\lvert B - \beta\rvert \to 0$ and mimics a giant planet. Combining $a_0$ with RV amplitude $K$ directly constrains the photocentric-to-primary scale factor $\alpha_p = a_{\rm phot}/a_p$ (near $1$ for dark planets, near $0$ for equal-flux twins) and immediately exposes luminous companions via large $K$ or SB2 lines.

![gdr4 p292 gaia11 astrospectro](../../assets/images/gdr4_p292_gaia11_astrospectro.png)
*Fig. 17 of [[DPACP-292_The_Exoplanet_Candidate_Catalogue\|DPACP-292]], p. 16. Joint Gaia DR4 `AstroSpectroSB1` photocentric orbit (top) and RVS radial-velocity curve (bottom) of `Gaia-11 b` (HD 89703), illustrating internal 3D orbit confirmation.*

---

## In class (7 Dec 2026, Prof. Piotto)

- **Single-planet 3D fit ($\epsilon$ Eridani b, `65:09 to 71:11`, slide 16)**: Prof. Piotto showcased the K2 V star at $d = 3.20$ pc ($10.4$ ly) whose giant planet ($a \approx 3.5$ au) was discovered by RVs in 2000. The slide 16 joint Gaia DR4 + RV fit (Sozzetti et al. 2026, A&A, subm.) yields photocentric semimajor axis $a_0 = 1.62 \pm 0.12$ mas, $P = 2,645 \pm 17$ d ($7.24$ yr), $e = 0.04 \pm 0.03$, $i = 32^\circ \pm 3^\circ$, and $M_p \approx 1.3\,M_{\rm J}$ (Fig. 26 fit) or $0.91 \pm 0.04\,M_{\rm J}$ (independent fit), with a dotted curve completing the orbit beyond Gaia's 66-month baseline. *(DR4 sync - `[[DPACP-226_High-Accuracy_Dynamics]]` Sect. 5.3 independently fixes $\varpi$ to its linear value to avoid $G = 3.48$ CCD saturation crosstalk, finding $P = 2824 \pm 376$ d, $a_1 = 1.66 \pm 0.34$ mas, $i = 45.7 \pm 6.4^\circ$, $\Omega = 336 \pm 13^\circ$, and $M_2 = 1.20 \pm 0.27\,M_{\rm J}$, aligned within $1.7\sigma$ in $i$ and $1.5\sigma$ in $\Omega$ with the outer debris disk.)*
- **Two-planet 3D fit (**HD 82943 b & c**, `71:11 to 75:32`, slide 17)**: Addressing a student question from 10 November, Piotto presented the complex epicyclic sky wobble of **HD 82943** (Sozzetti et al. 2026, A&A, subm.), an **F9 V** host at $d = 27.59$ pc ($1.15 \pm 0.05\,M_\odot$, $T_{\rm eff} = 5,920 \pm 95$ K, $[\mathrm{Fe/H}] = +0.23 \pm 0.06$ dex; loosely called an "early-type star" in speech, though late-F solar-type). Fitted in the two-Keplerian `RvCombined` model, the two RV-discovered (2003) planets sit in a **2:1 resonance** with a **mutual inclination of $8^\circ$**: **HD 82943 c (inner)** has $M = 4.78^{+1.78}_{-0.89}\,M_{\rm J}$, $P = 219.3^{+2.2}_{-1.0}$ d, $a = 0.742$ au, $e = 0.425^{+0.030}_{-0.020}$, $i = 22^\circ \pm 3^\circ$; **HD 82943 b (outer)** has $M = 4.80^{+1.98}_{-0.88}\,M_{\rm J}$, $P = 442.4^{+2.3}_{-7.9}$ d, $a = 1.187$ au, $e = 0.203^{+0.070}_{-0.065}$, $i = 16^\circ \pm 2^\circ$. Combining Gaia astrometry with RVs cleanly solves the two-planet orbit (**"we should not be scared"** by multi-planet systems).

![exo 2026-12-07 p16 epsilon eridani b](../../assets/images/exo_2026-12-07_p16_epsilon_eridani_b.png)
*Joint Gaia DR4 epoch astrometry and RV fit of $\epsilon$ Eridani b (Sozzetti et al. 2026, A&A, subm.) (p. 16 of lecture_EP_07_12_2026.pdf).*

![exo 2026-12-07 p17 hd82943 two planet](../../assets/images/exo_2026-12-07_p17_hd82943_two_planet.png)
*Two-Keplerian `RvCombined` astrometric + RV orbit of HD 82943 b & c in 2:1 resonance with mutual inclination $8^\circ$ (Sozzetti et al. 2026, A&A, subm.) (p. 17 of lecture_EP_07_12_2026.pdf).*

---

## Gaia DR4 sync

- **Automated single-channel limits (`[[DPACP-292_The_Exoplanet_Candidate_Catalogue]]` Sect. 4)**: The DR4 exoplanet pipeline (`OrbitalAlternativeMultiple`) fits two-Keplerian triples (1,088 total, 22 containing one companion $< 30\,M_{\rm J}$ paired with a $> 30\,M_{\rm J}$ stellar or brown-dwarf companion), but includes **zero automated two-planet Keplerian fits yet**. Resolving multi-planet architectures therefore relies on joint astrometry + RV fits (`RvConstrainedMultipleSystems` or custom epoch-astrometry + RV MCMC).
- **3D confirmations in DR4 (`DPACP-292`, `[[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]`)**:
  - **8 newly confirmed Gaia DR4 planets (`Gaia-7 b` to `Gaia-14 b`)**: Four confirmed internally via `AstroSpectroSB1` (`Gaia-10 b` to `Gaia-13 b`), three via external RVs + Gaia astrometry (`Gaia-7 b` to `Gaia-9 b`), and one nearly coplanar ($J = 5.1^\circ$) circumbinary planet via `K2A0` + RVS (`Gaia-14 b`).
  - **60 `K2A0` + `SB1SB1` triples (`DPACP-248` Sect. 5.4)**: Joint MCMC fits of `epoch_astrometry` and `rvs_epoch_parameters_single` break the $\pi$ node ambiguity on every system and directly measure mass ratio vs. flux ratio.
  - **`RvConstrained` fits (`DPACP-292` Sect. 7)**: Jointly fitting 662 known RV planets in 564 systems recovers $P$ and $e$ tightly for $a_0/\sigma_{a_0} > 3$ while exposing the $\sim 30\,\mu{\rm as}$ per-transit systematic floor below $a_0 \approx 50\,\mu{\rm as}$.

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] | [[Gaia_DR4_MOC]]
- **Source lecture note**: 2026-12-07 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_07_12_2026.pdf, slides 16 to 17
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-226_High-Accuracy_Dynamics]]
