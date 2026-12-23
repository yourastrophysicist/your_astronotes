---
layout: "default"
title: "Newton-Raphson maximisation of the log posterior"
---
# Newton-Raphson maximisation of the log posterior

The first tool for a posterior whose gradient is not linear in the parameters. Pretend the problem is linear around the current point by a second order Taylor expansion, solve that linear problem, move, and repeat. It is the many dimensional version of Newton's method of tangents ([[Newton-Raphson method]]).

## Notation

Parameters $\boldsymbol{x} = (x_1, \dots, x_n)$, log posterior $L(\boldsymbol{x}) = \ln P(\boldsymbol{x} \mid \boldsymbol{d})$,

$$\nabla L = \left(\frac{\partial L}{\partial x_1}, \dots, \frac{\partial L}{\partial x_n}\right), \qquad (\nabla\nabla L)_{ij} = \frac{\partial^2 L}{\partial x_i \partial x_j}.$$

The maximum $\boldsymbol{x}_0$ solves $\nabla L(\boldsymbol{x}_0) = \boldsymbol{0}$, with $\nabla\nabla L$ negative definite there. If $\nabla L = A\boldsymbol{x} + \boldsymbol{c}$ this is one linear system ([[Linear gradient of the log posterior, the maximum as a linear system]]). Here it is not.

## The step

Start from a trial point $\boldsymbol{x}_1$, not the maximum. The gradient there is not zero, so the first order term stays in the expansion,

$$L(\boldsymbol{x}) \simeq L(\boldsymbol{x}_1) + \nabla L(\boldsymbol{x}_1)\cdot(\boldsymbol{x} - \boldsymbol{x}_1) + \frac{1}{2}(\boldsymbol{x} - \boldsymbol{x}_1)^T\,\nabla\nabla L(\boldsymbol{x}_1)\,(\boldsymbol{x} - \boldsymbol{x}_1).$$

Take the gradient with respect to $\boldsymbol{x}$. $L(\boldsymbol{x}_1)$ is a constant and drops. The linear term gives $\nabla L(\boldsymbol{x}_1)$. The quadratic term gives a factor 2 because the Hessian is symmetric, which cancels the $\frac12$,

$$\nabla L(\boldsymbol{x}) \simeq \nabla L(\boldsymbol{x}_1) + \nabla\nabla L(\boldsymbol{x}_1)\,(\boldsymbol{x} - \boldsymbol{x}_1).$$

The gradient has been linearised. Set it to zero and solve the linear system,

$$\boxed{\boldsymbol{x}_0 \simeq \boldsymbol{x}_1 - \left[\nabla\nabla L(\boldsymbol{x}_1)\right]^{-1}\nabla L(\boldsymbol{x}_1)}$$

This is the Newton-Raphson step. In one dimension it reduces to $x_0 = x_1 - L'(x_1)/L''(x_1)$, Newton's tangent method applied to $L'$.

## Iterating

The step does not land on the maximum, because $L$ is not really quadratic. It moves the point closer. Expand again at the new point, take a new step, and stop when the change between successive vectors is below the chosen precision. Close to the maximum the convergence is very fast.

Two checks.
- If $L$ is exactly quadratic (the Gaussian linear model), the expansion is exact and one step lands on $\boldsymbol{x}_0$ from any starting point.
- At the converged point, $-[\nabla\nabla L]^{-1}$ is already the covariance of the Laplace approximation ([[Hessian of the log posterior and the parameter covariance matrix]]).

## Failure modes (from class)

1. **Local maxima.** Fine for a smooth posterior with one peak. With several peaks, start on the wrong side and you converge to another maximum, not the global one. Multimodal posteriors cannot be handled this way.
2. **Starting in a flat tail.** Start far out, say 25 $\sigma$ away. The gradient is numerically almost zero, the step is tiny, and the method thinks it has converged.
3. **Cost of the Hessian.** With thousands of parameters each step inverts a huge matrix. CMB analyses used it until WMAP and Planck made the maps millions of pixels, then moved on. Conjugate gradient methods compute the product $[\nabla\nabla L]^{-1}\nabla L$ without inverting (outside the course).
4. **Degenerate directions.** Even for nearly Gaussian posteriors, a degeneracy means wandering for a long time along one direction ([[Parameter degeneracy and well-measured linear combinations]]).
5. **Far from Gaussian.** With many parameters the posterior is often very non-Gaussian away from the peak, so the local quadratic picture is poor.

## Quasi or quadratic maximum likelihood

When the posterior is well behaved and you know you start close to the peak, a single step can be enough, done analytically. In cosmology this is what is usually meant by a **quasi maximum likelihood** or **quadratic maximum likelihood estimator** (QML), one Newton-Raphson iteration from a good starting point.

## Machine learning remark

He linked it to the training of neural networks, where a cost function of billions of weights is minimised iteratively and the same traps appear (local minima, overfitting). Strictly, ML training uses gradient descent, which steps along $-\nabla$ of the cost with a learning rate and no Hessian. Newton-Raphson uses the Hessian. The recording calls them the same thing, so check.

## Wikipedia definitions

- **Newton's method in optimization**. Finds stationary points of a twice differentiable function by iterating $x_{k+1} = x_k - [\nabla^2 f(x_k)]^{-1}\nabla f(x_k)$, which converges quadratically near the solution. ([Wikipedia](https://en.wikipedia.org/wiki/Newton%27s_method_in_optimization))
- **Gradient descent**. A first order iterative method that steps against the gradient, scaled by a step size. ([Wikipedia](https://en.wikipedia.org/wiki/Gradient_descent))
- **Conjugate gradient method**. An iterative algorithm for large symmetric positive definite linear systems that avoids forming the inverse. ([Wikipedia](https://en.wikipedia.org/wiki/Conjugate_gradient_method))

> Definitions are paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Classification of posterior maximisation problems, from linear algebra to Monte Carlo]]
- [[Newton-Raphson method]]
- [[Newton-Raphson for systems of equations]]
- [[Laplace quadratic approximation of the posterior]]
- [[Posterior averages as Monte Carlo sample means]] - what comes when Newton-Raphson fails
- Source lecture note 2026-10-19 - Astro-Statistics and Cosmology (part 1, 24:30 to 48:30), handwritten page 2026-10-19_astrostat_class_notes.jpg
- **Verify**. The step and the expansion are on the board and on Jessica's page. The one-step exactness for a quadratic $L$ and the Laplace covariance remark are my own. The ML remark is flagged above.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf and notes_liguori_astrostatistics.pdf, Chapter 3
