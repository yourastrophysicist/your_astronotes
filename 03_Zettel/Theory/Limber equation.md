---
layout: "default"
title: "Limber equation"
---
the **Limber equation** relates the angular correlation function $w(\theta)$ of a projected catalogue to the spatial correlation function $\xi(r)$, given the radial distribution of the sources. it lets us infer 3D clustering from 2D positions. a power law $\xi \propto r^{-\gamma}$ projects to $w \propto \theta^{1-\gamma}$.

## definition

Wikipedia has no article on the Limber equation (checked: "Limber approximation" returns 404), so the definition here is the professor's.

notes §1.1.3 and Appendix 1.A.1 (p. 1.11 and 1.50 to 1.53); slide 15: "its spatial and angular versions have a relatively simple relationship between them. This allows one to extract an estimate of the spatial function from the angular version." first discussed by Rubin (1954) and Limber (1954).

assumptions (slide 15):
1. clustering is independent of source luminosity (the **Limber hypothesis**). it fails for cD galaxies, which sit in the centres of rich clusters.
2. $\theta_{12} \ll 1$ rad.
3. the physical separation of a pair is much smaller than the distance to the sources, $r_{12} \ll d^\ast$.

## the formula

low redshift (Euclidean), notes [1.8] = [A.9]:

$$\boxed{\,w(\theta) \simeq \frac{\theta \displaystyle\int_0^\infty \psi^2(x)\,x^5\,dx \int_{-\infty}^{\infty} dy\;\xi\!\left(d^* x\,\theta\sqrt{1+y^2}\right)}{\left[\displaystyle\int_0^\infty \psi(x)\,x^2\,dx\right]^2}\,}$$

with $x = d/d^\ast$ the reduced distance ($d^\ast$ the typical distance of the sample), $y = (x_1 - x_2)/(x\theta)$, and $\psi(x)$ the visibility function [A.5].

cosmological distances (notes [1.12a], slide 20): replace $\psi$ by the redshift distribution $dN/dz$:

$$w(\theta) = \frac{2}{c}\int_0^\infty dz\left(\frac{dN}{dz}\right)^2 H(z)\int_0^{\pi_{\max}} d\pi\;\xi\!\left(\sqrt{d_A^2\theta^2 + \pi^2}\right)\times\left[\int_0^\infty dz\,\frac{dN}{dz}\right]^{-2} \qquad [1.12a]$$

with $H(z) = H_0\sqrt{\Omega_m(1+z)^3 + \Omega_K(1+z)^2 + \Omega_\Lambda}$ and $\pi$ the separation along the line of sight.

## the derivation (Appendix 1.A.1)

1. **one-galaxy probability.** a galaxy of luminosity $L$ in $dL\,dV$: $\delta P = \Phi(L)\,dL\,dV$ [A.1], with $\Phi$ the luminosity function (Schechter, cutoff at $L^\ast$).
2. **pair probability.** $\delta^4 P = \Phi(L_1)\Phi(L_2)[1 + G(L_1,L_2,r_{12})]\,dL_1dV_1dL_2dV_2$ [A.2].
3. **Limber hypothesis.** factorise: $G(L_1,L_2,r_{12}) = \xi(r_{12})$, independent of $L$ [A.3].
4. **selection.** flux limit $S_0$ through a selection function $f(S/S_0)$. typical distance $d^\ast = (L^\ast/4\pi S_0)^{1/2}$ [A.4].
5. **surface density.** with $dV = d^2\,dd\,d\Omega$ and $S = L/4\pi d^2$:

   $$n_\Omega = \frac{d^{*3}}{3}\int_0^\infty \psi(x)\,x^2 dx, \qquad \psi(x) = \int_0^\infty \Phi(L)\,f\!\left[\frac{L}{L^*}x^{-2}\right]dL \quad [A.5]$$

   $\psi$ is the probability that a source at reduced distance $x$ is selected.
6. **pair counts on the sky.** integrate [A.2] along both lines of sight and compare with [1.3]:

   $$n_\Omega^2[1 + w]\,d\Omega_1 d\Omega_2 = d\Omega_1 d\Omega_2\,\frac{d^{*6}}{9}\int\psi(x_1)x_1^2dx_1\int\psi(x_2)x_2^2[1 + \xi(r_{12})]\,dx_2 \quad [A.6]$$

   the "1" term reproduces $n_\Omega^2$ and cancels, leaving $w$ as the $\xi$-weighted double integral over $[\int\psi x^2dx]^2$.
7. **geometry.** cosine rule, [A.7]: $r_{12}^2/d^{\ast2} = x_1^2 + x_2^2 - 2x_1x_2\cos\theta$.
8. **small angle, close pairs.** $\cos\theta \simeq 1 - \theta^2/2$, so $r_{12}^2 = d^{\ast2}[(x_1 - x_2)^2 + x_1x_2\theta^2]$. only $x_1 \approx x_2$ contribute; set $x = (x_1+x_2)/2$, $x_1x_2 \approx x^2$, $y = (x_1-x_2)/(x\theta)$:

   $$r_{12}^2 = d^{*2}x^2\theta^2(1 + y^2) \quad [A.8]$$

