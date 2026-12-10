---
layout: project
title: MAE 3270 Torque Wrench
description: Final HW Assignment for MAE 3270, made first pass design of torque wrench
technologies: Ansys, Granta, Autodesk Fusion
image: "/assets/images/mesh_final.png"
---

The first part of the assignment consisted of performing both hand and FEM analysis on a provided baseline design. The baseline used M42 steel and had dimensions of L = 16 in, h = 0.45 in, and b = 0.5 in per the figure below.

![Baseline Design]({{ "/assets/images/baseline.png" | relative_url }}){: .inline-image-r}

The hand calculations gave a maximum normal stress of $$\sigma_n = 35.56 \ \text{ksi}$$ and a load point deflection of $$0.421 \ \text{in}$$. 

The FEM was set up using a 0 displacement boundary condition on the top 0.4 in of the wrench handle and a 37.5 lbf force applied as a shear on the back end of the handle ($$\frac{600 \ \text{lbf-in}}{16 \ \text{in}} = 37.5 \ \text{lbf}$$).

![Ansys Baseline Setup]({{ "/assets/images/baseline_setup.png" | relative_url }}){: .inline-image-r}

Here are the results for max normal stress and deflection from the Ansys:

![Baseline Deflection]({{ "/assets/images/deformation baseline.png" | relative_url }}){: .inline-image-r}

![Baseline Max Normal]({{ "/assets/images/max normal in beam baseline.png" | relative_url }}){: .inline-image-r}

As you can see, I took the maximum normal stress from a path along the edge of the beam. This was done to avoid the stress concentration near the drive, which we were not focusing on for this assignment. The maximum normal stress was 34.32 ksi, and the deflection was 0.467 in.

The FEM and hand calculated stresses are close, but the FEM is about 1000 psi lower. This is because the stress concentration around the drive reduces the stress around the concentration area, so the max beam stress occurs further from the drive and is thus lower. 

In addition, the FEM deflection is about 0.04 in greater than the hand calculated deflection. This is because the hand calculations don't take into account the rotation of the drive itself; they just treat it as a fixed support. Meanwhile, the Ansys takes that into account, resulting in slightly more deflection. 

After checking the baseline model and ensuring that the Ansys setup lined up with the hand calculations, I iterated through materials and dimensions until I came up with a design that satisfied a deflection of 1 in, a FOS in stress of 2, a FOS against cracking of 2, and a FOS in stress in fatigue for 10^5 cycles of 1.5. My CAD model is shown below. 

![Final Design (1)]({{ "/assets/images/final_cad_1.png" | relative_url }}){: .inline-image-r}

![Final Design (2)]({{ "/assets/images/final_cad_2.png" | relative_url }}){: .inline-image-r}

After much iteration, I chose dimensions L = 18 in, h = 0.60 in, b = 0.34 in. 

I ended up choosing Aluminium 7055 for its combination of low cost, machinability, and favorable mechanical properties. I chose to analyse to yield strength over tensile strength because aluminium is a ductile metal. For my analysis, I took the lower bound of yield strength, fracture toughness, and fatigue strength and the upper bound of Young's modulus from Granta to be as conservative as possible. This gave a Young's modulus of E = 10.3 msi, a fracture toughness of $$K_{IC}$$ = 24 ksi-in^0.5, a fatigue strength of 50.2 ksi after 10^5 cycles, and a yield strength of 78.5 ksi. It has a machining speed of 210 sfm, making it easier to machine than other materials with comparable yield strength to Young's modulus and fracture toughness to Young's modulus ratios, which were the ratios that needed to be maximised in order to get high deflection without yield. It also has a reasonable price of $2.93/lb, putting the cost of material for one wrench at $1.13. Finally, the material is both recyclable and excellent at resisting fresh water. 

I used pretty much the exact same FEM setup as with the baseline model but with an adjusted load of 33.33 lbf ($$\frac{600 \ \text{lbf-in}}{18 \ \text{in}} = 33.33 \ \text{lbf}$$). 

![Final Design FEM Setup]({{ "/assets/images/final_setup.png" | relative_url }}){: .inline-image-r}

After running the FEM, I got a deflection of 1.17 in and a maximum normal stress of 29.07 ksi (along the path of the beam). These numbers varied similarly to the baseline from the hand calculated values; the deflection was slightly higher while the maximum normal stress was slightly lower. Thus, it still passes all 4 criterion. 

![Final Design Stress Contour Map]({{ "/assets/images/contour_final.png" | relative_url }}){: .inline-image-r}

![Final Design Stress Along Path]({{ "/assets/images/max normal in beam final.png" | relative_url }}){: .inline-image-r}

If I were actually designing this for sale, some other factors I would consider are ergonomics and labor cost. I would try and design the torque wrench to be comfortable to hold; the current design has very sharp edges and would not be comfortable to apply a 600 lbf-in torque to. In addition, I would make sure the final design geometry was also relatively easy to manufacture to reduce labor costs associated with manufacturing. 

In addition, some additional topics I would need to research would be the ergonomics of maintenance and the average clearance of a torque wrench. In order to make the wrench ergonomically favorable, I would need to figure out what shapes feel nicest to hold and which geometries apply even loads to the hand when pulled on. Then, I would need to ensure that the length of the wrench wouldn't cause it to frequently hit other parts of the device it is being used on. 

In order to acquire this information, I would likely want to run ergonomic tests on prototypes of the wrench shape; a 3D printer would be incredibly useful for this endeavor. In terms of the torque wrench being too long, I would try and reach out to  mechanics and consumers who we are designing the wrench for to get the details on what kinds of clearances they have in the things they most commonly work on. For both points, I would also likely have more experienced coworkers whose knowledge I could lean on to make a solid design. 

Because engineers have to work in such varied environments, lifelong learning is essential. I am learning a small pool of knowledge that can be applied to countless scenarios, and it is important to be able to pick up whatever extra information is necessary to complete an engineering task well. To that end, I will try to approach every new engineering task with an open mind, and I hope to be able to continue learning about new technologies and systems for the entirety of my career. 