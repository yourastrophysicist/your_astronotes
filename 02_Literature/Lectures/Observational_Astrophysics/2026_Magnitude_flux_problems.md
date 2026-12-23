---
layout: "default"
title: "2026_Magnitude_flux_problems"
course: "Observational Astrophysics"
source: "C:\\Users\\user\\Documents\\Projects\\1st_Semester\\OBSERVATIONAL ASTROPHYSICS\\2026-27\\Magnitude_Flux_Applications_Students.pdf"
---
# Magnitudes and Their Astrophysical Consequences: Classroom Questions (2026/27)


Direct PDF: Magnitude_Flux_Applications_Students.pdf | Deck 3 slides 36 to 40

*Note: my solutions, no official key. All numerical values computed in Python.*

Companion notes: [[Pogson magnitudes and flux relation]], [[Magnitudes and photometric systems]], [[Distance modulus]], [[The CCD equation]] | Index: [[Observational_Astrophysics_MOC]]

---

## Question 1: One magnitude deeper: how much fainter?


**Statement.** A survey detects sources down to an apparent magnitude of $m_{\rm lim} = 25$. A new survey, in the same photometric band and at the same detection SNR, reaches $m_{\rm lim} = 26$.
a) What is the ratio of the two limiting fluxes, $F_{ {\rm lim},26}/F_{ {\rm lim},25}$?
b) How many times fainter are the faintest detectable sources in the deeper survey?
c) Does a gain of one magnitude correspond to a $10\%$, $50\%$, or $100\%$ decrease in limiting flux? Explain why none of these guesses is exact.

### Solution


**a) Flux ratio**
By Pogson's law, $m_1 - m_2 = -2.5\log_{10}(F_1/F_2)$, so:

$$\frac{F_{ {\rm lim},26}}{F_{ {\rm lim},25}} = 10^{-0.4(26 - 25)} = 10^{-0.4} \approx 0.3981$$

**b) Factor fainter**

$$\frac{F_{ {\rm lim},25}}{F_{ {\rm lim},26}} = 10^{+0.4} \approx 2.512$$

The faintest detectable sources in the $m_{\rm lim} = 26$ survey are **$2.512$ times fainter** than in the $m_{\rm lim} = 25$ survey.

**c) Percentage decrease in limiting flux**

$$\frac{F_{ {\rm lim},25} - F_{ {\rm lim},26}}{F_{ {\rm lim},25}} = 1 - 10^{-0.4} \approx 1 - 0.3981 = 0.6019 = 60.19\%$$

None of $10\%$, $50\%$, or $100\%$ is exact:
- A $10\%$ decrease would be $\Delta m \approx 0.11\text{ mag}$ (small-variation regime).
- A $50\%$ decrease (factor $2$ fainter) is $\Delta m = 2.5\log_{10}(2) \approx 0.75\text{ mag}$, not $1\text{ mag}$.
- A $100\%$ decrease would mean zero flux ($m \to +\infty$).
Because the magnitude scale is logarithmic with base $100^{1/5} = 10^{0.4} \approx 2.512$, each $+1\text{ mag}$ step multiplies the flux by $0.3981$, reducing it by $60.19\%$.

Related zettels: [[Pogson magnitudes and flux relation]], [[Magnitudes and photometric systems]].

---

## Question 2: One magnitude deeper: how much farther?


**Statement.** Consider sources with identical luminosity $L$. Assume Euclidean geometry, no cosmological evolution, and no extinction or K-correction differences. Use the flux limits from Question 1.
a) By what factor does the maximum observable distance increase?
b) By what factor does the accessible volume increase, assuming complete sky coverage and $V \propto D^3$?
c) Why should the volume result not be extrapolated directly to surveys of high-redshift galaxies?

### Solution


**a) Maximum distance factor**
In Euclidean space, $F = L/(4\pi D^2)$, so for fixed $L$, $D_{\max} \propto F_{\rm lim}^{-1/2}$:

