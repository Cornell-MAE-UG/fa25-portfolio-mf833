---
layout: project
title: "Wind Turbine Blade Design"
description: MAE 4272 Blade Design Project
skills: [Airfoil Selection, Blade Element Momentum Theory, MATLAB, Fusion 360, Wind Tunnel Testing, Data Analysis]
image: /assets/images/BladeDesign/blade-cad.png
imagealt: Fusion 360 tip view of the twisted SG6043 wind turbine blade
---

*Team: Manuely Feliz Portes, Navya Gopinath Penati, Ava Rosenow, and Kate Sevigny · Cornell MAE 4272*

## Project Overview

Our team was asked to design, 3D print, and test a three-bladed wind turbine rotor that produces as much mechanical power as possible at low wind speeds, so a turbine like it could generate useful power in more places. The blades had to fit strict limits: a span of at most 6 inches, an axial depth under 2 inches, and the speed and torque range of the magnetic particle brake used to load the turbine (up to 3,500 RPM and 0.07–3.5 N·cm). We designed for a wind speed of 6 m/s and a rotor speed of 2,000 RPM.

## Design Process

We chose the SG6043 airfoil because it produces high lift at the low Reynolds numbers a small blade sees, and its camber helps generate torque. The blade tapers in chord and twists along its span so each section meets the wind near its best angle of attack, and we used nearly all of the allowed size (5.89 in span, 1.74 in depth). We then built a MATLAB model using blade element momentum theory that splits the blade into sections and predicts torque, power, and bending stress across a range of wind speeds. It predicted 2.18 N·cm of torque and 4.57 W of power at the design point, inside the brake's range, and a peak bending stress of about 6.1 MPa, well under the material's allowable stress with a safety factor of 1.5.

![Isometric view of the blade in Fusion 360]({{ "/assets/images/BladeDesign/blade-cad-isometric.png" | relative_url }}){: width="300" }
*Isometric view of the final blade in Fusion 360, showing the tapered chord, twist, and hub attachment.*

![Predicted rotor torque versus wind speed at 2,000 RPM]({{ "/assets/images/BladeDesign/torque-model.png" | relative_url }}){: style="width:100%;max-width:640px" }
*Predicted rotor torque versus wind speed at 2,000 RPM, with the brake's torque limits shown.*

## Testing Summary

We mounted the printed blades on a turbine shaft in a wind tunnel and loaded it with the magnetic particle brake, adjusting the brake to run the rotor at different speeds. LabVIEW recorded wind speed (from a Pitot tube), rotor speed, torque, and power for 46 steady-state points between 1,983 and 3,019 RPM at 4.7–4.9 m/s. From these we built a power curve and calculated the power coefficient and tip-speed ratio. The highest measured power was 1.50 W at 1,998 RPM, about 4.2 times the 0.361 W maximum from the baseline turbine we tested earlier in the course, and the blades stayed intact at every speed tested. Measured power was lower than the model's prediction, largely because the tunnel ran below the 6 m/s design speed. Next steps would be testing at 6 m/s, adding points below 2,000 RPM to find the true peak, and using CFD to iterate on camber and pitch before printing.

![Measured power versus rotor speed compared with the Lab 4 baseline]({{ "/assets/images/BladeDesign/power-vs-lab4.png" | relative_url }}){: style="width:100%;max-width:640px" }
*Measured power versus rotor speed for our blades, compared with the maximum power of the Lab 4 baseline turbine.*

## My Contribution

I helped select the SG6043 airfoil, analyzed the wind tunnel data and made the result plots, drafted the experimental analysis, and formatted the final report.
