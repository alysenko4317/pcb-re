# MGE Pulsar 1500 — UPS reverse engineering

This project preserves an old, partially reverse-engineered power-board schematic attributed to an MGE Pulsar 1500 UPS. The original drawing date, PCB revision and completeness are unknown. It was reconstructed from hardware rather than obtained as a factory service schematic.

The purpose of this archive is to retain the circuit information that is already available, identify the power-conversion topology and collect documentation for future repair and reverse-engineering work. No repair outcome, measured waveforms or firmware dump are presently documented for this unit.

## Materials in this repository

- [Power board schematic — original SVG](./mge_pulsar_power_board.svg): a large sPlan export containing the battery DC/DC converter, inverter, portions of the mains circuitry, gate drivers, auxiliary power supply, sensing circuits and inter-board connections.

[![Partial power board schematic](./mge_pulsar_power_board.svg)](./mge_pulsar_power_board.svg)

> **Status:** preliminary, unverified reverse-engineered drawing. The SVG is preserved unchanged. Several unfinished connections and duplicated reference designators are visible; this is not a complete or validated circuit diagram or netlist.

## Identification and product documentation

MGE UPS SYSTEMS marketed several products under the Pulsar name. In particular, the plain Pulsar 1500, Pulsar 1500 RT, Pulsar EX/EXtreme and Pulsar Evolution 1500 are not interchangeable hardware identifiers.

The most direct documentary match to the name of this project is the European **Pulsar 1500 / Pulsar 1500 RT** family described in the manufacturer's installation and user manual, document **34008097EN/AB**. The product brochure identifies the series as an online, double-conversion UPS with an automatic bypass and input power-factor correction.

The drawing is marked approximately 220 V AC on the input and output, and it shows a separate battery converter, split high-voltage DC link, output inverter and bypass relay. These features are compatible with an online UPS, but do not uniquely identify the exact Pulsar generation or hardware revision. An actual rating plate, PCB assembly number and photographs would be needed to establish the match.

### Reference specifications (European Pulsar 1500 / 1500 RT)

| Parameter | Published specification |
|---|---|
| Topology | Online double conversion, automatic bypass |
| Apparent / active output power | 1500 VA / 1350 W in standard configuration |
| Nominal output | 230 V AC, ±3%; adjustable 200–250 V |
| Nominal frequency | 50/60 Hz, ±0.5% |
| Input power factor | Greater than 0.95 |
| Input range | 184–284 V at full load; lower minimum input at reduced load |
| Nominal output current | 6.5 A at 230 V |
| Internal battery | Three 12 V, 9 Ah sealed lead-acid batteries in series (36 V nominal) |
| External batteries | Optional EXB modules; output rating changes with external modules |
| Communication | USB, RS-232, optional network/management card |
| Output management | Programmable PowerShare outlets |

