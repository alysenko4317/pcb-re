# EDE UPPS-500 / WWGJ-ES-650W — Reverse Engineering

Reverse-engineering project for the **EDE UPPS-500**, a 500 W portable power station with a pure sine wave inverter, integrated battery charger and UPS functionality.

The main board is particularly interesting because the inverter does not require a general-purpose programmable microcontroller. Instead, its two power conversion stages are controlled by separate soldered-in modules:

- **KA7500C + LM324** — high-frequency DC/DC converter, gate drive and protection circuitry.
- **EG8010** — digital sinusoidal PWM (SPWM) generation for the high-voltage DC/AC inverter.

The purpose of this project is to document the hardware, collect related schematics and service information, and make the device easier to study and repair.

---

## Device identification

| Parameter | Value |
|---|---|
| Brand / model | EDE UPPS-500 |
| Device type | Portable power station with UPS functionality |
| Main PCB | `WWGJ-ES-650W/20181018/1.1` |
| PCB revision | 1.1 |
| PCB date code | 2018-10-18 (interpreted from the silkscreen) |
| Rated AC output | 500 W |
| Advertised battery energy | 453 Wh |
| Battery system | 12 V class |
| Advertised battery chemistry | LiFePO4 (EDE documentation; actual pack chemistry not verified here) |
| AC output | 220 V AC, 50 Hz, pure sine wave |
| Solar charging input | Up to 18 V / 100 W, according to the manual |
| Dimensions | 110 × 135 × 280 mm |
| Weight | Approximately 3 kg |
| DC/DC PWM controller | KA7500C |
| Analog control and protection | LM324 |
| DC/AC SPWM controller | EG8010 |

The **650 W** marking on the PCB suggests that the board may have been designed as a common platform for several power ratings. It should not be interpreted as a verified continuous power rating for this particular 500 W unit.

### OEM platform and related products

The enclosure of the investigated EDE unit is **visually identical to the ExpertPower Omega 453**, as confirmed by the owner of this reverse-engineering project. The matching housing and specifications strongly suggest a common OEM platform, although identical internal PCB revisions have not yet been established.

