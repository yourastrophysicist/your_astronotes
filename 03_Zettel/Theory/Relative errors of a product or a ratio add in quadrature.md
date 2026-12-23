---
title: "Relative errors of a product or a ratio add in quadrature"
type: zettel
created: 2026-10-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - statistics
  - error-propagation
---

# Relative errors of a product or a ratio add in quadrature

> *Sums and differences add absolute errors in quadrature. Products and ratios add relative errors in quadrature.*

---

## Derivation for a ratio
$f = a/b$, with $\partial f/\partial a = 1/b$ and $\partial f/\partial b = -a/b^2$.

$$\sigma_f^2 = \frac{\sigma_a^2}{b^2} + \frac{a^2\sigma_b^2}{b^4}$$

Divide both sides by $f^2 = a^2/b^2$.

$$\left(\frac{\sigma_f}{f}\right)^2 = \frac{\sigma_a^2}{a^2} + \frac{\sigma_b^2}{b^2}$$

For $f = ab$ the same steps give the same result.

## The relative error
$\sigma_x/x$, times 100 for a percentage.
- 10 m on 100 m is 10%. 5 m on 100 m is 5%. 5 m on 50 m is 10%. The same absolute error can be a different relative error.
- It compares the precision of quantities of different size.
- It can exceed 1 when the error is larger than the value.

## Where the lab uses it
Dividing by the normalised flat, $S/f$, and the ratio of target to comparison star in differential photometry.

## Trap
Do not forget the squares. Do not mix the two rules, absolute for sums, relative for products.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-21 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture_13_10_2026.pdf, slide 17
- [[Propagation of independent Gaussian errors, the sum of squared partial derivatives]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
- [[Differential Photometry and Comparison Star Selection]]
