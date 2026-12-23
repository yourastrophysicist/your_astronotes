---
layout: "default"
title: "Computational_Astrophysics_MOC"
---
# Computational Astrophysics — Map of Content

My own writing for this course: Computational Astrophysics, in my words | 00 Start Here

> **Master Year 2 Semester 1** | **A.Y. 2026/2027**  
> **Lecturer**: **Prof. Tiziano Zingales**  
> **Teaching Assistants**: Bartolomeo Bottazzi Baldi, Riccardo Simonetto  
> **Schedule**:  
> • Tuesday 12:45 – 14:30 (**Aula P1C [Edificio Ricci Curbastro]**, room to confirm) — Lezione / Theory  
> • Friday 08:45 – 10:20 (**LabP104 [Edificio Ricci Curbastro]**) — Laboratorio / Computational Practice  
> *(times changed on 2026-10-02 after a class vote, previously Tue 12:30 and Fri 08:30)*  
> **Timetable Dashboard**: Master Year 2 Semester 1 Timetable | Exams autumn 2026 sprint


---

## Course Overview

Computational Astrophysics introduces the numerical techniques, statistical inverse methods, and high-performance computing (HPC) workflows required to model and interpret astrophysical systems—with a focused application on exoplanetary detection and atmospheric characterization.

The curriculum balances algorithmic theory with collaborative scientific software engineering:
1. **Scientific Software Infrastructure**: Building containerized, version-controlled Python packages (`daneel`) following PEP standards.
2. **Exoplanetary Dynamics & Transits**: Keplerian orbital mechanics, transit geometry, Mandel & Agol analytical formulations, and stellar limb darkening.
3. **Machine Learning & Deep Learning**: Linear basis function models, regularized regression, Fisher's discriminant, Random Forests, Multi-Layer Perceptrons, backpropagation, CNNs, and Generative Adversarial Networks (GANs).
4. **Atmospheric Radiative Transfer**: Equations of radiative transfer, line broadening profiles (Lorentz, Doppler, Voigt), and plane-parallel atmospheres.
5. **Atmospheric Retrieval Frameworks**: Solving the non-linear inverse problem in spectroscopy with TauREx 3.
6. **Bayesian Statistics & Evidence Computation**: Conjugate models, MCMC sampling, and John Skilling's Nested Sampling (MultiNest, PolyChord).
7. **High-Performance Distributed Computing**: Flynn's taxonomy, Amdahl's Law, OpenMPI / `mpi4py` distributed memory programming, and CloudVeneto OpenStack deployment.

---

## Complete Lecture & Laboratory Notes

### Pillar I: Scientific Software Engineering & Environment
- 2026-10-16 Lecture 05 - First lab on `daneel` and Assignment 1. Modules, packages and imports, function arguments, the repository layout, `pyproject.toml` with hatchling and the `daneel` entry point, `pip install -e .`, conda environments, docstrings and Sphinx, the YAML input file, `argparse`, batman and the ExoCTK limb darkening calculator. Written from the recording, checked against the course repository, and cross-checked section by section (2026-12-02) against POD_CA25_Laboratory_PyModule.pdf (pp. 1 to 32; discrepancies marked for `import numpy as np` on p. 3, legacy `setup.py` on p. 11, and `yaml.FullLoader` on p. 16; ExoCTK `c1`/`c2` mean confirmed on p. 30).
- 2026-10-09 Lecture 03 - Git and GitHub, fork of the course repository, the three layers (working directory, staging area, repository), undoing, remotes, branches, cherry-pick, rebase and merge conflicts. Slides: POD_CA25_Laboratory_Git.pdf.
- 2026-10-06 Lecture 02 - Introduction to exoplanets as the science case, direct imaging, radial velocity and transit methods, orbital elements, limb darkening and the Mandel and Agol model. Slides: POD_CA25_Lecture1_introduction to_Exoplanets.pdf.
- 2026-10-02 Lecture 01 — Course setup, AI policy, hypervisors, Docker hands-on, volumes, and the Tuesday/Friday time change. Slides: POD_CA25_Lecture0.pdf, POD_CA25_Laboratory0.pdf, and POD_CA25_Laboratory_Docker.pdf.
- [[00_Course_Overview_and_Computational_Laboratories]] — Simulations as astrophysical laboratories, course roadmap, and grading policy. Slides: POD_CA25_Lecture0.pdf.
- [[01_Linux_Containers_and_Docker_Architecture]] — Virtualization vs. containerization, Docker daemon, multi-layer Dockerfiles, bind mounts, and headless Jupyter. Slides: POD_CA25_Laboratory_Docker.pdf.
- [[02_Version_Control_with_Git_and_GitLab]] — Distributed version control DAG, staging area, branching models, 3-way merges vs. rebasing, and GitLab workflows. Slides: POD_CA25_Laboratory_Git.pdf.
- [[03_Modular_Python_Software_Architecture_and_Packaging]] — Module namespaces, `pyproject.toml`, editable installs (`pip -e .`), Sphinx documentation, and testing. Slides: POD_CA25_Laboratory_PyModule.pdf.

### Pillar II: Exoplanet Mechanics & Transit Photometry
- [[04_Exoplanet_Demographics_Orbital_Mechanics_and_Transits]] — Exoplanet detection methods, 3D Keplerian orbits, RV semi-amplitude, Mandel & Agol (2002) transit geometry, and Seager & Mallén-Ornelas stellar density inversion. Slides: POD_CA25_Lecture1_introduction to_Exoplanets.pdf.

