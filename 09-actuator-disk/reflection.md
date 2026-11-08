# Actuator-Disk Lab — Derivations and Reflection

**Name:**

**Instructions:** Replace the `[Your work here]` placeholders with your calculations and explanations. Keep the section and question labels so they can be checked against `results.csv`. Use plain text/Markdown equations; short algebraic steps are sufficient when the derivation is clear. Consult `README.md` for the complete definitions, assumptions, and questions.

## Part A — Tip-speed dimensional analysis

**A1.** Give the fundamental dimensions of thrust, density, tip speed, and diameter. Solve for the powers a, b, and c, and define the dimensionless thrust coefficient C_T,U.

[Your work here]

**A2.** Show the conversion between C_T,U and C_T,Omega. Why is it only a change of normalization?

[Your work here]

**A3.** At constant thrust coefficient, how does thrust scale with diameter when (i) angular speed is fixed and (ii) tip speed is fixed? Explain.

[Your work here]

## Part B — Actuator-disk assumptions and mass conservation

**B1.** Briefly describe the streamtube control volume, the assumptions of the model, and why a fixed-area upstream cylinder is inappropriate.

[A streamtube is bounded by streamlines, so no air passes through its sides. This model assumes steady, incompressible flow moving along the rotor axis, with uniform speed at the disk and air at rest far upstream. It ignores swirl, viscosity, blade drag, ground effect, and interactions between rotors. Far upstream and in the far wake, pressure returns to the surrounding air pressure at that height. Air speed stays the same immediately across the disk, but pressure increases.

As the air speeds up, the streamtube narrows to keep the mass flow rate constant. We cannot treat it as a cylinder with constant area because the air moves very slowly far upstream, so a much larger area is needed to supply the airflow through the disk]

**B2.** Obtain the mass-flow rate at the disk, define the pressure jump, and relate pressure jump to thrust.

[Your work here]

## Part C — Momentum conservation

**C1.** Show the axial momentum balance (downward positive) and substitute the mass flow rate.

[Your work here]

**C2.** Why is another equation needed to determine both induced velocity and far-wake velocity?

[For specified thrust, density, and disk area, the momentum equation contains two unknown velocities, vi and vw. Another independent relationship is required to determine them separately.]

## Part D — Bernoulli and the pressure jump

**D1.** Apply Bernoulli separately above and below the disk. Derive the pressures p'^− and p'^+.

[Your work here]

**D2.** Obtain the pressure jump and combine it with the momentum balance to derive the far-wake speed and actuator-disk thrust equation.

[Your work here]

**D3.** Why cannot Bernoulli be applied directly across the disk? Why can the gravitational term be removed from the pressure-perturbation form without neglecting the quadcopter's weight?

[Bernoulli cannot be applied unchanged across the disk because the rotor adds mechanical energy to the air. It must be applied separately above and below the disk.

Writing Pabs=Ph + P eliminates the explicit gravitational term because Ph+rho gz is constant in the hydrostatic background. This accounts for the air’s weight; the drone still requires total upward thrust Mg to hover.]

## Part E — Power and diameter

**E1.** Derive induced velocity vi from a specified thrust and then derive ideal induced power Pi. Check the units.

[Your work here]

**E2.** Obtain total ideal hover power for N rotors supporting mass M. How does it depend on diameter at fixed vehicle weight and rotor count?

[Your work here]

**E3.** Explain why ideal induced power alone is insufficient for selecting a commercial propeller.

[Ideal induced power excludes blade drag, wake swirl, motor and ESC losses, and rotor interactions. Commercial selection also requires thrust, torque, current, RPM, battery compatibility, and frame-clearance data]

## Part F — Inflow ratio and model limitations

**F1.** Define lambda, derive the relationship between lambda and C_T,U, and show how this connects the tip-speed and induced-air-speed thrust formulas.

[Your work here]

**F2.** Can dimensional analysis plus actuator-disk theory determine motor RPM? What additional information is needed?

[Dimensional analysis and actuator-disk theory alone cannot determine hover RPM because they do not establish the actual thrust coefficient for the propeller maybe measured thrust-versus-RPM data, a reliable propeller coefficient, or a blade aerodynamic model can help as additional info]

## Part G — Your quadcopter

**G1. Design inputs and units.** Give the all-up mass of your quadcopter (including battery and payload), planned commercial propeller diameter, and a comparison diameter. State whether the mass is measured or estimated, identify the propeller size/model if known, show the conversions to SI, and explain whether the comparison propeller would fit the frame.

[My estimated drone mass is 566.4 g = 0.5664 kg, based on my earlier component sizing table, including the battery and onboard electronics. This is a preliminary estimate because the drone is not fully assembled, and the table uses a 100 g frame allowance; guards, mounting hardware, and other unfinished parts may increase the final mass by a bit.

My planned propeller is the Gemfan Hurricane 51466 V2, with a diameter of 5.1 inches:
D=5.1(0.0254)=0.12954m
For comparison, I selected a hypothetical 6-inch commercial propeller size:

Dcomp=6(0.0254)=0.1524 m.]

**G2. Actuator-disk calculation.** Using the mass of your quadcopter and installed rotor diameter, show intermediate calculations for disk area `A`, hover thrust per rotor `T`, mass flow `m_dot`, induced velocity `vi`, far-wake velocity `vw`, pressure jump `Delta_p`, and ideal power per rotor `Pi`. Enter the selected outputs in `results.csv`.

[Your work here]

**G3. Rotor diameter comparison.** Calculate total ideal induced hover power at your planned diameter and chosen comparison diameter at the *same total weight and rotor count*. Check your computed ratio against the diameter scaling law. What practical considerations might prevent choosing the larger rotor?

[Your work here]

**G4. Connecting blade and air speeds (conditional).** If you have a measured or documented estimate of the **loaded hover RPM**, give the source, convert it to `Omega` and `U_tip`, and calculate `lambda` and `C_T,U` in two ways. If this information is unavailable, leave the three RPM-dependent CSV entries blank and explain why actuator-disk theory cannot determine them by itself. Note that a motor's `KV` value is not a loaded hover-RPM measurement.

[My earlier motor-sizing work did not include loaded hover RPM because the test source did not report it. The tests also used a substitute Dalprop 5047 propeller. Therefore, I left hover RPM, inflow ratio, and tip-speed thrust coefficient blank. The calculated no-load speed cannot be used as loaded hover RPM.]

## Final synthesis

Explain in 2–4 sentences why the tip-speed thrust scaling and actuator-disk thrust equation are compatible, and what each model can and cannot predict.

[The tip-speed equation describes thrust using blade speed and a dimensionless coefficient, while actuator-disk theory describes thrust using the momentum imparted to the air. They are compatible through CT,U=(pi/2)lambda^2. Actuator-disk theory predicts ideal induced velocity and power for a specified thrust, while predicting operating RPM and selecting a commercial propeller require blade aerodynamic or measured performance data]
