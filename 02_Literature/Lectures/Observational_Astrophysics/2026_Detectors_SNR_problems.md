---
layout: "default"
title: "2026_Detectors_SNR_problems"
course: "Observational Astrophysics"
source: "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\Detectors_SNR_Problems_Students.pdf"
---
# Detectors and Signal-to-Noise: Classroom Problems (2026/27)


Direct PDF: Detectors_SNR_Problems_Students.pdf | Deck 4 slides 20 to 30

*Note: my solutions, no official key. All numerical values computed in Python.*

Companion lecture: [[2026_CCD_and_SNR]] | Index: [[Observational_Astrophysics_MOC]]

Standing assumptions stated on the problem sheet: Poisson statistics for source, sky, and dark current; independent read noise between pixels and exposures; background mean known accurately enough that its estimation adds negligible noise; all source rates refer to light collected within the stated photometric aperture; ignore spatial pattern noise (SPN) unless explicitly included.

---

## Problem 1: Signal-to-noise ratio in aperture photometry


**Statement.** An astronomical source produces $s = 6\text{ e}^-\text{ s}^{-1}$ within an aperture containing $N_{\rm pix} = 25$ pixels. The sky background contributes $S_{\rm sky} = 2.5\text{ e}^-\text{ s}^{-1}\text{ pix}^{-1}$, the dark current is $D = 0.005\text{ e}^-\text{ s}^{-1}\text{ pix}^{-1}$, and the CCD read noise is $\mathrm{RON} = 3\text{ e}^-$ rms per pixel per exposure. You acquire one $t = 300\text{ s}$ exposure. Neglect residual spatial pattern noise (SPN).
a) Calculate the total number of source electrons collected in the aperture.
b) Calculate the variances from source shot noise, sky shot noise, dark current, and read noise.
c) Find the total $1\sigma$ uncertainty on the background-subtracted source signal and its S/N.

### Solution


**a) Total source electrons**

$$N_* = s\,t = (6\text{ e}^-\text{ s}^{-1})(300\text{ s}) = 1800\text{ e}^-$$

**b) Individual variances**
Because the four noise processes are independent and all quantities are already in photoelectrons:
- Source shot-noise variance:

  $$\sigma_*^2 = N_* = 1800\text{ e}^{-2}$$

- Sky shot-noise variance (integrated over $N_{\rm pix} = 25$ pixels):

  $$\sigma_{\rm sky}^2 = N_{\rm pix}\,S_{\rm sky}\,t = 25 \times 2.5 \times 300 = 18\,750\text{ e}^{-2}$$

- Dark-current variance:

  $$\sigma_{\rm dark}^2 = N_{\rm pix}\,D\,t = 25 \times 0.005 \times 300 = 37.5\text{ e}^{-2}$$

- Read-noise variance (single readout):

  $$\sigma_{\rm RON}^2 = N_{\rm pix}\,\mathrm{RON}^2 = 25 \times 3^2 = 225\text{ e}^{-2}$$

**c) Total $1\sigma$ uncertainty and S/N**
Adding independent variances in quadrature:

$$\sigma_{\rm tot}^2 = 1800 + 18\,750 + 37.5 + 225 = 20\,812.5\text{ e}^{-2}$$

$$\sigma_{\rm tot} = \sqrt{20\,812.5} \approx 144.27\text{ e}^-$$

$$\frac{S}{N} = \frac{N_*}{\sigma_{\rm tot}} = \frac{1800}{144.2654} \approx 12.48$$

Related zettels: [[The CCD equation]], [[CCD noise sources]], [[Aperture photometry]].

---

## Problem 2: Which noise source dominates?


**Statement.** Using the same observing conditions and integration time as in Problem 1:
a) Compare the four variance contributions and identify the dominant term.
b) Classify the observation as read-noise-, source-shot-noise-, or sky-background-limited.
c) What approximate dependence on exposure time do you expect for S/N in this regime, provided the noise regime does not change?

### Solution


**a) Variance budget**
Dividing each variance by $\sigma_{\rm tot}^2 = 20\,812.5\text{ e}^{-2}$:

