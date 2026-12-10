---
layout: project
title: Modeling a Torque Wrench
description: Utilizing Mechanics of Materials to analyze & design a torque wrench
technologies: [Materials]
image: /assets/images/materials/improved-deformation.png
---

<style> .proj-hero { background: #eef1f4; color: #1f2933; border-left: 6px solid #3a6ea5; padding: 3rem 2rem 2rem; margin-bottom: 2rem; } .proj-hero h1 { font-family: 'Merriweather', serif; font-size: 2.4rem; line-height: 1.2; margin: 0 0 0.8rem; color: #1f2933; } .proj-hero p { margin: 0; line-height: 1.7; max-width: 60ch; color: #4b5563; } .section-label { font-family: 'Merriweather', serif; font-size: 1.25rem; color: #1f2933; border-bottom: 1px solid #c9d1da; padding-bottom: 0.3rem; margin: 2.5rem 0 1rem; } .sub-label { font-size: 1.05rem; color: #3a6ea5; margin: 1.5rem 0 0.5rem; } .highlight-box { background: #f6f8fa; color: #1f2933; border: 1px solid #dde3ea; padding: 1.2rem 1.5rem; margin: 1rem 0; line-height: 2.2; text-align: center; overflow-x: auto; } .result-table { width: 100%; border-collapse: collapse; margin: 1rem 0; } .table-wrap { overflow-x: auto; } .result-table th, .result-table td { padding: 0.55rem 0.8rem; border-bottom: 1px solid #e3e8ee; text-align: left; } .result-table th { background: #f6f8fa; color: #1f2933; font-weight: 600; border-bottom: 2px solid #c9d1da; } .result-table td:not(:first-child), .result-table th:not(:first-child) { text-align: right; } .fig { margin: 1.2rem 0; text-align: center; } .fig img { max-width: 100%; border: 1px solid #e3e8ee; } .fig figcaption { font-size: 0.9rem; color: #6b7280; margin-top: 0.4rem; } .fig-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; } .download-btn { display: inline-block; margin-top: 1.5rem; padding: 0.7rem 1.4rem; background: #3a6ea5; color: #fff; border-radius: 4px; font-weight: 600; text-decoration: none; } .download-btn:hover, .download-btn:focus { background: #1f2933; color: #fff; } @media (max-width: 600px) { .proj-hero h1 { font-size: 1.8rem; } } </style>

<a class="back-arrow" href="{{ "/projects/" | relative_url }}">← Back to Projects</a>

<div class="proj-hero">
  <h1>Modeling a Torque Wrench</h1>
  <p>A mechanics of materials group project with Bridget McAvoy and Isaac Khan. We analyzed a baseline torque wrench by hand and with FEM, then redesigned it to be lighter and cheaper while staying safe under a 600 in·lbf torque.</p>
</div>

<h2 class="section-label">The baseline design</h2>
<p>The baseline wrench is a 16 in rectangular bar (b = 0.5 in, h = 0.45 in, E = 32×10⁶ psi). We modeled it as a cantilever fixed at the drive head, with the force needed to produce 600 in·lbf applied at the handle tip.</p>
<p>Assumptions: linear elastic material, Euler–Bernoulli beam bending, the head treated as a rigid fixed support, and a 0.04 in edge crack for the fracture check.</p>
<div class="highlight-box">
  P = T / L &nbsp;&nbsp; M<sub>max</sub> = PL &nbsp;&nbsp; I = bh³ / 12<br>
  σ<sub>max</sub> = Mc / I &nbsp;&nbsp; δ = PL³ / 3EI<br>
  K<sub>I</sub> = 1.12 σ<sub>max</sub> √(πa)
</div>

<div class="table-wrap">
<table class="result-table">
  <tr><th>Result</th><th>Hand calculation</th><th>FEM</th></tr>
  <tr><td>Tip load, P</td><td>37.5 lbf</td><td>37.5 lbf</td></tr>
  <tr><td>Maximum normal stress</td><td>35.6 ksi</td><td>130.8 ksi</td></tr>
  <tr><td>Load point deflection</td><td>0.421 in</td><td>0.466 in</td></tr>
  <tr><td>Weight / cost</td><td>1.04 lb / $6.24</td><td>–</td></tr>
</table>
</div>

<figure class="fig">
  <img src="{{ "/assets/images/materials/hand-calcs.png" | relative_url }}" alt="Hand calculations for the baseline torque wrench">
  <figcaption>Hand calculations for the baseline design</figcaption>
</figure>
<div class="fig-row">
  <figure class="fig">
    <img src="{{ "/assets/images/materials/og-def.png" | relative_url }}" alt="FEM total deformation of the baseline wrench">
    <figcaption>Baseline FEM deformation: 0.466 in at the tip</figcaption>
  </figure>
  <figure class="fig">
    <img src="{{ "/assets/images/materials/og-stress.png" | relative_url }}" alt="FEM normal stress of the baseline wrench">
    <figcaption>Baseline FEM normal stress, peaking at the head</figcaption>
  </figure>
</div>

<h2 class="section-label">Comparing hand calculations and FEM</h2>
<h3 class="sub-label">Stress</h3>
<p>The FEM peak stress is about 3.7 times the hand calculation. Beam theory gives the nominal bending stress, but it cannot see the sharp geometry change where the handle meets the drive head. That corner creates a stress concentration. Away from the head, the FEM agrees with beam theory: a probe on the beam reads 35.1 ksi, within 2% of the hand value of 35.6 ksi.</p>
<h3 class="sub-label">Deflection</h3>
<p>The FEM deflection is 11% higher than the hand calculation, which is close agreement. Deflection depends on bending along the whole length, so the local geometry at the head barely affects it. The small extra deflection comes from the FEM support not being perfectly rigid, plus shear and 3D effects that simple beam theory ignores.</p>

<h2 class="section-label">Improved design</h2>
<h3 class="sub-label">Material: aluminum 7075-T6</h3>
<p>7075-T6 is a heat-treated, zinc-strengthened aluminum alloy. It has one of the highest strength-to-weight ratios of common alloys, so it can carry the bending load in a light bar. Its lower stiffness also lets the wrench flex a visible amount, which suits a deflection-style torque wrench.</p>
<div class="table-wrap">
<table class="result-table">
  <tr><th>Property</th><th>Value</th></tr>
  <tr><td>Young’s modulus, E</td><td>10.5×10⁶ psi</td></tr>
  <tr><td>Yield strength, σ<sub>y</sub></td><td>71.8 ksi</td></tr>
  <tr><td>Fracture toughness, K<sub>IC</sub></td><td>24.3 ksi√in</td></tr>
  <tr><td>Fatigue strength (10⁵ cycles)</td><td>33.3 ksi</td></tr>
  <tr><td>Density</td><td>0.101 lb/in³</td></tr>
  <tr><td>Cost</td><td>$2.72/lb</td></tr>
</table>
</div>

<h3 class="sub-label">Geometry</h3>
<p>We lengthened the handle to 20 in, which lowers the tip force to 30 lbf for the same 600 in·lbf. The cross-section is 0.54 in × 0.55 in. We added fillets where the handle meets the drive head to reduce the stress concentration that dominated the baseline.</p>
<div class="fig-row">
  <figure class="fig">
    <img src="{{ "/assets/images/materials/cad-pics.png" | relative_url }}" alt="CAD model showing the 20 inch length and 0.54 by 0.55 inch cross-section">
    <figcaption>20 in handle length, 0.54 x 0.55 in cross section</figcaption>
  </figure>
</div>

<h3 class="sub-label">Hand calculation results</h3>
<p>I scripted the analysis in MATLAB using the same equations as the baseline, with safety factors X = strength / applied stress for each failure mode.</p>
<div class="table-wrap">
<table class="result-table">
  <tr><th>Check</th><th>Baseline</th><th>Improved</th></tr>
  <tr><td>Maximum bending stress</td><td>35.6 ksi</td><td>22.0 ksi</td></tr>
  <tr><td>Tip deflection</td><td>0.421 in</td><td>1.02 in</td></tr>
  <tr><td>Yield safety factor, X<sub>o</sub></td><td>10.4</td><td>3.26</td></tr>
  <tr><td>Fracture safety factor, X<sub>K</sub></td><td>1.06</td><td>2.78</td></tr>
  <tr><td>Fatigue safety factor, X<sub>S</sub></td><td>4.22</td><td>1.51</td></tr>
  <tr><td>Weight</td><td>1.04 lb</td><td>0.600 lb</td></tr>
  <tr><td>Cost</td><td>$6.24</td><td>$1.63</td></tr>
</table>
</div>
<p>Every safety factor is above 1, and fatigue is the controlling mode. The fracture safety factor more than doubled, fixing the baseline’s weakest point. The new wrench is about 42% lighter and costs about 74% less.</p>

<h3 class="sub-label">FEM setup and results</h3>
<p>We fixed the outer faces of the drive square (using zero displacement) and applied a 30 lbf (133.45 N) force perpendicular to the face at the handle tip.</p>
<div class="fig-row">
  <figure class="fig">
    <img src="{{ "/assets/images/materials/bcs.png" | relative_url }}" alt="Fixed displacement support on the drive square faces">
    <figcaption>Displacement support on the drive faces</figcaption>
  </figure>
  <figure class="fig">
    <img src="{{ "/assets/images/materials/force.png" | relative_url }}" alt="30 lbf force at the handle tip">
    <figcaption>30 lbf load at the tip</figcaption>
  </figure>
</div>
<p>The peak normal stress is 38.4 ksi in tension and 38.5 ksi in compression, both at the fillet beside the drive. That is less than a third of the baseline’s 130.8 ksi peak, so the fillets did their job. The tip deflection is 1.13 in, about 11% above the hand value of 1.02 in, the same agreement we saw in the baseline. It is within the project requirement.</p>
<div class="fig-row">
  <figure class="fig">
    <img src="{{ "/assets/images/materials/improved-stress.png" | relative_url }}" alt="FEM normal stress at the filleted head of the improved design">
    <figcaption>Normal stress peaks at the fillet</figcaption>
  </figure>
  <figure class="fig">
    <img src="{{ "/assets/images/materials/improved-max.png" | relative_url }}" alt="Close-up on max normal stress at the filleted head of the improved design">
    <figcaption>38.4 ksi peak stress</figcaption>
  </figure>
  <figure class="fig">
    <img src="{{ "/assets/images/materials/improved-deformation.png" | relative_url }}" alt="FEM total deformation of the improved design">
    <figcaption>1.13 in tip deflection</figcaption>
  </figure>
</div>

<h3 class="sub-label">Manufacturing and environment</h3>
<p>7075-T6 is fully recyclable and machines well, at around 250 sfm, faster than typical steels. It resists corrosion in fresh water, solvents and UV. It can suffer stress corrosion cracking in chloride or wet environments, but a torque wrench is only loaded briefly, which limits that risk.</p>

<h2 class="section-label">Reflection</h2>
<h3 class="sub-label">Factors for a real product</h3>
<p>When creating parts to sell for profit, I’d consider the affordability of the stock required to make the part, ease of access to the material, and ability to scale up for mass production. I would want the torque wrench to be made of a material that is relatively cheap at a large scale and easy to manufacture/machine so that most of the parts pass through quality checks on the first try and to consumers without defects or recalls. Additionally, I would want to choose a material that is easily recyclable or repurposable in the future to ensure that something can still be made in the future after the original design is changed or stops being used. Finally, I would want the torque wrench to have consumer appeal through an aesthetically pleasing appearance - this could be done by polishing the metal parts, adding gripping that increases the ergonomics of the torque wrench, or using different colors to market towards different audiences. 
</p>
<h3 class="sub-label">What I would need to learn</h3>
<p>I would need to understand who the primary consumer market is to understand how I should shape the aesthetics of the product - for example, what should the packaging look like?. Additionally, I would need to know the most common uses of the torque wrench to adjust its design for the comfort of the user and to potentially add new features for usability. What features make the torque wrench multipurpose for users? What lengths allow them to apply reasonable force, and what lengths could cause discomfort or pain? I would also need to understand the cost of the stock, the limitations of machining/manufacturing the torque wrench, comparison of costs of different materials, and comparison of different manufacturing processes with their pros and cons. 
</p>
<h3 class="sub-label">How I would learn it</h3>
<p>I would go to local hardware and general tooling stores to see what kinds of features current torque wrenches being sold have. I’d try to ask questions to the people around me to see if they use torque wrenches, and if so, in which applications they find it useful. This would give me a good background on what kind of torque wrenches commonly exist, how they’re marketed, and their general uses. I would then research different types of materials: I could use some of the resources we’ve explored in class for this, such as materials textbooks and Granta. I would use these to create a trade table of different types of materials, their density (to ensure the torque wrench stays lightweight), and their yield strength. I’d likely add additional material properties, but would try to stay within reason to not overcomplicate the trade study. I could also set up some sort of testing rig to use different types of torque wrenches on a joint, and document how easy or difficult they are to torque a joint. I could test their fatigue life through this and determine which lengths are feasible or unreasonable. Finally, I could talk to manufacturing engineers or other engineering students to see what kind of manufacturing processes may work for this product. 
</p>
<h3 class="sub-label">Lifelong learning</h3>
<p>Lifelong learning is essential for engineers as each new perspective aids in the design and creative thinking behind products. We live in a constantly changing world, and if I, as an engineer, cannot grow and adapt with our surroundings, then I cannot be a contributor to that growth. New technologies are being developed and integrated every day, and it is the responsibility of a good engineer to learn about them and understand their impact. I envision myself approaching continuous learning through hard work and an open mind. I think it is really important to continue to seek out new learning opportunities beyond a structured classroom setting. It is also essential to not form preconceptions about new ideas and technologies simply because they are new. By keeping an open mind, I will be able to learn a lot more and grow my perspective throughout my life. 
</p>