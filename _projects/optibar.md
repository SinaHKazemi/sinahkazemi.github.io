---
layout: page
title: OPTiBAR
description: Optimized rebar detailing for concrete structures
img: assets/img/projects/optibar-gui.png
title_img: assets/img/projects/optibar-wordmark.svg
title_img_dark: assets/img/projects/optibar-wordmark-dark.svg
_styles: >
  .post-header .post-title { width: 5.18em; max-width: 100%; height: 0.95em; margin-bottom: 0.5rem; overflow: hidden; text-indent: -9999px;
  background: url("/assets/img/projects/optibar-wordmark.svg") no-repeat left center / contain; }
  html[data-theme=dark] .post-header .post-title { background-image: url("/assets/img/projects/optibar-wordmark-dark.svg"); }
importance: 2
summary: >-
  Desktop software that turns CSI SAFE design results into rebar detailing maps, using optimization to minimize the number of distinct bar
  lengths while keeping extra steel to a minimum.
github: https://github.com/OPTiBAR/OPTiBAR
docs: https://optibar.github.io/OPTiBAR/
---

OPTiBAR turns the design results of a concrete structure in **CSI SAFE** into a rebar detailing map. It places the typical, additional
and shear rebars, then reduces the number of different bar lengths with an optimization that keeps the extra steel as small as possible,
so the drawing stays practical to cut, place and check.

**Links:** [Code](https://github.com/OPTiBAR/OPTiBAR) · [Documentation](https://optibar.github.io/OPTiBAR/)

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/optibar-gui.png" title="OPTiBAR desktop app" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The OPTiBAR desktop app.
</div>

What it does:

- **Reads the SAFE model and design results** from the Access database that SAFE exports.
- **Computes the rebar detailing** of every design strip: theoretical lengths from the required steel, required lengths from the design
  code, and practical lengths rounded and reduced to the number of length types you allow.
- **Analyses scenarios**, comparing the rebar mass for a range of allowed length types to find a good trade-off.
- **Produces drawings and reports**: a DXF detailing map, a PDF sketch, and the results as Excel, CSV or JSON.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/optibar-dxf-plan.svg" title="DXF detailing map" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/optibar-analysis.svg" title="Scenario analysis" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: the generated DXF detailing map. Right: rebar mass for different numbers of allowed length types.
</div>
