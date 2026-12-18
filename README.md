# Cyanotype: a basemap printed in sunlight

**[Live demo](https://akhilavg1425.github.io/cyanotype/)** · [Full-screen map](https://akhilavg1425.github.io/cyanotype/map.html) · Geog 572 Lab 3, UW–Madison

![Zoom 6-11 design mockup](img/mock-z6-11-survey.jpg)

A custom Mapbox Studio basemap styled after cyanotype prints, with a scrolling explainer that walks through the design.

## The idea

A cyanotype records light. Paper coated with iron salts turns Prussian blue where the sun hits it, and anything laid on top stays white. Anna Atkins used the process in 1843 for the first book illustrated with photographs. I treat the basemap the same way: land is the exposed sheet, water is the darkest exposure, and mapped features print in white or pale blue. With one hue, all contrast has to come from value, line weight and texture.

## What's in the explainer

1. Inspiration board (Atkins prints, blueprint and fern studies)
2. Design notes on hue, halos, coastlines and texture
3. Zoom-level mockups (z0-5 specimen, z6-11 survey, z12+ plan)
4. The live slippy map at the end

## Tools

Mapbox Studio (style and textures), Mapbox GL JS v3, a small ScrollMap library for the scrolling story, HTML/CSS/JavaScript.

## Structure

```
index.html        scrolling design explainer
map.html          full-screen basemap
css/  js/  lib/   styles, explainer logic, ScrollMap
img/              inspiration board, textures and mockups
Lab3.jpg          Atkins fern print used in the inspiration board
```

## Run locally

Serve the folder with any static server, for example `python -m http.server`, then open `http://localhost:8000`. The map reads the style ID and a public Mapbox token from `js/config.js`.

## Credits

Design and code by Akhila Vattaluri Gangireddigari. Anna Atkins, *Photographs of British Algae: Cyanotype Impressions* (1843-53), The Metropolitan Museum of Art, public domain. Basemap data © Mapbox © OpenStreetMap contributors.
