# Mini Encabulator – PCB Design

## Overview

The Mini Encabulator is a microcontroller-based PCB project designed using **KiCad**. It uses an ATtiny85 microcontroller to control an LED, with its operation determined by a push button and a potentiometer.

The circuit performs two primary functions:
- Blinks an LED when the user presses and holds the push button.
- Adjusts the LED blinking rate according to the potentiometer position.

The project covers the complete PCB design workflow, from schematic development and component selection to PCB layout, routing, and Gerber generation.

## Features

- ATtiny85-based control circuit.
- Push-button input with hardware debouncing.
- Potentiometer-based blinking-rate adjustment.
- LED output with current-limiting resistor.
- Regulated 5V power supply using an LM1117 voltage regulator.
- AVR ISP programming interface.
- Custom PCB layout with front and back copper layers.
- Gerber and drill file generation for PCB fabrication.

## Components Used

| Component | Purpose |
|---|---|
| ATtiny85 | Main microcontroller |
| LM1117-5.0 | 5V voltage regulator |
| MBR0520 | Reverse-current protection |
| Push button | User input |
| Potentiometer | Blinking-rate adjustment |
| LED | Visual output |
| Resistors | Current limiting and pull-up |
| Capacitors | Filtering and debouncing |
| AVR ISP header | Microcontroller programming |
| Connectors | External power and peripheral connections |

## Working Principle

The circuit is powered through an input connector. The LM1117 voltage regulator provides a regulated 5V supply to the ATtiny85 and other circuit components.

When the push button is pressed, the microcontroller starts generating pulses to control the LED. The potentiometer provides an adjustable analog voltage to an ADC input of the ATtiny85, allowing the microcontroller to vary the LED blinking frequency.

An RC network is connected to the push-button input to reduce unwanted transitions caused by mechanical button bouncing.

## PCB Design Workflow

The PCB was designed using **KiCad**, following these stages:

1. **Schematic Design:** Created the circuit schematic and established electrical connections between the microcontroller, power supply, and peripheral components.
2. **Component Association:** Assigned suitable footprints to all schematic symbols.
3. **PCB Layout:** Imported the footprints into the PCB editor and arranged the components.
4. **Board Design:** Defined the PCB outline, mounting holes, connector labels, and silkscreen information.
5. **Routing:** Connected the components using copper tracks on the front and back copper layers.
6. **Ground Plane:** Added copper zones and ground stitching vias.
7. **Design Verification:** Checked the PCB layout and electrical connections before fabrication.
8. **Gerber Generation:** Exported Gerber and drill files for PCB manufacturing.

## Software Used

- **KiCad:** Schematic capture and PCB layout.
- **Gerber Viewer:** For inspecting manufacturing output files.

## Repository Structure

```text
Mini-Encabulator/
│
├── Schematic/
│   └── Circuit schematic files
│
├── PCB/
│   └── PCB layout files
│
├── Gerber/
│   └── Drill files
│
└── README.md
```

*Adjust the folder names to match the actual files in the repository.*

## Manufacturing Files

The Gerber files and NC drill files generated from KiCad are included in the repository for PCB fabrication.

These files provide the manufacturing information required by a PCB fabrication service.

## Learning Outcomes

- Gained practical experience with schematic capture and PCB layout.
- Learned component footprint assignment and PCB routing.
- Understood the importance of ERC and DRC checks.
- Worked with copper zones, vias, and ground stitching.
- Learned to generate Gerber and drill files for PCB manufacturing.

## Conclusion

This project provided hands-on experience in designing a complete microcontroller-based PCB using KiCad. It helped develop practical skills in circuit design, component selection, PCB layout, routing, and preparation of manufacturing files.
