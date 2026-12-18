# Component list and verification notes

This list records only the components visible in the supplied circuit references. It is not a complete, approved bill of materials and must not be used as a mains construction guide.

| Item | Marking / description in supplied references | Notes |
|---|---|---|
| Switch | DPDT switch | Contact arrangement and ratings are not specified. |
| LED 1 | Red LED | Indicator branch shown in the reference. |
| LED 2 | Yellow LED | Indicator branch shown in the reference. |
| LED 3 | Green LED | Indicator branch shown in the reference. |
| Diodes | 1N4004 in the initial simulation image; 1N4007 in the later circuit reference | **Mismatch:** confirm the actual fitted diode and update the schematic/BOM. |
| Resistors | 47 kΩ, three branches | Simulation summary estimates approximately 0.55 W dissipation for each conducting resistor. A suitable power rating and thermal design have not been verified. |
| Supply shown in simulation | 230 V RMS, 50 Hz AC | Hazardous mains-level voltage; do not reproduce as a student breadboard circuit. |


## Safety

The schematic references line, neutral, and earth and shows a 230 V RMS source. This is hazardous. Do not infer that the circuit is safe because it has resistors and LEDs. Any mains-connected design requires qualified review of isolation, component ratings, thermal behavior, fault protection, enclosure, and applicable electrical standards.