| Noise component | Variance ($\text{e}^{-2}$) | Share of total variance |
|---|---|---|
| Sky shot noise | $18\,750.0$ | $90.09\%$ |
| Source shot noise | $1800.0$ | $8.65\%$ |
| Read noise | $225.0$ | $1.08\%$ |
| Dark current | $37.5$ | $0.18\%$ |

Sky shot noise dominates by an order of magnitude over source shot noise and by nearly two orders of magnitude over read noise. (Keeping only the sky term would give $\mathrm{S/N} \approx 1800/\sqrt{18\,750} \approx 13.15$, within $5.4\%$ of the exact $12.48$.)

**b) Regime classification**
The observation is **sky-background-limited** (sky shot noise provides $90.1\%$ of the total variance).

**c) Scaling with exposure time**
In the sky-background-limited regime ($N_{\rm pix} S_{\rm sky} t \gg N_\ast, N_{\rm pix} D t, N_{\rm pix}\mathrm{RON}^2$):

$$\frac{S}{N} \approx \frac{s\,t}{\sqrt{N_{\rm pix}\,S_{\rm sky}\,t}} = \frac{s}{\sqrt{N_{\rm pix}\,S_{\rm sky}}}\,\sqrt{t} \propto \sqrt{t}$$

Doubling the S/N requires $4\times$ the exposure time, as long as the observation remains in the sky-limited regime (and before SPN becomes important).

Related zettels: [[The CCD equation]], [[CCD noise sources]].

---

## Problem 3: Residual pattern noise and longer exposures


**Statement.** Repeat Problem 1 but now assume an uncorrected residual spatial pattern noise of $\mathrm{SPN} = 0.5\%$. For this exercise, model its $1\sigma$ contribution as $0.005$ times the total (source + sky) electrons accumulated in the aperture. Assume this residual does not average down with exposure time.
a) Calculate the total noise and S/N for a single $300\text{ s}$ exposure.
b) Repeat the calculation for a single $3600\text{ s}$ exposure, with all rates unchanged.
c) Compare the improvement with the ideal $\sqrt{t}$ scaling, and determine the limiting S/N as $t$ becomes very large under this model.

### Solution


Under this model, the SPN standard deviation and variance are:

$$\sigma_{\rm SPN} = \mathrm{SPN}\cdot(N_* + N_{\rm sky}) = 0.005\,(s + N_{\rm pix} S_{\rm sky})\,t, \qquad \sigma_{\rm SPN}^2 = \bigl[\mathrm{SPN}\cdot(s + N_{\rm pix} S_{\rm sky})\,t\bigr]^2$$

Notice that $s + N_{\rm pix} S_{\rm sky} = 6 + 25 \times 2.5 = 68.5\text{ e}^-\text{ s}^{-1}$.

**a) Single $t = 300\text{ s}$ exposure**
- Total source + sky electrons: $N_\ast + N_{\rm sky} = 1800 + 18\,750 = 20\,550\text{ e}^-$.
- SPN noise: $\sigma_{\rm SPN} = 0.005 \times 20\,550 = 102.75\text{ e}^-$, so $\sigma_{\rm SPN}^2 = 10\,557.56\text{ e}^{-2}$.
- Total variance:

  $$\sigma_{\rm tot}^2 = 20\,812.5 + 10\,557.5625 = 31\,370.06\text{ e}^{-2}$$

- Total noise and S/N:

  $$\sigma_{\rm tot} = \sqrt{31\,370.0625} \approx 177.12\text{ e}^-, \qquad \frac{S}{N} = \frac{1800}{177.1160} \approx 10.16$$

  Even at $300\text{ s}$, SPN already accounts for $33.7\%$ of the total variance and lowers S/N from $12.48$ to $10.16$.

**b) Single $t = 3600\text{ s}$ exposure ($12\times$ longer)**
- $N_\ast = 6 \times 3600 = 21\,600\text{ e}^-$
- $N_{\rm sky} = 25 \times 2.5 \times 3600 = 225\,000\text{ e}^-$
- $N_{\rm dark} = 25 \times 0.005 \times 3600 = 450\text{ e}^-$
- $\sigma_{\rm RON}^2 = 25 \times 3^2 = 225\text{ e}^{-2}$
- $N_\ast + N_{\rm sky} = 246\,600\text{ e}^-$
- $\sigma_{\rm SPN} = 0.005 \times 246\,600 = 1233.0\text{ e}^-$, so $\sigma_{\rm SPN}^2 = 1\,520\,289.0\text{ e}^{-2}$
- Total variance:

  $$\sigma_{\rm tot}^2 = 21\,600 + 225\,000 + 450 + 225 + 1\,520\,289 = 1\,767\,564\text{ e}^{-2}$$

