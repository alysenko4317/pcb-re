# HP PowerWise 1000 (C4277A) On-Line UPS – Reverse Engineering

Reverse engineering of a mid-1990s **HP PowerWise 1000 (C4277A)** on-line (double-conversion) UPS with electronics designed by Astec Custom Power.

The schematics were originally traced around 2016 by examining the physical PCBs directly, before I started using PCB photographs and digital trace reconstruction in my later projects. This repository preserves that work together with editable sPlan sources, schematic previews, internal photographs, and historical and component documentation. The aim is to help with repair, study and further reverse engineering of this uncommon UPS.

These are independently reconstructed circuits, not factory service drawings or PCB manufacturing files.

## Device identification and historical background

[![HP PowerWise 1000 rear panel](./_img/back_side.jpg)](./_img/back_side.jpg)

The nameplate identifies this unit as HP C4277A, the 230 V version of the PowerWise 1000. Several PCBs carry the ASTEC logo and a 1994 copyright; the rear panel bears a CE 95 marking. These indicate a design and production era around 1994–1995, rather than the exact manufacture date of this unit.

| Parameter | Value / evidence |
|---|---|
| Manufacturer / brand | Hewlett-Packard |
| Model / product number | PowerWise 1000 / C4277A |
| Topology | On-line double conversion |
| Rated output | 1000 VA / 700 W |
| AC input | 220 / 230 / 240 V, 50 Hz, 6 A max. (nameplate) |
| AC output | 220 / 230 / 240 V, 50 Hz, selectable; rated load PF 0.7 |
| Battery system | Four series-connected 12 V sealed lead-acid batteries; 48 V nominal |
| External battery connector | 54 V DC, 1.5 A charging; 48 V DC, 20 A discharging (rear label) |
| Outputs | Three IEC outlets, 1000 VA / 700 W combined |
| Communications | DB-25 COMM PORT, modular BATT COMM, 8-position OPTION SWITCH |
| PCB design markings | ASTEC CUSTOM POWER (S) PTE LTD / ACP(S), © 1994 |
| Manufacture | Malaysia (nameplate) |

