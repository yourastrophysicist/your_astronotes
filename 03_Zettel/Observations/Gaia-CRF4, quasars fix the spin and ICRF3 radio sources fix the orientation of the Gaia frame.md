---
layout: "default"
title: "Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame"
---
# Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame

Because Gaia measures relative angles between stars, an unconstrained AGIS solution defines an internal reference frame $\tilde C$ that can have an arbitrary solid-body orientation offset $\boldsymbol\varepsilon_0$ and constant spin $\boldsymbol\omega$ relative to the International Celestial Reference System (ICRS). In the small-angle approximation, the true ICRS frame $C$ is recovered by rotating $\tilde C$ by $\boldsymbol\varepsilon(t) = \boldsymbol\varepsilon_0 + (t - t_\mathrm{ep})\boldsymbol\omega$:

$$C = \tilde C + \boldsymbol\varepsilon \times \tilde C,$$

which shifts source positions and proper motions according to

$$(\tilde\alpha - \alpha)\cos\delta = \mathbf q'\boldsymbol\varepsilon_0, \quad \tilde\delta - \delta = -\mathbf p'\boldsymbol\varepsilon_0, \qquad \tilde\mu_{\alpha*} - \mu_{\alpha*} = \mathbf q'\boldsymbol\omega, \quad \tilde\mu_\delta - \mu_\delta = -\mathbf p'\boldsymbol\omega.$$

Two complementary sets of extragalactic sources determine these six parameters:
- **Orientation $\boldsymbol\varepsilon_0$**: fixed by optical counterparts of radio quasars in ICRF3 S/X. Out of 4536 ICRF3 S/X sources, 3262 have suitable Gaia counterparts and 2835 were used after rejecting 427 (13%). ICRF3 positions were propagated from J2015.0 to the DR4 reference epoch J2017.5 to account for Galactic aberration.
- **Spin $\boldsymbol\omega$**: fixed by requiring distant quasars to have zero mean proper motion, using 1 883 052 quasar candidates (with 8766, or about 0.5%, rejected; check p. 370 wording where both total and rejected counts are stated).

At microarcsecond precision, quasars do not have strictly zero apparent proper motion: the centripetal acceleration of the solar-system barycentre towards the Galactic centre ($g \simeq 2 \times 10^{-10}$ m s$^{-2}$, giving a dipole glide amplitude of $a = g/c \simeq 4.3$ µas/yr as printed, or about 5 µas/yr in the map validation) creates a systematic proper-motion dipole. AGIS solves for this Galactic acceleration glide jointly with $\boldsymbol\omega$.

New in DR4, the frame alignment is computed from 6-parameter secondary-mode solutions of the primaries, and the spacecraft attitude is rotated accordingly before the main secondary run. The public table `gaia_crf4` lists about 2.8 million candidates (drawn from 48 external catalogues in Table 4.6, coded in `found_in_catalogue` and `catalogue_id`), of which about 2 million are flagged as Gaia-CRF4 members. Proper-motion systematics on quasars dropped sharply from DR3 to DR4, down to 3.2 µas/yr on scales $> 10^\circ$ (and 2.8 µas/yr at 5 deg smoothing after subtracting the Galactic acceleration glide).

## Source
- DR4 documentation, chapter 4: `gaia_crf4` table p. 303, ICRF3 epoch propagation p. 306, frame rotation equations, ICRF3/QSO counts, and Table 4.6 pp. 368 to 372, quasar proper-motion RMS p. 392.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[AGIS, the Gaia astrometric global iterative solution as block-iterative least squares]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[Proper motion and stellar kinematics]]
- [[Gaia_DR4_MOC]]
