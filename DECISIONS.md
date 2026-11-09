# Design Decision Log


MY DECISIONS

|2026-08-28| I picked Track one because im not a senior and i think i cant use this opportunity to learn more about autonomous systems 

| 2026-09-03 | Changed propulsion motor from T-Motor VELOX V2207 V2 1750KV to EMAX ECO II 2207 1700KV | The EMAX motor is compatible with the planned 6S, 5.1-inch propeller setup and has independent bench-test thrust data close to my configuration. The test produced approximately 1670 gf maximum thrust, giving a thrust-sizing ratio of 8.48%, which is below the required 35%. |

|2026-09-04 | i decided to use a 20 × 2 mm carbon-fiber plate and 10 mm OD × 0.45 mm wall aluminum tube. i choose this parts becauase they are two real candidates to compare, though i havent proved they were suitable drone arms. The manufacturer also sells a 2 mm-thick sheet and provides its density. I chose 20 mm as a starting strip width that could be cut from that sheet. then i used the actual example size linked in the instructions. the hollow cross-section allows for comparing a tube against a solid flat plate. I stil dont know if they withstand flight and landing loads without breaking, yielding, or buckling. if they Will they bend or twist too much and affect motor alignment?How will the motor and frame connect? As Drilling the plate could weaken it locally, and clamping the thin tube could crush it, etc.

|2026-09-11| going forward with the 02 file measuremnet of 20 x 2mm carbon fiber plate and used the self weight corrected load at 0 and 60mm.

|2026-10-06| (For 05 homework) I will retain the current frame geometry and 2 mm arm-root fillets for further evaluation.

Evidence: The CAD frame mass is 42.60 g. The sampled filleted hover stresses were 7.62, 7.75, and 7.83 MPa with increasing mesh refinement. The full-throttle motor-mount displacement was 2.49 mm, approximately 3.52% of the 70.71 mm arm length. Results are recorded in 05-frame-fea/fea-results.csv.

Remaining uncertainty: The calculated factor of safety of 5.46 is provisional. Material tensile strength and the highest relevant stress i feel require more verification though.

|2026-10-16|  I retained the EMAX ECO II 2207 1700KV motors, Gemfan 51466 V2 propellers, 50A ESC, and 6S 1300mAh 120C battery; KremerFPV’s Dalprop 5047 substitute test data supports the sizing targets for this lab, but RPM verification remains incomplete.

|2026-11-26| 
| Decision | Choice | Reason | Evidence |
|---|---|---|---|
| Flight controller | Keep Holybro Kakute H7 V1.5 and separate Tekko32 F4 50A ESC | Smaller, lighter, and less expensive than the Pixhawk 6C Mini. Supports ArduPilot. ESC rating of 50A exceeds the required 45.24A. Mounting clearance and delivery still need checking. | [Kakute](https://holybro.com/products/kakute-h7), [ArduPilot support](https://ardupilot.org/copter/docs/common-holybro-kakuteh7.html), [ESC](https://holybro.com/products/tekko32-f4-4in1-50a-esc) |