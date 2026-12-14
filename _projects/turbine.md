---
layout: project
title: Wind Turbine Blade Design
description: Design, simulation, and wind-tunnel testing of 3D-printed turbine blades
technologies: [MATLAB, Ansys, CAD, 3D Printing, LabVIEW, Wind Tunnel Testing]
image: /assets/images/unnamed.jpg
---

This project involved the design, analysis, and wind-tunnel testing of **3D-printed blades for a small three-blade wind turbine**, completed as part of MAE 4272 (Fluids and Heat Transfer Laboratory). The goal was to capture as much energy as possible from a realistic, variable wind (a Weibull distribution averaging about 4.6 m/s) while the rotor turns at a single fixed speed. The design also had to meet real engineering limits: 6 in blades on a standard hub, a rotation rate below 2000 rpm, and a torque the test brake could absorb.

We set the design point from the wind statistics (4.69 m/s, 1762 rpm, tip-speed ratio of 7), then screened airfoils for both efficiency and robustness. We chose the NACA 2410 for its broad lift-to-drag peak and printable trailing edge. A MATLAB model based on ideal-rotor theory set the blade's chord taper (41.5 mm to 8.3 mm) and twist (39° to 2°) so that each section operates at its best angle of attack. We validated the design with both a hand-calculated beam model and an Ansys structural simulation, which predicted a safety factor of about 11 for the Accura 25 resin and a hub torque within the brake's range.

<p align="center">
  <img src="{{ '/assets/images/fig2.png' | relative_url }}" alt="Blade chord and twist distribution" style="width:100%; max-width:700px; height:auto;">
</p>

We tested the rotor in a wind tunnel at four wind speeds between 3.5 and 5.5 m/s. At each speed, a magnetic particle brake added load in small steps until the rotor stalled, while LabVIEW logged wind speed, rotation rate, torque, and power. From this data we built power curves and computed the power coefficient and tip-speed ratio to compare performance across wind speeds. The blades survived every test, including runs above 3000 rpm, and produced up to 2.8 W. However, measured power fell about 4× below prediction, and the rotor stalled before reaching its design speed. We traced this to simplifications in the aerodynamic model, such as airfoil data taken at a higher Reynolds number than the blades actually experienced, and used those findings to define improvements for a second design iteration.

<p align="center">
  <img src="{{ '/assets/images/fig5.png' | relative_url }}" alt="Measured power curves at each wind speed" style="width:100%; max-width:500px; height:auto;">
</p>

This was a fully collaborative effort, with the work divided equally across our four-person team. I contributed throughout the project, from airfoil selection and blade geometry through structural analysis, wind-tunnel testing, data analysis, and the final report and presentation.