# Reflection — truss arm force paths

## Case 2A vs. Case 2B

- Case 2A: which member has the largest \(|N|\), and is it in tension or
  compression? 
  *BD carries the largest force and is −1000 gf, which means compression.*
- Case 2B: which member has the largest \(|N|\), and is it in tension or
  compression? 
  *CE carries the largest force and +1000 gf, which means tension* 
- Is the maximum force magnitude the same or different between 2A and 2B? 
*Both cases have the same maximum force magnitude of 1000 gf*
- If the magnitudes are the same, why can the distinction between tension
  and compression still matter for a slender truss member? 
  *The difference in sign matters because a slender member in compression can buckle*

## The vertical member in Case 2B

- What force did you obtain in member `BC`?
*The force in BC is 0 gf*
- Explain this result directly from equilibrium of joint `B`. Which forces
  are available to balance the vertical direction at that joint?
  *At joint B, AB and BD are horizontal, BC is vertical, and there is no external vertical load* 
  *Vertical equilibrium therefore requires the force in BC to be zero*
- Does this mean `BC` is unnecessary in a real quadcopter arm? Why or why
  not? Name at least two loading situations in which the answer could
  change.
  *No it isnt unnecessary as it can help maintain the geometry and carry force under other loading conditions. Its force could change if a battery or electronics load acts at joint B and if landing contact introduces a vertical load there.*

## Adding more cells at fixed arm size

For this section, `L_total = 120 mm`, `h = 30 mm`, and `P = 250 gf` remain
fixed while the number of cells is increased.

- As `n` increases, what happens to the cell width?
*As the number of cell reduces, the cell width decreases according to w = 120/n*
- What happens to the maximum \(|N|\) anywhere in the truss as `n`
  increases?
  *The diagonals become steeper, increasing their vertical direction cosine. Each diagonal can therefore provide the required vertical force with a smaller axial-force magnitude.*
- What happens to the magnitude of the diagonal-member force? Explain this
*The diagonal-force magnitude decreases from 559.017 gf for two cells to 416.667 gf for three cells, 353.553 gf for four cells, and 300.463 gf for six cells*
- Why is this trend different from the trend in the diagonal force? Relate
  your answer to the overall bending moment that the arm has to transmit
  near the body.
- In Family A, is the root-region chord carrying the largest load primarily
  in tension or compression?
  *the most highly loaded root-region chord is the top chord in compression.*
- In Family B, is the root-region chord carrying the largest load primarily
  in tension or compression?
  *bottom chord in tension*

## Design interpretation

- Based only on axial-force magnitude, does increasing the number of cells
  make the truss unambiguously better?
  *Increasing the number of cells does not make the truss unambiguously better based only on axial-force magnitude. The diagonal forces decrease, but the maximum chord force will remains the same*
- What additional penalties or failure modes could appear as more members
  are added? Consider at least mass, joints/fasteners, manufacturability,
  and buckling. 
  *More cells introduce more members and joints, which can increase mass, and manufacturing cost/effort and creating more room for failure*
- If you had to choose between Family A and Family B for this idealized
  upward-thrust load before doing a full buckling analysis, which load-path
  feature would you pay the most attention to, and why?
*i think more attention should be made to members carrying compression with their unsupported lengths. Family B places the largest chord force in tension, which is favorable for that family, but its rectangular-cell diagonals are in compression and must also be checked for buckling*
## Anything still hard to pin down

*(What assumptions in this pin-jointed, force-only model are least realistic
for an actual quadcopter arm?)*
*so this model assumes almost non real life perfectly pin-jointed connections, straight members carrying only axial force, rigid body attachments, and loads applied only at joints. An actual quadcopter arm has joints with finite stiffness, manufacturing imperfections, member bending, self-weight, vibration, etc. This force-only analysis does not calculate stress, deflection, joint strength, or buckling capacity.*