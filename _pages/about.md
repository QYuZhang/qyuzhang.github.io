---
layout: about
title: About
permalink: /
subtitle: Mechanical Engineering student at the University of Michigan · <a href="https://sites.google.com/umich.edu/arcad-lab/">Agile Robot Control and Design (ARCaD) Lab</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular

selected_papers: false # publications are written out below so they can show multiple preview images
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news is placed manually in the page body below
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
---

<style>
  .qz-section-title { margin-top: 2.2rem; }
  .qz-item { margin: 1.2rem 0 2.2rem; }
  .qz-media { display: flex; gap: 10px; margin-bottom: 0.9rem; }
  .qz-media > img,
  .qz-media > video,
  .qz-media > .qz-soon {
    flex: 1 1 0;
    min-width: 0;
    height: 240px;
    object-fit: cover;
    border-radius: 6px;
    background: #fff;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.15);
  }
  .qz-media > .qz-wide { flex: 2 1 0; }
  .qz-media > .qz-contain { object-fit: contain; }
  .qz-media > .qz-photo-bg { background: #e6e0d6; }
  .qz-soon {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 1rem;
    border: 2px dashed var(--global-divider-color, #ccc);
    box-shadow: none !important;
    background: transparent !important;
    color: var(--global-text-color-light, #777);
    font-size: 0.95rem;
  }
  .qz-media > .qz-soon { border-color: var(--um-maize, #ffcb05); }
  .qz-soon strong { display: block; font-size: 1.1rem; color: var(--global-theme-color, #00274c); margin-bottom: 0.3rem; }
  .qz-title { font-weight: 600; font-size: 1.08rem; }
  .qz-title a { color: var(--global-text-color, #222); }
  .qz-title a:hover { color: var(--global-theme-color, #00274c); }
  .qz-authors, .qz-venue, .qz-desc { margin: 0.2rem 0; }
  .qz-venue { font-style: italic; }
  .qz-note { font-size: 0.92rem; color: var(--global-text-color-light, #777); margin: 0.2rem 0; }
  .qz-links { margin-top: 0.4rem; }
  .qz-links a {
    display: inline-block;
    font-size: 0.8rem;
    padding: 0.15rem 0.6rem;
    margin: 0.15rem 0.35rem 0.15rem 0;
    border: 1px solid var(--global-text-color, #222);
    border-radius: 4px;
    color: var(--global-text-color, #222);
  }
  .qz-links a:hover { border-color: var(--um-maize, #ffcb05); background: var(--um-link-hover-bg, rgba(255,203,5,0.35)); color: var(--global-text-color, #222); text-decoration: none; }
  @media (max-width: 576px) {
    .qz-media > img, .qz-media > video, .qz-media > .qz-soon { height: 130px; }
  }
</style>

I am an undergraduate student in Mechanical Engineering at the University of Michigan (B.S.E. expected 2027). I work as an undergraduate research assistant in the [ARCaD Lab](https://sites.google.com/umich.edu/arcad-lab/) with Prof. Yanran Ding, where I design the legs and a 2-DOF four-bar ankle mechanism for the Arcadian V2 adult-size humanoid. I am also the technical lead of WolverBotKickers, a student team building a humanoid robot for RoboCup, and an Instructional Aide for ME 440 (Intermediate Dynamics and Vibrations).

Before Michigan, I studied mathematics and physics at NYU Tandon, where I worked on biped motor control with Project STEP and powertrain design with NYU Formula SAE. I am most interested in legged robot hardware — mechanism design, fabrication, and bringing learned locomotion controllers onto physical robots.

<h2 class="qz-section-title">news</h2>
{% include news.liquid limit=true %}

<h2 class="qz-section-title"><a href="{{ '/publications/' | relative_url }}" style="color: inherit">publications</a></h2>

<div class="qz-item">
  <div class="qz-media">
    <img class="qz-contain" src="{{ '/assets/img/publication_preview/arcadian_robot.png' | relative_url }}" alt="Arcadian humanoid robot" loading="lazy" data-zoomable>
    <img src="{{ '/assets/img/publication_preview/arcadian_locomotion.gif' | relative_url }}" alt="Arcadian locomotion" loading="lazy">
    <img src="{{ '/assets/img/publication_preview/arcadian_box.gif' | relative_url }}" alt="Arcadian carrying a box" loading="lazy">
  </div>
  <div class="qz-title"><a href="https://arcadian-humanoid.github.io/">Arcadian: Open-Source Humanoid Ecosystem for Accessible and Customizable Research and Education</a></div>
  <p class="qz-authors">Zelin Shen, Gabriel Ramos Salinas, <strong><em>Qiyu Zhang</em></strong>, Yue Qin, Chen Qian, Yanran Ding</p>
  <p class="qz-venue">Under review at <a href="https://www.ieee-ras.org/conferences-workshops/fully-sponsored/icra">IEEE International Conference on Robotics and Automation (ICRA)</a>, 2027</p>
  <p class="qz-note">Ongoing: V2 with new features is in progress.</p>
  <div class="qz-links">
    <a href="https://arxiv.org/pdf/2611.29868">Paper</a>
    <a href="http://arxiv.org/abs/2611.29868">arXiv</a>
    <a href="https://arcadian-humanoid.github.io/">Website</a>
    <a href="https://youtu.be/zyMP3eyXLSI">Video</a>
    <a href="https://anonymous-humanoid.gitbook.io/docs">Documentation</a>
  </div>
</div>

<h2 class="qz-section-title"><a href="{{ '/projects/' | relative_url }}" style="color: inherit">selected projects</a></h2>

<div class="qz-item">
  <div class="qz-media">
    <img class="qz-contain" src="{{ '/assets/img/projects/arcadian_v2_leg_cad.jpg' | relative_url }}" alt="Arcadian V2 leg CAD" loading="lazy" data-zoomable>
    <video src="{{ '/assets/video/arcadian_v2_swing_side.mp4' | relative_url }}" poster="{{ '/assets/img/projects/arcadian_v2_swing_side_poster.jpg' | relative_url }}" autoplay muted loop playsinline></video>
    <video src="{{ '/assets/video/arcadian_v2_ankle_rom.mp4' | relative_url }}" poster="{{ '/assets/img/projects/arcadian_v2_ankle_rom_poster.jpg' | relative_url }}" autoplay muted loop playsinline style="object-position: center 65%;"></video>
  </div>
  <div class="qz-title"><a href="{{ '/projects/arcadian-v2/' | relative_url }}">Arcadian V2: Humanoid Leg &amp; Parallel Ankle (ARCaD Lab)</a></div>
  <p class="qz-desc">Leg and 2-DOF parallel ankle design for Arcadian V2, the next version of our open-source adult-size humanoid. Two shank motors drive ankle pitch and roll through rod-end links; first hardware tests shown.</p>
  <div class="qz-links"><a href="{{ '/projects/arcadian-v2/' | relative_url }}">Project Page</a></div>
</div>

<div class="qz-item">
  <div class="qz-media">
    <video src="{{ '/assets/video/mark_simple_walk.mp4' | relative_url }}" poster="{{ '/assets/img/projects/mark_simple_walk_poster.jpg' | relative_url }}" autoplay muted loop playsinline></video>
    <img class="qz-contain" src="{{ '/assets/img/projects/mark_simple_cad.jpg' | relative_url }}" alt="Mark Simple full CAD assembly" loading="lazy" data-zoomable>
    <video src="{{ '/assets/video/mark_simple_real_walk.mp4' | relative_url }}" poster="{{ '/assets/img/projects/mark_simple_real_walk_poster.jpg' | relative_url }}" autoplay muted loop playsinline style="object-position: center 68%;"></video>
  </div>
  <div class="qz-title"><a href="{{ '/projects/mark-simple/' | relative_url }}">Mark Simple: A Small Biped Robot</a></div>
  <p class="qz-desc">A personal biped robot project: full mechanical design in CAD, a learned walking policy tested in simulation, and a physical prototype now walking on hardware.</p>
  <div class="qz-links"><a href="{{ '/projects/mark-simple/' | relative_url }}">Project Page</a></div>
</div>

<div class="qz-item">
  <div class="qz-media">
    <img class="qz-contain qz-photo-bg" src="{{ '/assets/img/projects/mark2_leg.jpg' | relative_url }}" alt="Mark 2 leg structure" loading="lazy" data-zoomable>
    <div class="qz-soon"><strong>Full robot coming soon</strong>This project is updated as the build progresses.</div>
  </div>
  <div class="qz-title"><a href="{{ '/projects/mark-2/' | relative_url }}">Mark 2: Next-Generation Biped (In Progress)</a></div>
  <p class="qz-desc">The leg structure of Mark 2: an aluminum-plate leg with a linkage-driven ankle. The full robot is coming soon, and I will keep this page updated as the build progresses.</p>
  <div class="qz-links"><a href="{{ '/projects/mark-2/' | relative_url }}">Project Page</a></div>
</div>

<div class="qz-item">
  <div class="qz-media">
    <img src="{{ '/assets/img/projects/incuparent.jpg' | relative_url }}" alt="Incuparent incubator prototype" loading="lazy" data-zoomable>
    <img class="qz-wide qz-contain" src="{{ '/assets/img/projects/incuparent_system_diagram.png' | relative_url }}" alt="Incuparent system diagram" loading="lazy" data-zoomable>
  </div>
  <div class="qz-title"><a href="{{ '/projects/incuparent/' | relative_url }}">Incuparent: An Incubator for the Sartorius Incucyte SX5</a></div>
  <p class="qz-desc">Multidisciplinary Design Program project with Sartorius: an incubator built around the Incucyte SX5 live-cell imaging system that holds the cell tray at 37 ± 0.5 °C and ≥ 90% RH. Hardware team.</p>
  <div class="qz-links"><a href="{{ '/projects/incuparent/' | relative_url }}">Project Page</a></div>
</div>
