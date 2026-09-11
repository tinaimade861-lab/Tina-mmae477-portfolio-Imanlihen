# Reflection — shear force, bending moment, and self-weight

## What changed since your last pass (01)

I used my prevoius mass of 566.4g from 01 assignment which i then used as W (T_hover=W/4) which gave me 141.6 which i then used as tip load.  With this assignmnet i got to add both the arms distributed individual weights to the shear and moment analysis. That is, I included the arm's own weight, spread along its length, when calculating shear force and bending moment.


## Your numbers

- P = T_hover, per-motor hover thrust from `01` (gf): 141.6
- Arm length, L (mm): 120 (given)
- M(0), idealized / point-load-only (gf·mm):16992

**Analysis 1 — flat plate**
- Material (CF or aluminum): Carbon Fiber

- Part sourced (name + link): "DragonPlate EconomyPlate solid carbon-fiber sheet, 2 mm × 6″ × 6″" + "https://dragonplate.com/economyplate-solid-carbon-fiber-sheet-2mm-x-6-x-6"

- Width x thickness (mm): 20 mm × 2 mm; the 20 mm width is our chosen strip width cut from the sheet

- Density, rho, and where it came from (g/mm³ or g/cm³ + source): 1.44 g/cm³ = 0.00144 g/mm³, rounded from the manufacturer’s listed 0.052 lb/in³

- Area, A (mm²): 40 mm²

- w0 = rho x A (gf/mm): 0.0576 gf/mm

- Total arm self-weight, w0 x L (gf): 6.912 gf (M(0)=PL−(w0​L^2)/2)

- M(0) with self-weight included (gf·mm): 16,577.28 gf·mm ((16,577.28−16,992)/16,992)*100

- Change in M(0) from self-weight, as a percent of the idealized value: −2.44%, meaning a 2.44% decrease

**Analysis 2 — round tube**
- Material (the other one — CF or aluminum):Aluminum

- Part sourced (name + link): "https://ksmetals.com/products/al45mm1m-2" + "K&S round aluminum tube, 10 mm OD × 0.45 mm wall × 1 m long" 

- Outer diameter x wall thickness (mm):10 mm × 0.45 mm

- Density, rho, and where it came from (g/mm³ or g/cm³ + source): 2.70 g/cm³ = 0.00270 g/mm³

- Area, A (mm²): 13.5012 mm²

- w0 = rho x A (gf/mm): 0.0364527 gf/mm

- Total arm self-weight, w0 x L (gf): 4.3743 gf

- M(0) with self-weight included (gf·mm): 16,729.54 gf·mm

- Change in M(0) from self-weight, as a percent of the idealized value: −1.54%, meaning a 1.54% decrease

## Comparing the two

- Which of your two candidates has the lower M(0) — the plate or the tube?
we see that the carbon-fiber plate has the lower root bending moment: 16,577.28 gf·mm, compared with 16,729.54 gf·mm of the aluminum tube. This greater self-weight offsets more of the upward thrust’s moment
- Your best guess as to why: is it mostly the material (density
  difference), mostly the shape (area difference), or genuinely both? You
  don't have enough data here to prove it cleanly — say what you'd need to
  check to actually isolate the cause.Both density and cross-sectional area affect self-weight through \(w_0=\rho A\). 
Although carbon fiber has the lower density, our plate’s area is much larger—40 mm² versus 13.5012 mm²—making the plate heavier overall. so both i guess. 
To isolate the effects, compare both geometries using the same material, then compare the same geometry using each material
- Is self-weight actually negligible for a build this size? What would
  have to change (bigger arm, heavier material, lighter thrust) for that
  answer to flip?
Ignoring self-weight could be reasonable for a rough estimate, depending on the required accuracy.
However, It becomes more significant with a longer arm, higher density, larger cross-sectional area, or lower tip thrust.

## Anything still hard to pin down
The arm is modeled as a uniform cantilever with an ideal fixed attachment.
Dimensions and density are nominal; so actual parts may vary.
The analysis uses hover thrust and excludes maneuvering loads.
Strength, deflection, and attachment details still need checking.