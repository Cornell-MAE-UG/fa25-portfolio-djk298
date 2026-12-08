---
layout: project
title: "Brake for Impact! Modeling Rocket Apogee Control"
description: Airbrakes for rocket drag and apogee control
technologies: [MATLAB, Dynamic Modeling, Controls]
image: /assets/images/system-dynamics.png
---

<style>
  .proj-hero { background: #10243e; color: #fff; border-bottom: 8px solid #e4572e; padding: 3rem 2rem 2rem; margin-bottom: 2rem; }
  .proj-hero h1 { font-family: 'Merriweather', serif; font-size: 2.4rem; line-height: 1.2; margin: 0 0 0.8rem; color: #fff; }
  .proj-hero p { margin: 0; line-height: 1.7; max-width: 60ch; color: #dce6f2; }
  .section-label { font-family: 'Merriweather', serif; font-size: 1.25rem; color: #10243e; border-bottom: 2px solid #e4572e; padding-bottom: 0.3rem; margin: 2.5rem 0 1rem; }
  .highlight-box { background: #eaf1f8; color: #10243e; border-left: 5px solid #10243e; padding: 1.2rem 1.5rem; margin: 1rem 0; line-height: 2.2; text-align: center; overflow-x: auto; }
  .download-btn { display: inline-block; margin-top: 1.5rem; padding: 0.7rem 1.4rem; background: #b63a17; color: #fff; border-radius: 4px; font-weight: 600; text-decoration: none; }
  .download-btn:hover, .download-btn:focus { background: #10243e; color: #fff; }
  @media (max-width: 600px) { .proj-hero h1 { font-size: 1.8rem; } }
</style>

<a class="back-arrow" href="{{ "/projects/" | relative_url }}">← Back to Projects</a>

<div class="proj-hero">
  <h1>Brake for Impact!</h1>
  <p>An MAE 3260 group project with Bridget McAvoy on airbrakes that deploy four leaves to help a rocket hit a 10,000 ft target apogee. I worked on the physics model and Bridget worked on the controller.</p>
</div>

<h2 class="section-label">The system</h2>
<p>A Maxon motor drives a rack and pinion that extends the leaves perpendicular to the airflow. The central flight computer in the avionics bay sends the motor a position command. The brakes act only during coast, after motor burnout, and can only lower apogee.</p>

<h2 class="section-label">My work: physics-based model</h2>
<p>I treated the rocket as a point mass flying straight up:</p>
<div class="highlight-box">
  m(t) dv/dt = T(t) − m(t)g − F<sub>drag</sub><br>
  F<sub>drag</sub> = ½ρv² [C<sub>d,body</sub>A<sub>body</sub> + u(t) C<sub>d,brakes</sub>A<sub>brakes</sub>]
</div>
<p>Here u is the leaf extension, from 0 (closed) to 1 (fully open). The model assumes constant thrust over a 5 s burn, constant gravity and air density, no wind, and instant leaf motion. Sensor noise and controller delay are not included.</p>
<p>The model is designed to check:</p>
<ul>
  <li>whether 10,000 ft falls between the fully open and closed apogees</li>
  <li>the latest time full braking can start and still meet the target</li>
  <li>the actuator torque needed under the air load on the leaves</li>
</ul>

<h2 class="section-label">Controller (Bridget McAvoy)</h2>
<p>Bridget compared PID, lookup table, guess-and-check and altitude lookup table designs. She selected guess-and-check: each cycle, the controller picks an extension, predicts apogee, and adjusts until the prediction matches the target or the leaves reach a limit.</p>
<p>It needs little storage and no prior flight data, and it responds to the current flight. The tradeoffs are more in-flight computation and some risk of not converging.</p>

<a class="download-btn" href="{{ "/assets/airbrakes-report.pdf" | relative_url }}" target="_blank">Download full report (PDF)</a>