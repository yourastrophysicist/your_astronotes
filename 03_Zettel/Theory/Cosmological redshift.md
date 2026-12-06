---
layout: "default"
title: "Cosmological redshift"
---
photons emitted at a past cosmic time arrive today with longer wavelength. the **cosmological redshift** measures how much the scale factor has grown between emission and reception:
$$1 + z = \frac{a(t_0)}{a(t_e)} = \frac{1}{a(t_e)}$$

## definition

Wikipedia ([Redshift](https://en.wikipedia.org/wiki/Redshift)): "a redshift is an increase in the wavelength, or equivalently, a decrease in the frequency, of electromagnetic radiation." of its three forms (Doppler, gravitational, cosmological), the cosmological one is caused by the expansion of the universe and "can be written as a function of $a$, the time-dependent cosmic scale factor".

the professor (notes Section 0, p. 0.10; Rodighiero slides, Chapter 0, slide 14): "the cosmological redshift $z$ is a measure of how much the scale factor has changed from the epoch when the signal has been sent to that it has been received". for large distances "the redshift is a very fundamental measure of distance".

## the formula

$$\boxed{\, \frac{\lambda_{\rm obs}}{\lambda_{\rm emit}} = \frac{\nu_e}{\nu_0} = 1 + z = \frac{1}{a(t_e)} \,}$$

a photon emitted at $z = 1$ has its wavelength doubled by today; at $z = 4$, multiplied by 5.

## the derivation (notes section 0.2)

assumptions: RW metric (0.1), source $Q$ at comoving $r_e$ emitting at $t_e$, fundamental observer $O$ at $r = 0$ receiving at $t_0$; radial photon, so $d\vartheta = d\varphi = 0$.

1. **null condition.** $ds^2 = 0$ in (0.1) with only $dt$ and $dr$ gives $c\,dt/a(t) = dr/\sqrt{1-kr^2}$ (sign chosen for an incoming ray).
2. **integrate source to observer**, eq. (0.01):
$$\int_0^{r_e}\frac{dr}{c\sqrt{1-kr^2}} = \int_{t_e}^{t_0}\frac{dt}{a(t)}$$
3. **second wave crest**, emitted at $t_e + dt_e$, received at $t_0 + dt_0$. the left side is the same (comoving coordinates do not change), so
$$\int_{t_e}^{t_e+dt_e}\frac{c\,dt}{a(t)} = \int_{t_0}^{t_0+dt_0}\frac{c\,dt}{a(t)}$$
(the common interval $[t_e+dt_e, t_0]$ cancels).
4. **short intervals**, $dt_e, dt_0 \ll t_0$, so $a$ is constant across each:
$$\frac{dt_e}{a(t_e)} = \frac{dt_0}{a(t_0)}, \qquad a(t_0) = 1$$
5. **periods to frequencies.** $dt$ is one period, so
$$\frac{a(t_e)}{a(t_0)} = \frac{dt_e}{dt_0} = \frac{\nu_0}{\nu_e}, \qquad \nu_0 = \nu_e\, a(t_e)$$
6. **definition of $z$** from the Doppler convention, $z \equiv (\nu_e - \nu_0)/\nu_0 = a(t_e)^{-1} - 1$:
$$\boxed{(1+z) = a(t_e)^{-1} = \nu_e/\nu_0}$$

**checks.** at low $z$ it gives back $v \simeq cz$ (p. 0.10). $k$ dropped out: the redshift depends only on the ratio of scale factors, not on the geometry or the path.

![obscos_deck_ch0_s12.png](../../assets/images/obscos_deck_ch0_s12.png)
*Set-up of the derivation: photons sent from source Q at comoving coordinate $r_e$ and time $t_e$ to a fundamental observer at $r = 0$, with the null-geodesic integral (Rodighiero slides, Chapter 0, slide 12; notes p. 0.9).*

## Doppler or not?

at low $z$ the formula reduces to $z \approx v/c$, which is why $cz$ is called a recession velocity. at $z \gtrsim 1$, "$v = cz$" exceeds $c$ and has no meaning.

Wikipedia adds a caution: the usual picture of photons "stretched by expanding space" "can be misleading". the cosmological redshift "can be interpreted as an accumulation of infinitesimal Doppler shifts along the trajectory of the light" (Bunn and Hogg 2009). the two descriptions give the same $1 + z = 1/a$; what is wrong is applying the special-relativistic Doppler formula to the total $z$.

## consequence: photons lose energy

$\nu_0 = \nu_e/(1+z)$, so radiation energy density scales as $a^{-4}$: $a^{-3}$ from volume, $a^{-1}$ from energy (notes p. 0.15). the same $1+z$ also slows the arrival rate, which gives the two factors of $(1+z)$ in [[Luminosity distance]].

## the implications

- **CMB photons** observed at $\lambda \sim 1$ mm were emitted at $\sim 1\,\mu$m at $z = 1100$; $T = 2.725 \times 1101 \approx 3000$ K (my check).
- **Lyman-$\alpha$** (1216 Å) from $z = 6$ is observed at about 8500 Å.
- **CO(1-0)** at 115 GHz from $z = 6$ is observed at about 16 GHz.

## practical use

once $z$ is measured from line shifts:
- scale factor at emission, $a = 1/(1+z)$.
- CMB temperature then, $T = T_0(1+z)$.
- photon energy density then, $\rho_\gamma \propto (1+z)^4$.
- distances and times need a cosmological model: [[Radial comoving distance]], [[Time-redshift relation]].

## what the professor stresses

- the derivation from the RW metric with two successive signals (notes pp. 0.9-0.10, slides 12-13).
- $z$ measures the change of scale factor "between two cosmic epochs" (slide 14), and generalizes $v = cz$ "to sources at any distances in space-time" (p. 0.10).

## likely oral questions

- *derive $1+z = 1/a(t_e)$.* steps 1-6 above.
- *is the cosmological redshift a Doppler effect?* not globally; locally it is a sum of infinitesimal Doppler shifts. the global formula depends only on $a(t_e)/a(t_0)$.
- *why does radiation dilute as $a^{-4}$?* volume plus redshift of each photon.

## where it goes wrong

- the redshift gives the ratio of scale factors and nothing else, unless a model is assumed.
- gravitational redshift and peculiar Doppler shifts add on top, at the level of $10^{-3}$ for galaxies.
- $v = cz$ is a low-$z$ approximation.

## sources

- course notes, Section 0, pp. 0.9-0.10, eq. (0.01)
- Rodighiero slides, Chapter 0, slides 12-14
- Wikipedia, [Redshift](https://en.wikipedia.org/wiki/Redshift)
- Bunn and Hogg 2009, The kinematic origin of the cosmological redshift, [arXiv:0808.1081](https://arxiv.org/abs/0808.1081)

## see also

- [[Hubble's law and cosmological redshift]]
- [[Hubble law]]
- [[FLRW metric]]
- [[Comoving vs proper coordinates]]
- [[Radial comoving distance]]
- [[Spectroscopic redshift from line shifts]]
- [[Time-redshift relation]]
- [[Photon decoupling and CMB]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- derivation rewritten in the notes' form (keeping $k$, two wave crests, eq. 0.01); "not a Doppler effect" softened per Bunn and Hogg 2009; figure and sources added.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Redshift|500](https://commons.wikimedia.org/wiki/Special:FilePath/Redshift.svg?width=600)
*Absorption lines in the optical spectrum of a supercluster of distant galaxies (BAS11) (right), as compared to those in the optical spectrum of the Sun (left). Arrows indicating Redshift* ([Commons file page](https://commons.wikimedia.org/wiki/File:Redshift.svg), Georg Wiora (Dr. Schorsch) created this image from the original JPG. Derivative work:Kes47 (talk), CC BY-SA 3.0, as used on the Wikipedia article [Redshift](https://en.wikipedia.org/wiki/Redshift))

- **Redshift**. "In physics, a redshift is an increase in the wavelength, or equivalently, a decrease in the frequency, of electromagnetic radiation (such as light). The opposite change, a decrease in wavelength and increase in frequency and energy, is known as a blueshift." ([Wikipedia](https://en.wikipedia.org/wiki/Redshift))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Comoving vs proper coordinates]]
- [[Cosmic look-back time]]
- [[Distance ladder derivations]]
- [[FLRW metric]]
- [[Hubble flow distances]]
- [[Hubble law]]
- [[K-correction]]
- [[Killing vectors and conserved quantities]]
- [[Matter vs radiation density scaling]]
- [[Peculiar velocities of galaxies and structures]]
- [[Spectroscopic redshift from line shifts]]
- [[Time-redshift relation]]
- [[Timelike vs null vs spacelike]]
- [[Observational_Cosmology_MOC]]
