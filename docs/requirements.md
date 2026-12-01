# Design Criteria Review: Unicycle Hub

Responsible Engineer: Joshua Smith
System: Unicycle Hub
Date: 2026-11-26
Status: Requirements complete (2026-11-27)

## Requirements

| # | Requirement | Value | Unit | Type | Parent | Justification | Source | Verification | Notes |
|---|---|---|---|---|---|---|---|---|---|
| 1 | The rider shall be able to select gear ratio and drive mode without using hands. | N/A | N/A | Functional | — | In keeping with the spirit of a unicycle. | User | Demonstration | Current concept: separate axial button for each selection (cf. Schlumpf hub). |
| 2 | The hub shall allow gear ratio and drive mode to be selected independently. | N/A | N/A | Functional | — | Different slopes and riding conditions require different combinations of gear ratio and drive mode. | User | Demonstration | Four states: direct-1:1, direct-geared, coast-1:1, coast-geared. |
| 3 | The hub shall provide two gear ratios: 1:1 and one overdrive ratio. | 1:1, ≥ 1:1.44 | N/A | Functional | 6 | Two-speed hub. | User | Inspection | Minimum overdrive ratio from Req 6 (36 in wheel, 130 rpm, 20 mph). Final ratio TBR. |
| 4 | The hub shall provide two drive modes: direct (fixed) and coast (freewheel). | N/A | N/A | Functional | — | Dual-drive hub. | User | Demonstration | |
| 5 | The rider shall be able to change gear ratio while riding. | N/A | N/A | Functional | — | Necessary for increasing unicycle viability as a means of transport. | User | Demonstration | |
| 6 | In its fastest configuration, the hub shall enable a riding speed of 20 mph at a cadence of no more than 130 rpm. | 20 @ ≤130 | mph @ rpm | Performance | 11 | Top speed for transport; peak power in trained cyclists occurs around 110–135 rpm. | User; [6] | Analysis | Fastest configuration: overdrive ratio on the largest supported wheel (36 in). Gives i ≥ 1.44. |
| 7 | The hub shall operate over an ambient temperature range of 32–100 °F in dry conditions. | 32 – 100 | °F | Constraint | — | Will be riding in fair-weather conditions. | User | Analysis | |
| 8 | The hub shall prevent ingress of dust and water splash into its internal mechanisms. | N/A | N/A | Constraint | — | Prevents dust and water from corroding internal mechanisms. | User | Inspection | |
| 9 | The hub shall be designed for a maximum rider mass of 90 kg. | 90 | kg | Constraint | — | Rider mass on which ISO 4210 mountain-bicycle loads are based. | [5] §4.3 Table 1 | Analysis | 198 lb. |
| 10 | The hub shall accept crank lengths from 100 mm to 170 mm. | 100 – 170 | mm | Interface | — | Supported crank length range. | User | Inspection | 170 mm governs pedal torque. |
| 11 | The hub shall accept wheel sizes from 26 in to 36 in. | 26 – 36 | in | Interface | — | Supported wheel size range; matches the wheel sizes for which 125 mm COTS frames are available (Req 23). | User; [8]; [9] | Inspection | 36 in governs Req 6 and Req 14. |
| 12 | The hub shall withstand a static pedal torque of 255 N·m, in either rotational direction, without fracture or loss of drive or braking, in every gear and mode. | 255 | N·m | Performance | 10 | Static torque derived from the ISO 4210 drive-system and back-pedal brake static strength tests. | [5] §4.4.1; [2] §4.5; [1] §4.12.6, §4.6.7.2 | Test | Derived from ISO's 1500 N (337 lbf) vertical pedal force with the crank horizontal, applied at the longest supported crank, 170 mm (Req 10). |
| 13 | The hub shall withstand 50,000 cycles of a 216 N·m pedal torque without crack initiation. | 216 | N·m | Performance | 10 | Cyclic torque derived from the ISO 4210 mountain-bicycle crank assembly fatigue test. | [5] §4.6.2 Table 2; [1] §4.12.7 | Analysis | Derived from ISO's 1800 N (405 lbf) vertical pedal force with the crank at 45°, 50,000 cycles per side, applied at the longest supported crank, 170 mm (Req 10). |
| 14 | The hub-to-frame torque reaction shall withstand a static torque of 457 N·m without failure. | 457 | N·m | Interface | 3, 10, 11, 12, 16 | Brake and overdrive gearing both react torque against the COTS frame attachment. Brake reaction from the ISO 4210 static brake-torque test for hub brakes (fork), applied by analogy; gear reaction from torque equilibrium and power balance across the gearset. | [3] §5.6.2; [1] §4.9.8.1; Derived | Analysis | Governing case: brake reaction, 1000 N at ½ wheel diameter, 36 in wheel (Req 11). Gear reaction: 78 N·m (TBR) static, from Req 12 at 170 mm crank and i = 1.44, increasing with i; 66 N·m cyclic, 50,000 cycles (Req 13); zero in 1:1. Brake and gear reactions do not occur together. Current concept: frame clamps onto frame-fixed cylindrical protrusions where the bearings normally go; one side reacts brake torque, the other reacts gear torque. Hub bearings are located elsewhere. Torque lever added if the reaction causes slipping. |
| 15 | The hub shall withstand a 370 N lateral force applied at the rim without yielding. | 370 | N | Performance | — | ISO 4210 mountain-bicycle wheel static strength. | [4] §4.2 Table 1; [1] §4.10.3 | Analysis | 83 lbf. ISO limit for the whole wheel: ≤ 1.0 mm permanent deformation at the rim. |
| 16 | The hub shall provide braking in coast mode in both gear ratios. | N/A | N/A | Functional | 4 | Coast mode cannot slow the rider by back-pressure; ISO requires a back-pedal brake to function in any gear. | User; [1] §4.6.7.1 | Demonstration | In direct mode, braking is by back-pressure through the drive. Brake actuated by reverse pedal force. |
| 17 | In coast mode, the brake shall produce at least 260 N of braking force at the tire with a reverse pedal force of no more than 350 N. | 260 | N | Performance | 16 | ISO 4210 mountain-bicycle rear-brake performance value (dry). | [1] §4.6.8.1.3 Table 2; [2] §4.6.5.7 | Analysis | 58 lbf. ISO value is normalized to 100 kg total mass. Wet values omitted per Req 7. |
| 18 | Braking force at the tire shall be proportional to reverse pedal force within ±20 %. | 20 | ± % | Performance | 16 | ISO 4210 smooth, safe-stop (linearity) requirement for back-pedal brakes. | [1] §4.6.8.2; [2] §4.6.4, §4.6.5.3 | Analysis | |
| 19 | The crank shall rotate no more than 60° between the drive and brake positions. | 60 | ° | Performance | 16 | ISO 4210 back-pedal brake requirement. | [1] §4.6.7.1 | Inspection | |
| 20 | The brake shall retain at least 60 % of its braking performance after absorbing 75 Wh of braking energy in 15 min. | 75 | Wh | Performance | 16 | ISO 4210 mountain-bicycle hub/disc brake heat resistance. | [2] §4.7 Table 1; [1] §4.6.9 | Analysis | |
| 21 | Under overload, the hub shall fail first in user-replaceable components. | N/A | N/A | Constraint | — | Reduces repair cost and downtime. | User | Analysis | |
| 22 | The hub shall accept ISIS cranks. | ISIS | N/A | Interface | — | Standard splined crank interface on quality unicycle hubs; stronger than square taper and widely available across the Req 10 crank range. | User; [7] | Inspection | |
| 23 | The hub's frame attachment points shall be spaced 125 mm center to center. | 125 | mm | Interface | — | Maximizes internal space for the mechanism. Established unicycle standard with COTS frames available. | User; [8]; [9] | Inspection | 125 mm COTS frames: Nimbus Hatchet (26–29 in), Nimbus Oracle (32–36 in). |
| 24 | Each hub frame attachment point shall be a cylinder 42 mm in diameter and 12 mm wide. | 42 × 12 | mm | Interface | 23 | Matches the standard 42 mm × 12 mm bearing housings of COTS frames, so the frame clamps on without modification. | [8]; [9] | Inspection | Frame-fixed protrusions occupy the standard bearing location; hub bearings are located elsewhere. |
| 25 | Hub structural components shall have a design factor of safety of 1.25 on yield and 1.4 on ultimate, applied to the loads in Req 12 and Req 14. | 1.25 / 1.4 | N/A | Constraint | 12, 14 | NASA protoflight-approach factors for metallic structures; valid because Req 12 is verified by static proof test. | [10] | Analysis | Fatigue (Req 13) is checked separately. |
| 26 | The hub shall have 36 spoke holes. | 36 | holes | Interface | 11 | Unicycle standard; 36-hole rims are available across the full wheel range (Req 11). | User; [11]; [12]; [13]; [14] | Inspection | 36H rims: Nimbus Dominator2 (26, 27.5, 36 in), KH Freeride (27.5, 29 in), Velocity Blunt 35 (32 in). Fat and carbon rims are mostly 32H. |
| 27 | The hub flanges shall accept 14 g (2.0 mm) J-bend spokes. | 14 | gauge | Interface | — | Standard unicycle spoke size, so wheels can be built with common parts. | User | Inspection | |

