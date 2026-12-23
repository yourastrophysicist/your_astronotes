---
layout: "default"
title: "AGIS, the Gaia astrometric global iterative solution as block-iterative least squares"
---
# AGIS, the Gaia astrometric global iterative solution as block-iterative least squares

AGIS (Astrometric Global Iterative Solution) is the weighted least-squares fit that turns Gaia's CCD transit measurements into positions, parallaxes, proper motions, instrument calibration, and spacecraft attitude. In the general formulation, AGIS minimises the weighted residual norm over source parameters $\mathbf{s}$ and nuisance parameters $\mathbf{n}$ (attitude, calibration, and global parameters):

$$\min_{\mathbf s,\mathbf n}\ \|\mathbf f^\mathrm{obs} - \mathbf f^\mathrm{calc}(\mathbf s,\mathbf n)\|_M,\qquad W_l = \frac{w_l}{\sigma_l^2+\epsilon_l^2},\qquad \epsilon_l^2 = \epsilon_i^2 + \epsilon_c^2(t_l),$$

where $\sigma_l$ is the centroid error, $\epsilon_i$ is the source excess noise, and $\epsilon_c(t_l)$ is the calibration excess noise.

Because solving all unknowns simultaneously is intractable, AGIS splits the problem into four blocks: Source (S), Attitude (A), Calibration (C), and Global (G). Only a selected set of primary sources, slightly over 27 million in DR4 (27 032 984 primaries), enters the coupled S/A/C/G iteration. In DR4 the primary solution solves for about 164 million unknowns (135 million source, 20 million attitude, 5.7 million calibration, and 3.0 million global parameters) from about 18.4 billion elementary observations, giving a redundancy of about 112, plus roughly 30 million corrective-attitude parameters.

The blocks are updated iteratively. AGIS begins with simple iteration (SI) until the observation weights settle, then switches to conjugate gradients (CG) with a Gauss-Seidel type preconditioner, which runs about twice as fast as accelerated SI and four times as fast as SI. Inside cycle 4, AGIS also sits inside an outer loop with IDU and PhotPipe: five LSF/DIPD runs and six AGIS runs alternated so that improved astrometry and colours refine the PSF and centroids. In the last converged iteration, typical updates reached about 2 µas for AL attitude, 1 µas for calibration, and 0.4 µas for primary parallaxes.

![gdr4 doc03 agis overview](../../assets/images/gdr4_doc03_agis_overview.png)
*Fig. 4.1 of the DR4 documentation, p. 304. Inputs on the left feed AGIS (source, attitude, calibration, and global updates with iteration management), producing the four parameter groups on the right.*

Once the primary solution converges and the reference frame is aligned to Gaia-CRF4, attitude, calibration, and global parameters are frozen. A single secondary source update then runs independently for all remaining sources, processing nearly 115 billion FoV transits to yield 2.72 billion converged solutions.

## Source
- DR4 documentation, chapter 4: AGIS overview p. 303 to p. 309, least-squares objective pp. 347 to 348, primary selection and primary solution pp. 358 to 360, secondary solution p. 361, CG convergence and outer loop pp. 365 to 367.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]]
- [[Gaia_DR4_MOC]]
