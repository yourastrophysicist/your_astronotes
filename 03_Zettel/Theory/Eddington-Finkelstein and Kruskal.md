---
layout: "default"
title: "Eddington-Finkelstein and Kruskal"
---
the Schwarzschild metric in standard $(t, r, \theta, \phi)$ coordinates has a coordinate singularity at $r = 2GM$. **Eddington-Finkelstein** and **Kruskal-Szekeres** coordinates remove this singularity and reveal the global structure of the Schwarzschild geometry.

## the problem

at $r = 2GM$:
- $g_{tt} \to 0$ and $g_{rr} \to \infty$.
- the metric becomes ill-defined.

but Riemann is finite there (Kretschmann scalar = $48G^2M^2/r^6$, finite at horizon). so the singularity is **coordinate-only**, removable by a smart coordinate change.

## Eddington-Finkelstein (EF)

introduce **ingoing** EF coordinate $v = t + r^\ast$ with the **tortoise coordinate**:
$$r^* = r + 2GM\ln\lvert r/2GM - 1\rvert$$

the metric becomes:
$$ds^2 = -\left(1 - \frac{2GM}{r}\right)dv^2 + 2\,dv\,dr + r^2 d\Omega^2$$

properties:
- **smooth at $r = 2GM$**: no divergence in $g_{vv}$ or $g_{vr}$.
- **no time-reversal symmetry**: this metric describes ingoing geodesics smoothly. for outgoing, use $u = t - r^\ast$ instead.
- $v$ is constant along radial null ingoing geodesics. an infalling photon has constant $v$.

so EF is the natural coordinate system for **infalling** matter and light. used heavily in BH formation studies (collapse, accretion).

## the future + past horizons

Schwarzschild has more than one horizon when extended through the coordinate singularity. EF in $v$ describes the **future horizon** (where the future light cones tilt inward). EF in $u = t - r^\ast$ describes the **past horizon** (white hole).

## Kruskal-Szekeres

the maximally-extended Schwarzschild spacetime, covered by Kruskal coordinates $(T, X, \theta, \phi)$:
$$T = \sqrt{r/2GM - 1}\,e^{r/4GM}\sinh(t/4GM)$$
$$X = \sqrt{r/2GM - 1}\,e^{r/4GM}\cosh(t/4GM)$$
(for $r > 2GM$, analytic continuation handles $r < 2GM$).

metric in Kruskal:
$$ds^2 = \frac{32 G^3 M^3}{r}e^{-r/2GM}(-dT^2 + dX^2) + r^2 d\Omega^2$$

properties:
- **smooth across horizon**: $r = 2GM$ is the line $T = \pm X$, no singularity.
- **light cones at 45°**: like Minkowski. easy to see causal structure.
- **maximally extended**: covers four regions:
  - **I**: outside, our universe.
  - **II**: inside the BH (future).
  - **III**: another asymptotically-flat universe ("parallel universe").
  - **IV**: white hole (past).
![Pasted image 20260620132508.png](../../assets/images/Pasted%20image%2020260620132508.png)
regions III and IV are **mathematical artefacts** of the maximal extension. they don't exist in physical BHs (which form from gravitational collapse and never have a past horizon).

## Penrose diagrams
![Pasted image 20260620134402.png](../../assets/images/Pasted%20image%2020260620134402.png)

a conformal compactification of Kruskal: maps the entire (infinite) Kruskal spacetime to a finite diagram. light cones still at 45°, but null infinity is finite. used to draw global causal structure.

for Schwarzschild, the Penrose diagram is a square divided into four triangles (regions I-IV). singularities $r = 0$ are spacelike lines (curves of constant time, not place).

## see also

- [[Schwarzschild metric]]
- [[Schwarzschild horizon]]
- [[Schwarzschild Christoffels]]
- [[Radial infall]]
- [[Timelike vs null vs spacelike]]
- [[General_Relativity_MOC]]
- [[Ch 6 - Black Holes]]

---

### General Relativity Mathematical & Oral Defense Panel

![gr_q12_solution.png](../../assets/images/gr_q12_solution.png)
*Question 12 Oral Exam Model Solution: Radial free fall of a massive test particle from rest at $r_0$, proper time to reach the horizon $\Delta\tau = \frac{4}{3}\sqrt{\frac{r_0^3}{2GM}}$, and coordinate time divergence $t \to \infty$ due to coordinate singularity.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Kruskal–Szekeres coordinates|500](https://commons.wikimedia.org/wiki/Special:FilePath/Kruskal_diagram_of_Schwarzschild_chart.svg?width=600)
*Kruskal diagram showing Schwarzschild chart* ([Commons file page](https://commons.wikimedia.org/wiki/File:Kruskal_diagram_of_Schwarzschild_chart.svg), Dr Greg, CC BY-SA 3.0, as used on the Wikipedia article [Kruskal–Szekeres coordinates](https://en.wikipedia.org/wiki/Kruskal%E2%80%93Szekeres_coordinates))

- **Kruskal–Szekeres coordinates**. "In general relativity, Kruskal–Szekeres coordinates, named after Martin Kruskal and George Szekeres, are a coordinate system for the Schwarzschild geometry for a black hole. These coordinates have the advantage that they cover the entire spacetime manifold of the maximally extended Schwarzschild solution and are well-behaved everywhere outside the physical singularity." ([Wikipedia](https://en.wikipedia.org/wiki/Kruskal%E2%80%93Szekeres_coordinates))
- **Lecture Notes on General Relativity**. "These notes represent approximately one semester's worth of lectures on introductory general relativity for beginning graduate students in physics. Topics include manifolds, Riemannian geometry, Einstein's equations, and three applications: gravitational radiation, black holes, and cosmology." ([arXiv:gr-qc/9712019](https://arxiv.org/abs/gr-qc/9712019))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Schwarzschild horizon]]
- [[Schwarzschild metric]]
- [[General_Relativity_MOC]]

