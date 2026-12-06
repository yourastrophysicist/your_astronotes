---
layout: "default"
title: "Effective Area"
---
In optical telescopes, mirrors are perpendicular to the optical axis, and fully oriented toward the source, the effective area equals the geometric aperture area
In X-ray telescopes, mirrors are **cylinders** inclined at grazing angles, the consequence of grazing incidence is a strong reduction in collecting efficiency

![Screenshot 2026-04-07 at 01.09.09.png](../../assets/images/Screenshot%202026-04-07%20at%2001.09.09.png)
<font color="#bfbfbf">Comparison between an optical telescope (left) and an X-ray telescope (right). The optical mirror uses its full circular area. the X-ray mirror only uses a thin annular ring.</font>

---

## Geometric effective area

For an optical circular mirror:
$$A_{geo,opt} = \pi\frac{\phi^2}{4}$$

For a single **X-ray annular mirror** (inner diameter $\phi_2$, outer diameter $\phi_1$):
$$A_{geo,X} = \pi\frac{(\phi_1^2 - \phi_2^2)}{4}$$

This is much smaller than the optical case, a 1-m diameter annulus with 1 cm width collects $\pi \times 1 \times 0.01 \approx 0.03~\text{m}^2$ compared to $0.78~\text{m}^2$ for a full optical mirror

---

## Full effective area formula

The total effective area of an X-ray telescope includes all efficiency factors:
$$\boxed{A_{eff}(E) = A_{geo} \times R_{mirrors}(E) \times QE(E) \times T_{filter}(E)}$$

where
- $A_{geo}$: geometric collecting area of the mirror aperture
- $R_{mirrors}(E)$: reflectivity of the grazing-incidence mirrors, depends on coating material and $\theta_c(E) \propto \sqrt{\rho}/E$, see [[Grazing incidence]]
- $QE(E)$: quantum efficiency of the detector, limited at low $E$ by absorption in dead layers, at high $E$ by finite depletion depth, see [[Quantum efficiency]]
- $T_{filter}(E)$: transmission of optical blocking filters, absorbs UV/visible photons but also removes some soft X-rays

---

## Wolter I telescope - analytic formula

For a single [[Wolter Telescope\|Wolter I]] shell with focal length $f$, mirror length $L$, grazing angle $\theta$, reflectivity $R(E)$:
$$A_{eff}(E) = 8\pi f L \theta^2(E) \cdot R^2(E)$$

where the factor $R^2$ accounts for **two reflections** (paraboloid + hyperboloid), each with reflectivity $R$, and the factor $\theta^2$ comes from the annular geometry in terms of grazing angle

The reflectivity $R(E)$ falls sharply above the cutoff energy $E_c$ where $\theta_c(E) < \theta_{graze}$:
$$E_c = \frac{\sqrt{2\delta_0}}{E_{cutoff}} \propto \frac{\sqrt{\rho}}{E_{cutoff}}$$

Above $E_c$: total external reflection fails → $R \to 0$ → $A_{eff}(E)$ drops to near zero

---

## Nested shells

To increase $A_{eff}$, multiple **confocal shells** are nested together:
- each shell contributes its own annular area
- the total effective area is the **sum** over all shells:
$$A_{eff,total}(E) = \sum_{n=1}^{N} A_{eff,n}(E)$$

Additional advantage: different shells have different grazing angles, so they have different energy cutoffs → **broader energy response**

![Screenshot 2026-04-07 at 01.10.31.png](../../assets/images/Screenshot%202026-04-07%20at%2001.10.31.png)
<font color="#bfbfbf">Nested mirror assembly of the Chandra X-ray telescope. Four pairs of paraboloid/hyperboloid shells are nested concentrically to maximize effective area.</font>

---

## Energy dependence of $A_{eff}$

The effective area curve $A_{eff}(E)$ has a characteristic shape:

**Low-energy cutoff**: set by $T_{filter}(E)$ and $QE(E)$ (dead layers absorb soft X-rays), typical: $A_{eff} \to 0$ below $\sim 0.1$ to $0.2~\text{keV}$

**Peak**: usually at $\sim 0.5$ to $2~\text{keV}$ where reflectivity, QE, and filter transmission are all good

**High-energy cutoff**: set by $R_{mirrors}(E) \propto \theta_c(E)^2 \propto 1/E^2$, for iridium coating on Chandra: effective cutoff $\sim 8$ to $10~\text{keV}$. For multilayer NuSTAR mirrors (Bragg): extended to $\sim 79~\text{keV}$

---

## Comparison of real missions

| Mission | Peak $A_{eff}$ (cm$^2$) | Energy (keV) | HPD (arcsec) |
|---|---|---|---|
| Einstein | 200 | 1 | 15 |
| ROSAT | 400 | 1 | 5 |
| BeppoSAX | 330 | 1 | 60 |
| Chandra | 800 | 1 | 0.5 |
| XMM-Newton | 4650 | 1 | 14 |
| NuSTAR | 900 | 10 | 60 |

---

## Connection to count rate

The effective area enters directly into the count rate measured by the detector:
$$C = \int_{E_1}^{E_2} \mathcal{F}(E) \cdot A_{eff}(E) \, dE$$

where $\mathcal{F}(E) = F_E/E$ is the photon spectral flux, to recover $F$ from $C$, the full response including the redistribution matrix $R(I,E)$ must be inverted via spectral fitting. see [[Luminosity and Flux for -Instrumentations]] for the complete chain

---

### High-Energy Laboratory Diagnostics & Instrument Panels

![xray_detector_p4_img2.png](../../assets/images/xray_detector_p4_img2.png)
*Effective area $A_{\rm eff}(E) = A_{\rm geo} \times R_1(E) R_2(E) \times T_{\rm filter}(E) \times {\rm QE}(E)$ energy curve showing Au/Ir M-edges.*

![xray_detector_p4_img3.png](../../assets/images/xray_detector_p4_img3.png)
*Comparison of effective area curves across major X-ray missions: Chandra HRMA, XMM-Newton EPIC, Swift XRT, and NuSTAR.*


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Aperture (antenna)**. "In electromagnetics and antenna theory, the aperture of an antenna is defined as "A surface, near or on an antenna, on which it is convenient to make assumptions regarding the field values for the purpose of computing fields at external points." ([Wikipedia](https://en.wikipedia.org/wiki/Aperture_%28antenna%29))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Lab_High-Energy_MOC]]