The [aftermarket battery listing](https://www.osibatteries.com/hewlett-packard-powerwise-1000-ups-system-battery) specifies four 12 V / 7 Ah SLA batteries; this is not proof of the original battery capacity. For a 48 V / 7 Ah pack the nominal stored energy would be 336 Wh, before discharge-rate and conversion losses. At 700 W output, ideal battery current is 14.6 A at 48 V, or about 17.2 A at an illustrative 85% efficiency; it rises as battery voltage falls. Actual efficiency and runtime were not measured.

The [HP-UX Workstation Hardware Compatibility List, July 23, 1998, printed pp. 147–148](https://ftp.parisc-linux.org/docs/platforms/HP-UX_Workstation_HCL_980723_ng.pdf#page=149) independently confirms the model ratings and identifies the family:

| HP product number | Model | AC version | Rated output |
|---|---|---|---|
| C4275A/B | PowerWise 1000 | 120 V | 1000 VA / 700 W |
| C4277A/B | PowerWise 1000 | 230 V | 1000 VA / 700 W |
| C4276A/B | PowerWise 2100 | 120 V | 2100 VA / 1500 W |
| C4278A/B | PowerWise 2100 | 230 V | 2100 VA / 1500 W |

These identifiers are useful for locating documentation, not proof that boards or firmware are interchangeable. HP discontinued the PowerWise range on April 1, 1997 and transferred support to APC. The distinct PowerTrust line was not part of that transition. A [June 1995 PC Week review (Russian translation)](https://www.itweek.ru/infrastructure/article/detail.php?ID=77742) confirms continuous on-line operation and describes the management capabilities of the early 1 kVA PowerWise.

---

### Original Software Preservation

See [HP PowerWise Assistant — Software Preservation and Protocol Research](./powerwise-assistant.md) for archived installation media, original documentation, software identification, and future communication protocol research.

--- 

## Schematics

All schematics were drawn directly from the original boards.

### Power board

Files:

- `./schematics/power_board_ALL_IN_ONE.spl8`  
  Main **sPlan 8** project for the **power board schematic** (recommended, most up to date).

- `./schematics/power_board_ALL_IN_ONE.spl7`  
  Older **sPlan 7** version of the same schematic. Kept for compatibility with older sPlan installations.

- [power_board_ALL_IN_ONE.svg](./schematics/power_board_ALL_IN_ONE.svg) — vector export of the updated schematic, suitable for zooming and inspection without sPlan. The SVG is a visual export, not a netlist.

- `./schematics/sch_overview_power_board.jpg`  
  JPEG **overview of the power board schematic** – just for preview.

  [![Power board schematic overview](./schematics/sch_overview_power_board.jpg)](./schematics/power_board_ALL_IN_ONE.svg)

> Note: the JPEG overview may not always be perfectly in sync with the latest sPlan project.  
> The `.spl8` file should be treated as the **primary reference** for detailed work and updates.


#### Power conversion architecture

The SVG supports the following interpretation of the main power path. The diagram is functional, not a complete wiring diagram.

```mermaid
flowchart LR
    AC["AC mains"] --> F["Input EMI / switching"]
    F --> PFC["Dual-polarity boost rectifier"]
    PFC --> BUS["Split high-voltage DC link"]
    BAT["48 V battery"] --> DC["Push-pull DC-DC"]
    DC --> BUS
    BUS --> INV["IGBT half-bridge inverter"]
    INV --> LC["LC / output filtering"]
    LC --> OUT["AC output"]
```

Battery charging, bypass and the exact control algorithms are not fully reconstructed.

#### Mains rectifier and active PFC

The original notes identified the IRFPC50 section as a possible APFC circuit. The traced topology provides stronger evidence that this is a **split-bus, dual-polarity boost-type active rectifier (voltage-doubler PFC)**, rather than a conventional four-diode bridge followed by one boost switch.

X2 and X3 are the input line and neutral nodes. RL1 switches the input path; R58 (10 kΩ as drawn) bridges the relay contact and may provide a limited precharge path. L13 is the main input choke. D22 and D59 steer the two half-cycles into the switching branches around Q17 and Q19 (IRFPC50); D58 and D26 provide paths to the positive and negative rails. T3/T4 appear to sense switch current, while L9/L10 are annotated as four-turn windings on cores. CN1 carries Q17/Q19 control and associated feedback signals.

The neutral/common node is connected to the midpoint of the DC link in the drawing. This is characteristic of a voltage-doubler PFC architecture. The regulation law, switching frequency and sinusoidal input-current shaping still require confirmation from the control board or measurements. For a later illustration of the same architectural principle, see [Microchip voltage-doubler PFC topology, Figure 7-2](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/ReferenceManuals/11kW-Three-Phase-PFC-Demonstration-Application-Operation-Manual-DS70005637.pdf#page=21) (not an HP schematic).

#### Battery DC-DC converter

Q27–Q30 (four IRFP250 MOSFETs) form two parallel switch pairs driven by discrete transistor stages. T8 in this section has a centre-tapped primary connected to BAT+, with alternate primary ends switched towards BAT−. This is consistent with a high-frequency **push-pull step-up converter**, not a full bridge.

T6 and T7 appear to be primary current-sensing transformers. The centre-tapped high-voltage secondary has fast rectifier networks (D34/D34A, D35/D35A, D36, D37), with balancing resistors and capacitors across the series diodes. Coupled choke L16 feeds the positive and negative DC rails. The battery input includes F1 and C37 (1500 µF / 100 V as drawn). CN2 carries battery, enable, switch-drive and current-feedback signals.

Q31 (IRF840), L17, F3 and T9/T10 form an additional switching circuit connected to the battery branch. Its precise function, including possible charger involvement, is not established and should be studied together with the battery-related PCB.

#### Split high-voltage DC link

The red positive and blue negative rails share a green common midpoint. C14/C16 and C15/C19 are drawn as 330 µF / 450 V electrolytics, two in parallel on each side, giving approximately 660 µF per rail (330 µF equivalent across the two outer rails for a balanced arrangement).

The connector legends refer to +310 V and −310 V. These are original annotations, not verified operating setpoints. For a half-bridge producing an undistorted sine wave, 220 / 230 / 240 V RMS requires at least approximately 311 / 325 / 339 V peak relative to the midpoint, with additional headroom for regulation and losses. Thus ±310 V cannot be assumed to be the actual regulated bus voltage for all output settings. At the annotated ±310 V, the four capacitors would store about 63 J in total (E = ½CV² per rail).

The drawing also connects BAT− to the common node. Galvanic isolation between the battery and mains must not be assumed; common, protective earth and chassis are not interchangeable.

#### DC-AC inverter

Q7 and Q2 (IRGPF30F IGBTs) form a **half-bridge** across the split DC link. Their switching node feeds L14 and C33 (6 µF / 350 V as annotated), forming the principal LC output filter. D5/D6 provide freewheeling paths; additional diodes and capacitors provide commutation/clamping paths. T1/T2 appear to sense individual switch currents.

A noteworthy feature is the pair of separate **Astec AS3843** current-mode PWM circuits, IC821 and IC801, with discrete gate drivers, local supply rails and pulse-transformer coupling (T821/T801). Wave-shaping commands, timing, dead time and output regulation appear to depend on external control circuitry; it is not possible to infer the exact modulation algorithm or switching frequency from this drawing alone.

The [original IRGPF30F data sheet](https://static.chipdip.ru/lib/196/doc000196683.pdf) specifies a 900 V IGBT. Each half-bridge switch must block the total rail-to-rail voltage, not just one rail: about 620 V at the annotated ±310 V, before transient stresses.

CN3 carries fan control, AC output, DC-rail sensing, temperature and gate-driver-related signals. TS1/TS2 are annotated KTY81-120 temperature sensors. L15, C34 (X-type) and C35/C36 (Y-type) show a local output EMI network, distinct from the separate filter PCB.

#### Auxiliary gate-drive supplies

The lower schematic section around Q701 (IRFBE30), a multi-winding transformer and Q702/Q703 appears to be a self-oscillating switching converter. Secondary rectifiers D701–D704 and LC filters provide local voltages, including separately referenced Q7/Q2 gate-driver supplies. Its actual startup source, rail voltages and sequence have not been verified.

#### Scope and known transcription issues

The circuit includes the principal power path, local gate-drive, auxiliary supply, relay and sensing sections. It does not include the full separate EMI/relay board, charger-related modules or detailed control logic.

Review of the SVG identified several points to check against the physical PCB:

- T8 is reused for the battery step-up transformer and the auxiliary transformer.
- R20 appears twice with different values (75 Ω and 6.8 Ω); D31 and C705 also appear to identify more than one component.
- Values written as "mf" appear to mean µF rather than millifarads. Bare numeric capacitance values need unit verification.
- Some values and identifiers are incomplete (e.g. R* marked 6.8k?, R720, C713); L13/L14/L16 inductances and transformer winding data are not supplied.
- Connector legends such as ±310 V identify the monitored rails, but the traces include voltage dividers; they are not a verified statement of actual connector-pin voltages.

These are documentation ambiguities, not demonstrated hardware faults. Neither the master sPlan file nor SVG was changed during the README review.

The same schematic is also published here (original upload by the same author):

- **HP PowerWise 1000 On-Line UPS (power board) – Remont-AUD**  
  <https://remont-aud.net/load/drugaja_apparatura/vsjo_ostalnoe/hp_powerwise_1000_on_line_ups_power_board/247-1-0-84817>

---

### LED / front-panel board

Files:

- `./schematics/led_board.spl7`  
  **sPlan 7** schematic of the LED / front-panel board (indicators and buttons).

- `./schematics/sch_overview_led_board.jpg`  
  JPEG overview of the LED board schematic.

  [![LED board schematic overview](./schematics/sch_overview_led_board.jpg)](./schematics/sch_overview_led_board.jpg)

As with the power board, the JPEG is meant only as a **quick reference**; the sPlan file is the authoritative version. The photograph confirms two tactile switches (SW1, SW2), red and green LEDs, discrete transistor stages, an HD74HC02P logic IC (marking appears to be HC02) and a 13-pin CN201. The separate LED schematic was not supplied for this review; exact LED and button assignments remain to be checked.

---

## Internal photos

The `_img` folder contains a set of photos documenting the internals of HP PowerWise 1000.  
These document the boards and opposite sides of the same assembled UPS, not alternative hardware variants. The gallery retains the original JPEG paths in the repository.

### Gallery

> Click any thumbnail to open the full-size image.

#### Overall views and power section

| Back side | Side A | Side B | Top view | Auxiliary power / measurement board |
|----------|--------|--------|----------|-------------|
| [<img src="./_img/back_side.jpg" alt="Back side view" width="200">](./_img/back_side.jpg) | [<img src="./_img/side_A.jpg" alt="Side A view" width="200">](./_img/side_A.jpg) | [<img src="./_img/side_B.jpg" alt="Side B view" width="200">](./_img/side_B.jpg) | [<img src="./_img/up_view.jpg" alt="Top view" width="200">](./_img/up_view.jpg) | [<img src="./_img/pwr_board.jpg" alt="Auxiliary power and measurement board" width="200">](./_img/pwr_board.jpg) |

#### Control and interface boards

| Control board | Filter board | LED board | HD6473256P10 board | P87C550EBFFA board |
|--------------|--------------|-----------|--------------------|--------------------|
| [<img src="./_img/ctrl_board.jpg" alt="Control board" width="200">](./_img/ctrl_board.jpg) | [<img src="./_img/filter_board.jpg" alt="Filter board" width="200">](./_img/filter_board.jpg) | [<img src="./_img/led_board.jpg" alt="LED board" width="200">](./_img/led_board.jpg) | [<img src="./_img/HD6473256P10_board.jpg" alt="Control board with HD6473256P10" width="200">](./_img/HD6473256P10_board.jpg) | [<img src="./_img/P87C550EBFFA_board.jpg" alt="Control board with P87C550EBFFA" width="200">](./_img/P87C550EBFFA_board.jpg) |

### Board identification and distributed control architecture

Three different MCU-based boards are present in the same UPS. Their functions are inferred from placement, connectors and components; the controller schematics have not been traced.

| Board / photo | Identification and components | Likely function |
|---|---|---|
| [Power-control logic](./_img/ctrl_board.jpg) | ASTEC ©1994, PCB **042-61013800**; IC607 Motorola **MC68HC705B5CFN** (socketed PLCC), crystal marked 4.000, LM324/LM358/LM339-family analog ICs and CMOS logic | Conversion control, analog feedback, sequencing and protection |
| [Communications/interface](./_img/HD6473256P10_board.jpg) | Hitachi **HD6473256P10** (IC901, H8/3256), handwritten HP 119 label; PCF8582E-2 (IC905), MAX483 (IC906), DS1488N / MC1488P-marked line driver (IC908), 74HC logic; ASTEC ©1994 ACP | Serial communications, external interface and configuration |
| [Battery-related board](./_img/P87C550EBFFA_board.jpg) | ASTEC ©1994, PCB **042-61009200B** (as read from photo); Philips/Signetics **P87C550EBFFA** (IC1101), PCF8582E-2, MAX483, LM324N, LM358AN, fuse, BAT− terminal and power resistor | Battery measurement / charger-related control and communication |
| [Auxiliary power / measurement](./_img/pwr_board.jpg) | ASTEC ©1994, 1000-series reference designators, transformer, AS384x-marked IC1001 (suffix obscured), LM324/LM358, two JRC 4200D ICs, relay and magnetic components | Auxiliary power and analog instrumentation; this is not a full view of the main high-voltage PCB |
| [Mains filter / relay](./_img/filter_board.jpg) | Omron G7L-2A-P, AC 200–240 V coil, DPST normally open, 20 A contact ratings as marked; toroidal chokes and X2 capacitors (including 1 µF) | Filtering and AC switching; bypass wiring not traced |
| [LED/front panel](./_img/led_board.jpg) | ASTEC ©1994, two buttons, LED indicators, 13-pin CN201 | User interface |

The overall views show the main power PCB, large heatsink, transformers, electrolytics, ribbon cables and four-battery compartment.

The division of control among three different 1990s microcontroller architectures is particularly interesting:

- **MC68HC705B5** — Motorola M68HC05-family 8-bit MCU, OTP EPROM variant; [technical manual, Appendix C](https://www.nxp.com.cn/docs/en/data-sheet/MC68HC05B6.pdf) documents the memory map and bootstrap modes.
- **HD6473256P10** — Hitachi H8/300-family MCU, 48 KB program memory and 2 KB RAM; [H8/325 hardware manual](https://www1.futureelectronics.com/doc/RENESAS%20ELECTRONICS/HD6473258P10V.pdf).
- **P87C550EBFFA** — Philips 8051-family MCU, 4 KB EPROM, 128 bytes RAM, ADC and watchdog; [80C550/83C550/87C550 data sheet](https://www.keil.com/dd/docs/datashts/philips/8xc550_ds.pdf). Firmware revisions and readout-protection status are not established.

Both the H8 and Philips boards have serial EEPROM and differential-interface hardware. PCF8582E-2 is a 256-byte I²C EEPROM, plausibly used for configuration or calibration; MAX483 is a half-duplex RS-485/RS-422 transceiver. The exact inter-board and BATT COMM protocols remain unknown. The RS-232 line-driver marking on the H8 board supports the interpretation of an external serial interface. EEPROM contents would be useful in addition to MCU firmware dumps.

The pair of **NJM4200D analog multipliers** (JRC 4200D) on the auxiliary/measurement board is another interesting clue. These four-quadrant multipliers can perform multiplication and RMS-related computation. Their presence is consistent with analog voltage/current, power measurement or PFC reference generation in an era before inexpensive high-performance digital controllers; their specific roles are not yet established.

## Rear-panel configuration and communications

The [rear-panel photo](./_img/back_side.jpg) shows the following DIP-switch instructions:

| Switch | ON | OFF |
|---|---|---|
| S1 | Factory default settings | NVRAM settings |
| S2, S3 | See voltage table below | See voltage table below |
| S4 | Reserved | Reserved |
| S5 | Even parity | No parity |
| S6 | 9600 baud | 2400 baud |
| S7 | Unused | Unused |
| S8 | Site-wiring test disabled | Site-wiring test enabled |

| S2 | S3 | Output voltage |
|---|---|---|
| ON | ON | 230 V |
| ON | OFF | 220 V |
| OFF | ON | 240 V |
| OFF | OFF | 230 V |

The interaction with NVRAM settings has not been tested. Exact DB-25 wiring, serial framing beyond parity/baud and command protocol are unknown; connector shape is not sufficient to identify cable wiring. Transfer of support to APC does not imply compatibility with APC Smart-UPS protocols.

HP originally supplied **PowerWise Assistant** for configuration, event logging and shutdown management. A genuine [HP PowerWise Assistant Installation Guide, HP 5962-0868, October 1996, edition 3](https://community.hpe.com/hpeb/attachments/hpeb/itrc-249/3846/1/12019.pdf) survives as an attachment on the HPE forum. It identifies software media 5010-1721, revision D.01.00, and documents Windows 95, NT and NetWare support, serial connections and optional SNMP management (C4620A / C4692A). It is not a hardware service manual or protocol description.

Potential sources of original software for future protocol research are HP NetServer Navigator CDs (revisions G.01.65 and S.02.05 are mentioned in HPE discussions) and the standalone PowerWise Assistant CD. The HP NetServer LH Pro manual identifies the software's pwa installation directory. The application binaries and firmware dumps have not been located or examined here.

---

## Repository layout

```text
schematics/
  power_board_ALL_IN_ONE.spl7      – power board schematic (sPlan 7, legacy)
  power_board_ALL_IN_ONE.spl8      – power board schematic (sPlan 8, main/updated)
  power_board_ALL_IN_ONE.svg       – vector export (place supplied SVG here)
  sch_overview_power_board.jpg     – JPEG overview of the power board schematic
  led_board.spl7                   – LED / front-panel board schematic (sPlan 7)
  sch_overview_led_board.jpg       – JPEG overview of the LED board schematic

_img/
  back_side.jpg                    – rear view of the assembled UPS
  side_A.jpg                       – internal side A view
  side_B.jpg                       – internal side B view
  up_view.jpg                      – top view, cover removed
  pwr_board.jpg                    – auxiliary power / measurement board photo
  ctrl_board.jpg                   – control board photo
  filter_board.jpg                 – filter board photo
  led_board.jpg                    – LED/front-panel board photo
  HD6473256P10_board.jpg           – control board with HD6473256P10 MCU
  P87C550EBFFA_board.jpg           – control board with P87C550EBFFA MCU

README.md                          – this file
```

## Status

- ✅ Power board schematic – main topology reviewed against SVG; individual connections and values not exhaustively verified against hardware  
- ✅ LED board schematic – captured in sPlan and exported as JPG in the original repository; not independently reviewed here  
- 🟡 Control boards & logic – currently documented only as **photos**, not as full schematics  
- 🟡 No PCB layouts / photoplot-based tracing for this project (earlier work was done directly from the physical board)

This reverse-engineering effort was initially started around **2016**, when tracing was done directly from the physical PCB (without creating full PCB projects). The current repository consolidates that work into a more accessible and searchable form.

Open questions: actual regulated rail voltages, PFC/inverter timing, charger and bypass paths, control-board connector mapping, original PWA software and protocol, MCU firmware and EEPROM contents.

Contributions (photos, measurements, corrected designators, additional control-logic notes, connector maps, software references, firmware and EEPROM dumps) are very welcome.

## Documentation and further reading

### Original HP material and historical references

- [HP PowerWise Assistant Installation Guide — 5962-0868 (PDF)](https://community.hpe.com/hpeb/attachments/hpeb/itrc-249/3846/1/12019.pdf) — original HP booklet, 1996; software and management options.
- [HP-UX Workstation HCL, July 1998 (PDF)](https://ftp.parisc-linux.org/docs/platforms/HP-UX_Workstation_HCL_980723_ng.pdf#page=149) — product numbers, ratings, end-of-life and optional SNMP cards.
- [HP NetServer LH Pro User Guide, Chapter 4](https://manualzz.com/doc/48930517/hp-netserver-lh-pro-user-guide) — installation from Navigator media.
- [PC Week, June 30, 1995 — HP enters the UPS market (Russian)](https://www.itweek.ru/infrastructure/article/detail.php?ID=77742) — contemporary review of the 1 kVA PowerWise and its software.
- [HP Professional, August 1996, p. 38 (PDF)](https://hparchive.com/HP-Professional/HP-Professional-Vol-10-Num-08-Aug-1996.pdf#page=40) — period discussion of network-based UPS management.

### Forum threads and existing schematic

- [Remont-AUD — HP Powerwise 1000 On-Line UPS (power board)](https://remont-aud.net/load/drugaja_apparatura/vsjo_ostalnoe/hp_powerwise_1000_on_line_ups_power_board/247-1-0-84817) — original author's earlier publication, November 6, 2021, not independent factory documentation.
- [HPE Community — HP PowerWise Assistant software (2002)](https://community.hpe.com/t5/netservers/hp-powerwise-assistant-software/m-p/2859620) — original HP booklet attachment and leads to older Navigator revisions. A historical third-party website is mentioned but its current contents could not be retrieved.
- [HPE Community — Where do I post regarding old products? (2004)](https://community.hpe.com/t5/servers-general/where-do-i-post-regarding-old-products/td-p/3174568) — historical HP support information and Navigator CD reference.
- [Elektroda — HP PowerWise 1000 documentation request (2007, Polish)](https://www.elektroda.pl/rtvforum/topic872989.html) — earlier attempt to locate documentation; no schematic posted.

As of the December 2026 review, no independent complete factory schematic, hardware service manual, verified firmware dump or serial-protocol specification for C4277A was located. Unrelated HP PowerTrust, newer HP rack UPS and APC Smart-UPS documentation should not be substituted for this model.

### Component data sheets and hardware manuals

| Component | Reference |
|---|---|
| AS3843 / AS384x | [Original Astec Semiconductor Data Book, AS3842/3/4/5 section](https://bitsavers.computerhistory.org/components/astecSemiconductor/Astec_Semiconductor_Data_Book.pdf#page=73); [AS3843 data sheet](https://www.alldatasheet.com/datasheet-pdf/pdf/86497/ETC/AS3843.html) |
| IRFP250 | [Vishay IRFP250](https://www.vishay.com/en/product/91212/) — 200 V N-channel MOSFET |
| IRFPC50 | [Vishay IRFPC50](https://www.vishay.com/en/product/91243/) |
| IRGPF30F | [International Rectifier IRGPF30F (PDF)](https://static.chipdip.ru/lib/196/doc000196683.pdf) — 900 V fast IGBT |
| IRFBE30 | [Vishay IRFBE30 (PDF)](https://www.vishay.com/docs/91118/91118.pdf) |
| MC68HC705B5 | [Motorola/Freescale MC68HC05B6 family, Appendix C (PDF)](https://www.nxp.com.cn/docs/en/data-sheet/MC68HC05B6.pdf) |
| HD6473256P10 | [Hitachi H8/325 hardware manual (PDF)](https://www1.futureelectronics.com/doc/RENESAS%20ELECTRONICS/HD6473258P10V.pdf) |
| P87C550EBFFA | [Philips 80C550/83C550/87C550 (PDF)](https://www.keil.com/dd/docs/datashts/philips/8xc550_ds.pdf) |
| PCF8582E-2 | [Philips PCF8582E-2 serial EEPROM](https://www.alldatasheet.com/html-pdf/146345/PHILIPS/PCF8582E-2/1509/5/PCF8582E-2.html) |
| MAX483 | [Analog Devices / Maxim MAX483](https://www.analog.com/en/products/max483.html) |
| NJM4200D | [New Japan Radio NJM4200 analog multiplier (PDF)](https://www.farnell.com/datasheets/23912.pdf) |
| G7L-2A-P | [Omron G7L relay family](https://components.omron.com/eu-en/products/relays/G7L) |

---

## Safety notice

This UPS operates with:

- **Mains voltage** (e.g. 230 V AC),
- **High-voltage DC** (hundreds of volts on the DC bus),
- Significant energy stored in capacitors and battery packs.

Working on such hardware is **dangerous** and can be **lethal**.

- Do **not** attempt any measurements, repairs or modifications unless you clearly understand high-voltage safety.
- Hazardous voltage may remain after mains disconnection, including from the battery and charged capacitors. Do not assume logic common or battery negative is isolated from mains. Work only on de-energized equipment after all energy sources are disconnected and absence of hazardous voltage is verified by a qualified person.
- All information in this repository is provided **for educational and diagnostic purposes only**, with **no guarantee** of correctness.

---

## Trademarks & copyright

- **HP** and **PowerWise** are trademarks of their respective owners.
- The schematics in this repository are **reverse-engineered** from the original hardware.  
  Original designs remain the intellectual property of their respective owners.
- The same power-board schematic is also published on **Remont-AUD**  
  as “HP Powerwise 1000 On-Line UPS (power board)”.  
  This repository keeps a local copy (in `.spl7/.spl8`, SVG and JPEG form) to make it easier to find and to collaborate on updates.