$$\frac{D_{ {\max},26}}{D_{ {\max},25}} = \left(\frac{F_{ {\rm lim},25}}{F_{ {\rm lim},26}}\right)^{1/2} = \left(10^{0.4}\right)^{1/2} = 10^{0.2} \approx 1.585$$

Going $1\text{ mag}$ deeper increases the maximum distance by **$58.5\%$** (factor $1.585$).

**b) Accessible volume factor**
For $V = \frac{4}{3}\pi D_{\max}^3 \propto D_{\max}^3$:

$$\frac{V_{26}}{V_{25}} = \left(\frac{D_{ {\max},26}}{D_{ {\max},25}}\right)^3 = \left(10^{0.2}\right)^3 = 10^{0.6} \approx 3.981$$

Going $1\text{ mag}$ deeper increases the Euclidean survey volume by nearly a factor of **4** ($3.981\times$).

**c) Why this fails for high-redshift galaxy surveys**
1. **Non-Euclidean cosmological geometry**: luminosity distance $d_L(z) = (1+z)\,d_M(z)$ grows faster than comoving distance $d_M(z)$ because of $(1+z)$ photon energy loss and $(1+z)$ arrival-rate time dilation; meanwhile comoving volume $dV_c/dz$ does not scale as $d_L^3$.
2. **K-corrections**: fixed observed filters sample bluer rest-frame wavelengths at higher $z$, shifting flux in or out of the bandpass (e.g. across the $4000\text{ Å}$ or Lyman break).
3. **Luminosity and number-density evolution**: galaxies are not a static constant-$L$ population across cosmic time (star formation rate density, stellar mass function, and dust attenuation all evolve with $z$).
4. **Surface brightness dimming**: extended sources suffer cosmological $(1+z)^{-4}$ bolometric surface brightness dimming, altering completeness.

Related zettels: [[Distance modulus]], [[Pogson magnitudes and flux relation]], [[K-correction]].

---

## Question 3: From photometric uncertainty to stellar mass


**Statement.** A galaxy is at a known distance and has a fixed, known stellar mass-to-light ratio $\Upsilon = M_\star/L$ in the band being measured. Its apparent magnitude has an uncertainty $\sigma_m = 0.10\text{ mag}$.
a) Derive the dependence of stellar mass on apparent magnitude.
b) Estimate the fractional stellar-mass uncertainty $\sigma_{M_\star}/M_\star$.
c) Express the uncertainty in $\log_{10} M_\star$ in dex.
d) If the quoted $\pm 0.10\text{ mag}$ interval is transformed exactly rather than by linear error propagation, is the corresponding mass interval symmetric? Calculate its upper and lower percentages.
e) In real SED-fitting analyses, why might the total mass uncertainty be considerably larger?

### Solution


**a) Dependence of $M_\star$ on $m$**
At fixed known distance $D$ and fixed $\Upsilon = M_\star/L$, the luminosity is $L = 4\pi D^2 F$, and from Pogson's law $F = F_0\,10^{-0.4 m}$. Therefore:

$$M_\star = \Upsilon\,L = 4\pi D^2 \Upsilon F_0\,10^{-0.4 m} \propto 10^{-0.4 m}$$

In logarithmic form:

$$\log_{10} M_\star = -0.4\,m + \text{const}$$

**b) Linear fractional uncertainty $\sigma_{M_\star}/M_\star$**
Differentiating $\ln M_\star = -0.4\ln(10)\,m + \text{const}$:

$$\frac{dM_\star}{M_\star} = -0.4\ln(10)\,dm \approx -0.9210\,dm$$

For $\sigma_m = 0.10\text{ mag}$:

$$\frac{\sigma_{M_\star}}{M_\star} = 0.4\ln(10)\,\sigma_m \approx 0.921034 \times 0.10 \approx 0.0921 = 9.21\%$$

**c) Uncertainty in $\log_{10} M_\star$ (in dex)**
From $\log_{10} M_\star = -0.4\,m + \text{const}$ (which is exact and linear in $m$):

