# Reflection — motor sizing

**Write short answers based on your numbers in `results.csv`.**

## What changed since `01`

- Which earlier choices did you change (motor, KV, propeller, battery, ESC,
  or anything else), and why? Point to the `DECISIONS.md` rows.
  *Nothing changed I kept the same motor, propeller, ESC, and battery. My estimated onboard mass remains 566.4 g, requiring 141.6 gf of hover thrust per motor. I updated the calculations using KremerFPV’s tabulated 1700KV/6S results instead of approximate video readings. The test uses a Dalprop 5047 propeller, so it is a substitute for my selected Gemfan Hurricane 51466 V2.*
- If you changed nothing, why are you confident your `01` choices still
  hold?
*To be honest im not that confident my choices just seemed familair so i went with it* 
## Requirements

- Which requirements does your final choice meet, and which does it miss?
It meets all five sizing targets;
Hover thrust ratio: 8.69%, below 35%.

Hover throttle: approximately 21%, below 60%.

ESC: 50 A per motor, above the required 45.24 A.

Battery: advertised capability of 156 A, above the required 150.8 A, with little margin.

Estimated hover time: 12.02 minutes, above the 5-minute goal.
- For any requirement you miss, what would you change: KV, propeller, cell
  count, battery capacity, or something else? Explain using the lecture's
  ideas (for example, what KV does to speed per volt and current per unit
  torque).
My estimated configuration meets all five sizing targets, so no component change is needed based on these calculations. However, the results use substitute propeller data, and the RPM check remains unverified because the source does not report RPM.

## Model checks

- How does your full-throttle rpm compare with the no-load speed `KV × V`?
  Why must it be lower?
The calculated no-load speed is 37,740 RPM at the nominal battery voltage of 22.2 V. The source does not report RPM, so I could not calculate the loaded-speed ratio or verify this check. And it must be lower because producing torque requires current and a voltage drop across the winding resistance.
- Why is the motor current at hover larger than the battery current shown
  in the thrust table?
Because PWM supplies the motor intermittently while current continues circulating through the motor and ESC.
- How does your `Q/T` compare with the 15 mm assumed in Lab 07? Give one
  reason the two might differ.
Estimated hover torque is 0.03472 N m, giving Q/T of approximately 25 mm. This is about 67% higher than Lab 07’s assumed 15 mm. The actual propeller loading and the simplified motor-current model might explain the difference.
## Closing the loop

- Did your vehicle weight change after Steps 3–5? If so, by how much, and
  did your choice still meet the requirements after you repeated the
  calculation?
I really didnt change my components for this lab, so the estimated mass stayed at 566.4 g
## What is still uncertain

- Which number in your sizing is least reliable, and how could it be
  measured later in the course?
The hover performance of my exact motor and Gemfan propeller combination is uncertain because I used substitute propeller data. 