---
layout: page
title: Incuparent
description: Multidisciplinary Design Program × Sartorius — an incubator built around the Incucyte SX5.
img: assets/img/projects/incuparent.jpg
importance: 3
permalink: /projects/incuparent/
---

Incuparent is an incubator built around the Sartorius Incucyte SX5 live-cell imaging system, developed in the University of Michigan Multidisciplinary Design Program (MDP) with Sartorius. It keeps the cell tray inside the SX5 at **37 ± 0.5 °C** and **≥ 90% relative humidity**.

- **Temperature subsystem:** side boxes with heat pads and fans heat and circulate the air.
- **Humidity subsystem:** heated water trays add moisture.
- **Control:** a Raspberry Pi 5 runs PID temperature control through MOSFET-switched heaters, with SHT45 temperature and humidity sensors for feedback.

<div class="row mt-3">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/incuparent.jpg" title="Incuparent prototype" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/incuparent_system_diagram.png" title="Incuparent system diagram" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: the Incuparent prototype. Right: system diagram.
</div>

### My role (hardware team)

- Completed the basic design of the incubator cooling system.
- Designed a heating test setup with heater pads, thermocouples, AD8495 amplifiers, and Arduino data acquisition.
- Analyzed temperature rise across power inputs and documented repeatable test procedures to guide power budgeting and thermal design.
- Assisted with circuit assembly and fabrication of the final prototype.
