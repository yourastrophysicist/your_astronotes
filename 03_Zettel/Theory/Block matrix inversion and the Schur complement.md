---
layout: "default"
title: "Block matrix inversion and the Schur complement"
---
# Block matrix inversion and the Schur complement

The inverse of a matrix written in four blocks can be expressed through the blocks themselves. The combination $A - BD^{-1}C$ that appears is the Schur complement. Prof. Liguori's slides call the result the Woodbury formula for block matrix inversion. It is the step that shows that marginalising a multivariate Gaussian simply selects a sub-block of the covariance matrix.

## Formula

For square blocks $A$ and $D$, with $D$ and the two Schur complements invertible,

$$\begin{pmatrix} A & B \\ C & D \end{pmatrix}^{-1} = \begin{pmatrix} (A - BD^{-1}C)^{-1} & -(A - BD^{-1}C)^{-1}BD^{-1} \\ -(D - CA^{-1}B)^{-1}CA^{-1} & (D - CA^{-1}B)^{-1} \end{pmatrix}.$$

## Check of the upper left block

Write the inverse as $\begin{pmatrix} P & Q \\\\ R & S \end{pmatrix}$ and impose $\begin{pmatrix} A & B \\\\ C & D \end{pmatrix}\begin{pmatrix} P & Q \\\\ R & S \end{pmatrix} = \mathbb{1}$. The first column gives

$$AP + BR = \mathbb{1}, \qquad CP + DR = 0.$$

From the second equation $R = -D^{-1}CP$. Substituting in the first, $(A - BD^{-1}C)P = \mathbb{1}$, so $P = (A - BD^{-1}C)^{-1}$.

## Application to the precision matrix

Take the precision matrix $V = C^{-1}$ of a multivariate Gaussian in blocks,

$$V = \begin{pmatrix} V_{aa} & V_{ab} \\ V_{ba} & V_{bb} \end{pmatrix}, \qquad V_{ba} = V_{ab}^T.$$

The upper left block of its inverse is

$$C_{aa} = \left(V^{-1}\right)_{aa} = \left(V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right)^{-1}.$$

The right hand side is exactly the covariance obtained by integrating out $\boldsymbol{x}_b$ ([[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]]). So the covariance of the marginal is the block $C_{aa}$ of the original covariance, with no further algebra.

## Consequences

- **Sub-blocks do not commute with inversion**. $V_{aa} \neq C_{aa}^{-1}$ in general. The slides mark this with a warning. Equality holds only when $V_{ab} = 0$.
- **Determinant**. $\det V = \det V_{bb}\, \det\left(V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right)$. This is why the normalisation of the marginal comes out right after the integration.
- **Reading in terms of errors**. $C_{aa}$ is the marginalised covariance and $V_{aa}^{-1}$ is the conditional one. Their difference is the price of not knowing $\boldsymbol{x}_b$ ([[Parameter correlation and the degradation of marginalized error bars]]).
- **Scalar case**. For two parameters, $\sigma_x^2 = 1/(V_{xx} - V_{xy}^2/V_{yy}) = V_{yy}/\det V$, the result found on 2026-10-07 by inverting the $2 \times 2$ Hessian.

## A note on the name

The identity usually called the Woodbury matrix identity is

$$(A + UCV)^{-1} = A^{-1} - A^{-1}U\left(C^{-1} + VA^{-1}U\right)^{-1}VA^{-1}.$$

It follows from the block inversion formula by equating the two ways of writing the same block of the inverse. The block formula itself is more often called block matrix inversion or the Schur complement formula.

## Wikipedia definitions

- **Schur complement**. For a block matrix with blocks $A$, $B$, $C$, $D$, the Schur complement of $D$ is $A - BD^{-1}C$. It arises naturally when solving a block system by eliminating one group of variables. ([Wikipedia](https://en.wikipedia.org/wiki/Schur_complement))
- **Woodbury matrix identity**. The inverse of a rank $k$ correction of a matrix can be computed by a rank $k$ correction to the inverse of the original matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Woodbury_matrix_identity))
- **Block matrix**. A matrix interpreted as broken into sections called blocks or submatrices. ([Wikipedia](https://en.wikipedia.org/wiki/Block_matrix))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Square completion formula for a quadratic form with a linear term]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Source slides slides, October 2023, slides 42 and 43

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 42