## References

| Ref | Source | Link |
|---|---|---|
| [1] | ISO 4210-2:2023, Cycles — Safety requirements for bicycles — Part 2: Requirements for city and trekking, young adult, mountain and racing bicycles | — |
| [2] | ISO 4210-4:2014, Cycles — Safety requirements for bicycles — Part 4: Braking test methods | — |
| [3] | ISO 4210-6:2023, Cycles — Safety requirements for bicycles — Part 6: Frame and fork test methods | — |
| [4] | ISO 4210-7:2023, Cycles — Safety requirements for bicycles — Part 7: Wheel and rim test methods | — |
| [5] | ISO 4210-8:2023, Cycles — Safety requirements for bicycles — Part 8: Pedal and drive system test methods | — |
| [6] | Rouvy. Cycling cadence: optimal RPM guide. | https://rouvy.com/en/blog/cycling-cadence-optimal-rpm-guide |
| [7] | Unicycle.com. Square Taper Cranks (a.k.a. Cotterless) vs. ISIS Cranks. | https://www.unicycle.com/blog/square-taper-cranks-aka-cotterless-vs-isis-cranks/ |
| [8] | Unicycle.com (UK). Nimbus Oracle Disc Unicycle Frame (bearing spacing by wheel size). | https://www.unicycle.uk.com/nimbus-oracle-disc-unicycle-frame.html |
| [9] | Unicycle.com. 26" Nimbus Hatchet Frame (125 mm bearing spacing). | https://unicycle.com/26-nimbus-hatchet-frame-grey-42mm |
| [10] | NASA-STD-5001B w/Change 3 (2022). Structural Design and Test Factors of Safety for Spaceflight Hardware. Table 1. | https://standards.nasa.gov/standard/nasa/nasa-std-5001 |
| [11] | Unicycle.com. Nimbus 26" Dominator2 Rim (36 hole). | https://www.unicycle.com/nimbus-26-dominator2-rim/ |
| [12] | Kris Holm. Rims (27.5" and 29" Freeride, 36 hole). | https://krisholm.com/en/gear/component/rims |
| [13] | Unicycle.com. Velocity 32" Blunt 35 Rim (36H). | https://www.unicycle.com/velocity-32-blunt-35-rim-36h/ |
| [14] | Unicycle.com. Nimbus 36" Dominator2 Rim (36 hole). | https://www.unicycle.com/nimbus-36-dominator2-rim-black/ |
| User | Decision by responsible engineer | |
| Derived | Derived from the parent requirements listed in the Parent column | |
