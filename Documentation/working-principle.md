# Working principle

## Circuit blocks

The supplied circuit reference shows:

- A DPDT switch representing different line-connection states.
- Three indicator branches for red, yellow, and green LEDs.
- A series diode and 47 kΩ resistor in each shown indicator path.
- Line, neutral, and earth pad labels in the later circuit-reference image.

The diodes are shown with different part markings across the supplied references: 1N4004 in the initial simulation schematic and 1N4007 in the later drawing. The physical component must be checked; the repository does not assume which part is fitted.

## Intended simulation indication table

The supplied simulation summary reports the following mapping:

| Condition label in simulation | LEDs reported as ON |
|---|---|
| All OK | Red and Green |
| Earth faulty | Red only |
| Neutral faulty | Green only |
| L and N reversed | Red and Yellow |
| Live faulty | None |

The table reproduces the simulation report's labels. It does not independently establish the electrical behavior of a real installation or prove that a detected condition is safe.

## Interpretation and limitations

This is an indicator concept, not a calibrated measurement instrument. An LED state alone cannot establish conductor identity, absence of voltage, continuity, earth integrity, or safe isolation. A no-LED condition must never be interpreted as proof that a circuit is de-energized.

The circuit shown references mains voltage. Do not build or test it directly on 230 V AC. Any educational demonstration should use a suitably isolated, current-limited low-voltage setup designed and reviewed by a qualified person.
