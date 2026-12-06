---
layout: "default"
title: "Peculiar velocities of galaxies and structures"
---
**peculiar velocities** $\vec v_{\rm pec}$ are deviations of galaxy motions from the smooth Hubble expansion, induced by the gravitational pull of surrounding large-scale mass inhomogeneities.

## definition

Wikipedia ([Peculiar velocity](https://en.wikipedia.org/wiki/Peculiar_velocity)): in physical cosmology, peculiar velocity refers to the components of a galaxy's velocity that deviate from the Hubble flow, caused by gravitational attraction toward local overdensities.

the professor (course notes, Section 4, pp. 4.1-4.18; Cassata slides, Topic 2 `Peculiar velocity field.pdf`, slides 1-24): the observed recession velocity is $cz_{\rm obs} = H_0 d + v_{\rm pec,los}$. Peculiar velocities are both a noise source on local Hubble distances ($d \lesssim 50$ Mpc) and a direct dynamical probe of the total (dark plus luminous) matter density $\Omega_m$.

## modelling the peculiar velocity field (notes Section 4.3, pp. 4.6-4.10)

decompose the peculiar velocity field into a rotational (vorticity) component and an irrotational (potential) component:
1. **rotational motions** ($\nabla\times\vec v_{\rm pec} \neq 0$): not sourced by gravity; angular momentum conservation makes vorticity decay with expansion as $v_{\rm rot} \propto a^{-1}$, so primordial rotational modes vanish.
2. **potential motions** ($\vec v_{\rm pec} = -\nabla\phi_v$): driven by gravitational potential gradients. From linear continuity $\dot\Delta + a^{-1}\nabla\cdot\vec v_{\rm pec} = 0$ and $\dot\Delta = H f(\Omega_m)\Delta$, integrating against the Green's function of the Laplacian gives (notes eqs. 4.24-4.25; Cassata slides 12-13, 19):
   $$\vec v_{\rm pec}(\vec r) = \frac{H_0 f(\Omega_m)}{4\pi}\int \frac{\Delta(\vec r')\,(\vec r' - \vec r)}{|\vec r' - \vec r|^3}\,d^3r', \qquad f(\Omega_m) \approx \Omega_m^{0.6}$$
   where the professor notes that $\vec v_{\rm pec}$ is proportional to the gravitational acceleration $\vec g$: $\vec v_{\rm pec} = \frac{2 f(\Omega_m)}{3 H_0 \Omega_m}\vec g$.

for a spherical overdensity of mean contrast $\Delta$ (Virgo infall model, Cassata slide 16):
$$\frac{v_{\rm pec}}{v_{\rm Hubble}} = \frac{f(\Omega_m)}{3}\Delta \simeq \frac{\Omega_m^{0.6}}{3}\Delta$$
the fractional deviation from the Hubble flow depends linearly on $\Omega_m^{0.6}$ and $\Delta$, and **does not depend on scale**.

![obscos_deck_ch4_s16.png](../../assets/images/obscos_deck_ch4_s16.png)
*Virgo cluster infall relation showing that the fractional peculiar velocity $v_{\rm pec}/v_{\rm Hubble} = \frac{f(\Omega_m)}{3}\Delta \simeq \frac{\Omega_m^{0.6}}{3}\Delta$ depends linearly on the density parameter and density contrast, independent of scale (Cassata slides, Peculiar velocity field, slide 16).*

## observations: Virgo infall, CMB dipole, and redshift-space distortions

- **Virgo cluster infall:** the Local Group falls toward Virgo at $v_{\rm pec} \approx 200-300$ km/s (at $d \approx 16.5$ Mpc, $v_{\rm Hubble} \approx 1150$ km/s); Virgo is close enough to be mildly nonlinear, motivating larger-scale probes.
- **CMB dipole and deep galaxy dipoles** (notes Section 4.4.2, pp. 4.13-4.18; Cassata slides 20-21): the CMB dipole ($\Delta T = \pm 3.35$ mK) corresponds to a Solar System speed of $369$ km/s and a Local Group speed of $\sim 600$ km/s toward Hydra-Centaurus / the Great Attractor / Shapley Supercluster. Replacing total mass contrast $\Delta$ by biased galaxy light contrast $\Delta_{\rm light} = b\,\Delta$ gives
  $$\vec v_{\rm pec} = \frac{H_0 \beta}{4\pi}\int \frac{\Delta_{\rm light}(\vec r)}{r^2}\hat r\,d^3r, \qquad \beta \equiv \frac{f(\Omega_m)}{b} \approx \frac{\Omega_m^{0.6}}{b}$$
  comparing the Local Group's CMB dipole velocity with the flux-weighted galaxy dipole out to $\sim 300-400$ Mpc directly measures $\beta = \Omega_m^{0.6}/b$.
- **cosmic virial theorem** (Cassata slides 8-9): small-scale pairwise velocity dispersions scale as $v_{\rm pec} \sim 1000\,\text{km/s}\,\Omega_m^{1/2}$ on cluster scales.
- **redshift-space distortions (RSD):** coherent infall squashes large-scale structures along the line of sight (Kaiser effect), while virialised cluster motions stretch them radially (Fingers of God); see [[Redshift-space distortions]].

![obscos_deck_ch4_s20.png](../../assets/images/obscos_deck_ch4_s20.png)
*Application of linear peculiar velocity theory to the CMB dipole ($\pm 3354\,\mu$K), connecting $\vec v_{\rm pec}$ to the dipole integral of galaxy number counts $dN/dS$ out to $\gtrsim 300$ Mpc via $\beta = f(\Omega_m)/b$ (Cassata slides, Peculiar velocity field, slide 20).*

## what the professor stresses

- rotational peculiar velocities decay as $a^{-1}$, so late-time linear velocities are purely potential flows (notes p. 4.7; slide 10).
- the scale-independence of $v_{\rm pec}/v_{\rm Hubble} = (f/3)\Delta$ (slide 16).
- the degeneracy between $\Omega_m$ and galaxy bias $b$ in $\beta = \Omega_m^{0.6}/b$ when using galaxy light dipoles (slides 19-21).
- why Virgo is too close and already nonlinear, requiring deep surveys ($\sim 300-400$ Mpc) to converge the cosmological dipole (slides 18, 21).

## likely oral questions

- *why do rotational peculiar velocities vanish in linear theory?* no gravitational source generates vorticity ($\nabla\times\nabla\phi = 0$), and cosmic expansion damps existing vorticity as $a^{-1}$.
- *what parameter do galaxy-dipole comparisons with the CMB dipole actually measure?* $\beta = f(\Omega_m)/b \approx \Omega_m^{0.6}/b$, because galaxies trace light with bias $b$ rather than total mass directly.
- *why can we not use the Hubble law to measure distances to Virgo or nearby galaxies?* at $d \lesssim 50$ Mpc, $v_{\rm pec} \sim 200-600$ km/s is comparable to $H_0 d$, introducing $\sim 30\%$ errors; primary/secondary indicators (Cepheids, TRGB, Tully-Fisher, Fundamental Plane) are needed instead.

## where it goes wrong

- forgetting galaxy bias $b$ and claiming the galaxy dipole measures $\Omega_m$ directly instead of $\beta = \Omega_m^{0.6}/b$.
- confusing the Sun's CMB dipole velocity ($369$ km/s) with the Local Group's velocity ($620$ km/s after removing Galactic rotation).

## sources

- course notes, Section 4, pp. 4.1-4.18, eqs. (4.24)-(4.25), (4.29)
- Cassata slides, `Peculiar velocity field.pdf`, slides 1-24
- Wikipedia, [Peculiar velocity](https://en.wikipedia.org/wiki/Peculiar_velocity)
- Strauss & Willick 1995, Phys. Rep. 261, 271, [arXiv:astro-ph/9502079](https://arxiv.org/abs/astro-ph/9502079)

## changes 2026-11-29

- enriched from Section 4 course notes and Cassata slides, added rotational vs potential decomposition, Virgo infall equation, CMB/galaxy dipole $\beta = f/b$, embedded slides 16 and 20, Wikipedia definition, Strauss & Willick 1995 arXiv ref, what the professor stresses, and oral questions.

## see also

- [[Hubble law]]
- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Growth factor D(z)]]
- [[Redshift-space distortions]]
- [[Tully-Fisher relation]]
- [[Fundamental plane of ellipticals]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Peculiar velocity**. "Peculiar velocity or peculiar motion refers to the velocity of an object relative to a rest frame—usually a frame in which the average velocity of some objects is zero." ([Wikipedia](https://en.wikipedia.org/wiki/Peculiar_velocity))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Comoving vs proper coordinates]]
- [[Observational_Cosmology_MOC]]
