# Refrigerator Electronics — Reverse Engineering & Repair

A collection of real-world case studies involving refrigerator and freezer electronics: fault diagnosis, component-level repair, PCB tracing, circuit analysis and reverse engineering.

These are not factory service manuals. The material is based on actual boards that came to my workbench, photographs, measurements, experiments and, where necessary, schematics reconstructed by hand.

## How it all started

For the past five years, I have been living in a village. In a rural community, people who can fix things are always in demand.

It all began when I invited a refrigerator technician to repair my own refrigerator. Since we already had the appliance apart, I decided to take the opportunity to replace the triac controlling its fan on the electronic board.

The technician noticed that I could work with electronics at the component level. His own area of expertise was the electrical and refrigeration systems rather than electronic circuit repair, so he started bringing me refrigerator control boards from time to time.

What began as a small repair on my own refrigerator gradually turned into an unexpected second occupation alongside my main work as a software developer. And since I already enjoyed reverse engineering electronic devices, these repairs became a good opportunity to investigate circuits that I might otherwise never have encountered.

This section is the result: nine documented cases so far, with more to come.

## Case studies

The individual case descriptions are written in Russian. The links below lead to the corresponding project directories and their detailed documentation.

| # | Device / board | Case study |
|---:|---|---|
| 1 | [ATLANT — A46E02-M1](./1.ATLANT-A46E02-M1/) | TOPBAND control board with a MIP532-based switching power supply and semiconductor load switching. An early case retained primarily as a photographic reference; the original fault and repair details have not survived. |
| 2 | [Bosch — 9708050105](./2.Bosch-9708050105/) | A 1994 control board with aged electrolytic capacitors and heat-damaged PCB tracks. Reverse engineering of its unusual transformerless power supply based on the MC34063, component repair and thermal inspection. |
| 3 | [Samsung — DA92-00255B](./3.Samsung-DA92-00255B/) | Investigation of the fan speed regulation, tachometer feedback and temperature sensor circuits. The fan fault was traced to a contact in the fan itself, rather than the control board. |
| 4 | [Fagor — FE9J000A8](./4.Fagor-FE9J000A8/) | Electronic thermostat with a capacitive-dropper supply. A rectifier diode passed a standard multimeter test but exhibited abnormal reverse conduction at around 5 V. Replacing the rectifier diodes restored operation. |
| 5 | [Liebherr — MagicEye](./5.Liebherr-MagicEye/) | Failure of the control panel caused by contamination and corrosion around the MCU. Component removal, PCB cleaning, resistor replacement and reassembly restored operation. |
| 6 | [Samsung — CORE09-LED / DA41-00352A](./6.Samsung-CORE09-LED-DA41-00352A/) | An unresponsive user interface traced to leakage through two released push buttons. Investigation of the button scanning circuit and isolation of the defective buttons, which were subsequently replaced. |
| 7 | [Samsung — DA92-00123B](./7.Samsung-DA92-00123B/) | A switching power supply that experienced three destructive TOP245PN failures. The refrigerator returned to service after component replacement, but the exact cause of the original repeated failures remains unresolved. |
| 8 | [Whirlpool — WV1843 A+NFX](./8.Whirlpool-WV1843A+NFX/) | Cyclic controller resets, a capacitive-dropper supply and an unusual relay switching topology. Circuit reconstruction, supply current calculations and low-mains-voltage tests; improved bench performance after replacement of the dropper capacitor. |
| 9 | [Arçelik — KIK G08 / EP6195R-8](./9.Arcelik-KIK-G08-EP6195R-8/) | Investigation of a three-phase compressor inverter built around a Renesas RX111 MCU and an Infineon gate driver. Reconstruction of the IGBT bridge and current-sensing circuits. The fault could not be conclusively located, and a replacement board was purchased. |

## What is documented

The content varies from case to case. Depending on the board and the circumstances of the repair, a project may include:

- High-resolution PCB photographs, including microscope panoramas.
- Identification of boards, controller ICs, power components and compatible appliance models.
- PCB tracing projects in Sprint Layout and reconstructed schematics in sPlan and SVG.
- Circuit operation notes, electrical calculations and analysis of unusual design decisions.
- Diagnostic observations, measurements, oscilloscope traces and bench-test results, where available.
- Repair procedures, component substitutions and their supporting rationale.
- Links to datasheets, service manuals and relevant technical discussions.

## Beyond component replacement

The most interesting cases are often the ones in which a faulty component is not immediately obvious. A diode that passes a multimeter test, a push button that leaks current when released, or a normally functioning power supply that becomes unstable under particular operating conditions can all require a deeper understanding of the circuit.

For me, repair and reverse engineering go hand in hand. Rather than simply replacing a board or a suspicious component, I try to understand how the circuit works, what the controller is monitoring, and why the observed fault occurs.

Not every investigation ends with a successful repair or an established root cause. Some of the boards were brought to me without the appliance itself, making it impossible to reproduce all operating conditions. The archive therefore includes unsuccessful attempts, incomplete investigations and cases where the fault was ultimately found outside the electronic module.

These are worth documenting too: a reconstructed schematic, a verified measurement or an eliminated hypothesis may be useful in a future repair even when the original problem remains unresolved.

## Documentation and safety

The schematics are manually reconstructed and may be incomplete or contain inaccuracies. PCB tracing projects are intended for circuit analysis and repair, not for manufacturing replacement boards.

Many of these boards contain non-isolated mains-powered circuits and high-voltage DC links. The information is intended for educational and repair purposes; verify the circuit independently and use appropriate electrical safety precautions.

[← Back to the main repository documentation](../README.md)
