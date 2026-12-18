# Basic AC Fault Line Detector

A basic indicator-based AC line fault detection concept that uses a DPDT switch, rectifier diodes, current-limiting resistors, and three LEDs to indicate selected line conditions.

> **Important safety notice**
>
> The supplied schematic is drawn around a **230 V RMS, 50 Hz AC mains source**. Mains voltage can cause fatal electric shock, burns, fire, or equipment damage. This repository is documentation of the supplied circuit concept and its simulation—not a construction guide, certified design, or approval to connect the circuit to live mains.
>
> Do not assemble, probe, modify, or test this circuit on live mains or on a breadboard. Any physical evaluation must be redesigned for safe isolation and reviewed and supervised by a qualified electrical professional. Use an isolated, current-limited, low-voltage test arrangement for student demonstrations. Never use protective earth as a normal current-return path.

## Project overview

The project explores a simple visual indication method for selected AC line conditions. The supplied concept uses three indicator branches:

- **Red LED**
- **Yellow LED**
- **Green LED**

A DPDT switch changes the simulated connection condition. The expected indicator combinations are documented in the supplied simulation report.

The project is intentionally described as a **basic line-condition indicator concept**. It should not be treated as a certified line tester, protective relay, fault-location instrument, or substitute for proper electrical test equipment.

## Project objectives

1. Document the circuit concept and its indicator branches.
2. Explain the intended LED indications for the simulated conditions.
3. Record the simulation observations and limitations.
4. Keep the circuit reference, component notes, and test evidence organized.
5. Identify electrical safety and design-review requirements before any physical implementation.

## Circuit reference

The supplied circuit reference is available here:

![Circuit reference](Hardware/final-circuit-reference.png)

The image labels the line, neutral, and earth pads and shows three LED/diode/resistor branches. Some component markings differ between supplied images. In particular, one image labels the diodes as **1N4007**, while the initial simulation schematic labels them as **1N4004**. Verify the actual fitted parts and the final schematic before documenting a physical bill of materials.

## How the indication is intended to work

The supplied simulation report describes these expected states:

| Simulated condition | Simulated LED indication |
|---|---|
| All OK | Red + Green |
| Earth faulty | Red only |
| Neutral faulty | Green only |
| Live and neutral reversed | Red + Yellow |
| Live faulty | No LEDs |

These are the labels and outcomes reported by the supplied simulation. They are not proof that a physical circuit will reliably detect these conditions in a real installation.

See [Documentation/working-principle.md](Documentation/working-principle.md) and [Documentation/testing-results.md](Documentation/testing-results.md).

## Repository contents

```text
basic-fault-line-detector/
├── README.md
├── Hardware/
│   ├── final-circuit-reference.png
│   └── component-list.md
├── Documentation/
│   ├── project-overview.md
│   ├── working-principle.md
│   └── testing-results.md
├── Images/
│   ├── simulation-webpage.png
│   └── simulation-results.png
├── Videos/
│   └── demo-link.md
└── .gitignore
```

## Hardware and software

The supplied circuit images identify or show the following items:

- DPDT switch
- Red, yellow, and green LEDs
- 1N4004 / 1N4007 diodes (marking differs between supplied references; verify)
- 47 kΩ resistors
- AC source shown as 230 V RMS, 50 Hz in the simulation


## Simulation evidence

The supplied simulation summary reports that all five listed states matched the project's labels. The summary also reports a simulated operating range of 180–270 V and estimated resistor dissipation of approximately 0.55 W for each conducting 47 kΩ resistor.

These are **simulation-reported values**, not independently measured physical results. The simulation webpage and its summary are included in the `Images/` folder for traceability.

## Current limitations

- Simulation results have not been confirmed by documented physical bench measurements.
- The exact diode part fitted in the physical circuit is not confirmed by the supplied images.
- The resistor power rating and thermal behavior require a proper engineering review.
- Mains isolation, enclosure, creepage/clearance, fusing, transient protection, and fault-current behavior are not established by the supplied material.
- The circuit's indication logic must not be relied upon to establish that a conductor is safe to touch or that an installation is compliant.

## Future improvements

- Review and redesign the concept around an isolated, low-voltage demonstration supply.
- Verify component part numbers and ratings against manufacturer datasheets.
- Add a reviewed schematic with explicit connector and test-point labels.
- Document repeatable low-voltage test cases and measured results.
- Evaluate false indications, component tolerances, and failure modes.
- Obtain qualified electrical safety review before any mains-connected prototype is considered.

## Project status

**Documentation stage:** circuit reference and simulation observations documented.

**Physical validation:** not established by the supplied evidence.

## Contributors

Add the names of the actual project contributors here.

## Disclaimer

This project is provided for educational documentation. It is not a certified electrical safety device, installation tester, or protective device. Do not use it to make decisions about the safety of electrical wiring.
