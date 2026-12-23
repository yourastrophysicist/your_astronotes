---
title: "Aladin Lite and HiPS, an embeddable sky viewer with survey overlays"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - computational
  - web
  - visualisation
  - archives
---

# Aladin Lite and HiPS, an embeddable sky viewer with survey overlays
> *Aladin Lite is the CDS sky viewer as a JavaScript widget. It draws any survey stored as HiPS tiles, and catalogues on top, so a web tool gets Gaia, WISE and 2MASS overlays without hosting a single image.*

---

## Pieces
- **Aladin** is the sky atlas of the Centre de Donnees astronomiques de Strasbourg (CDS). **Aladin Lite** is its browser version, the one the challenge text suggests for display.
- **HiPS** (Hierarchical Progressive Survey) is an IVOA standard for an all-sky image cut into HEALPix tiles at increasing resolution, like map tiles. The viewer loads only the tiles it shows. Survey IDs look like `CDS/P/2MASS/color`, `CDS/P/allWISE/color`, `CDS/P/DSS2/color`.
- Catalogues (Gaia DR3, AllWISE, SIMBAD) are drawn as markers from VizieR or a cone search.

## Embedding (v3, from memory, check the CDS docs before the event)
```html
<div id="aladin" style="width:600px;height:400px"></div>
<script src="https://aladin.cds.unistra.fr/AladinLite/api/v3/latest/aladin.js" charset="utf-8"></script>
<script>
  A.init.then(() => {
    const a = A.aladin('#aladin', {survey: 'CDS/P/allWISE/color', fov: 0.2,
                                   target: '08 55 10.83 -07 14 42.5'});
    a.addCatalog(A.catalogFromVizieR('I/355/gaiadr3', '08 55 10.83 -07 14 42.5', 0.05));
  });
</script>
```
The CDS documentation page `aladin.cds.unistra.fr/AladinLite/doc/` returned 404 on 10 Nov 2026, so look for the current URL.

## How it fits the challenge
- The challenge text asks for coordinates in the URL, overlays from Gaia or WISE, a choice of field of view and metadata such as flags. Aladin Lite gives the overlay and the zoom. The SPHEREx frames themselves come from IRSA cutouts, see [[Querying SPHEREx at IRSA, SIA2 collections, TAP tables and IBE cutouts with astroquery]].
- Draw the SPHEREx frame as a FITS or PNG image layer on top of a WISE HiPS, and blink the layer, as in [[Blink comparator, from Pluto in 1930 to Backyard Worlds, discovery by comparing images]].
- A Gaia DR3 marker for a high proper motion star sits at the 2016.0 epoch. Move it by $\mu\,\Delta t$ to the SPHEREx epoch, or it will look offset by a pixel or two from the real star, see [[The five SPHEREx test targets, proper motions of one to two and a half pixels and two variable stars]].

## The rest of the stack, from the challenge text
- **Astropy** for FITS, WCS and units, see [[Reading FITS header keywords, values and comments with astropy]].
- Coordinates in the URL, for example `?ra=133.795&dec=-7.245&fov=0.1&band=D6`, so that any page can link or embed one view.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[FITS file structure, header data units, the primary HDU and its keywords]]
- [[SPHEREx Level 2 spectral image, IMAGE, FLAGS, VARIANCE, ZODI, PSF and the WCS-WAVE table]]
- [[Ecliptic system]]
