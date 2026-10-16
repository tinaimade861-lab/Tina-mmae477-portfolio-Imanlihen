# Reflection — 3D forces and moments on a quadcopter arm

**Write brief answers based on your calculations and the notebook plots.** Refer to the values in `results.csv` where useful; there is no need to copy all numerical output into this file.

## Reference inputs

All groups use the same prescribed beam: **L = 120 mm**, **b = 20 mm**, **h = 10 mm**, **E = 3.0 GPa**, **T = 250 gf**. These values provide a common comparison with the earlier 120 mm arm analysis; they need not match your group's previously selected plate.

## Step 1 — Vertical bending

- How closely does the FEA vertical tip deflection agree with the beam-theory prediction? Give the approximate percentage difference.
The FEA vertical tip deflection is 0.277766 mm, compared with 0.282432 mm from beam theory. FEA is approximately 1.65% lower, using the beam-theory value as the reference. The Section 8 vertical displacement plot shows close agreement along the arm, with zero displacement at the clamp and the largest displacement at the free end.
- How can we extract a representative tip deflection from the 3D FEA displacement field for comparison with the centerline deflection predicted by beam theory?
By fitting a small rigid-body translation and rotation to the tip-face nodal displacements. The fitted vertical translation will then represent movement of the tip-face centroid and can be compared with the beam centerline deflection to avoid treating the maximum displacement of an individual corner as centerline displacement.

## Step 2 — Bending in a second plane

- Which is greater: the vertical tip deflection from `Fy` or the lateral tip deflection from `Fz`? By what approximate factor?
 Fy is larger than lateral deflection under Fz. Beam theory gives a factor of 4, while the FEA face-fit values give approximately 3.91.
- Explain the difference using the two second moments of area, `I_y` and `I_z`.
Iy = hb^3/12 = 6666.67 mm^4 and Iz = bh^3/12 = 1666.67 mm^4. Therefore, Iy = 4Iz. Vertical bending uses EIz, while lateral bending uses E*Iy

## Step 3 — Thrust and motor reaction moment

- Which tip translations and rotations are expected to be nonzero under `Fy+My` according to the beam compliance matrix?
 the matrix predicts nonzero v_L, w_L, theta_y, and theta_z under Fy+My. 
- Compare the results for vertical thrust alone (`Fy`) and combined thrust and motor reaction moment (`Fy+My`). Which tip displacement components change when the motor reaction moment is included? How significant is the additional displacement relative to the vertical deflection produced by thrust?
The additional lateral displacement is about 4.7% of the vertical deflection produced by thrust alone as Adding the motor reaction moment introduces a lateral tip displacement  is approximately -0.01313mm, while the vertical displacement remains essentially unchanged at approximately  0.27777 mm

## Step 4 — Torsion

- Compare the deformation produced by `Fy` and `Mx`. Why is the displacement of the tip center a useful measure of bending deformation but not torsional deformation? What quantity should be used to characterize torsion?
Fy bends the centerline vertically, so tip-center displacement is a useful bending measure. Mx rotates cross-sections about the arm's longitudinal axis. The tip center can remain nearly stationary even while points away from the center move. Therefore, torsion is  the twist angle theta_x, as plotted in Section 11, rather than tip-center translation. 
- How well does the FEA tip rotation agree with the beam-theory torsion prediction? Identify one reason why the two might differ.
The FEA face-fit tip twist is 0.026154 degrees, compared with 0.026513 degrees from beam theory. FEA is approximately 1.35% lower. One reason for a difference is that the ideal clamp restrains cross-section warping, an end effect omitted from the simple Saint-Venant torsion prediction. 

## Model limitations

What is one assumption of this idealized beam/FEA model that could have an important effect on an actual manufactured quadcopter arm?
*isotropic material properties is assumed here. An actual 3D-printed arm can have different stiffness and strength along and across its layers.  Also print orientation and layer bonding could therefore change the deformation and failure behavior compared with this model*