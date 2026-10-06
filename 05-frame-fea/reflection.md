# Reflection — the whole frame in FEA

## Carried forward

- Arm design used in your frame (plate or tube) and material: Flat plate frame using 2 mm DragonPlate EconomyPlate woven carbon fiber, with 20 mm wide arms

- P = T_hover, from `01` (gf, and N):141.6 gf per motor, approximately 1.389 N

- P_max = your motor's max thrust at full throttle, from `01` (gf, and N):1670 gf per motor, approximately 16.378 N

- E, from `04` (GPa):70 GPa

- I for your arm's cross-section (mm^4):13.3333 mm⁴.

## Strength

- Strength value (MPa), and which kind (yield for aluminum, tensile for CF): Assumed tensile strength of 577 MPa from the Inventor carbon-fiber material. This value is not verified for my actual plate.
- Source (link or citation): https://dragonplate.com/economyplate-solid-carbon-fiber-sheet-2mm-x-6-x-6
- Converted to gf/mm^2 (MPa x 101.97):58,836.69 gf/mm².

## Checking the model (Step 1)

- Frame mass from your CAD model (g):42.60 g
- FEA software used:Autodesk Inventor Stress Analysis.
- Material assigned in the software (exact match, or closest substitute — say
  which):Carbon Fiber library material with E = 70 GPa, used as an isotropic approximation of the woven DragonPlate EconomyPlate.
- How that compares to the 100 g assumed in `01`:The modeled frame is 57.40 g lighter, or approximately 57.4% below the assumed mass
- If different: what W and T_hover would become with your actual frame
  mass: W = 566.4 − 100 + 42.60 = 509.00 g. T_hover = 509.00/4 = 127.25 gf per motor, approximately 1.248 N. I retained the original 141.6 gf load for this assignment to keep the comparisons consistent.
- L_cad, arm length in your model, body to motor-mount center (mm):70.71 mm
- y_hand_Lcad = P L_cad^3 / (3 E I) (mm):0.1753 mm

## Hover setup (Step 2)

- What region you fixed (which faces, roughly how big), and why that's a
  reasonable stand-in for a vehicle in flight:I fixed an approximately 30 × 30 mm patch at the center of the body plate. This represents the central support assumed in the cantilever model while allowing the surrounding plate and arm roots to flex. It is a simplified representation of the body balancing the motor loads in flight
- How you applied the four loads (confirm: four separate Force loads):I created four separate upward Force loads, one on each motor-mount face, perpendicular to the frame. Each hover load was 1.389 N, equivalent to approximately 141.6 gf.
- Part or assembly? If assembly, what does the default "bonded" contact
  assume about your joints?:The frame was modeled as one solid part, so bonded contacts between separate components were not needed.

## Frame vs. beam (Steps 3–4)

- Where the maximum von Mises stress is, in words:The highest displayed von Mises stress occurred near the corners of the central fixed patch. I treated these peaks as constraint artifacts and examined the arm-root corners outside the fixed region separately.

- Arm tip deflection, probed at the motor mount (mm): 0.2052 mm in the baseline filleted hover run.

- % difference from y_hand_Lcad:(0.2052 − 0.17534)/0.17534 × 100 = approximately 17.03% greater than the beam prediction.

- Mid-length arm stress (von Mises for aluminum, 1st principal for CF) —
  FEA (MPa and gf/mm^2) vs. beam theory, M c / I
  with M = P L_cad / 2 (gf/mm^2): The tensile-face midpoint first principal stress was 1.79 MPa, or 182.53 gf/mm². Beam theory predicted 375.47 gf/mm², approximately 3.68 MPa, using P = 141.6 gf, L_cad = 70.71 mm, c = 1 mm, and I = 13.3333 mm⁴. The FEA stress was approximately 51.4% lower. Load sharing through the surrounding frame members may explain part of this difference; the frame does not behave as an isolated cantilever.

- Why does the frame deflect more (or not) than the `04` beam? What did
  `04`'s model assume about the root that this one doesn't?:The frame tip deflected about 17% more than the beam prediction at the same arm length. The `04` model assumed a perfectly rigid arm root. In the complete frame, the central plate between the fixed patch and the arm roots can flex, adding displacement.

## Sharp vs. filleted corner (Step 5)