Source: [MGE manual 34008097EN/AB, section 6.1, p. 26](https://docs.rs-online.com/a2f2/0900766b807f7b8d.pdf#page=26) and [MGE Pulsar 700–1500 VA brochure](https://www.alliedelectronics.com/PDF/Power%20Protection/MGE%20Pulsar%20UPS%20brochure%20700-1500VA.pdf).

These ratings belong to the documented commercial model, **not** to an independently identified PCB. In particular, the voltage of the battery pack and the actual DC-link setpoints are not specified in the SVG.

### Original manuals and related product families

| Document | Scope |
|---|---|
| [Pulsar 700 / 1000 / 1500 and RT — installation and user manual, 34008097EN/AB (PDF)](https://docs.rs-online.com/a2f2/0900766b807f7b8d.pdf) | Best match for a European plain Pulsar 1500; installation, controls, configuration, alarms, battery replacement, technical specifications. |
| [Pulsar 700–1500 VA — original product brochure (PDF)](https://www.alliedelectronics.com/PDF/Power%20Protection/MGE%20Pulsar%20UPS%20brochure%20700-1500VA.pdf) | Architecture, product variants, EXB and communications options. Check regional voltage ratings. |
| [Pulsar 700/1000/1500 — North American user guide, 86-86700-00 A01 (PDF)](https://usermanual.wiki/Mge-Ups-Systems/MgeUpsSystemsPulsar1000UsersManual555707.798274628.pdf) | Related 120 V family; useful for enclosure, connectors and user interface comparisons, not for European power-stage ratings. |
| [Pulsar EXtreme 1500 VA — manual, 5103321100/AA](https://www.manualslib.com/manual/1128166/Mge-Ups-Systems-Pulsar-Extreme-1500-Va.html) | Earlier/other online family, including explanations of online and ECO modes. |
| [Pulsar EXtreme C / EXtreme CLA 1500C — manual (PDF)](https://eaton-power.ru/upload/iblock/bd7/bd7b0654b13d6731df9c1e2a8a5b48db.pdf) | Related family; alternative identification lead if the physical label includes the C or CLA suffix. |
| [Pulsar Evolution 500–1500 — manual (PDF)](https://docs.rs-online.com/e784/0900766b8096ad5d.pdf) | Different product family; not a substitute for the online Pulsar schematic. |

A factory component-level service manual, PCB layout, verified firmware image or matching manufacturer schematic was not located in the public sources searched. The manuals above are operating/installation documents, not circuit-level service documentation.

## Power-board architecture

The identifiable portion of the drawing can be summarized as follows. The dashed links are functional expectations, not recovered wiring.

```mermaid
flowchart LR
    AC["AC input P3/P4"] --> RY2["Input relay RY2"]
    RY2 --> RY1["Bypass transfer relay RY1"]
    RY1 --> OUT["AC output P1/P2"]
    RY2 -.-> REC["Mains conversion / split-bus supply (incomplete)"]
    REC -.-> BUS["Split high-voltage DC link"]
    BAT["Battery P5/P6/P7/W05"] --> DC["SG3525 push-pull converter"]
    DC --> BUS
    BUS --> INV["Q4/Q6 half-bridge"]
    INV --> FIL["Output filter and CT3"]
    FIL --> RY1
    AUX["UC3845 auxiliary converter (partial)"] --> DRV["TLP250 isolated gate drivers"]
    CTRL["Control board (not recovered)"] --> DRV
    DRV --> INV
    CTRL -.-> RY1
```

The coloured nets in the original drawing help distinguish the positive (red) and negative (blue) high-voltage rails, their common reference (green), the battery positive path (orange) and selected AC paths (brown). Colour is not proof of electrical isolation.

### AC input, mains conversion and bypass

The right-hand side shows the mains input P3 (L) and P4 (N), a MOV (MOV1), X-type capacitor C20, Y-type capacitors C1/C2, NTC1 and L4 (labelled 230 µH). RY2 is represented as a double-pole mains relay with a 12 V coil; the downstream line includes F1 (10 A, 250 V AC).

RY1 is a changeover relay (845HN-1C-C, coil shown as 6 V DC) whose common contact feeds the output. Its two states select the utility line or filtered inverter output. R22 (62 Ω) is depicted in the coil-supply path from the 12 V rail. The relay drawing supports the interpretation of an internal automatic bypass, rather than demonstrating the timing or firmware policy of the transfer.

There are two partly drawn rectification paths:

- D5–D8, C14 and a group of windings labelled T8 beside the input filter. Several terminals simply end in open lines. Neither all of the rectifier connections nor a complete switching stage is recovered.
- F1, CT2, L8 (2.6 mH), REC1 and steering diodes D29/D30, connected to the split bus. C93/R14 and C94/R40 form local RC networks. This resembles part of a mains-to-split-bus conversion stage, but does not establish its complete topology or control law.

The commercial brochure confirms PFC for the documented Pulsar family. The existing SVG does **not** establish which components implement the PFC, or whether the missing mains-stage circuitry belongs to a single or multiple converters. The charger cannot be reconstructed reliably from this fragment either.

Both relay drivers are identified as Q22 (C1213) in the drawing. These are separate depicted transistors, so at least one reference must be wrong or provisional. The relay control and coil-clamp networks include ZD4 / ZD6. Do not derive a wiring harness from these duplicated labels.

### Battery-to-high-voltage DC/DC converter

This is one of the most coherent portions of the schematic.

- P5/P6 are labelled as an external battery connection; P7 and W05 as the internal battery positive and negative connections.
- FC2 and FC3 are each marked 20 A, 125 V DC and are drawn in parallel between P7 and the battery-positive node. P6 joins the converter side of these fuses. The actual external-pack protection is not documented.
- C27 is marked 1200 mF, 63 V in the SVG; the likely physical interpretation is 1200 µF (see notation note below).
- U10 is an SG3525AN dual-output PWM controller, with outputs A and B at pins 11 and 14.
- Output A drives Q11, Q13 and Q13a; output B drives Q8, Q9 and Q9a. All six devices are labelled IRFP250. Each MOSFET has its own 10 Ω series gate resistor and 15 kΩ gate-to-source resistor.
- The two parallel MOSFET banks drive the outer ends of a centre-tapped transformer primary; the centre tap is connected to battery positive. This establishes a push-pull converter topology.
- R108/C67 and R96/C56 are 100 Ω / 1000 pF, 1 kV networks shown across the two MOSFET banks, consistent with switching-transient damping.
- D15–D18 (RHR15120, package marking of RHRP15120) rectify the secondary into positive and negative rail paths. The secondary centre tap is joined to the common green reference.
- L6 and L5 are each labelled 490 µH; D14 and D13 (UF3010), C26/C25 (likely 22 nF), and the associated 620 Ω resistor pairs form auxiliary diode/RC networks around the rail inductors. Their precise transient and freewheeling behaviour requires confirmation from the board.

The SG3525 provides alternating PWM outputs and provisions for dead time, soft start, error-amplifier feedback and shutdown. The SVG includes compensation and timing components as well as the transistor half of optocoupler U11 (TLP521-1). Its LED half, U11.1, appears separately near CN2/CN3. The drawing does not provide all values or a complete, verified feedback loop, so it cannot establish switching frequency, maximum duty cycle or shutdown thresholds. In addition, the controller symbol labels pin 13 Vcc and pin 15 VIN+; the datasheet distinguishes VC (output-stage supply, pin 13) from VCC (controller supply, pin 15). Verify both against the actual circuit.

**Transformer data sanity check.** The main transformer is labelled T8 with 2.85 mH per primary half and 16 mH per secondary half. If these were open-circuit magnetizing inductances measured consistently on the same ideal, tightly coupled core, their ratio would imply:

```
Ns / Np ≈ sqrt(16 / 2.85) ≈ 2.37
```

For the 36 V reference battery this gives only about 85 V peak per secondary half before rectification losses, not the voltage expected to sustain a 230 V half-bridge inverter. The numbers may be from in-circuit measurements, leakage-inductance measurements, another winding or a transcription error. The nominal battery voltage of this particular board is also not verified. Do not treat these inductance labels as a confirmed turns ratio or transformer replacement specification.

### Split high-voltage DC link

C23/C24 and C21/C22 are two parallel electrolytics on each rail, marked 330 mF / 450 V. Reading the nonstandard unit as µF gives 660 µF from the positive rail to the centre reference and another 660 µF from the centre reference to the negative rail.

The positive and negative rails supply the two series-connected IGBTs. The rail midpoint is drawn electrically continuous with battery negative, the transformer secondary centre tap and output neutral. This is a particularly important observation: the presence of a high-frequency transformer does **not** by itself demonstrate an isolated battery terminal or isolated control ground in this design. Verify the common connections against the real hardware.

For a sinusoidal 230 V RMS output, an ideal half-bridge requires a peak output of:

```
Vpeak = 230 × sqrt(2) ≈ 325 V
```

With a centred split supply, the theoretical minimum is approximately +325 V and −325 V (650 V rail to rail) at unity modulation, before allowing for losses and modulation headroom. This is a topology-based estimate, **not** a measured bus setpoint. The 450 V capacitor voltage is a component rating, not a specified operating rail voltage.

At the ideal theoretical minimum, and assuming 660 µF per rail, the two capacitor banks would store roughly 70 J altogether. The actual energy depends on voltage and the accuracy of the capacitance labels.

### Output inverter and filter

Q4 and Q6, both marked G4PH50UD (full part number IRG4PH50UD), form a half-bridge. Their shared switching node feeds the output filter through L1 and L2, each labelled 2.6 mH. C34 (0.22 µF / 275 V X-type), L3 and the output Y-type capacitors form further filtering. CT3 monitors inverter branch current before the changeover relay.

The power switches are 1200 V IGBTs with co-packaged fast antiparallel diodes. Such a pair is consistent with a split-link inverter. The control board must determine the switching sequence, modulation strategy and dead time; none of that firmware or timing information is present.

C42/R66 and C45/R71 (470 pF / 1 kV and 100 Ω as depicted) are RC networks across Q4 and Q6 respectively. The actual component values and switch-node waveform should be verified against hardware.

### Isolated IGBT gate drivers

Upper and lower switches have independent optical driver channels:

| Component | Upper channel | Lower channel |
|---|---|---|
| Driver | U6 TLP250 | U7 TLP250 |
| IGBT | Q4 | Q6 |
| Gate resistor | R62, 47 Ω | R67, 47 Ω |
| Gate-to-emitter resistor | R63, 47 kΩ | R68, 47 kΩ |
| Local rectifier | D31 | D32 |
| Local capacitors | C50, C51, C43 | C53, C52, C44 |
| Zener network | ZD1 | ZD2 |
| LED-side resistor | R65, 13 Ω | R70, 13 Ω |

According to Toshiba, TLP250 uses LED input pins 2/3, driver ground pin 5, output pins 6/7 and supply pin 8. The schematic shows the output pins tied together and a nominal 0.1 µF bypass capacitor between the supply pins. Each output side has a local rectified transformer winding and zener/capacitor network. This appears intended to provide a floating driver reference and potentially positive/negative gate-drive levels relative to the IGBT emitter. Exact gate voltages and zener nominal values are not recorded and must not be inferred.

The signals are routed toward CN2 labels INV_CTRL_P and INV_CTRL_N. The visible 13 Ω LED series resistors would be unusually low for direct 5 V logic drive, so the missing control-board driver, actual values and LED current must be validated before interpreting the interface.

The optocouplers isolate their input and output sides; whether the complete board offers protective galvanic isolation is a separate question.

### Auxiliary converter (UC3845)

U9 is a UC3845 peak-current-mode PWM controller operating Q14 (IRF630, not IRF830). The primary winding drawn over Q14 feeds a multi-winding transformer, also labelled T8. The inverter driver windings and D31/D32 are shown on its secondary side. This is strong evidence for a dedicated auxiliary driver supply, rather than a second copy of the main battery-power stage.

The Q14 gate network comprises R97 (47 Ω) and D34/R928 (2.4 Ω) for asymmetric gate charging/discharging, with R93 (47 kΩ) to the reference. R89/C54 form a 100 Ω / 1000 pF, 1 kV snubber. The source shunt R92 is marked 0.5 Ω.

Importantly, the actual connection from the top of R92 to pin 3 (ISENSE) is **not drawn**. Pin 3 instead terminates in R94/C63 to ground in the available SVG. Pin 4's oscillator network also has missing values and a line to the unfinished bottom connector. Therefore current limit and timing cannot be recovered from the schematic.

D35 and D39, C55 and D50 are shown in the supply/battery paths. D50 goes to the battery-positive net; the winding, diode directions and supply return require checking before assigning a charging or startup function. No full battery charger or regulated charging algorithm is established. The controller is not an identified MCU or firmware source.

### Current sensing, fan and inter-board interfaces

Three current transformers are shown:

| Designator | Position in the drawing | Associated circuitry |
|---|---|---|
| CT1 | Output path after RY1 | R33 burden and two lines toward CN3 (I OUT) |
| CT2 | Mains conversion branch after F1 | D19–D22 rectification, C29 and R37/R38; unresolved output |
| CT3 | Inverter branch before RY1 | D53–D56 rectification, R132 and routing toward CN2 |

CT1 and CT3 are labelled 0.3 µH and 1.8 µH on their respective winding symbols. These are transcribed labels; they are not calibrated current-transformer ratios. The direction, scaling and reference of the sensing signals remain unknown.

At the top of the drawing, Q24 (K941, likely 2SK941) is associated with a fan connection and six series 1N4007 diodes. The fan has a connection to the 12 V rail. Several high-value resistor strings (220 kΩ, 390 kΩ and 330 kΩ per element) connect the AC-output region to CN3 voltage-sense labels. However, the apparent connection of R128 (510 Ω) between the shared output-voltage net and Q24's gate is not credible as a direct mains-level MOSFET gate drive unless essential intervening circuitry is missing or the drawing is wrong. The fan control law and any fan-monitoring implementation are therefore unresolved.

CN2 includes labels GND, BYPASS, INV_SENSE_I (repeated), TS_SW, INV_C, INV_CTRL_P and INV_CTRL_N. CN3 includes FAN, V OUT, I OUT, +12 V, GND and unlabeled positions. Another row labelled CN3 appears at the bottom with mostly unfinished connections. No pin numbering, cable orientation, galvanic isolation boundary or complete control-board circuit is preserved. These labels are useful tracing landmarks, not a tested pinout.

## Component documentation

| Marking / device | Circuit role | Datasheet |
|---|---|---|
| SG3525AN | Dual-output PWM, battery DC/DC | [ST SG3525](https://www.st.com/en/power-management/sg3525.html), [onsemi SG3525A](https://www.onsemi.com/products/power-management/dc-dc-power-conversion/controllers/sg3525a) |
| IRFP250 | 200 V N-channel MOSFET, battery converter | [Vishay datasheet (PDF mirror)](https://www.mouser.com/datasheet/2/427/irfp250-1768624.pdf) |
| G4PH50UD / IRG4PH50UD | 1200 V IGBT with antiparallel diode | [International Rectifier / Infineon datasheet (PDF)](https://www.infineon.com/assets/row/public/documents/non-assigned/49/infineon-irg4ph50ud-datasheet-en.pdf) |
| RHR15120 / RHRP15120 | 15 A, 1200 V hyperfast recovery rectifier | [onsemi datasheet (PDF)](https://www.onsemi.com/download/data-sheet/pdf/rhrp15120-d.pdf), [original marking information](https://www.datasheetq.com/pdf-html/15320/Fairchild/1page/RHR15120.html) |
| TLP250 | Optically coupled IGBT/MOSFET gate driver | [Toshiba datasheet (PDF)](https://toshiba.semicon-storage.com/info/TLP250_datasheet_en_20190617.pdf?did=16821&prodName=TLP250) |
| UC3845 | Peak-current-mode auxiliary PWM | [TI UC3845 product page and datasheet](https://www.ti.com/product/UC3845) |
| IRF630 | 200 V N-channel MOSFET, auxiliary converter | [Vishay IRF630](https://www.vishay.com/en/product/91031/) |
| TLP521-1 | Phototransistor optocoupler | Package / manufacturer to be verified on the board |
| 2SK941, 2SK2610 | Fan-area device / reference legend only | Identification and package marking to be verified |

The component reference legend is not a BOM. For example, IRFP250 is available in different manufacturer implementations; some ratings given in the drawing's legend may not match every IRFP250 datasheet.

## Schematic integrity and possible copied material

The following are visible in the artifact itself and should be addressed before using it as a service reference.

| Observation | Assessment |
|---|---|
| T8 appears on the main push-pull transformer, auxiliary gate-driver transformer, and unfinished mains windings | At least three apparently different magnetic assemblies share a designator. Likely placeholders or transcription errors. |
| Q22 appears at both RY1 and RY2 | Duplicate reference. |
| R116 appears in both gate-driver supply networks | Duplicate reference. |
| C56 appears in the SG3525 feedback/compensation network and across a MOSFET bank | Duplicate reference with distinct functions. |
| D34 appears in the relay/12 V supply area and in the UC3845 gate network | Duplicate reference. |
| CN3 appears in two locations | Could be an intentionally split connector or incomplete duplication; no pin numbers to prove it. |
| D5–D8/C14 and the associated transformer windings contain dangling nets | Mains-stage tracing is unfinished. |
| U9 ISENSE-to-shunt connection missing; several R/C values not provided | Cannot infer current limit or oscillator parameters. |
| Q24 gate routing and the transformer inductance ratio are questionable | Require physical tracing; do not inherit these as validated design data. |
| 2SK2610 appears in the component legend but not as an identifiable placed component elsewhere on the sheet | Potential leftover from another project, or part of the omitted mains stage; cannot establish which. |
| Capacitors repeatedly use “mF” where µF is expected | Drawing notation is ambiguous; preserve original and explicitly record interpretation. |

Using conventional units, 330 mF would mean 330,000 µF. The physically plausible interpretation of the high-voltage capacitor markings is 330 µF, and 0.022 mF likely means 0.022 µF (22 nF). Likewise “mkH” is interpreted as µH. These are editorial interpretations, not edits to the source or measured values.

The battery converter, split DC link and inverter fit together as a meaningful power architecture. There is no positive evidence that the entire drawing belongs to another UPS. Conversely, its filename is not proof of provenance. Duplicate labels and isolated reference material cannot establish that a circuit block was copied from another project, rather than simply being unfinished. Do not silently remove or renumber any of these parts without corroborating PCB evidence.

## Communication, software and protocol research

The documented plain Pulsar family supports both serial and USB communications. There are surprisingly good public resources for its host protocol, even though the circuit-level hardware documentation is scarce.

### Original MGE utilities

The 34008097EN/AB manual refers to **UPS Config** for extended personalization. MGE originally distributed management and configuration tools with the **Solution-Pac** software suite.

- [MGE Power Management Software — original leaflet (PDF)](https://eaton-enkom.ru/upload/iblock/c2f/c2f2d9c0d8a6e365066d81556e5de4df.pdf) — documents the original Solution-Pac CD and the manufacturer download area.
- [Solution-Pac 2 review (iXBT, Russian)](https://www.ixbt.com/power/ups/solutionpac2.shtml) — 2005-period software distribution, screenshots and feature descriptions; reviewed with an Ellipse, not a confirmation of identical Pulsar compatibility.
- [DeLucaLabs: UPS MGE Pulsar 1500](https://www.delucalabs.com/blog/ups-mge-pulsar) — 2023 restoration of the exact-named model. The article includes internal photographs, battery and fan work, and configuration using an archived 2005 MGE utility under Windows XP. Its author describes retrieving it through the Internet Archive and refers to a project repository, but the executable/repository download was not independently located through the article. It also reports limited telemetry compatibility with Eaton UPS Companion. This is a useful lead for obtaining the original software, not a verified installer link.
- [Historical manufacturer site via the Wayback Machine](https://web.archive.org/web/*/http://www.mgeups.com/) — archive entry point (availability of individual downloads is not established).

No original installation image or firmware dump has been recovered for this project. Configuration software is not the same as embedded firmware.

### Network UPS Tools (NUT)

[NUT's Pulsar 1500 device data library](https://networkupstools.org/ddl/MGE_UPS_SYSTEMS/Pulsar_1500.html) contains real reports from both the USB HID and serial interfaces. It also links to recorded device data usable with the NUT dummy-ups driver. These allow host-side software testing without the physical UPS.

- [mge-shut driver documentation](https://networkupstools.org/docs/man/mge-shut.html) — serial HID/SHUT driver. Older Pulsar EX, ESV+ and ES+ products may instead require U-Talk; the exact family matters.
- [usbhid-ups driver documentation](https://networkupstools.org/docs/man/usbhid-ups.html) — USB HID UPS driver.
- [MGE SHUT protocol specification, reference 51029473ZA/AC (PDF)](https://networkupstools.org/protocols/mge/51029473zaac.pdf) — manufacturer protocol document preserved by NUT, describing HID objects transported over a serial link.
- [mge-hid.c](https://github.com/networkupstools/nut/blob/master/drivers/mge-hid.c) — MGE/Eaton HID object mapping and model-specific data.
- [libshut.c](https://github.com/networkupstools/nut/blob/master/drivers/libshut.c) — serial SHUT transport implementation.
- [libhid.c](https://github.com/networkupstools/nut/blob/master/drivers/libhid.c) — HID access layer.
- [usbhid-ups.c](https://github.com/networkupstools/nut/blob/master/drivers/usbhid-ups.c) — common USB/serial HID driver code.
- [NUT users list: Pulsar 1500, 2014](https://alioth-lists.debian.net/pipermail/nut-upsuser/2014-May/009030.html) — real diagnostic discussion concerning a persistent battery replacement flag after replacement.

Reports include firmware identifiers 00 and 01, nominal ratings of 1500 VA and 1350 W, input and bypass voltage, load, battery state, outlet control and alarm/test data. The firmware identifiers are strings reported by the UPS, not firmware images. NUT's “MGE HID” version identifies the driver mapping, not the UPS firmware.

For future reverse engineering, capturing the USB descriptors and read-only telemetry, or collecting serial HID object descriptions, would complement recovery of the control board. The actual connector pinout and interface levels must first be established; internal CN2/CN3 are not necessarily PC communication ports.

## Repair references and forum leads

- [DeLucaLabs — MGE Pulsar 1500 restoration](https://www.delucalabs.com/blog/ups-mge-pulsar): strongest photographic and practical lead for the exact-named product. Includes battery pack and fan; its thermal/fan modification should not be generalized to another hardware revision.
- [Elektroda — Pulsar EXtreme 1000C schematic request (Polish)](https://www.elektroda.pl/rtvforum/topic2499187.html): related-family schematic search; page access could not be verified fully and no schematic was recovered.
- [Monitor — MGE Pulsar Evolution 1500 fault (Russian)](https://monitor.espec.ws/section9/topic162232.html): different Pulsar product, archived repair discussion; not evidence of the same PCB.
- [HardWare.fr — MGE UPS configuration (French)](https://forum.hardware.fr/hfr/Hardware/Materiels-problemes-divers/configuration-onduleur-sujet_1039348_1.htm): discussion of locating legacy UPS Driver software for a related MGE model.

Exact component-string searches (SG3525, TLP250, IRFP250 and Pulsar 1500) did not yield an independently corroborated copy of this drawing or a compatible factory service schematic in the search results examined.

## Further work

- Locate photographs of the original front/rear panels, rating plate and all PCBs; record manufacturer assembly numbers, revisions and populated device markings.
- Establish the actual battery nominal voltage and separate the three apparent T8 magnetic assemblies.
- Verify the two relay paths, power-stage nets, current-shunt connection and gate driver references against the unpowered PCB.
- Recover the missing mains PFC/rectification and battery-charging circuitry before treating the power-board diagram as complete.
- Check repeated references and questionable capacitor/inductance units against physical parts.
- Document the control-board MCU and communication interface; look for service documentation and firmware only after exact board identification.
- Preserve original SVG separately from any future corrected or redrawn circuit.

**Electrical safety:** the drawing contains hazardous high-voltage circuitry and a battery-backed supply. The DC link can remain charged after AC disconnection, and the drawn common reference suggests that battery terminals may not be electrically isolated from mains. This archival schematic is not an instruction to energize a board or attach earth-referenced test equipment. See the safety instructions in the manufacturer manual and verify the circuit and absence of hazardous voltage before contact.
