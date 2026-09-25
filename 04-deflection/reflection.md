# Reflection — beam deflection, hand calc vs. Inventor

## Carried forward from 02 and 03

- Plate width, b (mm): 20mm
- Plate thickness, h (mm): 2mm
- Material (CF or aluminum): Carbon-fiber/epoxy plate
- P = T_hover (gf): 141.6 gf
- I = b h^3 / 12 (mm^4), from `03`: 20(2^3)/12 = 13.3333

## Young's modulus

- E, from a datasheet or reference (GPa): 70 GPa
- Source (link or citation): https://performance-composites.com/carbonfibre/mechanicalproperties_2.asp 
- E converted to gf/mm^2 (E_GPa x 101,972): 70 * 101972 = 7138040

## Hand calc

- EI (gf*mm^2): 95,173,866.67 gf·mm²
- y_hand = P L^3 / (3 E I), L = 120 mm (mm): 141.6(120^3)/(3 * 95173866.67) = 0.856975

## Inventor model and simulation

- Material assigned in Inventor (exact match, or closest substitute — say
  which): Custom CFRP, modeled as isotropic with E ≈ 70 GPa and assumed Poisson’s ratio = 0.39. This approximates the woven carbon-fiber sheet
- Constraint and load setup (brief description — confirms it matches the
  hand-calc assumptions): A 120 × 20 × 2 mm rectangular beam, fixed across one 20 × 2 mm end face. A 1.3886 N force acts at the opposite end, perpendicular to the broad face, bending through the 2 mm thickness. Self-weight is excluded.
- y_fea, maximum displacement (mm): 0.8226 mm
- % difference between y_fea and y_hand: −4.01%. I.e; Inventor predicts approximately 4% less deflection than the hand calculation.
- If the % difference is large (over ~25%), what did you check, and what
  did you find?
  N/A - the difference is below the assignment’s approximately 25% threshold.

## Stress check: root vs. mid-span

- sigma_vM, root, top surface — hand value (from `03`) (gf/mm^2): 1274.4
- sigma_vM, root, top surface — Inventor probe (gf/mm^2): 787.22384
- sigma_vM, mid-span (x = 60 mm), top surface — hand value (from `03`)
  (gf/mm^2):
- sigma_vM, mid-span, top surface — Inventor probe (gf/mm^2):
- Which station's hand and FEA values agree more closely?
- Does this match the prediction you made in `03`'s "thinking ahead to
  FEA" section? If not, what do you think explains the difference?

## Anything still hard to pin down

*(What's still an assumption or a guess here, and why? Real gaps are fine
to name.)*
