---
layout: project
title: Wind Turbine Blade Design
description: Designing, modeling and wind tunnel testing a three-blade small wind turbine rotor
technologies: [Blade Element Theory, MATLAB, CAD, Wind Tunnel Testing, LabVIEW]
image: /assets/images/blade-design/blade.png
---

<style> .essay-hero { background: #eef1f4; color: #1f2933; border-left: 6px solid #3a6ea5; padding: 3rem 2rem 2.2rem; margin-bottom: 2.5rem; } .essay-kind { font-family: 'Merriweather', serif; font-style: italic; color: #3a6ea5; margin: 0 0 0.9rem; font-size: 1rem; } .essay-hero h1 { font-family: 'Merriweather', serif; font-size: 2.4rem; line-height: 1.2; margin: 0 0 1rem; color: #1f2933; } .essay-dek { margin: 0; line-height: 1.7; max-width: 58ch; color: #4b5563; font-size: 1.05rem; } .essay-meta { margin: 1.4rem 0 0; font-size: 0.9rem; color: #6b7280; } .essay { max-width: 66ch; margin: 0 auto; font-family: 'Merriweather', Georgia, 'Times New Roman', serif; color: #1f2933; } .essay p { line-height: 1.9; margin: 0 0 1.3rem; font-size: 1.02rem; } .essay h2 { font-family: 'Merriweather', serif; font-size: 1.3rem; color: #1f2933; margin: 3rem 0 1.1rem; padding-left: 0.8rem; border-left: 3px solid #3a6ea5; line-height: 1.3; } .essay figure { margin: 2rem 0; } .essay figure img { display: block; width: 100%; height: auto; border: 1px solid #dde3ea; } .essay figcaption { margin-top: 0.6rem; font-size: 0.88rem; line-height: 1.6; color: #6b7280; } .essay math[display="block"] { margin: 0 0 1.3rem; font-size: 1.1rem; overflow-x: auto; } .todo { background: #fff6d6; border: 1px dashed #b58900; padding: 0.1rem 0.35rem; } .photo-slot { border: 2px dashed #b58900; background: #fff6d6; padding: 3rem 1.5rem; text-align: center; } @media (max-width: 600px) { .essay-hero h1 { font-size: 1.8rem; } .essay p { font-size: 1rem; } } </style>

<a class="back-arrow" href="{{ "/projects/" | relative_url }}">← Back to Projects</a>

<div class="essay-hero">
<p class="essay-kind">A mechanical design and testing project</p>
<h1>Small Wind Turbine Blade Design</h1>
<p class="essay-dek">We designed a three-blade rotor, predicted its performance in MATLAB, and tested it in a wind tunnel. It held up structurally but made about a quarter of the predicted power, and the gap showed what to change next.</p>
<p class="essay-meta">MAE 4272, Cornell University, Fall 2026 · Team of four: Allison Newman, Deepti Kousik, Theresa Franklin, Montserrat McCoy</p>
</div>

<article class="essay">

<h2>Project overview</h2>
<p>Our task was to design a small wind turbine blade that draws as much power as possible from the airflow in a wind tunnel without exceeding what the test hardware could handle. The limits were 2&nbsp;W of power and 3.5&nbsp;N·cm of torque at the brake, a maximum speed of 2000&nbsp;RPM, a 6&nbsp;inch blade (7&nbsp;inch rotor radius including the hub), and 2&nbsp;inches of depth along the rotor axis.</p>

<h2>Design process</h2>
<p>We chose a NACA 4412 airfoil, a cambered shape that had outperformed a symmetric one in an earlier lab, and set a design wind speed of 5.3&nbsp;m/s. The key target was the tip-speed ratio, the blade tip speed divided by the wind speed:</p>
<math display="block"><mrow><mi>λ</mi><mo>=</mo><mfrac><mrow><mi>Ω</mi><mi>R</mi></mrow><msub><mi>U</mi><mi>∞</mi></msub></mfrac><mo>=</mo><mn>5</mn></mrow></math>
<p>Here <math><mi>Ω</mi></math> is rotor speed, <math><mi>R</mi></math> is rotor radius and <math><msub><mi>U</mi><mi>∞</mi></msub></math> is wind speed. Using a MATLAB model based on blade element theory, we tapered the blade from a wide, stronger root to a narrow tip and twisted it so every section met the airflow at the same angle. The main tradeoff was that angle. The most efficient value, about 5°, pushed predicted power past the 2&nbsp;W limit, so we reduced it to 2°, giving a prediction of 1.95&nbsp;W at 1423&nbsp;RPM.</p>

<figure>
<img src="{{ "/assets/images/blade-design/blade-cad.png" | relative_url }}" alt="Two CAD views of the tapered, twisted blade attached to its hub">
<figcaption>Final CAD model: 152.4&nbsp;mm (6&nbsp;in) blade, shown along its length (left) and end-on to show the twist (right).</figcaption>
</figure>

<h2>Testing and results</h2>
<p>We mounted the printed rotor in the wind tunnel on a shaft connected to a magnetic particle brake. At wind speeds of 3.5, 4.2 and 5.3&nbsp;m/s, we increased the braking load in steps and used LabVIEW to record wind speed, rotor speed and torque. From these we calculated shaft power, <math><mrow><mi>P</mi><mo>=</mo><mi>τ</mi><mi>ω</mi></mrow></math> (torque times angular speed), and compared it with the model. Peak measured power was <strong>0.53&nbsp;W at 1859&nbsp;RPM, 73% below the prediction</strong>. The rotor stalled before it could be loaded down to its design speed. It stayed within the brake limits with no structural failures, but it was hard to start and spun at up to 3114&nbsp;RPM unloaded, above the 2000&nbsp;RPM limit. Likely contributors include airfoil data that did not match the low-speed flow in the tunnel, and losses the model left out. In a second iteration we would use better low-speed airfoil data, increase the blade angle and width for more starting torque, and lower the design speed.</p>


<figure>
<img src="{{ "/assets/images/blade-design/blade-graph.png" | relative_url }}" alt="Plot of power against tip-speed ratio: measured points peak at 0.533 watts at a ratio of 6.4, far below the predicted 1.95 watts at a ratio of 5">
<figcaption>Measured power at 5.3&nbsp;m/s (blue, peak in gold) against the predicted design point (red).</figcaption>
</figure>

<h2>My contribution</h2>
<p><span class="todo">[I helped build our blade model in MATLAB and designed our expiremental procedure with Montse. I focused primarily on the analysis and discussion of the data and plotted the power curves gained from our data. I explored different ways we could mitigate the issues faced in lab in the future and kept notes on each of our testing sessions.]</span></p>

</article>