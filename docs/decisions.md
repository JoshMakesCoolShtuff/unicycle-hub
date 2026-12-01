# Design decisions

Decisions made before this repo existed (2026-12-01) are recorded without exact dates.

| # | Decision | Alternatives considered | Reason |
|---|---|---|---|
| D-01 | Shift gear and drive mode with axial buttons, like the Schlumpf hub but with a separate button for each selection. | — | — |
| D-02 | Use ISO 4210 mountain-bicycle pedal and crank test loads as the hub design loads, then follow the internal torque paths in each mode. Rider mass 90 kg from ISO 4210; no separate landing load. | Guessed 200 lb rider mass | Loads come from a standard instead of a guess. |
| D-03 | Brake (back-pedal) only in coast mode, in both gear ratios. Direct mode brakes by back-pressure through the drive. | — | Coast mode can't slow the rider by back-pressure. |
| D-04 | Brake sits on the crank (pedal-speed) side of the gear train. | Wheel (high) side, which would be better | Avoids greatly complicating the hub. |
| D-05 | Use a COTS unicycle frame; frame-side requirements stay off the hub requirements. | — | — |
| D-06 | 125 mm frame-attachment spacing. | — | The mechanism needs the internal space. |
| D-07 | ISIS cranks. | Square taper | Standard on quality unicycle hubs, stronger, widely available across 100–170 mm. |
| D-08 | Frame clamps onto frame-fixed cylindrical protrusions at the standard bearing location; one side reacts brake torque, the other reacts gear torque; hub bearings are located elsewhere. A torque lever is added only if the clamp slips. | — | — |
| D-09 | Design factors of safety 1.25 on yield, 1.4 on ultimate. | — | NASA protoflight factors for metallic structures; valid because static strength is verified by proof test. |