$$\sigma(\log_{10} M_\star) = 0.4\,\sigma_m = 0.4 \times 0.10 = 0.040\text{ dex}$$

**d) Exact transformation of $m \pm 0.10\text{ mag}$**
Because $M_\star(m) \propto 10^{-0.4 m}$ is exponential (convex), a symmetric interval in $m$ maps to an **asymmetric** interval in $M_\star$:
- Brighter bound ($m - 0.10\text{ mag}$, higher mass):

  $$\frac{M_{\star,\text{upper}}}{M_\star} = 10^{+0.4(0.10)} = 10^{+0.04} \approx 1.0965 \implies +9.65\%$$

- Fainter bound ($m + 0.10\text{ mag}$, lower mass):

  $$\frac{M_{\star,\text{lower}}}{M_\star} = 10^{-0.4(0.10)} = 10^{-0.04} \approx 0.9120 \implies -8.80\%$$

The upper percentage ($+9.65\%$) is larger than the lower percentage ($-8.80\%$), bracketing the linear estimate ($9.21\%$).

**e) Why real SED-fitting mass uncertainties are much larger**
In practice, $\Upsilon$ is not known a priori; it is inferred from multi-band photometry with strong systematic uncertainties:
1. **Star formation history (SFH) and age-dust-metallicity degeneracies**: different SFH parameterizations (e.g. bursty vs smooth) and age/metallicity/dust trade-offs change $\Upsilon$ by $0.1$ to $0.3\text{ dex}$.
2. **Initial Mass Function (IMF) choice**: switching between Salpeter and Chabrier/Kroupa shifts $M_\star$ systematically by $\sim 0.24\text{ dex}$.
3. **Stellar population synthesis (SPS) model and nebular emission uncertainties**: treatment of TP-AGB stars, binary evolution, and strong emission lines contaminating broadband fluxes.
4. **Photometric redshift and distance uncertainties**: if $z$ is photometric rather than spectroscopic, $d_L(z)$ and rest-frame bandpass mapping add further error.

Related zettels: [[Pogson magnitudes and flux relation]], [[SED fitting basics]], [[Initial mass function]], [[Age-metallicity degeneracy]].

---

## Question 4: From magnitude to luminosity distance


**Statement.** A standard candle has a known absolute magnitude $M$. Its extinction-corrected apparent magnitude has an uncertainty $\sigma_m = 0.10\text{ mag}$. Assume $M$ and all other corrections are known exactly.
a) Write $D_L$ as a function of the distance modulus $m - M$.
b) Derive the first-order relation between fractional distance error and magnitude error.
c) What percentage uncertainty on $D_L$ corresponds to $0.10\text{ mag}$?
d) Transform the interval $m \pm 0.10\text{ mag}$ exactly. Are the resulting positive and negative distance errors identical?

### Solution


**a) $D_L$ as a function of $m - M$**
From the distance modulus definition $m - M = 5\log_{10}(D_L / 10\text{ pc})$:

$$D_L = 10\text{ pc} \times 10^{0.2(m - M)} = 10^{0.2(m - M) + 1}\text{ pc}$$

(Or in Mpc: $D_L = 10^{0.2(m - M) - 5}\text{ Mpc}$.)

**b) First-order fractional distance error**
Taking the natural logarithm, $\ln D_L = 0.2\ln(10)\,(m - M) + \text{const}$. Differentiating at fixed $M$:

$$\frac{dD_L}{D_L} = 0.2\ln(10)\,dm \approx 0.4605\,dm$$

Thus to first order:

$$\frac{\sigma_{D_L}}{D_L} = \frac{\ln 10}{5}\,\sigma_m \approx 0.4605\,\sigma_m$$

(Half the coefficient of flux/mass, because $F \propto D_L^{-2}$.)

**c) Percentage uncertainty for $\sigma_m = 0.10\text{ mag}$**

$$\frac{\sigma_{D_L}}{D_L} = 0.460517 \times 0.10 \approx 0.04605 = 4.61\%$$

