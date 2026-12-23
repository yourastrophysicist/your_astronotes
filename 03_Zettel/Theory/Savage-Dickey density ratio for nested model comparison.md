---
layout: "default"
title: "Savage-Dickey density ratio for nested model comparison"
---
# Savage-Dickey density ratio for nested model comparison

The Savage-Dickey Density Ratio (SDDR; Dickey 1971) is an exact mathematical shortcut that evaluates the Bayes factor between two nested models using only the parameter samples generated from a single MCMC run of the more complex model, completely bypassing high-dimensional evidence integration.

## Nested Model Framework

Consider two models $M_0$ and $M_1$:
- **Complex model $M_1$**: Parameterized by $(\theta, \omega)$, where $\theta$ are common nuisance/background parameters and $\omega$ is the parameter of interest.
- **Nested base model $M_0$**: A constrained subset of $M_1$ where $\omega$ is fixed to a specific theoretical value $\omega_0$ (e.g. $\Omega_k = 0$, or tensor-to-scalar ratio $r = 0$):

  $$p(D \mid \theta, M_0) \equiv p(D \mid \theta, \omega = \omega_0, M_1)$$

Assume the prior in the unrestricted model factorizes at the point of interest:

$$p(\theta, \omega \mid M_1) = p(\theta \mid \omega, M_1) p(\omega \mid M_1)$$

such that $p(\theta \mid \omega = \omega_0, M_1) = p(\theta \mid M_0)$.

## Mathematical Proof

By definition, the Bayes factor comparing $M_0$ to $M_1$ is:

$$B_{01} = \frac{p(D \mid M_0)}{p(D \mid M_1)}$$

Applying Bayes' theorem to the marginal posterior of $\omega$ under model $M_1$:

$$p(\omega \mid D, M_1) = \frac{p(D \mid \omega, M_1) p(\omega \mid M_1)}{p(D \mid M_1)}$$

Evaluating this relation specifically at $\omega = \omega_0$:

$$p(\omega = \omega_0 \mid D, M_1) = \frac{p(D \mid \omega = \omega_0, M_1) p(\omega = \omega_0 \mid M_1)}{p(D \mid M_1)}$$

Recognizing that the marginal likelihood $p(D \mid \omega = \omega_0, M_1)$ integrates over $\theta$:

$$p(D \mid \omega = \omega_0, M_1) = \int p(D \mid \theta, \omega = \omega_0, M_1) p(\theta \mid \omega = \omega_0, M_1) \, d\theta = \int p(D \mid \theta, M_0) p(\theta \mid M_0) \, d\theta = p(D \mid M_0)$$

Substituting $p(D \mid M_0)$ into the expression:

$$p(\omega = \omega_0 \mid D, M_1) = \frac{p(D \mid M_0) p(\omega = \omega_0 \mid M_1)}{p(D \mid M_1)} = B_{01} \cdot p(\omega = \omega_0 \mid M_1)$$

Rearranging yields the Savage-Dickey Density Ratio:

$$B_{01} = \frac{p(\omega = \omega_0 \mid D, M_1)}{p(\omega = \omega_0 \mid M_1)}$$

## Operational Significance

The Bayes factor between two nested models equals the ratio of the marginal posterior density of $\omega$ at $\omega_0$ to the prior density of $\omega$ at $\omega_0$, both evaluated entirely within model $M_1$:

$$B_{01} = \frac{\text{Posterior density at the null value}}{\text{Prior density at the null value}}$$

### Practical Advantages
1. **Computational efficiency**: No need to compute evidence for either model via Nested Sampling or thermodynamic integration; running standard MCMC on $M_1$ suffices.
2. **Intuitive geometry**: If the posterior distribution concentrates around $\omega_0$, the posterior density exceeds the prior density ($p(\omega_0 \mid D) > p(\omega_0)$), yielding $B_{01} > 1$ (evidence favors the simpler model $M_0$).

## Class derivation (Liguori, 2026-11-30, slides 228 to 230)

