# Reflection — principal stresses at two stations

## Carried forward from 02

- Plate width, b (mm): 20mm
- Plate thickness, h (mm): 2mm
- Material (CF or aluminum): carbon fiber
- V(0), self-weight included, from `02` (gf): 134.688
- M(0), self-weight included, from `02` (gf·mm): 16577.28
- V(60), self-weight included, from `02` (gf): 138.144
- M(60), self-weight included, from `02` (gf·mm): 8392.32

## Cross-section properties (same at both stations)

- Area, A = b h (mm²): 40mm²
- Moment of inertia, I = b h^3 / 12 (mm^4):13.333mm^4
- c = h / 2 (mm):1mm

## Root (x = 0)

**Neutral axis**
- tau_xy = 1.5 V(0) / A (gf/mm²): 5.0508
- sigma_1 (gf/mm²): +5.0508 (tension)
- sigma_2 (gf/mm²): -5.0508 (compression)
- theta_p (degrees): 45
- sigma_vM (gf/mm²): sqrt (sigma^2_x +3tau^2_xy)= 8.7482 
"sigma_x = 0 (bending normal stress) at the neutral axis" 

**Top surface**
- sigma_x = 6 M(0) / (b h^2) (gf/mm²): 1243.296
- sigma_1 (gf/mm²): 1243.296 (beacuse tau_xy is = 0 and already in its principal orientation)
- theta_p (degrees): 0
- sigma_vM (gf/mm²): sqrt (sigma^2_x +3tau^2_xy)=12.43.296 (beacuse tau_xy is = 0 and already in its principal orientation)

## Mid-span (x = 60 mm)

**Neutral axis**
- tau_xy = 1.5 V(60) / A (gf/mm²): 5.1804
- sigma_1 (gf/mm²): +5.1804 (tension)
- sigma_2 (gf/mm²): -5.1804 (compression)
- theta_p (degrees): 45
- sigma_vM (gf/mm²): 8.9727

**Top surface**
- sigma_x = 6 M(60) / (b h^2) (gf/mm²): 629.424
- sigma_1 (gf/mm²): 629.424
- theta_p (degrees): 0
- sigma_vM (gf/mm²): 629.424

## Sanity checks

- Root neutral axis: does sigma_1 - sigma_2 equal 2 * tau_xy? (yes/no, and
  the two numbers): yes both are 10.1016
- Root top surface: does sigma_1 equal your sigma_x there? (yes/no): yes
- Mid-span neutral axis: does sigma_1 - sigma_2 equal 2 * tau_xy? (yes/no): yes
- Mid-span top surface: does sigma_1 equal your sigma_x there? (yes/no): yes
- Did both top-surface sigma_vM values come out equal to their sigma_x?
  (yes/no): yes

## Root vs. mid-span — thinking ahead to FEA

- Which of your four points has the largest sigma_vM, and does that match
  what you'd expect (the root generally carries more moment than
  mid-span)?
as of now the top root surface has the highest von misses stress. this was expected becuse a the root carries the largest bending moment and we know that bending stress is ususlly greater on outer surface. 
- Given the Saint-Venant framing in the instructions: when you eventually
  check these hand-calc numbers against an FEA model of the same arm,
  which station do you expect to match more closely, and why? What
  specifically about the root makes it a worse fit for the beam-theory
  idealization than mid-span?
mid-span, x=60mm is expected using the smae geometry load and material on FEA model. This is becuase mid san is away from the attachment and motor load application. At the root, bolts, holes, clamps and the support restrains the arms which can create local stresses.
- What would you actually be looking at in an FEA contour plot to make
  that comparison — the same sigma_vM number, or something else?
i can compare the von misses stress at all four location and compare with my values. 
## Anything still hard to pin down *(What's still an assumption or a guess here, and why? Real gaps are fine to name)*
The design itself of how the plates connect could change local stress so i think design is key as well.