| Product | Relationship / evidence | Documentation |
|---|---|---|
| **ExpertPower Omega 453** | Closest visual match; same enclosure design, 453 Wh and 500 W class | [User manual](https://www.manualslib.com/manual/3113881/Expertpower-Omega-Series.html), [2017 product article](https://gadgetsin.com/expertpower-omega-453-portable-power-station.htm) |
| **Akyga PPS-453Wh (AKY1588)** | Closely matching housing, energy, power rating, dimensions and connectors | [Product specification (PDF)](https://www.elektronik.ropla.eu/pdf/stock/aky/aky1588.pdf) |
| **Hanergy Technology ES-500A / ES-500B / ES-500C** | Similar family of portable power stations with matching enclosure dimensions and solar charging specifications | [Product catalogue (PDF, p. 5)](https://www.enf.com.cn/Product/pdf/Crystalline/5fc5b4a16034b.pdf#page=5) |
| **ES-12VA / ES-12VB / ES-12VC** | Further OEM catalogue lead; 453 / 345 / 288 Wh variants respectively | [CTS supplier catalogue listing](https://lithiumbattery.en.made-in-china.com/product/osNxFOYCejkV/China-Rechargeable-Lithium-Ion-Battery-72V-96V-108V-LiFePO4-Battery-100ah-200ah-300ah-for-EV-E-Car-E-Truck-Battery.html) |

The ExpertPower model was already publicly documented in 2017, before the date code on the investigated PCB. The family may therefore include earlier board versions. Different brands, battery chemistries, regional mains connections and USB output configurations may also have been offered.

**Compatibility warning:** a matching enclosure is useful for identification, but it does not establish electrical interchangeability of boards, batteries or charging circuits.

### Original product documentation

- [EDE UPPS-500 — official product page](https://www.ede.net.ua/catalog/charging-stations/portativni-zariadni-stanciyi/test-1/2)
- [EDE UPPS-500 — user manual / passport (PDF, Ukrainian)](https://storage.ua.prom.st/2544310_passport_ede_upps_500_a4_v6.pdf)
- [EDE — FAQ](https://ede.net.ua/faq)
- [ExpertPower Omega series — user manual](https://www.manualslib.com/manual/3113881/Expertpower-Omega-Series.html)
- [Akyga PPS-453Wh — 500 W product specification (PDF)](https://www.elektronik.ropla.eu/pdf/stock/aky/aky1588.pdf)

No factory service manual or complete schematic explicitly identified as `WWGJ-ES-650W` has been located so far.

---

## PCB photographs

### Component side

[![WWGJ-ES-650W main PCB, component side](./pcb_face_vf1.webp)](./pcb_face_vf1.webp)

> This image is horizontally mirrored in the supplied photograph, which is convenient for aligning it with the solder-side image during reverse engineering. The silkscreen text must be read after horizontally flipping the image.

### Solder side

[![WWGJ-ES-650W main PCB, solder side](./pcb_back.webp)](./pcb_back.webp)

Both photographs document the board with the two control modules absent from their footprints. The large transformer position **T1** is also unpopulated in these photographs; this should not be interpreted as the normal assembled configuration.

### Main board landmarks

| Marking / feature | Probable function |
|---|---|
| B+, DC+, DC− | Battery and low-voltage DC power connections |
| FUSE1 / FUSE2 | Battery-side blade fuses |
| T1 | Main high-frequency step-up transformer |
| V1–V4 area | Low-voltage power MOSFET stage |
| DH1–DH4 | High-voltage rectifier stage |
| High-voltage electrolytic capacitors | Intermediate DC bus filtering |
| V5–V8 area | High-voltage inverter power switches |
| L1, L2, CBB1 | AC power filtering circuitry |
| Two Omron relays with 12 V coils | AC switching / probable mains bypass |
| EQ3016-7TS transformer | Separate mains-powered switching charger section |
| P+, P−, PV+, PV− | Additional power and solar connections; exact routing to be traced |
| J1 | 17-pin EG8010 SPWM module interface |
| J2 | 10-pin KA7500 + LM324 PWM module interface |
| FAN connectors, buzzer, RT positions | Cooling, alarm and thermal sensing |
| Low-ohmic resistors and optocouplers | Current monitoring and isolated feedback circuitry |

The table combines visible component markings with topology-based interpretation. Individual component types, ratings and connections still need confirmation where they are not visible in the photographs.

---

## Functional architecture

The inverter follows a conventional two-stage DC/DC/AC topology:

```mermaid
flowchart LR
    BAT["Battery / BMS<br/>12 V class"] --> F["Fuses & input filtering"]
    F --> DC["High-frequency<br/>push-pull DC/DC"]
    DC --> TR["T1 step-up transformer"]
    TR --> RECT["HV rectifier<br/>DH1–DH4"]
    RECT --> BUS["HV DC bus"]
    BUS --> HB["Full-bridge<br/>SPWM inverter"]
    HB --> LC["AC output filter"]
    LC --> REL["Relay switching"]
    REL --> OUT["AC output<br/>220 V / 50 Hz"]

    PWM["KA7500C + LM324<br/>J2"] --> DC
    SPWM["EG8010 module<br/>J1"] --> HB
    BUS -. "Voltage feedback" .-> PWM
    OUT -. "Voltage feedback" .-> SPWM
    AC["AC mains input"] -. "Probable bypass" .-> REL
    AC --> CHG["Mains charger"]
    CHG --> BAT
    PV["Solar input"] -. "Charging path to be traced" .-> BAT
```

This diagram represents the **working architectural model**, not a fully traced circuit. The exact relay logic, feedback isolation boundaries, solar charging path and battery-side switching remain to be reconstructed.

A 220 V RMS sine wave has a peak voltage of approximately 311 V. The intermediate DC bus must support the required output amplitude; its actual operating voltage and protection thresholds have not been measured in this project.

The presence of AC relays and the manufacturer's description of automatic transfer to battery operation are consistent with a standby/bypass-based UPS implementation. A true continuously operating double-conversion topology has not been established.

---

## DC/DC converter control module — KA7500C + LM324

The low-voltage power switches are controlled by a separate analog control module. The attached schematic was reverse-drawn from the hardware.

### Reverse-engineered schematic

[![KA7500C and LM324 PWM controller schematic](./3525.svg)](./3525.svg)

- [Open the SVG schematic](./3525.svg)
- The original filename `3525.svg` has been retained to match the existing repository artifact. Despite the filename, the PWM IC shown in the schematic is **KA7500C**, not SG3525.
- This is a module-level schematic, not a complete schematic of the main PCB.

### Operating principle

The KA7500 is a TL494-family PWM controller with an internal oscillator, two error amplifiers, a dead-time control input and a 5 V reference.

The module uses the following arrangement:

- Pin 13 (output control) is connected to the 5 V reference, selecting alternating/push-pull operation.
- Pins 8 and 11 (output transistor collectors) are tied to the positive supply.
- Pins 9 and 10 (emitters) drive two discrete complementary transistor output stages based on **S8050 / S8550**.
- The resulting G1 and G2 signals drive the two low-voltage MOSFET groups on the main PCB.
- IFB feeds the KA7500 error-amplifier circuitry; the schematic contains nominal reference levels of **145 mV** and **48 mV**, derived from the 5 V reference.
- These millivolt values are comparator/error-amplifier reference levels, not verified current limits in amperes. The external shunt and feedback network must also be taken into account.
- The LM324 sections provide auxiliary analog supervision, including temperature-related circuitry, alarm handling and voltage feedback. The auxiliary protection signals influence the KA7500 dead-time input through diode networks, reducing or inhibiting switching when required.

The exact shutdown, restart and hysteresis behavior at each operating limit remains to be verified.

### J2 — module interface

The following pin assignment is based on the reverse-drawn module schematic and the matching 2011 reference schematic. Pin 4 differs in labeling between the two documents.

| Pin | Signal | Description |
|---:|---|---|
| 1 | NTC | Temperature sensing interface |
| 2 | BUZZ | Alarm / buzzer interface |
| 3 | VCC | Nominal 12 V supply |
| 4 | NC / FAN-related | Marked NC in the local SVG; active transistor circuit in the reference design |
| 5 | VFB | Voltage feedback |
| 6 | GND | Common return |
| 7 | VCC | Nominal 12 V supply |
| 8 | G1 | First gate-drive output |
| 9 | G2 | Second gate-drive output |
| 10 | IFB | Current feedback |

Connector orientation and continuity to the main-board nets must be checked before treating this table as a replacement-module pinout.

### Closely matching reference schematic (2011)

**[KA7500 + LM324 controller schematic — PDF, Dianyuan](https://u.dianyuan.com/upload/space/2011/10/17/1318857461-544469.pdf)**

This document, dated **2011-09-28**, is particularly valuable. Its circuit topology matches the locally reverse-engineered module closely, including its unusual analog feedback network:

- Matching 100 kΩ / 2 kΩ / 1 kΩ divider and approximately 145 mV / 48 mV thresholds.
- Matching 6.14 V and 5.86 V reference network at a nominal 12 V supply.
- Matching S8050/S8550 outputs, auxiliary LM324 circuitry and 10-pin interface.
- Matching push-pull configuration of the KA7500.

It is not necessarily the exact same production revision. For example, a resistor shown as 68 kΩ in the local drawing is 22 kΩ (R39) in the reference circuit.

Some component values missing from the local SVG are available in the reference:

| Function | Reference designation | Value in 2011 schematic |
|---|---|---|
| Oscillator timing resistor | R22 | 2.7 kΩ |
| Oscillator timing capacitor | C6 | 4.7 nF |
| DTC resistor | R21 | 2.7 kΩ |
| DTC capacitor | C7 | 100 nF |
| COMP capacitor | E8 | 22 µF |

These values are useful for comparison, not confirmed measurements of the EDE module. In push-pull mode each output switches at half the oscillator frequency.

**Schematic erratum:** the power-pin annotations around U1.3 in the existing SVG are incorrect for a standard LM324. Pin 4 is V+, pin 11 is V−/GND, and pin 8 is the output of the third amplifier. The source graphic has not been modified as part of this README.

---

## DC/AC inverter control module — EG8010

The SPWM controller used in the investigated unit is **EG8010**, confirmed by the project owner.

Unlike a general-purpose MCU, EG8010 is a dedicated digital inverter ASIC with integrated sine-wave modulation, configurable dead time, soft start and protection functions. It requires no user firmware to implement the standard inverter control functions.

Relevant features of the EG8010:

- 12 MHz external oscillator.
- 23.4 kHz SPWM carrier.
- 50 Hz / 60 Hz fixed-frequency and adjustable-frequency operating modes.
- Unipolar and bipolar modulation options.
- Selectable dead time.
- Output voltage, current and temperature monitoring.
- Optional soft start and diagnostic/status interfaces.

These are chip capabilities, not necessarily all enabled or accessible in the EDE unit.

### EGS002 reference design

The 17-pin J1 footprint and the four repeated power-switch gate networks on the motherboard suggest an **EGS002-compatible or closely related module**. A standard EGS002 uses EG8010, two IR2110S half-bridge gate drivers and auxiliary comparator circuitry.

The EG8010 itself is confirmed; the exact module designation, driver ICs and pin-for-pin compatibility still require a photograph of the populated daughterboard or continuity measurements.

**[EGS002 schematic and EGP1000W reference power circuit — PDF](https://radiolux.com.ua/files/pdf/EGS002.pdf)**

This PDF contains both the internal EGS002 circuit and an example inverter motherboard circuit, including gate drive, voltage feedback, current sensing, temperature feedback and output filtering.

### J1 — reference EGS002 interface

| Pin | Standard EGS002 signal | Function |
|---:|---|---|
| 1 | IFB | Current feedback |
| 2 | GND | Common |
| 3 | 1LO | Half-bridge 1, low-side gate drive |
| 4 | GND | Common |
| 5 | VS1 | Half-bridge 1, switch-node return |
| 6 | 1HO | Half-bridge 1, high-side gate drive |
| 7 | GND | Common |
| 8 | 2LO | Half-bridge 2, low-side gate drive |
| 9 | VS2 | Half-bridge 2, switch-node return |
| 10 | 2HO | Half-bridge 2, high-side gate drive |
| 11 | GND | Common |
| 12 | +12V | Gate-driver supply |
| 13 | GND | Common |
| 14 | +5V | Logic supply |
| 15 | VFB | AC voltage feedback |
| 16 | TFB | Temperature feedback |
| 17 | FANCTR | Fan control |

This table documents the standard EGS002 interface for comparison; it is **not yet a verified netlist of J1 on WWGJ-ES-650W**.

### Documentation

- [EG8010 — manufacturer product page](https://egmicro.com/products/detail/?lang=en&name=EG8010)
- [EG8010 English datasheet (PDF)](https://radiolux.com.ua/files/pdf/EG8010.pdf)
- [EGS002 user manual](https://manuals.plus/m/35d4bd2f1fc31601fdddfe073414d4921a75bfb8ca70348c110443035af4b7dd)
- [EGS002 driver board and EGP1000W power circuit (PDF)](https://radiolux.com.ua/files/pdf/EGS002.pdf)

---

## Battery and charging circuitry

The EDE documentation advertises a LiFePO4 battery with an energy rating of 453 Wh. Some older OEM-family documentation associates the 453 Wh rating with a 41 Ah, nominal 12 V-class lithium battery.

The ratio is interesting:

`453 Wh / 41 Ah ≈ 11.05 V`

This is numerically consistent with an 11.1 V nominal 3S Li-ion pack, rather than a 41 Ah, 12.8 V nominal 4S LiFePO4 pack (approximately 525 Wh).

This is **not proof of the battery chemistry** used in the EDE unit. Older specifications may have carried over between different battery configurations, and usable versus nominal energy can differ. The actual pack label, series cell count, BMS and charger regulation voltage must be inspected before drawing any conclusion.

The main board appears to incorporate a separate AC-powered charger built around the **EQ3016-7TS** transformer. Its switching controller, feedback circuit, charge termination and solar-input topology are not yet documented. In particular, there is currently insufficient evidence to classify the solar charging circuit as MPPT.

---

## Related schematics and forum discussions

The following resources are not specific service documentation for the EDE model. They were selected because they document the same PWM module or a very similar two-stage inverter architecture.

### 1. Electrical Engineering Stack Exchange — KA7500/TL494 module analysis

**[Operation of the generic KA7500 (TL494) based boost board and soft-start adaptation](https://electronics.stackexchange.com/questions/618966/operation-of-the-generic-ka7500tl494-based-boost-board-and-soft-start-adaptati)**

Discussion of the same general KA7500 + LM324 controller family, with circuit drawings and analysis of feedback, auxiliary comparator networks and soft-start behavior. Particularly relevant to understanding the local module schematic.

### 2. Dianyuan — 48 V / 3000 W pure sine wave inverter (2014)

- [Original forum discussion](https://www.dianyuan.com/bbs/1489537.html)
- **[Full circuit diagram, uploaded by the forum author (PDF)](https://dianyuan-public.oss-cn-shenzhen.aliyuncs.com/community/2014/05/09/1399631935-45734.pdf)**

A complete inverter project using the **KA7500 + LM324** control module for DC/DC conversion and **EGS002 / EG8010** for DC/AC conversion. The main schematic includes a 10-pin PWM module interface and a 17-pin SPWM module interface, high-frequency transformers, high-voltage rectification, H-bridge, output filter and current/voltage feedback networks.

This is one of the most useful external references for reconstructing the EDE motherboard. It is a 48 V, 3000 W design, however, so component values, operating voltages and protection limits cannot simply be transferred to the 12 V EDE platform.

### 3. Dianyuan — related inverter project (2012)

- [Forum discussion and design materials](https://www.dianyuan.com/bbs/988297.html)

Another design using the TL494/KA7500 + LM324 and EG8010 combination. Useful as additional background on the modular architecture.

### 4. Dianyuan — standalone PWM module (2011)

- [KA7500 + LM324 module schematic (PDF)](https://u.dianyuan.com/upload/space/2011/10/17/1318857461-544469.pdf)

The closest located external schematic to the local `3525.svg` drawing.

### Datasheets

| Component | Manufacturer / documentation |
|---|---|
| KA7500C PWM controller | [onsemi datasheet (PDF)](https://www.onsemi.com/pdf/datasheet/ka7500c-d.pdf) |
| TL494 PWM controller | [Texas Instruments product page and datasheet](https://www.ti.com/product/TL494) |
| LM324 quad operational amplifier | [Texas Instruments product page and datasheet](https://www.ti.com/product/LM324) |
| EG8010 SPWM ASIC | [Manufacturer](https://egmicro.com/products/detail/?lang=en&name=EG8010), [English datasheet (PDF)](https://radiolux.com.ua/files/pdf/EG8010.pdf) |
| EGS002 reference module | [EGS002 schematic and EGP1000W reference design (PDF)](https://radiolux.com.ua/files/pdf/EGS002.pdf) |

---

## Project files and current status

| File | Description |
|---|---|
| [`pcb_face_vf1.webp`](./pcb_face_vf1.webp) | Main board, component side (mirrored for tracing) |
| [`pcb_back.webp`](./pcb_back.webp) | Main board, solder side |
| [`3525.svg`](./3525.svg) | Reverse-drawn KA7500C + LM324 module schematic |

### Remaining work

- [x] Photograph both sides of the main PCB.
- [x] Identify the main board and its two control IC families.
- [x] Reverse-draw the KA7500 + LM324 module.
- [x] Locate closely matching module schematics and comparable inverter designs.
- [x] Identify ExpertPower Omega 453 as a visually identical product.
- [ ] Confirm all J1 and J2 connections and exact SPWM daughterboard revision.
- [ ] Reconstruct the low-voltage power stage, T1 connections and current-sensing network.
- [ ] Reconstruct the high-voltage rectifier, bus, H-bridge and AC output filter.
- [ ] Trace the mains charger, solar input and relay-control circuits.
- [ ] Identify the original battery configuration and BMS.
- [ ] Correct the LM324 supply-pin labels and verify missing nominal values in the SVG.
- [ ] Locate a complete original schematic or board-level repair documentation for WWGJ-ES-650W.

No general-purpose inverter-controller firmware dump is currently part of this project. The inverter itself uses dedicated PWM and SPWM devices; this does not rule out separate programmable circuitry in the battery management, display or USB modules.

### Further search identifiers

```text
EDE UPPS-500
ExpertPower Omega 453
WWGJ-ES-650W
WWGJ-ES-650W/20181018/1.1
Akyga PPS-453Wh
AKY1588
ES-500A / ES-500B / ES-500C
ES-12VA / ES-12VB / ES-12VC
KA7500 LM324 10-pin PWM driver board
EG8010 EGS002 17-pin SPWM driver board
EQ3016-7TS
```

External reference documents are linked to their respective sources rather than included as repository files. If more board photographs, schematics or confirmed OEM matches become available, they would be useful additions to this project.

---

## Safety and scope

This is an independent reverse-engineering archive, not an official service manual. The board contains mains-connected circuitry, a high-voltage DC bus with energy stored in electrolytic capacitors, and a battery capable of supplying very high fault currents. Disconnecting the mains alone does not make the circuitry safe. Treat reference schematics as comparative material and verify the actual circuit before any hardware intervention.
