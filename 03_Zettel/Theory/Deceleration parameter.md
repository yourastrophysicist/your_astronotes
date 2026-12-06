---
layout: "default"
title: "Deceleration parameter"
---
the **deceleration parameter** $q_0$ measures the second derivative of the scale factor today, in units of the expansion rate. it is defined positive for deceleration, by historical convention, when everyone expected gravity to slow the expansion.

## definition

Wikipedia ([Deceleration parameter](https://en.wikipedia.org/wiki/Deceleration_parameter)): "a dimensionless measure of the cosmic acceleration of the expansion of space in a Friedmann–Lemaître–Robertson–Walker universe". "The minus sign and name 'deceleration parameter' are historical"; since the 1998-2003 evidence for acceleration, the present-day value is believed negative.

the professor (notes Section 0, p. 0.17, eq. (0.8); Rodighiero slides, Chapter 0, slide 26): "a further cosmological parameter, measuring the deceleration or the acceleration of the cosmological expansion", "naturally positive (to indicate deceleration under self-gravity), but may become negative (acceleration) for a sufficiently large value of the cosmological constant."

![obscos_notes_s0_p017.png](../../assets/images/obscos_notes_s0_p017.png)
*Eq. (0.7) linking curvature to the density parameters and eq. (0.8) defining $q_0 = -\ddot a a/\dot a^2 = \Omega_m/2 - \Omega_\Lambda$ (course notes, Section 0, p. 0.17).*

## the formula

$$\boxed{\, q_0 \equiv -\left.\frac{\ddot a\,a}{\dot a^2}\right|_{t_0} = \frac{\Omega_m}{2} - \Omega_\Lambda \,} \quad (0.8)$$

equivalently $q_0 = -\ddot a(t_0)/H_0^2$ with $a(t_0) = 1$.

## the derivation

1. **acceleration equation in parameter form**, first of (0.6):
$$\ddot a = -\frac{\Omega_m H_0^2}{2a^2} + \Omega_\Lambda H_0^2\,a$$
2. **evaluate today**, $a = 1$, $\dot a = H_0$:
$$\ddot a(t_0) = H_0^2\left(-\frac{\Omega_m}{2} + \Omega_\Lambda\right)$$
3. **divide by $-\dot a^2/a = -H_0^2$**: (0.8).

with radiation (pressure $p = \rho c^2/3$ counts in $\rho + 3p/c^2$): $q_0 = \Omega_m/2 + \Omega_r - \Omega_\Lambda$.

- pure matter, $\Omega_m = 1$: $q_0 = 0.5$ (EdS).
- empty (Milne): $q_0 = 0$.
- pure $\Lambda$: $q_0 = -1$.
- course values $0.3$, $0.7$: $q_0 = -0.55$ (my check).
- Planck $0.315$, $0.685$: $q_0 = -0.53$ (my check; Planck does not quote $q_0$ directly).

in the notes' section 0.4 the models are labelled by $q_0$: open $q_0 < 0.5$, flat $0.5$, closed $q_0 > 0.5$, valid when $\Lambda = 0$ (then $q_0 = \Omega_m/2$ and $k \propto \Omega_m - 1$).

## the general formula and its evolution

for fluids with equation of state $w_i$:
$$q = \frac{1}{2}\sum_i \Omega_i(z)\left(1 + 3 w_i\right)$$
a component accelerates only if $w < -1/3$. also
$$q = -1 - \frac{\dot H}{H^2}$$
so $q = -1$ means $H$ constant (de Sitter).

flat $\Lambda$CDM, no radiation:
$$q(z) = \frac{\tfrac{1}{2}\Omega_m (1+z)^3 - \Omega_\Lambda}{\Omega_m(1+z)^3 + \Omega_\Lambda}$$
$q \to 1/2$ at high $z$, $q \to -1$ in the future.

## the two redshifts that get confused

- **acceleration starts** at $q = 0$, $\Omega_m(1+z)^3 = 2\Omega_\Lambda$:
$$1 + z_{\rm acc} = \left(\frac{2\Omega_\Lambda}{\Omega_m}\right)^{1/3}$$
$z_{\rm acc} = 0.63$ for $0.315/0.685$, $0.67$ for $0.3/0.7$ (my check). this is the notes' "transition to phase a $z \sim 0.7$" (p. 0.31). the look-back time to $z_{\rm acc}$ is about 6 Gyr (my check).
- **$\Lambda$ equals matter** at $\Omega_m(1+z)^3 = \Omega_\Lambda$: $z_\Lambda = 0.30$ ($0.315/0.685$) or $0.33$ ($0.3/0.7$) (my check).

acceleration starts before $\Lambda$ dominates because its pressure counts three times in $\rho + 3p/c^2$.

## where the series comes from

Taylor expansion around today, $a(t_0) = 1$:
$$a(t) = 1 + H_0\,(t - t_0) - \frac{1}{2}\, q_0 H_0^2\,(t - t_0)^2 + \dots$$
$H_0$ and $q_0$ are defined **kinematically**, without dynamics. the Friedmann equations enter only to relate $q_0$ to the content, as in (0.8).

inserting in $1 + z = 1/a$ and $d_C = c\int dt/a$:
$$d_L = \frac{c}{H_0}\left[z + \frac{1 - q_0}{2}\, z^2 + \dots\right]$$

## the discovery

SN Ia at $z \sim 0.5$ are fainter than predicted for $q_0 \geq 0$. Riess et al. (1998): the high-$z$ SNe are "10% to 15% farther than expected" for $\Omega_m = 0.2$ without $\Lambda$, consistent with $q_0 < 0$ at $2.8\sigma$ and $3.9\sigma$ for two light-curve methods. Riess et al. (2004), with HST SNe at $z > 1$, see the earlier deceleration and place the transition at $z = 0.46 \pm 0.13$ in a simple kinematic model. see [[Supernova Hubble diagram]].

## what the professor stresses

- (0.7) and (0.8) together express the link between geometry, dynamics and kinematics (p. 0.17).
- positive under self-gravity, negative only with a large enough $\Lambda$.
- the change of phase at $z \sim 0.7$ in the standard model (p. 0.31).

## likely oral questions

- *define $q_0$ and derive (0.8).* acceleration equation at $t_0$.
- *why is acceleration evidence for $\Lambda$?* with $\Omega_m > 0$ and ordinary matter $q_0 > 0$; $q_0 < 0$ needs a component with $w < -1/3$.
- *when did acceleration begin?* $z \approx 0.6$-$0.7$, about 6 Gyr ago.

## where it goes wrong

- $q_0 = \Omega_m/2 - \Omega_\Lambda$ ignores radiation; fine today, wrong at high $z$.
- the $d_L$ series is only good for $z \lesssim 0.3$; high-$z$ SNe need the full integral.
- $z_{\rm acc}$ and $z_\Lambda$ are different redshifts.

## sources

- course notes, Section 0, pp. 0.11-0.13, 0.17, 0.31, eqs. (0.6), (0.8)
- Rodighiero slides, Chapter 0, slide 26
- Wikipedia, [Deceleration parameter](https://en.wikipedia.org/wiki/Deceleration_parameter)
- Riess et al. 1998, [arXiv:astro-ph/9805201](https://arxiv.org/abs/astro-ph/9805201)
- Riess et al. 2004, [arXiv:astro-ph/0402512](https://arxiv.org/abs/astro-ph/0402512)

## see also

- [[Hubble constant and deceleration parameter]]
- [[Friedmann equations]]
- [[GR Friedmann with Lambda]]
- [[Cosmological constant]]
- [[ΛCDM current parameters]]
- [[Supernova Hubble diagram]]
- [[Density parameters]]
- [[Cosmic eras]]
- [[Type Ia supernovae as standard candles]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- removed "Planck $q_0 = -0.527 \pm 0.011$" (not a Planck quoted parameter) and "1998 measured $q_0 \approx -0.6$" (not in the abstracts); replaced with the Riess 1998 and 2004 statements; added notes derivation, figure, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Deceleration parameter**. "The deceleration parameter q $q$ in cosmology is a dimensionless measure of the cosmic acceleration of the expansion of space in a Friedmann–Lemaître–Robertson–Walker universe. It is defined by: q = d e f − a ¨ a a ˙ 2 $q\ {\stackrel {\mathrm {def} }{=}}\ -{\frac { {\ddot {a}}a}{ {\dot {a}}^{2}}}$ where a $a$ is the scale factor of the universe and the dots indicate derivatives by proper time." ([Wikipedia](https://en.wikipedia.org/wiki/Deceleration_parameter))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[General_Relativity_MOC]]
- [[Observational_Cosmology_MOC]]
