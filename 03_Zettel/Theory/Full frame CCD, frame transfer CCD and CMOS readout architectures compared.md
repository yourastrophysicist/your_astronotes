---
title: "Full frame CCD, frame transfer CCD and CMOS readout architectures compared"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - CMOS
  - frame-transfer
  - readout
---

# Full frame CCD, frame transfer CCD and CMOS readout architectures compared

> *All three detectors turn photons into electrons in silicon pixels. They differ in where and when the charge becomes a voltage, and that sets the dead time between exposures.*

---

## Common chain

$$\text{photon} \xrightarrow{\ \text{photoelectric effect, QE}\ } e^- \xrightarrow{\ \text{potential well}\ } \text{stored charge} \xrightarrow{\ \text{output amplifier}\ } \text{voltage} \xrightarrow{\ \text{A/D converter, gain}\ } \text{ADU}$$

The five functions of a CCD are charge generation, charge accumulation, charge transfer, charge reading and conversion of the voltage into digital units.

## The three designs
| | classical (full frame) CCD | frame transfer CCD | CMOS |
| :--- | :--- | :--- | :--- |
| where charge becomes voltage | one output node, after shifting row by row to the serial register | same, but the image is first moved to a masked half | inside each pixel |
| dead time | the whole readout | almost none, the next exposure starts while the masked half is read | almost none, pixels are addressed like a memory |
| cost | needs a shutter or accepts smearing | half of the silicon is covered and collects no light | each pixel has its own amplifier, so more pixel to pixel differences |
| best for | long exposures of faint targets | series of short exposures of bright stars | very fast variability |

## Classical readout
Rows are shifted one at a time toward the reading register, which is then read pixel by pixel. Then the next row arrives, and so on. The first CCD Prof. Piotto used (September 1987, about 400 by 600 pixels) took **2.5 minutes** to read. With bright stars in globular clusters that saturate in 1 to 2 seconds, most of the night went into reading and not into collecting photons.

## Frame transfer
The device is twice as long as the exposed area. The half away from the sky is covered. At the end of an exposure the whole image is shifted quickly under the mask, the computer reads it out at leisure, and the exposed half is already integrating again. Same reading process, no lost time.

## CMOS
The photon releases an electron and the conversion to a voltage happens **in the pixel**, with no transfer. Suited to very fast sequences. The technology is still developing for quantitative photometry.

## PLATO uses two of them
Normal cameras have classical CCDs with 25 s exposures, the two fast cameras for very bright stars have frame transfer CCDs with 2.5 s exposures, see [[PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry]].

---

## Wikipedia definitions

- **Charge-coupled device**. An integrated circuit with an array of coupled capacitors, each of which can transfer its charge to a neighbour under external control. ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))
- **Active-pixel sensor**. An image sensor in which each pixel has a photodetector and one or more active transistors, the CMOS sensor of phones and cameras. ([Wikipedia](https://en.wikipedia.org/wiki/Active-pixel_sensor))
- **Photoelectric effect**. The emission of electrons from a material caused by electromagnetic radiation. In a CCD the electron is promoted inside the silicon and stays there. ([Wikipedia](https://en.wikipedia.org/wiki/Photoelectric_effect))
- **Analog-to-digital converter**. A system that converts an analogue signal into a digital one. ([Wikipedia](https://en.wikipedia.org/wiki/Analog-to-digital_converter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Charge packets shifted from pixel to pixel by clocking the gate voltages|600](https://commons.wikimedia.org/wiki/Special:FilePath/CCD_charge_transfer_animation.gif?width=700)
*Charge packets shifted from pixel to pixel by clocking the gate voltages* ([Commons file page](https://commons.wikimedia.org/wiki/File:CCD_charge_transfer_animation.gif))

![A CCD image sensor|600](https://commons.wikimedia.org/wiki/Special:FilePath/CCD_Image_sensor.jpg?width=700)
*A CCD image sensor* ([Commons file page](https://commons.wikimedia.org/wiki/File:CCD_Image_sensor.jpg))

![A scientific CCD|600](https://commons.wikimedia.org/wiki/Special:FilePath/Delta-Doped_Charged_Coupled_Devices_%28CCD%29_for_Ultra-Violet_and_Visible_Detection.jpg?width=700)
*A scientific CCD* ([Commons file page](https://commons.wikimedia.org/wiki/File:Delta-Doped_Charged_Coupled_Devices_%28CCD%29_for_Ultra-Violet_and_Visible_Detection.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf, slides 7 to 10
- [[CCD readout chain]]
- [[CCD readout]]
- [[Charge-Coupled Device]]
- [[CCD Readout Noise and Output Amplifier]]
- [[CCD readout time, duty cycle and planning exposures at the telescope]]
- [[Charge transfer efficiency and radiation damage of CCDs in space]]
- **Verify**: the cost row of the table and the shutter remark are standard additions. The size of the 1987 CCD is as heard.