### Pillar III: Machine Learning & Deep Learning Foundations
- 2026-10-27 Lecture 07 - Introduction to deep learning (Lecture 3, slides 3 to 102). Biological neuron and perceptron, deep and feed-forward networks written layer by layer, ReLU, sigmoid, tanh and softmax, MNIST with one-hot labels and cross-entropy, the training loop and the weight update, then CNNs (kernels, convolution, pooling, ReLU, deep stacking, fully connected vote) with the X and O example, the transit-stacking idea and the loss functions. Written from POD_CA26_Lecture3_Deep Learning.pdf, slides 3 to 102 and the recording, 17 slides embedded. GANs next time. Lessons of 30 October and three December dates to be rescheduled, mostly on Mondays. **Rescheduled on 29 Oct (Moodle):** Mon 9 Nov (LABP140), 16 Nov and 23 Nov (LABP036) hands-on, Mon 14 Dec theoretical lecture (P2C), all 16:30–18:30 in Ricci Curbastro, replacing 30 Oct and 1, 4, 11 Dec. See Master Year 2 Semester 1 Timetable.
- 2026-10-20 Lecture 06 - Second half of the machine learning slides (Lecture 2, slides 39 to 71). Least squares for classification and why linear models are the baseline (Ariel Data Challenge), Fisher's linear discriminant, PCA and a linear classifier on the iris flowers in PyTorch, decision trees with the Gini impurity on a vetting example, random forests with out-of-bag error and feature importance, and the Deep Learning book. Written from POD_CA26_Lecture2_Machine_Learning.pdf, slides 39 to 71 and the recording. The note also keeps the deep learning outline (Lecture 3 slides) read before class, which starts next time. Lab of Friday 30 October to be rescheduled by poll.
- 2026-10-13 Lecture 04 - Introduction to machine learning. Weak and strong AI, the AI winters, CPU, GPU and TPU, the kinds of learning, then linear models for regression with basis functions, Gaussian noise and maximum likelihood as least squares, the pseudo-inverse, gradient descent and stochastic gradient descent, and a linear regression in PyTorch. Written from the recording, with my handwritten page, checked against the slides (POD_CA26 Lecture 2) on 2026-10-20, checked against POD_CA26_Lecture2_Machine_Learning.pdf (slides 1 to 38 lectured; 39 to 70 summarised).
- [[05_Machine_Learning_Foundations_and_Regression_Models]] — Supervised learning, linear basis models (polynomial, Gaussian, sigmoidal), OLS normal equations, Ridge/Lasso regularization, SGD, and Random Forests. Slides: POD_CA26_Lecture2_Machine_Learning.pdf.
- [[06_Deep_Learning_Architectures_and_Optimization]] — Perceptrons, Multi-Layer Perceptrons, activation functions, backpropagation derivation, CNN convolution/pooling layers, and Zingales & Waldmann (2018) GAN exoplanet spectral generators. Slides: POD_CA26_Lecture3_Deep Learning.pdf.

