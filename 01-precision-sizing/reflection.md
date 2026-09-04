# Reflection — precision-sizing pass

## What changed since your first pass (00)

After updating my sizing table, the total onboard mass of my Track A autonomous quadcopter is:

W = 566.4 g

Since the quadcopter has four motors, the required hover thrust per motor is:

T_hover = W / 4

T_hover = 566.4 / 4 = 141.6 gf

For the motor thrust value, I used an independent thrust-stand test by KremerFPV titled "Emax ECO II 2207 - Thrust Tests & Flight Footage."

The test used an EMAX ECO II 2207 1700KV motor on 6S with a Spitfire T5148_5 5.1-inch 3-blade racing propeller. At maximum throttle, the thrust stand showed approximately:

T_max = 1670 gf

Link to this test: https://www.youtube.com/watch?v=--E1v2EwDhE. 

Source name: KremerFPV

Video: Emax ECO II 2207 - Thrust Tests & Flight Footage Video

My selected propeller is the Gemfan Hurricane 51466 V2, which is also a 5.1-inch 3-blade propeller. Its pitch is slightly different from the tested propeller, but it is the closest independent test condition I found to my intended build.

The thrust sizing ratio is therefore:

Margin = T_hover / T_max

Margin = 141.6 / 1670 = 0.0848

Margin = 8.48%

Since 8.48% is below the required maximum of 35%, the motor provides sufficient thrust for the estimated vehicle mass.

I changed my motor selection from the T-Motor VELOX V2207 V2 1750KV used in my first-pass sizing to the EMAX ECO II 2207 1700KV. The EMAX motor is still appropriate for a 6S, 5-inch-class quadcopter, and I was able to find independent bench-test thrust data for a configuration very close to my planned build.






