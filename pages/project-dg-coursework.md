---
layout: default
title: "Euler DG coursework"
permalink: /pages/project-dg-coursework
---
<p class="eyebrow">AEROSP 623 · Team coursework · Rebuilt December 2026</p>
<h1>Rebuilding a two-dimensional Euler DG solver</h1>
<p class="lead">From an archived course project to a runnable demonstration with numerical checks and fresh simulation results.</p>
<p><strong>My role:</strong> Contributed to the Finite Intelligence team's C++ CFD coursework. Rebuilt the archived DG solver with a fresh-start driver, repeatable tests, and diagnostics that reject invalid flow states.</p>
<p><strong>Takeaway:</strong> A flow image becomes more useful when its numerical assumptions and verification are reproducible. This rebuild connects a triangular DG discretization to explicit consistency tests.</p>
<h2>Flow around a three-element airfoil</h2>
<figure>
  <img src="{{ '/assets/dg/dg-airfoil-1.png' | relative_url }}" alt="Mach-number field and triangular mesh around the slat, main element, and flap in a subsonic Euler DG simulation" style="width:100%;height:auto" loading="lazy">
  <figcaption>Fresh solver output: freestream Mach 0.25, P1 DG on 2,054 triangles with curved geometry, after 3,000 local pseudo-time steps. This is a finite-iteration illustration, not a grid-converged aerodynamic prediction.</figcaption>
</figure>
<h2>What was checked</h2>
<ul>
  <li>Built the C++ solver from the archived source and bundled Eigen headers.</li>
  <li>Removed the driver's dependence on a saved restart solution.</li>
  <li>Tested uniform-flow preservation on 1,730 triangles at polynomial degrees 0, 1, 2, and 3; maximum state change remained below 10<sup>−13</sup> after 30 iterations.</li>
  <li>Added finite-value and sampled density/pressure checks; replaced archived sign reversals with explicit failures.</li>
  <li>Corrected the slip-wall pressure calculation and the boundary labels used for the uniform-flow test.</li>
</ul>
<p><strong>Methods:</strong> Compressible ideal-gas Euler, nodal DG, triangular meshes, curved geometry, Roe numerical fluxes, and SSPRK2 with local pseudo-time stepping.</p>
<p><strong>Provenance:</strong> Finite Intelligence, University of Michigan AEROSP 623 (2023). The archived team report names Baudouin Fonkwa Kamga, Erin Burrell, Max Paul Herzog, Sathvik Bhat, and William White. This page credits the team project and distinguishes the later rebuild work.</p>
<p><a href="{{ '/assets/dg/dg-verification.json' | relative_url }}">View uniform-flow verification results</a></p>
<p><a href="{{ '/pages/project-ale-dg' | relative_url }}">See the new independent ALE-DG project</a></p>