- Total noise and S/N:

  $$\sigma_{\rm tot} = \sqrt{1\,767\,564} \approx 1329.50\text{ e}^-, \qquad \frac{S}{N} = \frac{21\,600}{1329.4976} \approx 16.25$$

  (Without SPN, the $3600\text{ s}$ exposure would have reached $\mathrm{S/N} = 21\,600/\sqrt{247\,275} \approx 43.44$.)

**c) Comparison with $\sqrt{t}$ scaling and $t \to \infty$ limit**
- Ideal $\sqrt{t}$ improvement for $t_2/t_1 = 3600/300 = 12$:

  $$\sqrt{12} \approx 3.464$$

- Actual improvement with SPN:

  $$\frac{(\mathrm{S/N})_{3600}}{(\mathrm{S/N})_{300}} = \frac{16.2467}{10.1628} \approx 1.599$$

  Less than half of the ideal $\sqrt{12}$ gain, because $\sigma_{\rm SPN} \propto t$ overtakes the $\sqrt{t}$ shot noise ($86.0\%$ of variance at $3600\text{ s}$).
- Limiting S/N as $t \to \infty$: the $\propto t^2$ SPN variance dominates all $\propto t$ and $\propto t^0$ terms, so $t$ cancels between numerator and denominator:

  $$\left(\frac{S}{N}\right)_{\lim} = \lim_{t\to\infty}\frac{s\,t}{\mathrm{SPN}\cdot(s + N_{\rm pix} S_{\rm sky})\,t} = \frac{s}{\mathrm{SPN}\cdot(s + N_{\rm pix} S_{\rm sky})} = \frac{6}{0.005 \times 68.5} \approx 17.52$$

  By $3600\text{ s}$, the observation has already reached $92.7\%$ of the absolute ceiling ($17.52$).

Related zettels: [[Spatial pattern noise and its mitigation]], [[The CCD equation]].

---

## Problem 4: Detector gain and multiple readouts


**Statement.** A source delivers $900\text{ ADU s}^{-1}$ in total over an aperture of $N_{\rm pix} = 50$ pixels, while the sky contributes $1500\text{ ADU s}^{-1}\text{ pix}^{-1}$. The CCD has a gain of $g = 1\text{ e}^-\text{ ADU}^{-1}$, dark current $D = 2\text{ e}^-\text{ s}^{-1}\text{ pix}^{-1}$, and read noise $\mathrm{RON} = 5\text{ e}^-$ rms per pixel per readout. The total integration time is $t_{\rm tot} = 800\text{ s}$, obtained from $N_{\rm exp} = 40$ independent exposures of $t_{\rm exp} = 20\text{ s}$ each. Assume no frame saturates and neglect SPN.
a) Find the net source signal summed over the 40 frames in electrons and ADU.
b) Compute the total variance, including read noise from all 40 readouts.
c) Determine the $1\sigma$ uncertainty of the net source measurement and its S/N. Which contribution dominates?

### Solution


First convert ADU rates to photoelectrons using $g = 1\text{ e}^-\text{ ADU}^{-1}$ (Poisson statistics apply to electrons, not ADU; here $g = 1$ makes the numbers identical, but the conversion step is mandatory in general):

$$s = 900\text{ ADU s}^{-1} \times 1\text{ e}^-\text{ ADU}^{-1} = 900\text{ e}^-\text{ s}^{-1}$$

$$S_{\rm sky} = 1500\text{ ADU s}^{-1}\text{ pix}^{-1} \times 1\text{ e}^-\text{ ADU}^{-1} = 1500\text{ e}^-\text{ s}^{-1}\text{ pix}^{-1}$$

**a) Summed net source signal**
Over $t_{\rm tot} = 40 \times 20\text{ s} = 800\text{ s}$:

$$N_* = s\,t_{\rm tot} = 900 \times 800 = 720\,000\text{ e}^- = 7.20 \times 10^5\text{ e}^-$$

