# Testing and simulation results

## Evidence source

The results below are transcribed from the simulation-results image supplied with the project materials. The image explicitly states that the results are from a simulation and are not a physical bench test.

## Reported simulation states

| Condition | Simulated LEDs | Expected label | Reported outcome |
|---|---|---|---|
| All OK | Red + Green | Red + Green | Pass |
| Earth faulty | Red only | Red only | Pass |
| Neutral faulty | Green only | Green only | Pass |
| L and N reversed | Red + Yellow | Red + Yellow | Pass |
| Live faulty | None | None | Pass |

## Other values reported by the simulation summary

- Input range evaluated: 180 V to 270 V.
- Simulated peak LED current: approximately 6.9 mA.
- Simulated average LED current: approximately 2.2 mA.
- Estimated dissipation for each conducting 47 kΩ resistor: approximately 0.55 W.

These values are simulation-reported. They have not been independently measured or validated on a physical prototype.

## Important engineering observations

1. The simulation summary warns that a 1/4 W resistor would be operated above its rating in the stated condition.
2. The later circuit image labels the diodes as 1N4007, while the initial simulation image labels them as 1N4004.
3. The simulation summary notes that diode orientation affects whether the reported LED mapping is reproduced.
4. The supplied material does not provide a physical test setup, calibrated instruments, measured waveforms, thermal measurements, or a safety assessment.

## Physical test status

**No physical bench-test result is claimed in this repository.**

Do not perform live-mains testing. A safe test plan must be developed around an isolated, current-limited low-voltage source and reviewed by a qualified electrical professional.
