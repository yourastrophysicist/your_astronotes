---
title: "Planet-metallicity correlation, strong for giants and weaker for massive companions and small planets"
type: zettel
created: 2026-10-20
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - demographics
  - metallicity
  - planet-formation
---

# Planet-metallicity correlation, strong for giants and weaker for massive companions and small planets

> *Stars richer in metals host giant planets more often. The trend fits core accretion, since more metals mean more solid grains in the disk. It becomes weaker for the most massive companions and for planets smaller than Neptune, so it is not one rule for all planets.*

---

## The relation
- Same density as for mass and period ([[Occurrence rate density in log mass and log period, power laws and the giant planet rise beyond the snow line]]), with an explicit dependence on the metallicity of the host star in place of mass or radius.
- Parameterised as an exponential law in metallicity. The best known form is for giants (Fischer and Valenti 2005, my addition from [[Exoplanet demographic distributions and survey completeness]]),

  $$f_{\rm giant} \propto 10^{\,2.0\,[\mathrm{Fe/H}]}$$

  so a star with twice the solar iron abundance ($[\mathrm{Fe/H}] = +0.3$) is about four times more likely to host a giant.
- **The form on the slide (2026-10-20).** $\Gamma_{P,z} = \partial^2 N/\partial\log P\,\partial\log z = C\,P^{\alpha} z^{\beta}$, with **$\beta = 3.4 \pm 0.9$ from Petigura et al. (2018)**. Reading $z$ as the metal content relative to the Sun, $z = 10^{[\mathrm{Fe/H}]}$ (my reading), this is $10^{3.4[\mathrm{Fe/H}]}$, steeper than Fischer and Valenti. Then $[\mathrm{Fe/H}] = +0.3$ gives a factor $10^{1.0} \approx 10$. The early surveys on the slide are Santos (2003) and Fischer and Valenti (2005).
- The metallicity of the star is taken as the metallicity of the disk the planets formed from.

## Why it is intuitive
- More metals, more dust grains and particles in the disk, more material to build cores. In core accretion a core must reach about 10 Earth masses before the gas runs out, so a richer disk makes giants more likely ([[Protoplanetary disk evolution and core accretion paradigm]]).

## Where it breaks
- **Massive companions.** Santos et al. (2017) found the link with metallicity much weaker or absent for companions **above 4 Jupiter masses** (slide 8), which suggests that they do not form through core accretion. Gravitational instability of the disk is the usual alternative (my addition).
- **Small planets.** The correlation is weaker for planets smaller than Neptune (Buchhave et al. 2012). **Exception.** For periods shorter than about 10 days even small planets prefer metal-rich stars (Mulders et al. 2016, Wilson et al. 2018, Petigura et al. 2018). The few hot Neptunes are strongly metal-rich, like giants ([[Hot Neptune desert, the missing close-in Neptunes and their link to hot Jupiters]]).
- **Hot Jupiters.** Their rate is **0.5 to 1 percent** for periods of 1 to 10 days (slide 8, heard as "0.25 to 1"), and they are even rarer below 1 day (Howard et al. 2012, Sanchis-Ojeda et al. 2014). Compare the TESS benchmark of 0.39 per 100 FGK stars ([[Exoplanet occurrence rates, more than one planet per star, and the unknown eta Earth]]).
- **Cold giants.** Wittenmyer et al. (2016) find **$6.2 \pm 2.8$ percent** for planets of 0.3 to 13 $M_J$ at 3 to 7 AU with $e < 0.3$ (slide 8).
- **Take home.** Divide the planets by mass, radius or period and the results change. That is expected and important, but the errors are large, so consolidate the numbers before interpreting them.

---

## Wikipedia definitions

- **Metallicity**. The abundance of elements heavier than helium in a star, often given as $[\mathrm{Fe/H}]$, the logarithm of the iron-to-hydrogen ratio relative to the Sun. ([Wikipedia](https://en.wikipedia.org/wiki/Metallicity))
- **Core accretion**. The model in which a solid core grows from planetesimals and then captures a gas envelope. ([Wikipedia](https://en.wikipedia.org/wiki/Nebular_hypothesis))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-20 Exoplanetary Astrophysics
- [[Brown dwarf desert between the deuterium and hydrogen burning limits]]
- [[51 Pegasi b and the Hot Jupiter Paradigm]]
- **Slides**. lecture_20_10_2026.pdf, slide 8. Checked 2026-10-27. The Fischer and Valenti law was not shown in class, only cited on the slide.

## Figures from the slides of 2026-10-20

![exo 2026-10-20 p08 metallicity](../../assets/images/exo_2026-10-20_p08_metallicity.png)
*The metallicity slide, with the density $\Gamma_{P,z}$ and the Petigura et al. 2018 exponent.*