In ADU:

$$N_{*,\text{ADU}} = \frac{N_*}{g} = 720\,000\text{ ADU} = 7.20 \times 10^5\text{ ADU}$$

**b) Total variance across all 40 frames**
For $N_{\rm exp}$ independent exposures of duration $t_{\rm exp}$ (total time $t_{\rm tot} = N_{\rm exp} t_{\rm exp}$), Poisson terms depend only on $t_{\rm tot}$, while read noise adds in variance over all $N_{\rm exp}$ readouts:

$$\sigma_{\rm tot}^2 = N_* + N_{\rm pix}\,S_{\rm sky}\,t_{\rm tot} + N_{\rm pix}\,D\,t_{\rm tot} + N_{\rm exp}\,N_{\rm pix}\,\mathrm{RON}^2$$

Evaluating each term in $\text{e}^{-2}$:
- Source shot noise: $\sigma_\ast^2 = 720\,000 = 7.20 \times 10^5\text{ e}^{-2}$
- Sky shot noise: $\sigma_{\rm sky}^2 = 50 \times 1500 \times 800 = 60\,000\,000 = 6.00 \times 10^7\text{ e}^{-2}$
- Dark current: $\sigma_{\rm dark}^2 = 50 \times 2 \times 800 = 80\,000 = 8.00 \times 10^4\text{ e}^{-2}$
- Read noise (40 readouts): $\sigma_{\rm RON}^2 = 40 \times 50 \times 5^2 = 50\,000 = 5.00 \times 10^4\text{ e}^{-2}$

Total variance:

$$\sigma_{\rm tot}^2 = 720\,000 + 60\,000\,000 + 80\,000 + 50\,000 = 60\,850\,000\text{ e}^{-2} = 6.085 \times 10^7\text{ e}^{-2}$$

**c) $1\sigma$ uncertainty, S/N, and dominant contribution**

$$\sigma_{\rm tot} = \sqrt{60\,850\,000} \approx 7800.64\text{ e}^- \quad (= 7800.64\text{ ADU for } g = 1)$$

$$\frac{S}{N} = \frac{720\,000}{7800.6410} \approx 92.30$$

Variance shares: sky shot noise $98.60\%$, source shot noise $1.18\%$, dark current $0.13\%$, read noise $0.08\%$. **Sky shot noise** overwhelmingly dominates. Because $S_{\rm sky} t_{\rm exp} = 1500 \times 20 = 30\,000\text{ e}^-\text{ pix}^{-1} \gg \mathrm{RON}^2 = 25\text{ e}^{-2}\text{ pix}^{-1}$ in every single 20 s frame, splitting the 800 s integration into 40 exposures imposes essentially zero read-noise penalty.

Related zettels: [[CCD readout chain]], [[The CCD equation]], [[CCD noise sources]].

---

## Problem 5: A systematic floor on the limiting magnitude


**Statement.** A faint source is measured in a photometric aperture with angular area $A = 1\text{ arcsec}^2$. The sky surface brightness in the observing band is $\mu_{\rm sky} = 21.5\text{ mag arcsec}^{-2}$. Suppose that the source is much fainter than the sky within this aperture and that, after sky subtraction, an uncorrected residual produces a $1\sigma$ error equal to $\mathrm{SPN} = 0.5\%$ of the integrated sky counts. Assume this error is coherent across the aperture and does not average down with time.
a) Starting from the sky-dominated, SPN-limited expression for S/N, show that

$$m_{\rm lim} = \mu_{\rm sky} - 2.5\log_{10}\!\left[(\mathrm{S/N}) \times \mathrm{SPN} \times \left(\frac{A}{1\text{ arcsec}^2}\right)\right]$$

b) Find the limiting magnitude for a required $\mathrm{S/N} = 5$.
c) Does the limiting magnitude improve with longer exposure times in this idealized regime? State why the conclusion is not universal for real observations.

### Solution


**a) Derivation of $m_{\rm lim}$**
Let $F_\ast$ be the source flux (or count rate) inside the aperture and $I_{\rm sky}$ be the sky surface brightness in flux per $\text{arcsec}^2$, so the integrated sky flux in an aperture of angular area $A$ is:

