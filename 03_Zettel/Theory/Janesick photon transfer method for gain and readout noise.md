---
title: "Janesick photon transfer method for gain and readout noise"
type: zettel
created: 2026-09-29
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - instrumentation
  - ccd-detectors
  - calibration
---

# Janesick Photon Transfer Method for Gain and Readout Noise

> *The Janesick Photon Transfer Curve (PTC) is the definitive empirical method in astronomical instrumentation to determine the conversion gain ($g$, $e^-/\text{ADU}$) and readout noise ($\sigma_{\text{RON}}$, $e^-$) of a CCD camera directly from flat field and bias frame statistics without requiring an external calibrated light source.*

---

## Core Physical Intuition

A charge-coupled device (CCD) registers incoming photons by creating photoelectrons via the photoelectric effect in silicon ($1\text{ photoelectron per interacting photon}$ in the optical regime). During readout, the accumulated charge in each pixel well is converted into a voltage by an on-chip output sense node and then digitized into analog-to-digital units (ADU counts) by an Analog-to-Digital Converter (ADC):

$$I_{\text{ADU}} = \frac{N_{e^-}}{g}$$

where $g$ is the system conversion gain in units of electrons per ADU ($e^-/\text{ADU}$).

Because astronomers measure signals in digitized ADU counts rather than physical electrons, quantitative noise analysis requires measuring $g$ directly. Furthermore, digital counts are contaminated by electronic readout noise ($\sigma_{\text{RON}}$) introduced by the output amplifier and ADC circuitry.

In 1985, James R. Janesick developed the **Photon Transfer Curve (PTC)** technique. It exploits the fundamental physical law that photon-generated charge follows Poisson shot noise, where the physical variance in electrons equals the mean number of electrons:

$$\sigma_{e^-}^2 = \mu_{e^-}$$

By comparing how the measured variance in ADU ($\sigma_{\text{ADU}}^2$) scales with the mean signal level in ADU ($\mu_{\text{ADU}}$), the conversion gain $g$ and read noise $\sigma_{\text{RON}}$ emerge naturally from the slope and intercept.

---

## Mathematical Derivation and the Dual-Flat Method

### Variance Derivation in ADU Counts

Consider a pixel illuminated by an exposure generating an average of $\mu_{e^-}$ photoelectrons. The total variance in electrons includes Poisson shot noise and read noise:

$$\sigma_{\text{total}, e^-}^2 = \sigma_{\text{shot}, e^-}^2 + \sigma_{\text{RON}, e^-}^2 = \mu_{e^-} + \sigma_{\text{RON}, e^-}^2$$

Converting to measured ADU counts where $\mu_{\text{ADU}} = \mu_{e^-} / g$ and $\sigma_{\text{ADU}} = \sigma_{e^-} / g$:

$$\sigma_{\text{total}, \text{ADU}}^2 = \frac{\sigma_{\text{total}, e^-}^2}{g^2} = \frac{\mu_{e^-} + \sigma_{\text{RON}, e^-}^2}{g^2} = \frac{g \cdot \mu_{\text{ADU}} + \sigma_{\text{RON}, e^-}^2}{g^2}$$

Expanding yields the linear Photon Transfer equation:

$$\sigma_{\text{total}, \text{ADU}}^2 = \frac{1}{g} \mu_{\text{ADU}} + \sigma_{\text{RON}, \text{ADU}}^2$$

- The slope of variance versus mean signal is $\frac{1}{g}$. Therefore, the gain is the inverse slope:

  $$g = \frac{1}{\text{Slope}}$$

- The y-intercept represents the readout noise variance in $\text{ADU}^2$:

  $$\sigma_{\text{RON}, e^-} = g \cdot \sigma_{\text{RON}, \text{ADU}} = g \cdot \sqrt{\text{Intercept}}$$

### The Two-Flat Subtraction Algorithm (Janesick Formulation)

In real CCD detectors, spatial sensitivity varies across the pixel array due to variations in pixel geometry and semiconductor doping (pixel-to-pixel fixed-pattern non-uniformity). Computing spatial variance across a raw flat field overestimates $\sigma_{\text{total}}^2$ because structural gradients dominate over Poisson fluctuations.

To eliminate fixed pattern noise, Janesick formulated the **difference-image method** using two flat fields ($F_1, F_2$) acquired at identical illumination and exposure times, along with two zero-second bias frames ($B_1, B_2$):

1. **Mean Signal Level Calculation**:

   $$\mu_{\text{ADU}} = \frac{\langle F_1 \rangle + \langle F_2 \rangle}{2} - \frac{\langle B_1 \rangle + \langle B_2 \rangle}{2}$$

2. **Differential Variance Elimination of Fixed Patterns**:
   Construct the difference image $\Delta F = F_1 - F_2$. Because fixed pattern sensitivity is identical in both frames, subtraction completely removes static pixel variations, leaving only independent statistical noise:

   $$\sigma_{\Delta F}^2 = \sigma_{F_1}^2 + \sigma_{F_2}^2 = 2 \sigma_{\text{total}, \text{ADU}}^2 \implies \sigma_{\text{total}, \text{ADU}}^2 = \frac{\sigma^2(F_1 - F_2)}{2}$$

3. **Bias Subtraction for Pure Read Noise**:
   Similarly, subtracting two bias frames isolates pure readout noise:

   $$\sigma_{\text{RON}, \text{ADU}}^2 = \frac{\sigma^2(B_1 - B_2)}{2}$$

4. **Empirical Gain Formula**:
   Substituting into the photon transfer relation:

   $$g = \frac{(\langle F_1 \rangle - \langle B_1 \rangle) + (\langle F_2 \rangle - \langle B_2 \rangle)}{\sigma^2(F_1 - F_2) - \sigma^2(B_1 - B_2)} \quad [e^-/\text{ADU}]$$

---

## Logarithmic PTC Regimes and Full Well Capacity

Plotting $\log(\sigma_{\text{ADU}})$ versus $\log(\mu_{\text{ADU}})$ reveals three distinct physical regimes:

1. **Read Noise Regime (Low Flux)**: At very low illumination ($\mu_{\text{ADU}} \to 0$), the noise curve is flat (slope $\approx 0$) at $\sigma_{\text{RON}, \text{ADU}}$, dominated entirely by on-chip amplifier thermal and flicker noise.
2. **Shot Noise Regime (Intermediate Flux)**: Over the linear operational dynamic range, photon Poisson noise dominates. On a log-log plot, $\sigma_{\text{ADU}} \propto \sqrt{\mu_{\text{ADU}}}$, producing a characteristic slope of exactly $1/2$.
3. **Full Well Capacity and Saturation (High Flux)**: When pixel potential wells reach their physical charge storage capacity ($N_{\text{FW}} \sim 50,000 - 150,000\ e^-$), blooming occurs, charge spills into neighboring pixels, and measured variance drops sharply toward zero. The turnover point marks the detector full well limit.

---

## Connections & Zettel Links

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Lecture Context**: 2026-09-29 - Astrophysics Laboratory 2
- **Master Syllabus Reference**: [[02_Literature/Lectures/Astrophysics_Laboratory_2/Malavolta 01 - Bias Analysis and Detector Calibration]]
- **Related Zettels**:
  - Bias Frame and Electronic Offset
  - Flat Field Frame and Pixel Response Non-Uniformity
  - CCD Readout Noise and Output Amplifier
