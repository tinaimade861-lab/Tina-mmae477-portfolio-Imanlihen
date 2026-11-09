# AI log — bill of materials

**Partners:** (none)  **AI tool(s) used:** (Chatgpt)

One row for each AI suggestion that mattered to a decision, including the ones
you rejected. Catching an AI mistake is a good result: log it.

| # | Part | What the AI suggested or claimed | How we checked it | Source (link) | Kept / rejected, and why |
|---|---|---|---|---|---|
| 1 |Flight controller |ChatGPT suggested keeping the Kakute H7 and comparing it with the Pixhawk 6C Mini. |Checked Holybro specifications and ArduPilot’s supported-board documentation. |https://holybro.com/products/kakute-h7 ; https://ardupilot.org/copter/docs/common-holybro-kakuteh7.html  | Kept the Kakute because it is smaller, lighter, and less expensive. |
| 2 | ESC |ChatGPT suggested retaining the Tekko32 F4 4-in-1 50A ESC. |Checked its 4–6S compatibility and 50A continuous rating against the calculated requirement of 1.2 × 37.7 = 45.24A per motor. | https://holybro.com/products/tekko32-f4-4in1-50a-esc |Kept it because it supports the battery and exceeds the current requirement. |

