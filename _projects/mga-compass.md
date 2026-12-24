---
layout: page
title: MGA Compass
description: Exploring near-optimal designs of energy systems in real time
img: assets/img/projects/mga-compass.png
title_icon: assets/img/projects/mga-compass-logo.svg
title_icon_dark: assets/img/projects/mga-compass-logo-dark.svg
_styles: >
  .post-header .post-title { display: flex; align-items: center; gap: 0.5em; font-weight: 700; color: #000; }
  .post-header .post-title::before { content: ""; flex: none; width: 1.75em; height: 1.2em;
  background: url("/assets/img/projects/mga-compass-logo.svg") no-repeat center / contain; }
  html[data-theme=dark] .post-header .post-title { color: var(--global-text-color); }
  html[data-theme=dark] .post-header .post-title::before { background-image: url("/assets/img/projects/mga-compass-logo-dark.svg"); }
importance: 1
summary: >-
  An interactive platform to explore the near-optimal solutions of energy system models in real time, together with MGA Surveyor, a PyPSA
  implementation of the G-ORACLE method that maps the near-optimal space with a guaranteed tolerance.
github: https://github.com/EINS-TUDa/MGA-Compass
demo: https://enormous-raphaela-eins-tu-darmstadt-215a3282.koyeb.app/
docs: https://eins-tuda.github.io/MGA-Compass/
paper: https://doi.org/10.1109/EEM68581.2026.11589682
related_publications: true
---

Near-optimal solutions of an energy system model cost only a few percent more than the optimum, but they can be preferable for political
feasibility, social acceptance or environmental impact. MGA Compass makes this space of alternatives tangible: decision makers can move
through it interactively and see the trade-offs in real time.

**Links:** [Code](https://github.com/EINS-TUDa/MGA-Compass) ·
[Live demo](https://enormous-raphaela-eins-tu-darmstadt-215a3282.koyeb.app/) ·
[Documentation](https://eins-tuda.github.io/MGA-Compass/)

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/mga-compass.png" title="MGA Compass" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The MGA Compass platform, here exploring PyPSA-Eur solutions within 5% of the optimal cost.
</div>

The project has two parts:

- **MGA Compass** is an interactive platform to explore the near-optimal solutions of an energy system model in real time. The live demo
  shows the solutions of [PyPSA-Eur](https://github.com/PyPSA/pypsa-eur) within 5% of the optimal cost: electricity only, one node per
  country (34 nodes), one year at 3-hourly resolution.
- **MGA Surveyor** implements the G-ORACLE method for [PyPSA](https://pypsa.org). It computes the near-optimal space of a PyPSA model
  with a guaranteed bound on how much of it is still unexplored.

<div class="row justify-content-sm-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/g-oracle.svg" title="One G-ORACLE iteration" class="img-fluid rounded" %}
    </div>
</div>
<div class="caption">
    One G-ORACLE iteration: the inner (green) and outer (blue) approximations of the near-optimal space are refined until they are within
    the tolerance.
</div>

The methods behind the project are described in {% cite hajikazemi2026compass hajikazemi2026goracle %}.