Liguori's notation. Model 1 simple with $\phi$, model 2 complex with $(\phi, \psi)$, $\psi$ a single parameter, and $B_{12}$ is simple over complex (so $B_{12}$ here is $B_{01}$ above, $\psi$ is $\omega$, $\psi_\ast$ is $\omega_0$). Assumptions, nested $p_1(D \mid \phi) = p_2(D \mid \phi, \psi_\ast)$, and separable prior $\pi_2(\phi, \psi) = \pi_1(\phi)\,\pi_2(\psi)$.

1. Write $B_{12} = \int d\phi\,p(D \mid \phi, \psi_\ast)\,\pi_1(\phi)/q$, with $q = \int d\phi\,d\psi\,p(D \mid \phi, \psi)\,\pi_2(\phi, \psi)$ the evidence of model 2.
2. Multiply and divide by the number $p(\psi_\ast \mid D)$ and take the denominator inside the $\phi$ integral.
3. In the denominator only, use $p(\psi_\ast \mid D) = p(\phi, \psi_\ast \mid D)/p(\phi \mid \psi_\ast, D)$.
4. Bayes in model 2, $q\,p(\phi, \psi_\ast \mid D) = p(D \mid \phi, \psi_\ast)\,\pi_2(\phi, \psi_\ast)$. The likelihood cancels,

   $$B_{12} = p(\psi_* \mid D)\int d\phi\,\frac{p(\phi \mid \psi_*, D)\,\pi_1(\phi)}{\pi_2(\phi, \psi_*)}.$$

5. Separable prior, $\pi_1$ cancels, and conditional times marginal is the joint,

   $$B_{12} = \frac{\int d\phi\,p(\phi, \psi_* \mid D)}{\pi_2(\psi_*)} = \frac{p(\psi_* \mid D)}{\pi_2(\psi_*)}.$$

The route is longer than the one above, since the normalised conditional $\int d\phi\,p(\phi \mid \psi_\ast, D) = 1$ already finishes it at step 5. Step 4 is where the nested assumption pays off, step 5 is the only place the separable prior is used, and only $\pi_2(\phi \mid \psi_\ast) = \pi_1(\phi)$ is really needed (Verdinelli and Wasserman 1995 give the correction otherwise).

**His reading.** The denominator is the prior belief that the model is simple ($\Omega_k = 0$, massless neutrinos, no extension of the standard model). The numerator is the same belief after the data, the one dimensional marginal posterior of $\psi$ at $\psi_\ast$. If the belief in simplicity grew, $B_{12} > 1$. Both are densities, so it is a density ratio and not a ratio of probabilities. How to read it off a chain is in [[Savage-Dickey ratio in practice, the marginal posterior of the extra parameter read from an MCMC chain]].

## Short proof in class (Liguori, 2026-12-02)

On 2 Dec he gave the two line proof for a separable prior, the same route as the Mathematical Proof section above. $p(\psi_\ast \mid D) = p(D \mid \psi_\ast)\pi(\psi_\ast)/\mathcal Z_2$, then $p(D \mid \psi_\ast) = \int d\phi\,p(D \mid \phi, \psi_\ast)\,\pi(\phi \mid \psi_\ast)$ (the hierarchical joint into conditional step), separability gives $\pi(\phi \mid \psi_\ast) = \pi(\phi)$, nestedness turns the integral into $\mathcal Z_1$, so $B_{12} = \mathcal Z_1/\mathcal Z_2 = p(\psi_\ast \mid D)/\pi(\psi_\ast)$.

His comment on the two routes. The 30 Nov proof follows the traditional one in the original statistical papers and brings in separability only at the very end, so it keeps a useful expression for non-separable priors. The short one is simpler and more understandable.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- 2026-11-30 lecture (Part 2, sections 11 to 17)
- 2026-12-02 lecture (section 2, short proof)
- [[Savage-Dickey ratio in practice, the marginal posterior of the extra parameter read from an MCMC chain]]
- [[Laplace approximation of the Bayes factor for nested models]]
- [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio]]
- [[Bayesian evidence and model selection]]
- [[Lindley paradox in statistical hypothesis testing]]



## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 228 to 231, model_selection_notes.pdf, pp. 6 to 9, and astrostat_handwritten_notes_2023.pdf, pp. 162 to 166

## Linked References

- [[Bayesian evidence and model selection]]
- [[Lindley paradox in statistical hypothesis testing]]
- [[Astro-Statistics_and_Cosmology_MOC]]