### Pillar IV: Atmospheric Physics, Inverse Modeling, & HPC
- 2026-11-03 Lecture 08 - Introduction to radiation transfer (Lecture 4 deck, 61 slides, after Liou). Radiometric quantities and solid angle, Rayleigh and Mie scattering by size parameter, Planck, Stefan-Boltzmann, Wien and Kirchhoff with LTE, Bohr levels and the P and R branches, Lorentz, Doppler and Voigt broadening, Beer-Bouguer-Lambert, Schwarzschild's equation and the plane-parallel upward and downward solutions. No recording, written from the slides, with a slide-typo table (Wien constant, $C_1$, signs and squares). 8 slides embedded. Slides: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf. Assignment 2 out, due 30/11/2026.
- 2026-11-10 Lecture 09 - Radiative transfer, continued from the same Lecture 4 deck (no new deck, no recording). The note points to the 3 November write-up and its zettels, and keeps the slide typos to remember. Slides: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf. Slides covered today still to be filled in.
- 2026-11-17 Lecture 10 - Live note still an empty stub. Expected sources, the end of POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf or the start of retrieval in POD_CA25_Lecture5_Retrieval_frameworks.pdf (2025/2026 deck). To fill from the recording or the decks.
- 2026-11-24 Lecture 11 - Retrieval frameworks (Lecture 5 deck, 50 slides). The November 2026 census (6,473 NASA planets by method), de-trending with ICA and wavelet-ICA, the Spitzer data challenge, forward model against inverse retrieval, TauREx, the transmission and emission equations with the Guillot profile, RobERt, the ADI population study of thirty hot Jupiters, PlanetNet on Saturn, and ExoAI with AI sampling. No recording, written from the slides, with a diff against last year's deck. 8 slides embedded, 5 new zettels. Slides: POD_CA26_Lecture5_Retrieval_frameworks.pdf.
- 2026-11-26 Lecture 12 - Introduction to Bayesian statistics (Lecture 6 deck, 49 slides, text identical to last year's). Conditional probability by Venn counting, the fake coin (1/3 then 1/5), Beta prior conjugate to the binomial with three priors on 80 heads in 200, HDI against ROPE, the beta-binomial evidence and Bayes factor 4.85 with the Lee and Wagenmakers scale, posterior predictive 0.162, and why retrievals need samplers. No recording, written from the slides, numbers checked with scipy, all slide links listed. 8 slides embedded, 3 new zettels. Slides: POD_CA26_Lecture6_Bayesian_methods.pdf.
- 2026-12-01 - No class this week (1 and 4 Dec). The 23 Nov make-up hands-on replaced the lessons of 30 Oct and 1, 4, 11 Dec.
- 2026-12-14 Lecture 13 - Nested sampling (Lecture 7 deck, 174 slides; 11 redundant recycling/MC-noise slides trimmed vs 2025). Typical set ($dV \propto r^{D-1}$), Skilling's 1D prior-mass integral and free posterior weights $\hat{p}_i = \hat{w}_i/\hat{\mathcal{Z}}$, Probability Integral Transform, $K$ live points with $\mathrm{Beta}(K,1)$ shrinkage, stopping criterion with uniform-slab bound and final particle recycling (exponential + uniform shrinkage), KL-divergence error $\mathbb{V}[\ln\hat{\mathcal{Z}}] \sim H/K$ and single-run strand bootstrapping, constrained samplers (`MultiNest`, Buchner balls/cubes, `PolyChord`, HMC), dynamic nested sampling ($I(G,i)$ allocation) with `dynesty`, and applications (linear regression, MVN, galaxy SEDs $D=15$, SN `LSQ12dlf` $D=12$, exoplanet atmospheres $D=20$). No recording used, numerical checks verified, 10 slides embedded, 4 new zettels, 4 zettels + topic note updated. Slides: POD_CA26_Lecture7_Nested_Sampling.pdf.
- 2026-12-15 - Live note still an empty stub (12:45 session, P1C).
- 2026-12-18 - Live note still an empty stub (08:45 session, LabP104).
- 2026-12-22 - Live stub created 2026-12-22 (12:45 session, P1C; recording and slide deck not yet synced).
- [[07_Atmospheric_Radiative_Transfer_and_Line_Profiles]] — Specific intensity, blackbody laws, Rayleigh vs. Mie scattering, line broadening (Lorentz, Doppler, Voigt), Beer-Lambert extinction, and plane-parallel Schwarzschild RTE. Slides: POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf.
- [[08_Exoplanet_Atmospheric_Retrieval_Frameworks_and_TauREx]] — Transmission and emission spectroscopy, slant optical depth, $T(P)$ profiles, and hands-on TauREx 3 configuration (`.par`). Slides: POD_CA25_Lecture5_Retrieval_frameworks.pdf and POD_CA25_Laboratory_TauREx.pdf.
- [[09_Bayesian_Inference_and_Parameter_Estimation]] — Frequentist vs. Bayesian paradigms, Bayes' theorem, Beta conjugate priors, posterior updating, and Bayes Factors for model comparison. Slides: POD_CA25_Lecture6_Bayesian_methods.pdf.
- [[10_Nested_Sampling_and_Evidence_Computation]] — The typical set problem, Skilling's 1D prior mass transformation, live points, prior shrinkage statistics, evidence accumulation, and MultiNest/PolyChord algorithms. Slides: POD_CA25_Lecture7_Nested_Sampling.pdf.
- [[11_Parallel_Computing_Architectures_and_HPC_Scaling]] — Serial vs. parallel computing, Flynn's taxonomy, Shared vs. Distributed memory, Amdahl's Law (strong scaling limit), and Gustafson's Law (weak scaling). Slides: POD_CA25_Lecture8_Parallelization_and_MPI.pdf.
- [[12_MPI_Distributed_Memory_Programming_with_Python]] — SPMD paradigm, `mpi4py` buffers vs. pickled objects, point-to-point non-blocking communication (`Isend`/`Irecv`), collective reductions, and domain decomposition. Slides: POD_CA25_Lecture8_Parallelization_and_MPI.pdf and POD_CA25_Lecture9_MPI.pdf.
- [[13_CloudVeneto_HPC_Infrastructure_and_OpenStack_Deployment]] — CloudVeneto OpenStack architecture, SSH ProxyJump routing, local port forwarding, and remote VS Code development. Slides: POD_CA25_Lecture0.pdf, slides 33 and 35.

---

## Examination Structure & Grading (0 – 35 Scale)

$$\text{Final Grade} = \text{Score}_A + \text{Score}_B + \text{Score}_C$$

- **Part A: Laboratory Exercises (Mandatory)**: Development of group Python package (`daneel`) across two milestone deadlines:
  - *Module 1*: Machine learning tools for light curves and transit detection (Mid-November).
  - *Module 2*: Atmospheric modeling and TauREx integration (Mid-December).
  - *Scoring*: 5–7 points (on-time submission) / 1–3 points (late submission before exam).
  - **Assignment 2, "The Second Renaissance" (exoplanet detector), due 30/11/2026.** Brief: Assignment2_exoplanets.pdf. Tasks, each with commit hash and date in the report. A (0.83) one real exoplanet.eu planet with batman and a limb-darkening calculator, `assignment2_taskA.png`, little extra work after Assignment 1 task F. B (0.83) a second planet at half the radius, `assignment2_taskB.png`. C (0.83) a third at twice the radius, all three in one figure, `assignment2_taskC.png`. D (0.83) Random Forest on `tess_data.csv`, four `n_estimators`/`max_depth` combinations on one split, confusion matrix and precision in `report_random_forest_assignment2_taskD.txt`. E (0.83) one other scikit-learn model (linear, SVM or decision tree), compared with D, `report_[algorithm]_assignment2_taskE.txt`. F (0.83) the default network of `transit_analysis_deep_learning.ipynb` plus three variants, `report_cnn_assignment2_taskF.txt`. Challenges: G (0.67) `daneel -i params.yaml -d rf`, H (0.67) `daneel -i params.yaml -d cnn`, I (0.67) a GAN in `daneel.dream` with `--dream`, light curves truncated from 2000 to 1936 samples and reshaped to 44 × 44. Notebooks: `batman_tutorial.ipynb`, `transit_analysis_machine_learning.ipynb`, `transit_analysis_deep_learning.ipynb`, `Machine_learning_theoretical_lecture.ipynb`. Assignment 1 for reference: Assignment 1 - Report.
  - **Assignment 3, "A Spectral Journey" (TauREx), due 23/12/2026: submitted.** Repo `doddamre/HIPPO-C`, files in `assignment3/`, report `Assignment3_Submission_HIPPO-C.pdf` (Dhiti, 21 Dec, commit `80fe8ad`). Hashes: A `63d44ab` (16 Dec), B `6e644d0` and `204a130` (18 Dec), C `fba4d64` and `8f21e7a` (19 Dec), D `49e925b` (19 Dec). A, C and D were run by Jes, B by Dhiti.
  - status 13/11/2026: D pushed by me (6dce0cb). E basically done. F started by Dhiti, still being worked out. A, B, C and challenges G, H, I not reported yet.
- **Part B: Project Report**: A concise scientific paper ($\le 10$ pages) detailing research project results, submitted $\ge 3$ days prior to exam (1–3 points).
- **Part C: Final Oral Exam**: 10-minute scientific project presentation, followed by technical questions on algorithms, code architecture, and physical theory (1–25 points; negative scoring possible down to $-25$).
- *Honours*: Scores $> 30$ pass *con lode*.

---

## Conceptual Zettelkasten Index (`03_Zettel/Computational/`)

### Scientific Software Infrastructure
- [[Data-driven astrophysics and the computational approach]] — Course framing: model, code, data, validation loop, and why generative models blur real versus simulated data.
- [[Linux containers and Docker architecture in astrophysics]] — Virtualization vs containerization, namespaces, cgroups, and HPC Apptainer/Singularity.
- [[Dockerfile, images and container lifecycle commands]] — Dockerfile to image to container, keep-alive Jupyter trick, and the core `docker` commands.
- [[Docker volumes, bind mounts and persistent data]] — Software in the image, data in an external volume.
- [[Responsible use of AI coding assistants in computational astrophysics]] — Allowed, but ownership and oral questions stay with the student.
- [[Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit]] - Seven orbital elements, conics and the barycentric orbit behind radial velocity.
- [[Geometric transit probability R star over a]] - Derivation and numbers, the bias toward close-in planets.
- [[Transit contact times T14 and T23 and the circular-orbit duration relation]] - Contact times, impact parameter and stellar density.
- [[Stellar limb darkening, intensity profile and polynomial laws]] - Origin and polynomial laws used in transit models.
- [[Git three layers, working directory, staging area and repository]] - add, commit and push, and why the staging area exists.
- [[Fork, clone and remotes on GitHub, origin and upstream]] - Three copies of the course code, fetch, pull and push.
- [[Undoing in Git with amend, restore and stash]] - Which command for which mistake.
- [[Git branching strategy, stable main, development and feature branches]] - Stable main, a development branch and one branch per person.
- [[Cherry-pick, rebase and merge conflicts in Git]] - Three ways to integrate work and how to resolve a conflict.
- [[README, documentation and what stays out of a scientific repository]] - README, GitHub Pages, no secrets and no data sets.
- [[Python modules, packages and the import statement]] - A module is a file, a package a folder, and the forms of `import`.
- [[Positional and keyword arguments in Python functions, defaults and order]] - Order rules without `=`, names rule with it.
- [[pyproject.toml with hatchling, dependencies and the project.scripts entry point]] - The course file section by section and `daneel.__main__:main`.
- [[pip install and the editable install, site-packages and which python]] - Copy against link, and which environment gets the package.
- [[Conda environments for a project, create, activate and list]] - One environment per project, Python 3.10 for batman, `conda list`.
- [[Comments and docstrings as the source of Sphinx documentation]] - Docstrings against comments, and how Sphinx builds `docs/`.
- [[Reading a YAML input file into a Python dictionary]] - The `Parameters` input file and `yaml.safe_load`.
- [[argparse command line interface of daneel, flags, store_true and required input]] - `-i` required, `-t`, `-d`, `-a` as one exclusive switch, `-o`.
- [[Distributed version control DAG and GitLab workflows]] — Git DAG object store (blobs, trees, commits), 3-way merges vs rebasing, and CI/CD pipelines.
- [[Using scientific code responsibly - documentation, versions and notebook state]] — Reading library documentation, pinning package versions, and avoiding hidden notebook state.
- [[Modular Python packaging and scientific software architecture]] — PEP 517/621 `pyproject.toml`, editable installs (`pip -e .`), and object-oriented design.
- [[Python Class Architecture for Astronomical Pipelines]] — Clean inheritance, dataclasses, and vectorized pipeline modules.

### Machine Learning & Surrogate Emulators
- [[Weak AI, strong AI and the nesting of artificial intelligence, machine learning and deep learning]] - Three nested sets, and why every tool of today counts as weak AI.
- [[AI winters and the milestones from McCulloch and Pitts to deep networks]] - 1943 to 2006, the two winters, and the limits of energy, water and concentration ahead.
- [[CPU, GPU and TPU as hardware for machine learning]] - Serial against parallel processors and why training runs on GPUs.
- [[Supervised, unsupervised, self-supervised and reinforcement learning, and anomaly detection]] - Where the target comes from in each family, regression against classification.
- [[Linear basis function models, linear in the weights and not in the input]] - $y = \mathbf{w}^T\boldsymbol{\phi}(\mathbf{x})$, the common bases and the cocktail party problem.
- [[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]] - The derivation of $\mathbf{w}_{\rm ML} = \boldsymbol{\Phi}^\dagger \mathbf{t}$, the bias and the noise precision.
- [[Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter]] - The update rule, batch against stochastic, parameters against hyperparameters.
- [[Linear regression in PyTorch, module, loss, optimiser and training loop]] - The notebook "how to shoot a fly with a cannon" line by line.
- [[Least squares for classification, one linear model per class and its sensitivity to outliers]] - One linear model per class, $\tilde{\mathbf{W}} = \tilde{\mathbf{X}}^\dagger\mathbf{T}$, and the outlier problem.
- [[Fisher linear discriminant, between-class separation over within-class scatter]] - $J(\mathbf{w})$ and $\mathbf{w} \propto \mathbf{S}_W^{-1}(\mathbf{m}_2 - \mathbf{m}_1)$, derived.
- [[Decision trees for transit vetting, Gini impurity, greedy splits and overfitting]] - Nodes and leaves, Gini, greedy splits, regression trees and pruning.
- [[Random forests, bagging, random features, out-of-bag error and feature importance]] - Bootstrap, majority vote, 63.2% in bag, OOB error and which features matter.
- [[Supervised regression basis models and regularization]] — Linear basis expansion, OLS normal equations, Ridge L2 shrinkage, and Lasso L1 feature selection.
- [[Principal component analysis PCA]] — Eigen-decomposition of the covariance matrix and projection onto maximum-variance directions.
- [[Deep neural networks and backpropagation for astronomical spectra]] — Multi-layer perceptrons, backpropagation chain rule, CNN light curve vetting, and GAN spectral emulators.
- [[Biological neuron and the perceptron, a weighted sum passed through an activation]] - Soma, dendrites and axon against inputs, weights and activation, and the XOR correction.
- [[Feed-forward neural networks, hidden layers, the two-layer network function and universal approximation]] - $y_k = \sigma(\sum_j w^{(2)}_{kj} h(\sum_i w^{(1)}_{ji} x_i))$, deep means more than one hidden layer, and what the theorem does not promise.
- [[Activation functions ReLU, sigmoid, tanh and softmax, and why a network needs non-linearity]] - Two linear layers are one, ReLU inside, sigmoid or softmax at the output, softmax as a partition function.
- [[MNIST digits with a feed-forward network, flattening, one-hot labels, softmax and cross-entropy]] - 784 inputs, 10 outputs, one-hot targets, $\partial E/\partial a_k = y_k - t_k$, and the loss table.
- [[Training a neural network, forward pass, loss, backpropagation and the weight update]] - The loop, epochs, $\mathbf{w} \leftarrow \mathbf{w} - \eta\nabla E$ and the backward error $\delta_j$.
- [[Convolution layers, kernels as feature detectors and why flattening loses spatial correlation]] - Sliding kernels, the 19, 25, 37, 43 example, X and O features, and stacking transits in 2D.
- [[Pooling, ReLU and fully connected layers, stacking a CNN from pixels to votes]] - Max and average pooling, ReLU, deep stacking from edges to objects, and the fully connected vote.

### Atmospheric Physics & Inverse Modeling
- [[Atmospheric radiative transfer equation and Voigt profile]] — Specific intensity, plane-parallel Schwarzschild RTE, Doppler/Lorentz broadening, and Voigt convolution. Upward, downward and emergent solutions added 2026-11-03.
- [[Radiometric quantities, solid angle, specific intensity, flux density and the frequency-wavelength conversion]] - Solid angle, $I_\lambda$, $F_\lambda = \pi I_\lambda$ for isotropic light, wavenumber.
- [[Scattering regimes by size parameter, Rayleigh and Lorenz-Mie, and multiple scattering]] - $x = 2\pi a/\lambda$, molecules to hail, sunsets.
- [[Kirchhoff's law, emissivity equals absorptivity, grey bodies and local thermodynamic equilibrium]] - Cavity, $\epsilon_\lambda = A_\lambda$, LTE and why $J = B$.
- [[Molecular energy levels, rotational and vibrational transitions and the P and R branches]] - Bohr, rigid rotor, harmonic vibration, band structure.
- [[Line broadening in planetary atmospheres, natural, pressure and Doppler, and where each dominates]] - Lorentz from collisions, Doppler from thermal motion, Voigt between.
- [[Beer-Bouguer-Lambert law and Schwarzschild's equation, extinction and thermal emission along a path]] - Extinction, source function, formal solution, isothermal slab check.
- [[Exoplanet atmospheric retrieval and TauREx framework]] — Non-linear inverse modeling, atmospheric parameterization, and Bayesian parameter sampling.
- [[Forward model and inverse retrieval, the transmission and emission equations a retrieval code solves]] - Forward model against inverse retrieval, the SL19 transmission and emission equations, $\chi^2/N_{\rm obs}$ as the fit check. Added 2026-11-24.
- [[De-trending exoplanet light curves with independent component analysis and wavelet-ICA]] - Unsupervised ICA de-trending of Spitzer and Hubble light curves, the Spitzer data challenge, and wavelet-ICA from EEG. Added 2026-11-24.
- [[RobERt, a deep belief network that flags likely molecules in exoplanet emission spectra]] - Waldmann 2016, about 80k training spectra, 15 molecule labels, presence probabilities used as retrieval priors. Added 2026-11-24.
- [[Atmospheric Detectability Index and the first population study of hot Jupiter transmission spectra]] - Tsiaras et al. 2018, thirty WFC3 hot Jupiters ranked by ADI, and the first correlation checks. Added 2026-11-24.
- [[PlanetNet, a spatial and spectral convolutional network that maps clouds on Saturn]] - Waldmann and Griffith 2018, pixel classification of a spectral cube with spatial and spectral streams. Added 2026-11-24.
- [[Transit Modeling with batman]] — Mandel & Agol analytical transit light curve evaluation.
- [[Limb Darkening Computation with ldtk]] — Stellar atmosphere models and limb darkening coefficients.
- [[Quadratic limb darkening coefficients from the ExoCTK calculator for batman]] - The quadratic law, the ExoCTK steps and my WASP-12 b values.

### Bayesian Inference, Sampling & HPC
- [[Nested sampling algorithm and Bayesian evidence computation]] — Skilling 1D prior mass transformation, live points, prior shrinkage, MultiNest, PolyChord, and `dynesty` free posteriors.
- [[Nested sampling stopping criteria and recycling the final live points, exponential versus uniform shrinkage]] - Uniform-slab interior evidence bound $\mathcal{L}_{(K)}\hat{X}_n$ and recycling the final $K$ live points via uniform shrinkage. Added 2026-12-14.
- [[Nested sampling uncertainties, KL divergence error scaling and single-run strand bootstrapping]] - Statistical vs sampling uncertainties, $\mathbb{V}[\ln\hat{\mathcal{Z}}] \sim H(\pi\mid p)/K$, strand bootstrapping, and KLD stopping. Added 2026-12-14.
- [[Constrained prior sampling in nested sampling, MultiNest bounding ellipsoids against PolyChord slice sampling]] - Why naive prior rejection fails, bounding ellipsoids/balls (`MultiNest`, Buchner 2014) vs evolving live points (MCMC, `PolyChord` slice sampling, HMC), and multimodal benchmarks. Added 2026-12-14.
- [[Dynamic nested sampling, adaptive live-point allocation and the dynesty weight function]] - Targeted strands on $[\mathcal{L}_{\min}, \mathcal{L}_{\max}]$, variable-$K_i$ shrinkage, Higson et al. (2017) allocation weight $I(G,i)$, and `dynesty` astrophysical benchmarks. Added 2026-12-14.
- [[Beta prior conjugate to the binomial, pseudo-counts, posterior mean and posterior predictive]] - Beta(alpha+k, beta+n-k), pseudo-counts, posterior mean and MAP, posterior predictive. Added 2026-11-26.
- [[HDI and ROPE, deciding whether a coin is fair from its posterior]] - 95% HDI (0.33, 0.47) against ROPE [0.45, 0.55], and the frequentist p-value on the same data. Added 2026-11-26.
- [[Bayes factor for a fair coin against a Beta alternative, the beta-binomial marginal likelihood]] - closed-form evidence, B = 4.85 (25 with Beta(20, 30)), Lee and Wagenmakers scale. Added 2026-11-26.
- [[Affine-Invariant Ensemble MCMC with emcee]] — Goodman & Weare stretch-move ensemble sampling.
- [[MCMC Convergence Diagnostics and Autocorrelation Analysis]] — Gelman-Rubin $\hat{R}$, integrated autocorrelation time $\tau$, and burn-in trimming.
- [[Marginalized Posterior Distributions and Corner Plots]] — Multidimensional posterior visualization and credible contours.
- [[Parallel computing architectures and Amdahl scaling laws]] — Flynn taxonomy, shared vs distributed memory, Amdahl strong scaling, and Gustafson weak scaling.
- [[MPI distributed memory programming with mpi4py]] — SPMD execution model, non-blocking `Isend`/`Irecv`, collective operations, and buffer protocols.
- [[CloudVeneto HPC OpenStack infrastructure and remote clusters]] — OpenStack cloud architecture, SSH ProxyJump bastions, port forwarding, and remote VS Code.

### Related Master Courses
- [[Astro-Statistics_and_Cosmology_MOC]] — Bayesian foundations, Cox's theorem, Fisher matrices, and Markov Chain Monte Carlo.
- [[Astrophysics_Laboratory_2_MOC]] — CCD detector calibration, aperture photometry, detrending, and TESS time series analysis.
- [[Exoplanetary_Astrophysics_MOC]] — Exoplanet formation, migration, interior structures, and planetary atmospheres.
- Fluid_and_Plasma_Dynamics_MOC — Hydrodynamics, accretion disks, and astrophysical fluid instabilities.


---

## Literature & Primary Sources

**Course slides from Prof. Zingales** (`02_Literature/Book/COMPUTATIONAL ASTROPHYSICS/`):
- 2026 decks: POD_CA26_Lecture2_Machine_Learning.pdf, POD_CA26_Lecture3_Deep Learning.pdf, POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf, POD_CA26_Lecture5_Retrieval_frameworks.pdf, POD_CA26_Lecture6_Bayesian_methods.pdf, POD_CA26_Lecture7_Nested_Sampling.pdf
- 2025/2026 decks: POD_CA25_Lecture0.pdf, POD_CA25_Lecture1_introduction to_Exoplanets.pdf, POD_CA25_Lecture5_Retrieval_frameworks.pdf, POD_CA25_Lecture6_Bayesian_methods.pdf, POD_CA25_Lecture7_Nested_Sampling.pdf, POD_CA25_Lecture8_Parallelization_and_MPI.pdf, POD_CA25_Lecture9_MPI.pdf, POD_CA25_Laboratory0.pdf, POD_CA25_Laboratory_Docker.pdf, POD_CA25_Laboratory_Git.pdf, POD_CA25_Laboratory_PyModule.pdf, POD_CA25_Laboratory_TauREx.pdf
- Assignment brief: Assignment2_exoplanets.pdf


Canonical and modern arXiv astro-ph.IM benchmark papers underlying the simulation-code architecture above.

- [[Springel_2005_GADGET-2_Cosmological_Simulation_Code\|Springel (2005) — The Cosmological Simulation Code GADGET-2]] — Tree-PM gravity, SPH hydrodynamics
- [[Springel_2010_AREPO_Moving_Mesh_Code\|Springel (2010) — AREPO Moving-Mesh Hydrodynamics]] — Voronoi moving mesh, Galilean invariance
- [[Pillepich_2018_IllustrisTNG_Simulations\|Pillepich et al. (2018) — First Results from IllustrisTNG]] — kinetic-mode AGN feedback, stellar-to-halo-mass relation

---

## Master Figure Index (Computational Astrophysics)

> Every figure is a page or crop from the course material (slides, lecture notes, handwritten notes), or from Wikipedia. Nothing is drawn or plotted by us. Slides that were only section titles or off topic were removed on 2026-10-27.

| Asset | What it shows | Source | Used in |
| :--- | :--- | :--- | :--- |
| `comp_exo_p05.png` | What is a planet | POD_CA25_Lecture1_introduction to_Exoplanets.pdf, p. 5 | [[04_Exoplanet_Demographics_Orbital_Mechanics_and_Transits]] |
| `comp_exo_p15.png` | Discovery methods, direct imaging | POD_CA25_Lecture1_introduction to_Exoplanets.pdf, p. 15 | [[04_Exoplanet_Demographics_Orbital_Mechanics_and_Transits]] |
| `comp_exo_p25.png` | Kepler's laws for the two-body problem, $P^2 = 4\pi^2 a^3 / GM$, and the relative orbit $r = a(1 - e^2)/(1 + e\cos\nu)$ | POD_CA25_Lecture1_introduction to_Exoplanets.pdf, p. 25 | [[04_Exoplanet_Demographics_Orbital_Mechanics_and_Transits]] |
| `comp_2026-11-03_p04 to p56 (13 slides)` | EM spectrum, solid angle, units table, scattering by size, multiple scattering, sunsets, blackbody cavity, Planck curves, hydrogen levels, rotational levels, Lorentz and Doppler shapes, extinction layer, plane-parallel geometry | POD_CA26_Lecture4_Introduction to Radiative Transfer.pdf | 2026-11-03 lecture and its 7 zettels |
| `comp_2026-10-27_p009 to p097 (17 slides)` | Perceptron, network layers, two-layer network, MNIST, cross-entropy, SGD, backpropagation cycle, convolution, kernel example, pooling, CNN architecture, X and O features, ReLU, putting it together | POD_CA26_Lecture3_Deep Learning.pdf | 2026-10-27 lecture and its 7 zettels |
| `comp_ml_p20.png` | Linear basis function models (4) | POD_CA25_Lecture2_Machine_Learning.pdf, p. 20 | [[05_Machine_Learning_Foundations_and_Regression_Models]] |
| `comp_radtrans_p05.png` | Electromagnetic spectrum, definitions and units | POD_CA25_Lecture4_Introduction to Radiative Transfer.pdf, p. 5 | [[07_Atmospheric_Radiative_Transfer_and_Line_Profiles]] |
| `comp_retrieval_p05.png` | Timeline of exoplanet missions, Hubble and Spitzer to Webb, PLATO, Ariel and Roman | POD_CA25_Lecture5_Retrieval_frameworks.pdf, p. 5 | [[08_Exoplanet_Atmospheric_Retrieval_Frameworks_and_TauREx]] |
| `comp_retrieval_p15.png` | Planet atmosphere studies as a cycle of instruments (Hubble, JWST, Ariel), data analysis, atmospheric modelling, and big data with machine learning | POD_CA25_Lecture5_Retrieval_frameworks.pdf, p. 15 | [[08_Exoplanet_Atmospheric_Retrieval_Frameworks_and_TauREx]] |
| `comp_retrieval_p25.png` | Recognising atmospheric features with deep learning, a deep belief network that labels molecules in a spectrum (Waldmann 2016) | POD_CA25_Lecture5_Retrieval_frameworks.pdf, p. 25 | [[08_Exoplanet_Atmospheric_Retrieval_Frameworks_and_TauREx]] |
| `comp_nestedsamp_p10.png` | Posterior estimation via sampling | POD_CA25_Lecture7_Nested_Sampling.pdf, p. 10 | [[10_Nested_Sampling_and_Evidence_Computation]] |
| `comp_nestedsamp_p30.png` | Motivation, sampling the posterior | POD_CA25_Lecture7_Nested_Sampling.pdf, p. 30 | [[10_Nested_Sampling_and_Evidence_Computation]] |
| `comp_nestedsamp_p50.png` | Nested sampling algorithm, the samples ordered by likelihood $\mathcal{L}_N > \dots > \mathcal{L}_1 > 0$ | POD_CA25_Lecture7_Nested_Sampling.pdf, p. 50 | [[10_Nested_Sampling_and_Evidence_Computation]] |
| `comp_mpi_p05.png` | What is parallel computing | POD_CA25_Lecture8_Parallelization_and_MPI.pdf, p. 5 | [[12_MPI_Distributed_Memory_Programming_with_Python]] |
| `comp_mpi_p15.png` | MISD example in Flynn's taxonomy, several algorithms on the same input stream (GPUs, Thinking Machine CM-2) | POD_CA25_Lecture8_Parallelization_and_MPI.pdf, p. 15 | [[12_MPI_Distributed_Memory_Programming_with_Python]] |
| `comp_2025_docker_p14_workflow.png` | Docker workflow, Dockerfile to image to containers, and the registry | POD_CA25_Laboratory_Docker.pdf, p. 14 | [[01_Linux_Containers_and_Docker_Architecture]] |
| `comp_2025_git_p{26,52,65}_*.png` | Git file states, working on a new branch, rebase | POD_CA25_Laboratory_Git.pdf | [[02_Version_Control_with_Git_and_GitLab]] |
| `comp_2025_bayes_p{22,33,37}_*.png` | Bayesian inference with each term labelled, Beta posterior of the coin flip, Bayesian model comparison | POD_CA25_Lecture6_Bayesian_methods.pdf | [[09_Bayesian_Inference_and_Parameter_Estimation]] |
| `comp_2026-11-26_p{12,17,31,32,35,41,45,47}_*.png` | Venn conditional probability, fake coin after two heads, a Beta shape, three priors, posteriors with HDI, coin Bayes factor, posterior predictive, KELT-11b retrieval cost | POD_CA26_Lecture6_Bayesian_methods.pdf | 2026-11-26 lecture and its zettels |
| `comp_2026-12-14_p{018,028,035,074,085,091,113,117,142,172}_*.png` | Typical set ($dV \propto r^{D-1}$), evidence/posterior weights, MCMC vs NS, $\mathrm{Beta}(K,1)$ shrinkage, recycling shrinkage, NS uncertainties, MultiNest vs Buchner balls, evolving samples (MCMC/PolyChord/HMC), dynamic allocation ($G=0,0.25,1$), exoplanet atmosphere retrieval ($D=20$) | POD_CA26_Lecture7_Nested_Sampling.pdf | 2026-12-14 lecture and its 4 new zettels |
| `comp_2025_parallel_p{10,23,25}_*.png` | Flynn's SISD, SIMD, MISD and MIMD, shared memory, distributed memory | POD_CA25_Lecture8_Parallelization_and_MPI.pdf | [[11_Parallel_Computing_Architectures_and_HPC_Scaling]] |
| `commons_AmdahlsLaw.png` (from Wikimedia Commons) | Amdahl's law, speedup against number of processors (Daniels220, CC BY-SA 3.0) | Wikipedia, Amdahl's law | [[11_Parallel_Computing_Architectures_and_HPC_Scaling]] |

---

## Professor Tiziano Zingales Oral Exam Defense Preparation Matrix

| Exam Question | Governing Equation(s) | Blackboard Derivation Flow & Strategy | Professor Trap Points & Pitfalls |
| :--- | :--- | :--- | :--- |
| **1. Nested Sampling Algorithm and Evidence Calculation** | $\mathcal{Z} = \int \mathcal{L}(\theta) \pi(\theta) d\theta = \int_0^1 \mathcal{L}(X) dX$<br>$X(\lambda) = \int_{\mathcal{L}(\theta) > \lambda} \pi(\theta) d\theta$ | 1. State the limitation of standard MCMC in calculating Bayesian evidence $\mathcal{Z}$ (requires normalized harmonic mean which has infinite variance).<br>2. Define Skilling's 1D prior volume mapping $X \in [0, 1]$.<br>3. Walk through algorithm: initialize $N_{\mathrm{live}}$ points from prior; find lowest likelihood $\mathcal{L}_{\mathrm{min}}$; shrink volume $\langle X_i \rangle = \exp(-i/N_{\mathrm{live}})$; replace with sample from prior having $\mathcal{L} > \mathcal{L}_{\mathrm{min}}$.<br>4. Compute evidence trapezoidal sum $\mathcal{Z} = \sum \mathcal{L}_i w_i$ with $w_i = \frac{1}{2}(X_{i-1} - X_{i+1})$.<br>5. Explain stopping criterion: $\mathcal{L}_{\mathrm{max}} X_i < \epsilon \mathcal{Z}$. | **Trap**: Confusing evidence calculation with posterior parameter sampling; failing to explain how MultiNest performs ellipsoidal clustering to sample multi-modal posteriors. |
| **2. Exoplanet Atmospheric Transmission Retrieval in TauREx 3** | $\Delta \delta(\lambda) \approx \frac{2 R_p n H}{R_\ast^2}$<br>$H = \frac{k_B T}{\mu g}$ | 1. Formulate the non-linear inverse problem: observed transmission spectrum $\mathbf{d} \to$ atmospheric forward model $\mathbf{F}(\boldsymbol{\theta})$.<br>2. Structure forward model: hydrostatic equilibrium $\frac{dP}{dz} = -\rho g \to$ vertical $P-T$ profile parametrization $\to$ chemical equilibrium / molecular opacities $\kappa_\nu(P, T) \to$ formal radiative transfer.<br>3. Derive transmission chord optical depth $\tau_\lambda(b) = 2 \int_0^\infty \kappa_\lambda(r) \frac{r dr}{\sqrt{r^2 - b^2}}$.<br>4. Explain scale height modulation: why transit depth increases logarithmically with absorption cross-section $\sigma(\lambda)$.<br>5. Connect forward model to nested sampler (MultiNest) to retrieve gas abundances. | **Trap**: Neglecting the strong degeneracy between reference radius $R_0$ and atmospheric base pressure $P_0$; omitting collision-induced absorption ($\mathrm{H_2}-\mathrm{H_2}, \mathrm{H_2}-\mathrm{He}$). |
| **3. Parallel Computing with `mpi4py` and Amdahl's Law** | $S(N) = \frac{1}{(1-p) + \frac{p}{N}}$<br>$\lim_{N \to \infty} S(N) = \frac{1}{1-p}$ | 1. Present Flynn's taxonomy (focusing on MIMD distributed memory architectures).<br>2. Derive Amdahl's law for strong scaling: show that if $5\%$ of code is strictly serial ($p = 0.95$), maximum possible speedup on an infinite number of processors is $S \le 20$.<br>3. Contrast with Gustafson's law for weak scaling ($S(N) = N - (1-p)(N-1)$).<br>4. Write on the blackboard the core `mpi4py` distributed pattern: `MPI.COMM_WORLD`, `comm.Get_rank()`, `comm.Get_size()`, `comm.Scatterv`, and `comm.Allreduce`.<br>5. Explain non-blocking communications (`MPI.Isend`, `MPI.Irecv`) to overlap computation and network communication. | **Trap**: Causing deadlocks by using blocking synchronous `Send`/`Recv` in ring configurations; ignoring communication latency overhead when decomposing small grid sizes. |
| **4. Regularized Machine Learning: Ridge ($L_2$) vs Lasso ($L_1$)** | $\mathcal{L}_{\mathrm{Ridge}} = \|\mathbf{y} - X\mathbf{w}\|^2 + \lambda \|\mathbf{w}\|_2^2$<br>$\mathcal{L}_{\mathrm{Lasso}} = \|\mathbf{y} - X\mathbf{w}\|^2 + \lambda \|\mathbf{w}\|_1$ | 1. Formulate linear regression and ordinary least-squares normal equations $\mathbf{w} = (X^T X)^{-1} X^T \mathbf{y}$.<br>2. Add $L_2$ regularization: solve analytically $\mathbf{w}_{\mathrm{Ridge}} = (X^T X + \lambda I)^{-1} X^T \mathbf{y}$, showing how $\lambda I$ guarantees matrix invertibility.<br>3. Add $L_1$ regularization: draw the geometric contours of the quadratic loss function intersecting the $L_1$ diamond ($\lvert w_1\rvert + \lvert w_2\rvert \le C$) vs $L_2$ sphere ($w_1^2 + w_2^2 \le C$).<br>4. Prove geometrically why $L_1$ corners force non-essential weights to exact zero, performing automatic sparse feature selection. | **Trap**: Claiming Lasso has an analytical closed-form solution (it requires coordinate descent or subgradient optimization); failing to standardize input features prior to regularized fitting. |
| **5. From folder to `daneel` command** | `daneel = "daneel.__main__:main"`<br>`daneel -i params.yaml -t -o lc.png` | 1. Make and activate a conda environment, check `which python`.<br>2. Walk through `pyproject.toml`: build backend (hatchling), dependencies, `[project.scripts]`.<br>3. `pip install -e .` and why it links instead of copying.<br>4. Follow a call: `argparse` reads `-i` and `-t`, `Parameters` reads the YAML into a dict, the `transit` section goes to batman.<br>5. Name the three things that make the plot reproducible: commit hash, `conda list`, input file. See Lecture 05. | **Trap**: saying `pip install .` shows your edits (only `-e` does); confusing a module (file) with a package (folder); calling the `>=` bounds in the course file exact pins. |
| **6. From a linear classifier to a random forest** | $\tilde{\mathbf{W}} = \tilde{\mathbf{X}}^\dagger\mathbf{T}$<br>$J(\mathbf{w}) = \frac{\mathbf{w}^T\mathbf{S}_B\mathbf{w}}{\mathbf{w}^T\mathbf{S}_W\mathbf{w}}$, $\mathbf{w} \propto \mathbf{S}_W^{-1}(\mathbf{m}_2 - \mathbf{m}_1)$<br>$G = 1 - \sum_k p_k^2$ | 1. Least squares classification, one model per class, pseudo-inverse, and why outliers hurt.<br>2. Fisher. Means alone give $\|\mathbf{w}\| \to \infty$ and overlap, so maximise between over within scatter, derive the direction.<br>3. A tree for vetting (centroid shift, depth), Gini of a node and the gain of a split, greedy growth, overfitting and pruning.<br>4. Random forest, bootstrap plus random features, majority vote, out-of-bag error ($1 - 1/e$ in bag), feature importance (depth and period for transits).<br>5. Why the linear model stays as the baseline (Ariel challenge). See Lecture 06. | **Trap**: saying Gini is minimised by gradient descent (it is a greedy search); reading 15 ppt as parts per trillion; calling Fisher a classifier without a threshold; treating out-of-bag error as a test set or importance as causality; standardising with the statistics of the whole data set. |
| **7. From a perceptron to a convolutional network** | $y = \phi(\sum_i w_i x_i + b)$<br>$y_k = \sigma\big(\sum_j w^{(2)}_{kj} h(\sum_i w^{(1)}_{ji} x_i)\big)$<br>$y_k = e^{a_k}/\sum_j e^{a_j}$, $E = -\sum_k t_k \ln y_k$, $\partial E/\partial a_k = y_k - t_k$<br>$S(i,j) = \sum_{m,n} I(i+m,j+n)K(m,n)$ | 1. The perceptron from the biological neuron, and why the activation is needed (two linear layers are one).<br>2. Write the two-layer network, count its parameters, state universal approximation and its limits.<br>3. MNIST, flatten to 784, one-hot labels, softmax, cross-entropy, derive $y_k - t_k$.<br>4. The training loop and the update with the minus sign, backpropagation of $\delta_j$.<br>5. Why flattening loses structure (faces, transits stacked by period), the convolution with a numerical example, feature maps.<br>6. Pooling, ReLU, deep stacking, flatten and the fully connected vote, and the loss for regression or classification. See Lecture 07. | **Trap**: the plus sign in the weight update (board); saying a single perceptron solves XOR; reading universal approximation as "training will find it"; binary cross-entropy for 10 classes; saying CNN kernels are cut out of images rather than learned; two sigmoid outputs for a binary task. |

---

## Essential Formulas Quick Sheet (Computational Astrophysics)

- **Kepler's Equation**: $M = E - e \sin E$ solved via $E_{n+1} = E_n - \frac{E_n - e \sin E_n - M}{1 - e \cos E_n}$
- **True Anomaly**: $\tan\left(\frac{\nu}{2}\right) = \sqrt{\frac{1+e}{1-e}} \tan\left(\frac{E}{2}\right)$
- **Nested Sampling Evidence**: $\mathcal{Z} = \sum_{i=1}^M \mathcal{L}_i w_i$ with $w_i = \frac{1}{2}(X_{i-1} - X_{i+1})$
- **Prior Volume Contraction**: $X_i = e^{-i / N_{\mathrm{live}}}$
- **Amdahl's Law Speedup**: $S(N) = \frac{1}{(1-p) + p/N}$
- **Quadratic Limb Darkening**: $I(\mu)/I(1) = 1 - u_1(1-\mu) - u_2(1-\mu)^2$, $\mu = \cos\theta$
- **Voigt Profile**: $H(a, u) = \frac{a}{\pi} \int_{-\infty}^\infty \frac{e^{-y^2}}{(u-y)^2 + a^2} dy$
- **Fisher Discriminant**: $\mathbf{w} \propto \mathbf{S}_W^{-1}(\mathbf{m}_2 - \mathbf{m}_1)$
- **Gini Impurity**: $G = 1 - \sum_k p_k^2$, and the bootstrap in-bag fraction $1 - e^{-1} \approx 0.632$
- **Softmax and Cross-Entropy**: $y_k = e^{a_k}/\sum_j e^{a_j}$, $E = -\sum_k t_k\ln y_k$, $\partial E/\partial a_k = y_k - t_k$
- **Weight Update**: $\mathbf{w}^{(\tau)} = \mathbf{w}^{(\tau-1)} - \eta\,\nabla E$
- **Convolution Output Size**: $N_{\rm out} = (N - k)/s + 1$ per side, "valid" positions only