**d) Exact transformation of $m \pm 0.10\text{ mag}$**
Because $D_L \propto 10^{+0.2 m}$ is exponential, the positive and negative errors are **not identical**:
- Upper distance bound ($m + 0.10\text{ mag}$, fainter implies farther):

  $$\frac{D_{L,\text{upper}}}{D_L} = 10^{+0.2(0.10)} = 10^{+0.02} \approx 1.0471 \implies +4.71\%$$

- Lower distance bound ($m - 0.10\text{ mag}$, brighter implies closer):

  $$\frac{D_{L,\text{lower}}}{D_L} = 10^{-0.2(0.10)} = 10^{-0.02} \approx 0.9550 \implies -4.50\%$$

The positive error ($+4.71\%$) exceeds the negative error ($-4.50\%$), bracketing the linear approximation ($4.61\%$).

Related zettels: [[Distance modulus]], [[Pogson magnitudes and flux relation]].

---

## Question 5: The observing-time cost of one magnitude


**Statement.** A telescope reaches $m_{\rm lim} = 25$ at a fixed signal-to-noise threshold in $1\text{ hour}$. Assume identical observing conditions, throughput, and sky brightness in the same band, and that the observations are **sky-background limited**.
a) How does SNR scale with source flux $F$ and exposure time $t$?
b) How many times longer must the exposure be to reach $m_{\rm lim} = 26$ at the same SNR?
c) How many hours would be needed in this idealized case?
d) Would the answer be the same if the source's own photon noise, rather than the sky background, dominated? Explain.

### Solution


**a) Sky-background-limited SNR scaling**
In the sky-limited regime ($N_{\rm pix} S_{\rm sky} t \gg N_\ast$, dark, $\mathrm{RON}^2$), the signal is $S \propto F\,t$ while the noise is $N \approx \sqrt{N_{\rm pix} S_{\rm sky} t} \propto \sqrt{t}$ (independent of $F$). Therefore:

$$\mathrm{SNR} \propto \frac{F\,t}{\sqrt{t}} = F\sqrt{t}$$

**b) Exposure-time factor for $+1\text{ mag}$**
At fixed $\mathrm{SNR}$, $F\sqrt{t} = \text{const} \implies t \propto F^{-2}$:

$$\frac{t_{26}}{t_{25}} = \left(\frac{F_{25}}{F_{26}}\right)^2 = \left(10^{0.4}\right)^2 = 10^{0.8} \approx 6.310$$

Going $1\text{ mag}$ deeper in the sky-limited regime requires **$6.31$ times** the exposure time.

**c) Required hours**
Starting from $t_{25} = 1\text{ hour}$:

$$t_{26} = 6.310 \times 1\text{ hour} \approx 6.31\text{ hours}$$

**d) Source-photon-noise-limited regime**
**No**, the answer is smaller. When the source's own photon noise dominates ($N_\ast \gg N_{\rm pix} S_{\rm sky} t$):

$$\mathrm{SNR} \approx \sqrt{N_*} \propto \sqrt{F\,t}$$

At fixed $\mathrm{SNR}$, $F\,t = \text{const} \implies t \propto F^{-1}$:

$$\frac{t_{26}}{t_{25}} = \frac{F_{25}}{F_{26}} = 10^{0.4} \approx 2.512 \implies t_{26} \approx 2.51\text{ hours}$$

In the source-limited regime you only need to collect the same number of source photons ($2.51\times$ longer), whereas in the sky-limited regime you must also beat down the sky shot noise that keeps accumulating during the longer exposure ($2.51^2 = 6.31\times$ longer).

Related zettels: [[The CCD equation]], [[Pogson magnitudes and flux relation]], [[CCD noise sources]].

---

## Linked References


- [[Observational_Astrophysics_MOC]]
- [[2026_CCD_and_SNR]]
- [[Pogson magnitudes and flux relation]]
- [[Magnitudes and photometric systems]]
- [[Distance modulus]]
- [[The CCD equation]]
- [[SED fitting basics]]
- [[K-correction]]