$$F_{\rm sky} = I_{\rm sky}\left(\frac{A}{1\text{ arcsec}^2}\right)$$

In the sky-dominated ($F_\ast \ll F_{\rm sky}$), SPN-limited regime, the $1\sigma$ noise is $\sigma_{\rm SPN} = \mathrm{SPN} \cdot F_{\rm sky}$ (time $t$ cancels between signal $F_\ast t$ and noise $\mathrm{SPN}\cdot F_{\rm sky} t$):

$$\frac{S}{N} = \frac{F_*}{\mathrm{SPN}\cdot F_{\rm sky}} = \frac{F_*}{\mathrm{SPN}\cdot I_{\rm sky}\,(A / 1\text{ arcsec}^2)}$$

Solving for the limiting flux $F_{\rm lim}$ at a required detection threshold $\mathrm{S/N}$:

$$\frac{F_{\rm lim}}{I_{\rm sky}} = (\mathrm{S/N}) \times \mathrm{SPN} \times \left(\frac{A}{1\text{ arcsec}^2}\right)$$

Converting the flux ratio to magnitudes via Pogson's law ($m_{\rm lim} - \mu_{\rm sky} = -2.5\log_{10}(F_{\rm lim}/I_{\rm sky})$, where $\mu_{\rm sky}$ is the magnitude of $1\text{ arcsec}^2$ of sky):

$$m_{\rm lim} = \mu_{\rm sky} - 2.5\log_{10}\!\left[(\mathrm{S/N}) \times \mathrm{SPN} \times \left(\frac{A}{1\text{ arcsec}^2}\right)\right]$$

which is the required expression.

**b) Numerical value for $\mathrm{S/N} = 5$**
With $\mu_{\rm sky} = 21.5\text{ mag arcsec}^{-2}$, $\mathrm{S/N} = 5$, $\mathrm{SPN} = 0.005$, and $A = 1\text{ arcsec}^2$:

$$(\mathrm{S/N}) \times \mathrm{SPN} \times \frac{A}{1\text{ arcsec}^2} = 5 \times 0.005 \times 1 = 0.025$$

$$-2.5\log_{10}(0.025) = -2.5 \times (-1.60206) \approx +4.005\text{ mag}$$

$$m_{\rm lim} = 21.5 + 4.005 \approx 25.51\text{ mag}$$

**c) Dependence on exposure time and real-world caveats**
- In this idealized model, $t$ cancels completely, so **the limiting magnitude does not improve with longer exposure time**. It hits a systematic ceiling set solely by $\mu_{\rm sky}$, $\mathrm{SPN}$, and $A$.
- **Why this is not universal in real observations**:
  1. **Dithering, drift scanning, and stacking** place the target on different physical pixels across sub-exposures, causing uncorrelated pixel-to-pixel flat-field residuals to average down as $\sim 1/\sqrt{N_{\rm dither}}$ rather than staying coherent forever.
  2. **Improved flat-fielding** (twilight/night-sky superflats, illumination corrections) lowers the effective SPN below $0.5\%$ (down toward $\sim 0.1\%$ or better on small scales).
  3. **Local background estimation** (sky annulus or local 2D background model) removes large-scale flat-field gradients so only residuals on the aperture scale survive.
  4. **Smaller apertures** (better seeing, adaptive optics, or space telescopes like HST/JWST) shrink $A$, pushing $m_{\rm lim}$ fainter by $-2.5\log_{10}(A)$.
  5. **The floor is only reached at long $t$.** At short exposures the shot-noise and read-noise terms ($\propto t$ and $\propto t^0$ in variance) dominate over the SPN term ($\propto t^2$), and there $m_{\rm lim}$ does get fainter with time, as on slide 30 of [[2026_CCD_and_SNR]] where the curve flattens only above $\sim 10^4\text{ s}$.

Related zettels: [[Spatial pattern noise and its mitigation]], [[The CCD equation]], [[Pogson magnitudes and flux relation]].

---

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[2026_CCD_and_SNR]]
- [[The CCD equation]]
- [[CCD noise sources]]
- [[CCD readout chain]]
- [[Spatial pattern noise and its mitigation]]
- [[Aperture photometry]]
- [[Pogson magnitudes and flux relation]]