9. **change variables.** $dx_2 \to d(x_1 - x_2) = x\theta\,dy$, extend $y$ to $\pm\infty$ (the integrand dies off since $\xi$ decays). this splits the integral into one along the line of sight ($x$) and one across the pair ($y$), giving [A.9] above.
10. **power law.** insert $\xi = Br^{-\gamma}$:

    $$w(\theta) = \theta^{1-\gamma}\,B\,d^{*-\gamma}\left[\int\psi x^2dx\right]^{-2}\int_0^\infty\psi^2(x)\,x^{5-\gamma}dx\int_{-\infty}^{\infty}(1+y^2)^{-\gamma/2}dy$$

11. **the $y$ integral.** with $z = 1 + y^2$ it is a Beta function:

    $$\int_{-\infty}^{\infty}(1+y^2)^{-\gamma/2}dy = \frac{\Gamma(1/2)\,\Gamma[(\gamma-1)/2]}{\Gamma(\gamma/2)} \equiv H_\gamma$$

result: $w(\theta) = A\,\theta^{1-\gamma}$, so

$$\boxed{\,\delta = \gamma - 1\,}$$

the angular slope is one less than the spatial one (notes [1.9], [1.10]). the APM value $\delta \simeq 0.8$ gives $\gamma \simeq 1.8$.

for cosmological distances the amplitude becomes (notes [1.12b], slide 20):

$$A = \frac{\sqrt\pi\,\Gamma[(\gamma-1)/2]}{c\,\Gamma(\gamma/2)}\,r_0^\gamma\int_0^\infty dz\left(\frac{dN}{dz}\right)^2 H(z)\,d_A^{1-\gamma}\times\left[\int_0^\infty dz\,\frac{dN}{dz}\right]^{-2} \qquad [1.12b]$$

checks:
- dimensions: $\theta$ is dimensionless, $B\,d^{\ast-\gamma}$ is dimensionless because $B = r_0^\gamma$. fine.
- depth scaling: at fixed $\psi$, $A \propto d^{\ast-\gamma}$ while the angle enters as $\theta\,d^\ast$ inside $\xi$. this is [1.7] again.
- $\gamma \to 1$: $\Gamma[(\gamma-1)/2]$ diverges. the line-of-sight integral of $r^{-1}$ is logarithmically divergent, so the projection needs $\gamma > 1$.

## worked numbers

$H_\gamma$ for $\gamma = 1.8$ (my check): $\Gamma(0.5) = 1.7725$, $\Gamma(0.4) = 2.2182$, $\Gamma(0.9) = 1.0686$, so $H_{1.8} = 1.7725 \times 2.2182/1.0686 \approx 3.68$.

## where it goes wrong

- the notes print the Gamma function in [1.10] and [A.11] as $\Gamma(\gamma - 1/2)$; the slide 20 form [1.12b] and the Beta-function integral give $\Gamma[(\gamma-1)/2]$ (my check). with $\gamma = 1.8$ the two differ: $\Gamma(1.3) = 0.897$ against $\Gamma(0.4) = 2.218$.
- [1.10] also carries a factor $1/2$ that I could not reproduce: the substitution $y \to z$ is two-to-one, so the $1/2$ from $dy = dz/2y$ cancels against the two branches $y > 0$, $y < 0$ (my check). [1.12b] has no such factor.
- the Limber hypothesis fails when clustering depends on luminosity, as SDSS shows it does (brighter and redder galaxies cluster more, notes Fig. 5). in practice one applies Limber to narrow luminosity or colour bins.
- at large $\theta$ or for very narrow $dN/dz$ the small-angle and $r_{12} \ll d^\ast$ assumptions fail.
- at high $z$ the result depends on $dN/dz$; a wrong photometric-redshift distribution biases the inferred $r_0$.

## what the professor stresses

- the three assumptions in a red box (slide 15).
- the use: "the Limber equation allows us to guess the behavior of the spatial correlation function from data on the angular one" and the conclusion $\gamma \sim 1.8$ (slide 16).
- the cosmological generalisation with $dN/dz$, $d_A$ and $H(z)$ (slide 20); for high-$z$ populations with no spectroscopic redshifts, $dN/dz$ comes from a spectroscopic subsample, photometric redshifts, or models (notes p. 1.20).

likely oral questions:
1. *state the Limber hypothesis and the other assumptions.* luminosity-independent clustering; $\theta \ll 1$; $r_{12} \ll d^\ast$.
2. *derive the relation between the slopes.* insert $\xi = Br^{-\gamma}$ in [A.9], pull out $\theta^{1-\gamma}$: $\delta = \gamma - 1$.
3. *how do you get $r_0$ of a high-$z$ population with only imaging?* measure $w(\theta)$, estimate $dN/dz$, invert [1.12b] for $r_0$.

## see also

- [[Large-scale structure of the present-day universe]]
- [[Angular two-point correlation function]]
- [[Spatial two-point correlation function and Landy-Szalay estimator]]
- [[Clustering strength of different populations and galaxy bias]]
- [[Angular diameter distance]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 1, §1.1.3 p. 1.11 to 1.14 (PDF pages 43 to 46), Appendix 1.A.1 p. 1.50 to 1.53 (PDF 82 to 85), eqs. [1.8] to [1.12b], [A.1] to [A.11].
- Rodighiero slides, Chapter 1, slides 15, 16, 20.
- Limber D. N. 1954, ApJ 119, 655; Rubin V. C. 1954 (as cited in the notes); Coles P. & Lucchin F., *Cosmology* (the derivation the notes follow).
