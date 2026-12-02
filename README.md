# PLC-Based Automated Paint Mixing and Dispensing System

## Project Overview

Designed and implemented a PLC-based automated paint mixing and dispensing system integrating electrical control, mechanical components, fluid-handling mechanisms, and a Human-Machine Interface (HMI).

The system dispenses predetermined quantities of two base colors and subsequently mixes them using a motor-driven paddle to produce a selected shade.

[View the full technical report (PDF)](documentation/paint-mixer-report.pdf)

## Project Demonstration

[Watch the automated paint mixer in operation (MP4)](paint-mixer-demo.mp4)

## Hardware Components

| Component | Specification |
|---|---|
| Controller | CLICK PLC |
| User interface | HMI with RS-232 communication |
| Peristaltic pumps | Two 12 V DC pumps |
| Nominal pump flow rate | 60 mL/min per pump |
| Mixing motor | 6 V DC motor |
| Main power supply | 24 V DC |
| Voltage regulation | DC-DC buck converters |
| Container detection | Mechanical switch |
| Mixing paddle | Custom 3D-printed design |

## System Architecture

The system consists of four primary subsystems:

- **Control:** CLICK PLC executing ladder logic.
- **User interface:** HMI for recipe selection and system operation.
- **Electrical:** Multi-voltage power distribution and relay-based load control.
- **Mechanical:** Peristaltic pumps, fluid reservoirs, mixing container, and motor-driven paddle.

## Electrical Design

- Implemented a 24 V DC primary power distribution system.
- Used DC-DC buck converters to supply the 12 V pumps and 6 V mixing motor.
- Integrated relay-based switching for actuator control.
- Incorporated container-detection feedback into the control system.
- Selected electrical components based on system voltage and current requirements.

### Electrical schematic

![Electrical schematic](images/electrical-schematic.png)

<details>
<summary>Power distribution diagram</summary>

![Power distribution](images/power-distribution.png)

</details>

## PLC Programming

Developed ladder logic to coordinate the automated dispensing and mixing process.

The programmed sequence includes:

1. User selects the desired paint recipe.
2. The system verifies container presence.
3. Both pumps dispense paint according to their respective timer setpoints.
4. The mixing motor activates after both dispensing timers finish.
5. The system completes the mixing cycle and resets for subsequent operation.

Stop and reset functionality was incorporated to interrupt operation and return the system to its initial state.

<details>
<summary>PLC ladder logic and container detection</summary>

**Container detection**

![Container detection](images/container-detection.png)

**Pump control**

![Pump ladder logic](images/pump-ladder-logic.png)

**Mixer control**

![Mixer ladder logic](images/mixer-ladder-logic.png)

**Cycle completion**

![Completion logic](images/completion-logic.png)

</details>

### HMI Integration

<details>
<summary>HMI programming, button configuration and tag database</summary>

![HMI programming](images/hmi-programming.png)

![HMI button configuration](images/hmi-button-configuration.png)

![HMI tag database](images/hmi-tag-database.png)

</details>

## Paint Recipe Calculations

Using the nominal pump flow rate of 60 mL/min, each pump theoretically dispenses 1 mL per second.

For a target mixture volume of 50 mL:

| Recipe | Pump 1 | Pump 2 | Target Volume |
|---|---|---|---|
| Orange 1 | 15 s | 35 s | 50 mL |
| Orange 2 | 25 s | 25 s | 50 mL |
| Orange 3 | 35 s | 15 s | 50 mL |

These values represent theoretical dispensing quantities. Actual volumes require experimental flow-rate calibration.

## Mechanical Integration

Collaborated on the development of a custom 3D-printed mixing paddle and integrated the pumps, reservoirs, motor, and supporting mechanical structure with the electrical control system.

### Mechanical design

![Mixing paddle CAD](images/paddle-cad.png)

![Mixing support](images/mixing-support.png)

## Testing and Troubleshooting

The completed prototype demonstrated automated paint dispensing and PLC-controlled motor activation.

Mechanical challenges encountered during testing included:

- Intermittent mixing-paddle attachment failure.
- Motor wiring becoming disconnected.
- Mechanical interference during mixing.

These challenges highlighted the importance of mechanical reliability, electrical strain relief, and system-level integration.

## Future Improvements

- Calibrate pump flow rates for accurate dispensing.
- Implement a more reliable motor-to-paddle coupling.
- Improve motor wiring and strain relief.
- Measure actuator startup currents.
- Verify paint volume accuracy and color repeatability.

## Technical Skills Demonstrated

- PLC programming and ladder logic
- HMI integration
- Industrial automation
- Electrical component selection
- DC power distribution
- Relay-based motor control
- Sequential control and interlocks
- Hardware troubleshooting
- Electromechanical system integration
- Rapid prototyping

## Project Documentation

- [Full technical report (PDF)](documentation/paint-mixer-report.pdf)
- [Technical images and diagrams](images/)
