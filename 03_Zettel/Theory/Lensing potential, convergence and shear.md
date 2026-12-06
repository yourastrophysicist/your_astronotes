---
layout: "default"
title: "Lensing potential, convergence and shear"
---
the **lensing potential** $\psi(\theta)$ is the scaled projection of the Newtonian potential of the lens. its gradient is the reduced deflection angle, its Laplacian is twice the **convergence** $\kappa = \Sigma/\Sigma^\ast$, and the trace-free part of its Hessian is the **shear** $\gamma$. $\kappa$ magnifies isotropically, $\gamma$ stretches circles into ellipses.

## definition

Wikipedia ([Gravitational lensing formalism](https://en.wikipedia.org/wiki/Gravitational_lensing_formalism)): "the deflection potential can also be written as a scaled projection of the Newtonian gravitational potential $\Phi$ of the lens"; the Jacobian of the lens map splits into a convergence term and "a trace-free term involving the shear"; the "critical surface density (not to be confused with the critical density of the universe)" normalises $\kappa$.

the professor's framing (course notes, Section 2.4, "The general lensing solution", pp. 2.15-2.20): for a lens without symmetry, "a most effective treatment ... in terms of a lensing potential", whose first and second derivatives give the deflection and the surface density.

## the formula

$$\psi(\theta) = \frac{1}{D'}\frac{2}{c^2}\int dz\,\Phi(D_D\theta, z) \qquad [2.19]$$

$$\nabla_\theta\psi = \alpha \quad [2.20], \qquad \nabla_\theta^2\psi = 2\kappa, \quad \kappa \equiv \frac{\Sigma}{\Sigma^*}, \quad \Sigma^* = \frac{c^2}{4\pi G}\frac{D_S}{D_D D_{DS}} \quad [2.11],[2.22],[2.23]$$

$$\gamma_1 = \tfrac12(\psi_{11} - \psi_{22}) = \gamma\cos 2\phi, \qquad \gamma_2 = \psi_{12} = \gamma\sin 2\phi \qquad [2.31]$$

$$A_{ij} = \frac{\partial\beta_i}{\partial\theta_j} = \delta_{ij} - \psi_{ij} = (1-\kappa)\begin{pmatrix}1&0\\0&1\end{pmatrix} - \gamma\begin{pmatrix}\cos 2\phi & \sin 2\phi\\ \sin 2\phi & -\cos 2\phi\end{pmatrix} \qquad [2.25],[2.32]$$

$$\mu = \frac{1}{\det A} = \frac{1}{(1-\kappa)^2 - \gamma^2} \qquad [2.26],[2.33]$$

## the derivation

assumptions: thin lens, weak field, small angles (notes p. 2.7).

1. **deflection as a line integral**: $\hat\alpha = \frac{2}{c^2}\int\nabla_\perp\Phi\,dl$ ([2.3]); the factor 2 is the GR factor of [[Light deflection]].
2. **change variables** $\xi = D_D\theta$, so $\nabla_\theta = D_D\nabla_\xi$. applying $\nabla_\theta$ to [2.19] gives $\frac{D_D}{D'}\frac{2}{c^2}\int\nabla_\perp\Phi\,dz = \frac{D_{DS}}{D_S}\hat\alpha = \alpha$ ([2.20]).
3. **second derivative**: $\nabla_\theta^2\psi = \frac{D_D D_{DS}}{D_S}\frac{2}{c^2}\int\nabla_\perp^2\Phi\,dz$. write $\nabla_\perp^2 = \nabla^2 - \partial_z^2$; the $\partial_z^2$ term integrates to $[\partial_z\Phi]_{-\infty}^{+\infty} = 0$ for a bounded lens (the notes argue by forward-backward symmetry).
4. **Poisson** $\nabla^2\Phi = 4\pi G\rho$ and $\int\rho\,dz = \Sigma$: $\nabla_\theta^2\psi = \frac{8\pi G D}{c^2}\Sigma = 2\Sigma/\Sigma^\ast$ ([2.21]-[2.23]). a two-dimensional Poisson equation.
5. **invert it** with the 2D Green function $\ln\lvert\theta\rvert/2\pi$: $\psi = \frac1\pi\int\kappa(\theta')\ln\lvert\theta-\theta'\rvert\,d^2\theta'$ and $\alpha = \frac1\pi\int\kappa(\theta')\frac{\theta-\theta'}{ \mid \theta-\theta'\vert^2}d^2\theta'$ ([2.24]). in practice a grid of $\Sigma$ and FFTs (p. 2.18).
6. **Jacobian**: from $\beta = \theta - \nabla\psi$, $A_{ij} = \delta_{ij} - \psi_{ij}$ ([2.25]). split the symmetric matrix into trace ($\kappa$) and trace-free ($\gamma_1, \gamma_2$) parts ([2.30]-[2.32]).
7. **circular source of radius $R$** (Enia Lesson 1, slides 48-51): with $\gamma = 0$ the image is a circle of radius $R/(1-\kappa)$; with shear, an ellipse with axes $a = R/(1-\kappa-\gamma)$, $b = R/(1-\kappa+\gamma)$.

checks:
- $\det A = (1-\kappa)^2 - \gamma^2$, so $\mu = ab/R^2$: consistent with "image area over source area".
- uniform sheet with $\Sigma = \Sigma^\ast$: $\kappa = 1$, $\gamma = 0$, $\beta = 0$ for every $\theta$, the "perfect lens" of p. 2.10.
- point lens outside the mass: $\kappa = 0$, $\gamma = \theta_E^2/\theta^2$ (my check); on the ring $\gamma = 1$ and $\det A = 0$.
- $\gamma$ is a spin-2 quantity: rotating axes by $\varphi$ rotates $(\gamma_1, \gamma_2)$ by $2\varphi$.

## worked numbers

$\Sigma^\ast$ (my check, following Narayan and Bartelmann's scaling): $\Sigma^\ast = 0.35\ \text{g cm}^{-2}\,(D/1\,\text{Gpc})^{-1}$ with $D = D_D D_{DS}/D_S$, i.e. about $1.7\times10^3\,M_\odot\,\text{pc}^{-2}$ for $D = 1$ Gpc. the notes ([2.12b]) take $D = c/H_0 \approx 4200$ Mpc and get $\approx 0.1$ g cm$^{-2}$ (my check: 0.083).

## figures

![obscos_notes_s2_p104.png](../../assets/images/obscos_notes_s2_p104.png)
*A circular source mapped by convergence alone (larger circle) and by convergence plus shear (ellipse): $\kappa$ magnifies isotropically, $\gamma$ distorts (course notes, Section 2, Fig. 9, p. 2.19).*

![obscos_enia_l1_s52.png](../../assets/images/obscos_enia_l1_s52.png)
*Maps for a simulated lens of the convergence, the lensing potential, and the two shear components $\gamma_1, \gamma_2$: "convergence closely follows the lens mass distribution", "potential immediately gives an intuition on deflection angle", "shear is just a mess" (A. Enia, Lesson 1, slide 52).*

## what the professor stresses

- the two "fundamental properties": $\nabla\psi = \alpha$ and $\nabla^2\psi = 2\kappa$ (Enia Lesson 1, slides 43-44; notes [2.20], [2.23]).
- the Hessian of $\psi$ "describes the deviation of the lens mapping from the identity mapping" (p. 2.18).
- $\Sigma > \Sigma^\ast$ defines a strong lens, $\kappa < 1$ weak lensing with a one-to-one map (pp. 2.10, 2.20).
- the cosmological use is the inverse problem: from observed shapes ($\gamma$) back to $\kappa$, i.e. to mass (p. 2.17).

likely oral questions:
- *define $\psi$ and show that its gradient is the deflection.* steps 1-2.
- *show that its Laplacian is $2\kappa$.* steps 3-4.
- *what do convergence and shear do to a round galaxy?* $\kappa$ enlarges, $\gamma$ makes an ellipse with axis ratio $(1-\kappa-\gamma)/(1-\kappa+\gamma)$.
- *what is $\Sigma^\ast$ physically?* the surface density that focuses every ray from the source onto the observer.

## where it goes wrong

- the printed shear matrix in [2.32] has $\cos\phi$ in both diagonal entries and uses $\phi$ instead of $2\phi$. the trace-free part must be $\begin{pmatrix}\cos2\phi & \sin2\phi\\ \sin2\phi & -\cos2\phi\end{pmatrix}$ (standard form in Bartelmann and Schneider 2001, section 3; my check: otherwise $\mathrm{Tr}A \neq 2(1-\kappa)$).
- calling $\gamma$ a vector. it transforms as spin 2.
- the mass-sheet degeneracy: adding a uniform sheet and rescaling, $\kappa \to \lambda\kappa + (1-\lambda)$, leaves image shapes unchanged. shear alone fixes $\kappa$ only up to this.
- confusing $\Sigma^\ast$ with the cosmological critical density $\rho_c$ ([[Critical density]]).

## see also

- [[Gravitational lensing - intro]]
- [[Lens equation and Einstein radius]]
- [[Critical curves and caustics]]
- [[Weak lensing and cosmic shear]]
- [[Bartelmann_Schneider_2001_Weak_Gravitational_Lensing]]
- [[Observational_Cosmology_MOC]]

## sources

- course notes, Section 2, pp. 2.9-2.20, eqs. [2.6], [2.9bis]-[2.12b], [2.19]-[2.33]; Fig. 9.
- A. Enia, Lesson 1, slides 43-52.
- Wikipedia, [Gravitational lensing formalism](https://en.wikipedia.org/wiki/Gravitational_lensing_formalism).
- Bartelmann M., Schneider P. 2001, Phys. Rep. 340, 291, [arXiv:astro-ph/9912508](https://arxiv.org/abs/astro-ph/9912508).
- Narayan R., Bartelmann M., [arXiv:astro-ph/9606001](https://arxiv.org/abs/astro-ph/9606001).