- How you refined the mesh (smaller Average Element Size, Local Mesh
  Control, or your software's equivalent):  I reduced Average Element Size from 0.100 to 0.050 and then 0.025 for both geometries.

- Which stress you tracked (von Mises for aluminum, 1st principal for CF): I tracked 1st Principal Stress, the maximum principal tensile stress.

- Where the highest stress was in the sharp version, and in the filleted
  version: The highest sampled relevant stresses were near an inside arm-root corner on the back face, outside the fixed patch. I excluded the peaks associated with the fixed region. These probes did not establish the absolute maximum throughout the frame.

- Did max displacement settle as the mesh got finer, in both versions?: Yes. Filleted maximum displacement was 0.2590, 0.2603, and 0.2615 mm. Sharp maximum displacement was 0.2579, 0.2599, and 0.2616 mm. Both changed very little with refinement and reached nearly identical final values.

- Filleted version — did the highest stress settle? (values at each
  refinement, MPa):The sampled corner stress was 7.62, 7.75, and 7.83 MPa. It appeared to stabilize, changing by approximately 1.03% between the last two meshes.

- Sharp version — did the highest stress settle, or keep climbing? (values
  at each refinement, MPa): The sampled corner stress increased from 6.837 to 8.10 to 8.18 MPa. The last increase was approximately 0.99%. These sampled readings appeared to level off, so my results did not clearly demonstrate the expected sharp-corner singularity. Probing near the corner rather than its exact peak may explain this.

- Based on what you saw: which of these stress numbers would you trust for
  a design decision, and why?: I would place more confidence in the filleted stress trend because it represents a finite-radius corner and changed little with refinement. However, I would confirm the highest stress outside the fixed region before using it for a final design decision. Stable readings near a sharp corner do not prove that its actual peak stress has converged

## Full throttle and factor of safety (Step 6)

- Predicted peak stress at full throttle, by scaling hover (MPa):Scaling the sampled filleted corner stress gives 7.83 × (1670/141.6) = 92.35 MPa.

- Predicted tip deflection at full throttle, by scaling hover (mm):0.2114 × (1670/141.6) = 2.493 mm

- Simulated peak stress at full throttle (MPa):The highest sampled arm-root corner stress was 105.6 MPa. The displayed global maximum was 120.5 MPa
- Simulated tip deflection at full throttle (mm): 2.49 mm at the motor-mount center.
- Did prediction and simulation agree? If not, what was wrong?:Tip displacement agreed within approximately 0.13%. The sampled corner stress was approximately 14.4% above the prediction. The cause remains unresolved; matching probe positions and load magnitudes should be checked before treating the stress readings as directly comparable.

- Highest trustworthy stress at full throttle, and where it is (MPa, and
  gf/mm^2) — von Mises for aluminum, max principal (sigma_1) for CF: The highest sampled first principal stress outside the fixed patch was 105.6 MPa, or 10,768.03 gf/mm², near the filleted arm-root corner on the back face. I have not confirmed that this is the highest relevant stress throughout the frame.

- FoS = strength / that stress: Still Using the unverified tensile-strength assumption, FoS = 577/105.6 = 5.46.

- If you checked the software's Safety Factor plot: its minimum, and what
  it divides by:  I did not use a recorded minimum from this plot. The calculation above compares first principal tensile stress with assumed tensile strength.

- Does your frame clear FoS >= 1.5 at full throttle?:The provisional calculation exceeds 1.5, but a confirmed conclusion requires a supported laminate tensile strength and verification of the relevant peak stress.

- Is full-throttle tip deflection more than ~10% of L_cad?: No. 2.49/70.71 × 100 = approximately 3.52%, below 10%.

## What you'd change

*(If FoS or mass missed the mark: what would you change, why, and what
would it cost in mass? If both are fine: what's the next thing that could
break this frame that you haven't modeled yet?)*
*I would retain the 2 mm arm-root fillets and carry the current geometry forward for further evaluation. The modeled frame mass was 42.60 g, below the original 100 g assumption so  Before confirming the design, I would verify laminate strength and the relevant peak stress. Landing impacts, motor vibration, and mounting-hole damage are additional failure cases that this static analysis did not cover*

## Anything still hard to pin down

*(What's still an assumption or a guess here, and why? Isotropic CF,
perfectly rigid bolts, the fixed center, no self-weight — real gaps are
fine to name.)*

*The provisional safety factor is 5.46 using the assumed tensile strength of 577 MPa and sampled corner stress of 105.6 MPa. The supplier’s product page does not provide laminate tensile strength, so material strength remains unverified. The woven carbon-fiber plate was approximated as isotropic, and its tensile strength remains unverified. The fixed-center patch idealizes how the body balances motor thrust in flight. Self-weight, dynamic loads, and motor attachment flexibility were not modeled. The corner readings were sampled probes rather than confirmed maxima, and the full-throttle corner stress did not match the hover scaling exactly. The thrust source also used a slightly different propeller from my selected one.*