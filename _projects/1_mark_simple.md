---
layout: page
title: Mark Simple
description: A small biped robot — CAD design, physical prototype, and a learned walking policy in simulation.
img: assets/img/projects/mark_simple_cad.jpg
importance: 1
permalink: /projects/mark-simple/
---

Mark Simple is a personal biped robot project. I designed the full mechanical assembly in CAD, trained a walking policy for it in simulation, and built a physical prototype that now walks on hardware.

<div class="row mt-3">
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include video.liquid path="assets/video/mark_simple_walk.mp4" class="img-fluid rounded z-depth-1" autoplay=false muted=false loop=true controls=true %}
  </div>
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/mark_simple_cad.jpg" title="Mark Simple full assembly" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: walking policy running in simulation. Right: full CAD assembly of Mark Simple.
</div>

<div class="row justify-content-sm-center mt-3">
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include video.liquid path="assets/video/mark_simple_real_walk.mp4" class="img-fluid rounded z-depth-1" autoplay=true muted=true loop=true controls=true %}
  </div>
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/mark_simple_build.jpg" title="Mark Simple physical prototype" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: walking test of the physical prototype (with a safety tether). Right: the physical Mark Simple prototype.
</div>
