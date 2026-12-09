---
layout: project
title: ENGRD 2020 Statics and Mechanics of Solids
description: Designing a pedestrian truss bridge 
technologies: Structural steel, Square HSS
featured: false   # change to true to always show this project on your home page
image: /assets/images/2020-cover.jpg
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

The Ithaca community is planning to construct a lightweight pedestrian bridge across a
narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction.

**Loading conditions:**

-The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load

-The loading must be transferred symmetrically to the two longitudinal trusses

-The self-weight of the truss members must be included in the final design verification

**Design must be:**

-Rigid

-Constructed from straight members connected by idealized pin joints

-Symmetrical about the centerline of the bridge

**Requirements and Choices:**

![cycle]({{ "/assets/images/2020-1.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**Chosen Material and Truss Sketch:**

Below, the material chosen (structural steel) and its property table is shown, along with an initial sketch of the truss and a free body diagram.

![cycle]({{ "/assets/images/2020-2.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**Force Calculations:**

Below are the calculations to find the point loads on the bottom joints using the distributed load, the reactions at A and D, and the member forces using the method of joints.

![cycle]({{ "/assets/images/2020-3.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![cycle]({{ "/assets/images/2020-4.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![cycle]({{ "/assets/images/2020-5.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![cycle]({{ "/assets/images/2020-6.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![cycle]({{ "/assets/images/2020-7.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**Choosing Cross Section and Comparing Factor of Safety:**

Below, a cross section shape and size are chosen after taking into account the minimum area and moment of inertia. After this, the yield factor of safety and buckling factor of safety are calculated at different members to compare to the minimum factor of safety of 2.0 and all found to be above that threshold.

![cycle]({{ "/assets/images/2020-8.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![cycle]({{ "/assets/images/2020-9.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**Comparing Vertical Deflection:**

Below, the vertical deflection is calculated using the virtual work method and found to be far below the maximum vertical deflection value (25 mm).

![cycle]({{ "/assets/images/2020-10.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**Self Weight:**

(Redoing the calculations but considering self weight)

Below, the total structure mass and the structure self weight are found. After this, they are used in repeated calculations to compare the factor of safety and deflection to the given thresholds and determine that the bridge is viable. 

![cycle]({{ "/assets/images/2020-11.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![cycle]({{ "/assets/images/2020-12.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**Truss Design Summary:**

Type: 3 panel Warren truss

Material: Structural steel

Cross-sectional shape: Hollow square tube (Square Hollow Structural Section / HSS)

Dimensions: Outer width b = 50 mm, wall thickness t = 3.0 mm for each member

Area: 564 mm<sup>2</sup>




**Conclusion:**

This truss design fulfills all given requirements
![cycle]({{ "/assets/images/2020-13.jpg" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
