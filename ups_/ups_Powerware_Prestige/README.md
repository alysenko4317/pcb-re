# Powerware 9 Prestige Series 600–1800 VA UPS – Reverse Engineering

Reverse-engineering project for the **Exide Electronics / Powerware 9 Prestige Series 600–1800 VA** (later Eaton Powerware) online UPS.

The goal of this repository is to document:

- Power & control board **schematics** (reverse-drawn)
- **PCB layouts** traced from photos
- **Firmware dump** from the 27C256 ROM
- Notes on disassembly and analysis of the **MC68HC11** controller code

…so that other people repairing or studying these UPS units can actually find some technical information by searching the web.

---

## Device identification

Single-phase **online (double-conversion) UPS**, branded as:

> **Powerware 9 Prestige Series, 600–1800 VA**

The photographed firmware label identifies Exide Electronics and carries a 1995 copyright date. The actual hardware and ROM are from the 1990s generation; the user guide linked below is a later edition for the same product family. The exact catalog number and VA rating of the examined unit have not been established from a nameplate in the available photographs.

Front-panel / case photo for visual identification:

[<img src="./_img/device.jpg" alt="Powerware 9 Prestige UPS" width="350">](./_img/device.jpg)

Click the image to open the full-size version.

### Manufacturer documentation and model variants

- [Powerware 9 Prestige Series User's Guide, 600–1800 VA (PDF)](https://powerprosinc.com/files/powerware-prestige-600-1800-user-manual.pdf) — manufacturer manual, dated 20 February 2001. A local copy is stored as [`Powerware PRESTIGE User Manual.pdf`](./Powerware%20PRESTIGE%20User%20Manual.pdf). [Alternative HTML copy](https://www.manualslib.com/manual/521238/Powerware-Prestige-Series-9.html).
- [Powerware 9 Prestige product brochure (PDF, August 2000)](https://unitedpowerups.com/wp-content/uploads/2017/03/Prestige9.pdf) — family overview, ratings, operating characteristics and accessories. It also covers larger models, which should not be assumed to share this circuit.

The user guide is especially useful for identifying units by their model codes, interpreting front-panel indications and alarm conditions (chapter 7), and working with the serial interface (chapter 5). It is an operating manual, **not** a component-level service manual. No verified manufacturer service schematic for the examined board revision was located.

The 208–240 V family includes the following models (user guide, printed pp. 55–56):

| Model | VA | W |
|---|---:|---:|
| 600P1HVSE | 600 | 420 |
| 800P1HVSE | 800 | 560 |
| 1000P1HVSE | 1000 | 700 |
| 800P2HVSE (EXT) | 800 | 560 |
| 1000P2HVSE (EXT) | 1000 | 700 |
| 1250P2HVSE (EXT) | 1250 | 875 |
| 1500P2HVSE (EXT) | 1500 | 1050 |
| 1800P2HVSE (EXT) | 1800 | 1200 |

The guide lists a 140–276 V AC input range for 600–1250 VA HV models and 150–276 V AC for 1500–1800 VA models, 50/60 Hz operation, sinusoidal output selectable among 208/220/230/240 V AC with ±3% regulation, and 12 V, 5 Ah sealed lead-acid battery blocks. The 120 V versions have different catalog codes and specifications. These are family specifications, not independently measured values for the unit documented here.


---

## Hardware overview

The UPS is split into two main boards:

1. **Power board** (`./power_board`)
2. **Control board** (`./control_board`)

### Power board

The reverse-drawn power-board schematic shows a transformerless main power-conversion path with a split high-voltage DC link. The low-power gate-driver transformers are a separate matter: they provide local gate-drive isolation, not mains-to-output isolation.

| Circuit section | Identification from the reverse-drawn schematic |
|---|---|
| Input rectification / boost conversion | Positive and negative boost paths around L1/L2, Q101/Q104 and D101/D104; separate diode paths from the AC input and battery bus |
| DC link | Split rails labelled **+350 V / −350 V**, referenced to the neutral/midpoint (approximately 700 V rail-to-rail) |
| Battery input | `BAT_60V` and `BAT_EXT`, 30 A fuses F1/F2, relay K3; nominal 60 V battery string |
| Output inverter | Two series IGBTs Q100/Q103 (GT25Q101) connected between the positive and negative rails; their common switching node feeds L3 and the output filter |
| Current sensing | CT1/CT2 in the boost paths and CT3 in the inverter path |
| Output transfer | Relay K1 bypass path, K2A/K2B output switching |
| Feedback / configuration | Separate rail, input and output voltage sensing; current sense signals; temperature sensing and 208/220/230/240 V selector SW1 |

**Topology clarification:** the reconstructed circuit is a two-switch **half-bridge** inverter referenced to the midpoint of the split DC link, not a four-switch H-bridge. In normal online operation, the AC/DC stage maintains the DC link and the inverter produces the AC output. The battery supplies the conversion stages during a mains interruption. The bypass relay provides a separate path around the inverter. The full sequence of relay switching and the control law remain to be verified.

A 230 V RMS sine wave requires a peak of approximately 325 V (`230 × sqrt(2)`); 240 V RMS requires approximately 339 V. A nominal ±350 V DC link therefore makes sense for this output architecture. The earlier notes mentioned ±310 V, while the original repair narrative refers to a −370 V-side channel. The SVG itself labels ±350 V, so this is the documented schematic value, not a claim that the actual rails are fixed at precisely 350 V in every operating mode. The regulation set point and limits should be established from the firmware or measurements.

Each rail is drawn with two 470 µF / 450 V electrolytic capacitors in parallel. At 350 V, the nominal stored energy is about 58 J per rail (`E = 0.5 × 940 µF × 350²`), or about 115 J in the two capacitor banks combined, before accounting for other components. This is a useful indication of the hazards of the DC link even after switch-off.

The examined unit uses a 60 V nominal battery system (five 12 V blocks in series; nominal 300 Wh if populated with 5 Ah blocks). Actual deliverable energy is lower and depends on battery condition, discharge rate, cutoff and conversion losses. The external-battery configuration may differ.

This is a distinctly older design, typical of equipment from the 1990s: even the isolated IGBT gate drivers are built from discrete transistors, diodes, zener diodes, resistors and capacitors rather than dedicated gate-driver ICs. Technologically it is dated, but from an engineering and reverse-engineering point of view it is quite interesting.

Artifacts in the repo:

- [`./sch.spl8`](./sch.spl8)  
  Reverse-drawn **schematic** in **sPlan 8** format. This is the editable source.  
  > Status: ~**90% complete** – good enough to understand the topology, although some minor details may still be missing. The sPlan file has **not** yet received the later positional-designator corrections that currently exist only in the SVG export.

- [`./sch-all.svg`](./sch-all.svg)  
  Complete combined SVG export of the reconstructed schematic. It is kept as the single-sheet source drawing and is not shown in full on this page. The figures below are split views of this same `sch-all.svg`, prepared so the power stage and the gate drivers can be marked up separately in the text.  
  > After AI-assisted comparison with the PCB photos, many copied gate-driver designators were corrected in the SVG exports. Those corrections have **not** been transferred back into `sch.spl8`, so a fresh sPlan export would overwrite them. Orange labels with a trailing `?` mark candidate mappings that still need verification; a dash marks a copied symbol with no separate PCB equivalent. [`./sch-all.svg.bak`](./sch-all.svg.bak) is the previous combined SVG export, before those designator corrections.

- [`./power_board/mge-pulsar-power-preview.svg`](./power_board/mge-pulsar-power-preview.svg)  
  Power-stage sheet used on this page. The board-to-board connector is shown in compact form as matching labels `P1`–`P11`.

  [![Power stage schematic](./power_board/mge-pulsar-power-preview.svg)](./power_board/mge-pulsar-power-preview.svg)

  The same sheet with the mating connector drawn in full is [`./power_board/mge-pulsar-power.svg`](./power_board/mge-pulsar-power.svg). Matching `P1`–`P11` labels denote the same electrical connections on the power-stage and gate-driver sheets.

The older overview image [`./power_board/sch_overview.png`](./power_board/sch_overview.png) remains in the repository.

### IGBT gate driver

The four reconstructed gate-driver channels:

[![Four gate-driver channels](./control_board/mge-pulsar-gate-drivers-preview.svg)](./control_board/mge-pulsar-gate-drivers-preview.svg)

This preview keeps the four channels compact. The same sheet with the mating connector and power-board gate networks drawn in full is [`./control_board/mge-pulsar-gate-drivers.svg`](./control_board/mge-pulsar-gate-drivers.svg).

One isolated channel, driver 1 / T2:

[![Gate driver 1 schematic](./control_board/mge-pulsar-gate-driver-1.svg)](./control_board/mge-pulsar-gate-driver-1.svg)

A longer Russian description of the same channel is in [`prestige-igbt-gate-driver-ru.md`](./prestige-igbt-gate-driver-ru.md). The four physical driver channels on the control board are colour-coded on the labelled panoramas in [`control_board/ai-work/pcb-driver-panoramas-labeled/`](./control_board/ai-work/pcb-driver-panoramas-labeled/). The older single-channel PNG [`./control_board/gate_drv_sch.png`](./control_board/gate_drv_sch.png) remains as an earlier drawing of the same circuit.

The driver is implemented entirely from discrete components and uses a **high-frequency isolation transformer**. The primary-side transistors **Q11/Q12** form the excitation/control circuit of the transformer. The reconstructed circuit is consistent with high-frequency excitation controlled by the logic side rather than transmission of a static level. The exact carrier frequency, modulation and timing have not been established.

Photographic marking `JT` on the dual SOT-143 diodes is consistent with **BAS28**. Older drawings used **BAS25**. This identification is from package marking and should be confirmed before any parts substitution. On the PCB the corresponding transistors are SMD types (`PZT2222A`, `2N7002`, `MMBT3904`/`MMBT3906` or equivalent), even where the reconstructed schematic uses the through-hole family names.

On the isolated secondary side, the same transformer provides both **power and control information** for the driver:

- **D16.1 / C61** generate the approximately **+12 V** rail;
- **D9.1 / C28** generate the approximately **−12 V** rail;
- **Q14/Q15** form the output stage connected to the power IGBT gate, with Q15 providing the active gate-discharge path. The connector exposes separate Gate and Discharge signals; on the power board the external resistors/diodes complete their connection to the IGBT. The ±12 V supplies are local to the channel, not common logic-ground rails.

While high-frequency energy is present on the transformer secondary, C61 and C28 charge through their rectifier paths. Once the total isolated supply span becomes high enough, the **D8 (21 V) / Q13** threshold network changes state. Q13 then drives Q14, causing the IGBT gate to be charged. At the same time, Q17 is driven on through R53 and provides regenerative feedback that keeps the driver in its **ON state**. In other words, this part of the circuit behaves as a small discrete latch rather than requiring the transformer waveform itself to source the IGBT gate continuously.

Turn-off is handled by **Q16**. While the required high-frequency component is still present on the transformer secondary, negative excursions through **D16.2** prevent **C27** from charging to the Q16 turn-on threshold. When those pulses disappear, C27 charges through **R48** (2 kΩ in the schematic), Q16 turns on, Q17 is forced off and Q15 is driven on. The circuit therefore changes to its other stable state and actively discharges the power IGBT gate. The energy stored in C61/C28 allows this turn-off action to remain available briefly even after excitation of the isolation transformer has stopped.

This arrangement is an interesting example of an isolated, transformer-powered **set/reset gate driver built entirely from discrete components**. The 21 V zener network is consistent with qualifying the combined positive/negative supply span before allowing turn-on. The C27 value is not recorded in the drawing, so a numerical loss-of-carrier timeout cannot be derived reliably. The description above is the functional interpretation of the reconstructed circuit, not a measured timing specification.

### Power PCB tracing

- `./power_board/pcb/pcb.lay6_2.lay6`  
  Power PCB in **Sprint-Layout 6** format, traced from photo templates.  
  **Important note:** this is **not** a manufacturing-ready PCB:
  - element sizes and track widths may not match the original,
  - main purpose is to **match front/back layers and connections** for schematic reverse-engineering.

Photo templates used for tracing:

- Component side: [`./power_board/pcb/orig/face_side.jpg`](./power_board/pcb/orig/face_side.jpg), [`./power_board/pcb/orig/face_side_a.jpg`](./power_board/pcb/orig/face_side_a.jpg)
- Solder side: [`./power_board/pcb/orig/back_side.jpg`](./power_board/pcb/orig/back_side.jpg), [`./power_board/pcb/orig/back_side_a.jpg`](./power_board/pcb/orig/back_side_a.jpg)
- Additional processed views: [`./power_board/pcb/IMG_1028_1 (285_2_-20).jpg`](<./power_board/pcb/IMG_1028_1 (285_2_-20).jpg>), [`./power_board/pcb/IMG_1030_1_adj_2.jpg`](./power_board/pcb/IMG_1030_1_adj_2.jpg)

The power-board silkscreen includes `SW REV 101073` and a 2001 date code. The examined control board carries a matching `101073145B` barcode family.

### Repair that led to this reverse engineering

This project started as a repair rather than as a purely academic reverse-engineering exercise. I bought this UPS, powered it up, and after roughly ten minutes it stopped starting normally and began entering a fault state. That made it necessary to trace the power circuitry and understand the gate-driver logic.

The UPS was ultimately returned to working condition. The fault was localized to the isolated gate driver for the **−370 V-side power IGBT channel**: **Q16 had failed**. Because Q16 is responsible for detecting the disappearance of the transformer excitation and switching the discrete latch into the gate-discharge state, its failure prevented the channel from operating correctly. Replacing the faulty device restored normal operation.

The repair was the main reason the power-board schematic, PCB tracing and the separate gate-driver schematic were produced. The −370 V designation is retained as recorded in the original repair notes; the schematic marks the negative rail −350 V. No additional component replacements or measurements are inferred here.

Related repair reports for the same product family (Polish, Elektroda):

- [Prestige EXT 750 — low battery capacity indication and absent charging current (2010)](https://www.elektroda.pl/rtvforum/topic1662304.html). The owner explicitly describes five series-connected batteries. The thread is useful context for the nominal 60 V battery architecture, but contains no confirmed component-level repair.
- [Prestige EXT — no front-panel indications / backup operation (2013)](https://www.elektroda.pl/rtvforum/topic2543578.html). A report of abnormal indications and suspect heat-discoloured PCB areas; no verified solution or schematic was posted. The two-module configuration should not be assumed identical to the examined board.


### Control board

The control board hosts the **MCU** and low-voltage logic that drives the power stage.

Identification from the component-side panorama:

| Marking | Identification |
|---|---|
| `MC68HC11K1CFN4`, `2D56N`, `ZQELB9647` | Motorola M68HC11 **K1** MCU, 84-pin PLCC; ROM disabled, 768 B internal RAM, 640 B internal EEPROM, non-multiplexed external bus, four hardware PWM channels, enhanced timer, ADC, SCI and SPI |
| `C16.000` | 16 MHz crystal; consistent with a 4 MHz E-clock on the HC11K1 |
| U4 / `143650345-000` / `VERSION 02.13` / `© EXIDE EL. 1995` / `9E7E` | External firmware EPROM label; 32 KiB AT27C256 per the programmer record |
| `RA7606`, `RAY Y 9525` (as read from photograph) | Unidentified PLCC-44 IC; see revision comparison below. No verified data sheet or pinout located. A short unverified note is stored as [`components/RA7606.txt`](./components/RA7606.txt) |
| `101073145B` / `SP123100` | Control board barcode label (photographic reading; useful search identifiers) |

Other ICs identified from the component-side panorama and datasheet pinouts (photographic reading, not a continuity survey):

| Ref | Identification | Role suggested by the part type |
|---|---|---|
| U2 | MC34064 | Undervoltage / reset supervisor |
| U3 | 74HC164D | 8-bit serial-in parallel-out shift register |
| U5 | SMP220SRI | Off-line switch-mode controller, consistent with a local auxiliary supply |
| U6 | RA7606 | Unknown PLCC-44 device |
| U7 | LM431ACM | Adjustable shunt reference |
| U8 | ULN2004A | Seven-channel Darlington driver, typically for relays or similar loads |
| U10 | MC34072 | Dual op-amp |
| ISO1–ISO4 | CNY17-3 | Optocouplers; ISO4 is rotated 180° relative to the other three |

Pin functions from the datasheets, with panorama coordinates, are tabulated in [`control_board/ai-work/pcb-ic-pinouts/pinout-map.csv`](./control_board/ai-work/pcb-ic-pinouts/pinout-map.csv). These are package pinouts, not traced board nets.

The K1 derivative is important for reverse engineering: unlike the common A-series HC11 variants, its reset-default peripheral register block starts at `0x0000`, and its internal RAM extends to `0x037F` in the default overlapping register/RAM arrangement. The 640-byte internal EEPROM normally starts at `0x0D80` when enabled. INIT/INIT2 and CONFIG may change the mappings. Therefore an A8/A1 register-symbol map should not simply be reused for this board.

Component documentation:

- [Motorola M68HC11 K Series technical data (MC68HC11KTS/D)](https://dtsheet.com/doc/334856/freescale-mc68hc11k1cfn2) — memory map, peripheral register definitions, interrupts and timing. [Exact MC68HC11K1CFN4 datasheet listing](https://www.alldatasheet.com/datasheet-pdf/pdf/103656/MOTOROLA/MC68HC11K1CFN4.html).
- [Motorola M68HC11 Reference Manual, Rev. 3 (1991, PDF)](https://bitsavers.trailing-edge.com/components/motorola/68HC11/1991_M68HC11RM_Reference_Manual_Rev3.pdf) — CPU architecture and instruction set; use the K-series device documentation for derivative-specific registers.
- [Freescale AN1242 — external memory interfaces](https://www.nxp.com/docs/en/application-note/AN1242.pdf) — includes the non-multiplexed K-series family.
- [Atmel AT27C256R data sheet](https://www.alldatasheet.com/datasheet-pdf/pdf/56140/ATMEL/AT27C256.html) — 32K × 8 OTP EPROM; package and programming details depend on the exact physical suffix.
- Local copies of several component documents are collected in [`./components/`](./components/), including the K-series technical summary, AT27C256, gate-driver transistors and selected power semiconductors.


Artifacts:

- `./control_board/pcb_prestigio_ctrl.lay6`  
  Sprint-Layout 6 project for the **control board PCB**, traced from photos.  
  > Status: **work in progress**, early routing used as a helper to understand connectivity.

- High-quality panoramas of the control board (both sides):  

  **Component side (face):**  
  [<img src="./control_board/pano/panorama_face.jpg" alt="Control board – component side" width="950">](./control_board/pano/panorama_face.jpg)

  **Solder side (back):**  
  [<img src="./control_board/pano/panorama_back.jpg" alt="Control board – solder side" width="950">](./control_board/pano/panorama_back.jpg)

  These panoramas are intended for **component identification** (all SMD markings are readable)
  and for cross-checking the Sprint-Layout project.

  The Photoshop AutoMerge panoramas above look smoother, but they are a poor match as Sprint-Layout templates. For tracing, the manually stitched images are more usable: [`IMG_P_C.jpg`](./control_board/pano/IMG_P_C.jpg) (component side), [`IMG_P_C-HL.jpg`](./control_board/pano/IMG_P_C-HL.jpg) (same view with local highlighting), [`IMG_B_P.jpg`](./control_board/pano/IMG_B_P.jpg) (solder side) and [`IMG_B_P_VF.jpg`](./control_board/pano/IMG_B_P_VF.jpg) / [`panorama_back_FV.jpg`](./control_board/pano/panorama_back_FV.jpg) (solder side flipped to the same left-right orientation as the component side). See [`control_board/pano/info.txt`](./control_board/pano/info.txt).

- `./control_board/sch_psu_templ.spl8`  
  sPlan template related to the control-board auxiliary supply. Treat it as a working fragment, not as a finished control-board schematic.

### Control-board photo markup (`ai-work`)

The folder [`./control_board/ai-work/`](./control_board/ai-work/) contains later photographic mark-up of the same panoramas. It is working material for tracking which parts have already been placed on the schematic, not a substitute for continuity checks.

| Folder | Contents |
|---|---|
| [`pcb-driver-panoramas-marked/`](./control_board/ai-work/pcb-driver-panoramas-marked/) | Four gate-driver channels outlined on both sides; SVG overlay layers and `marker-index.csv` |
| [`pcb-driver-panoramas-labeled/`](./control_board/ai-work/pcb-driver-panoramas-labeled/) | Same driver mark-up with positional designators added |
| [`pcb-ic-pinouts/`](./control_board/ai-work/pcb-ic-pinouts/) | Datasheet pin names overlaid on the ICs and optocouplers |
| [`pcb-discrete-semiconductors/`](./control_board/ai-work/pcb-discrete-semiconductors/) | Discrete transistors, diodes and related packages, with confidence levels in CSV |

Driver-channel colours used in the labelled panoramas: cyan = driver 1 / T2, yellow = driver 2 / T3, magenta = driver 3 / T4, green = driver 4. Each `README.txt` in those folders records image size, colour legend and limitations. Zip archives of the same sets are stored beside the folders.

**Component side, driver designators:**  
[<img src="./control_board/ai-work/pcb-driver-panoramas-labeled/panorama_face_marked.jpg" alt="Control board component side with gate-driver designators" width="950">](./control_board/ai-work/pcb-driver-panoramas-labeled/panorama_face_marked.jpg)

**Solder side, flipped, driver designators:**  
[<img src="./control_board/ai-work/pcb-driver-panoramas-labeled/panorama_back_FV_marked.jpg" alt="Control board solder side with gate-driver designators" width="950">](./control_board/ai-work/pcb-driver-panoramas-labeled/panorama_back_FV_marked.jpg)

**IC pin labels:**  
[<img src="./control_board/ai-work/pcb-ic-pinouts/panorama_face_pinouts.jpg" alt="Control board IC pin labels" width="950">](./control_board/ai-work/pcb-ic-pinouts/panorama_face_pinouts.jpg)

**Discrete semiconductors:**  
[<img src="./control_board/ai-work/pcb-discrete-semiconductors/panorama_face_discrete.jpg" alt="Control board discrete semiconductors, component side" width="950">](./control_board/ai-work/pcb-discrete-semiconductors/panorama_face_discrete.jpg)

---

## Firmware

The control board uses an external **27C256** EPROM with the UPS firmware.

- `./rom/27c256.bin`  
  Raw **firmware dump** from the AT27C256 EPROM  
  (read with a **GQ-3X** programmer).  
  The Ghidra project keeps a second copy as `./rom_dasm/27c256.bin`.

### Firmware identity and integrity

The following values were calculated directly from `27c256.bin` rather than taken from the sticker:

| Property | Value |
|---|---|
| File length | 32,768 bytes (`0x8000`) |
| CPU mapping used for analysis | `0x8000–0xFFFF` |
| Firmware version | `02.13` (also visible in the ROM copyright string) |
| EPROM label | `143650345-000`, U4 |
| Additive checksum (sum of all unsigned bytes modulo 65536) | `0x9E7E` |
| SHA-256 | `422b3adbc4adc4bd9f09e8bc383fee0c96d0a92c48e203e32b1ea768437c0086` |
| Reset vector | `0xFFFE → 0xCBC8` |

The 16-bit additive checksum exactly matches the `9E7E` code printed on the EPROM label. This is strong corroboration that the dump belongs to that labelled firmware revision. It is not a cryptographic certificate from the manufacturer. The MCU's own EEPROM contents, if used for configuration/calibration, are not part of this external EPROM dump.

### Ghidra disassembly project

- `./rom_dasm/`  
  Ghidra project for disassembling and analysing the 27C256 firmware.

This project uses an additional HC11 language module for Ghidra:

- **MC68HC11 language for Ghidra** (third-party project):  
  <https://github.com/GaryOderNichts/ghidra-hc11-lang>

#### How to use with Ghidra (short version)

1. Install Ghidra.
2. Clone / download [`ghidra-hc11-lang`](https://github.com/GaryOderNichts/ghidra-hc11-lang) and install it into Ghidra’s `Processors` folder (see that project’s README).
3. Open the project in `./rom_dasm/` (e.g. `HC11_UPS.gpr`).
4. Make sure the program is loaded as:
   - **Processor**: HC11
   - **Base address**: `0x8000` (27C256 mapped to `0x8000–0xFFFF`)
5. The reset vector at `0xFFFE` points to `0xCBC8` in this dump. Start code analysis there, create the interrupt labels below, and follow initialization, ISRs, the main loop and serial protocol routines. Use the K-series register map independently of the CPU language module.

> The disassembly / analysis is **in progress**, not complete. Function names, flags and comments will likely evolve over time.

The language module's [Ghidra stack-frame issue #6902](https://github.com/NationalSecurityAgency/ghidra/issues/6902) is worth keeping in mind when reviewing decompiler output: HC11 stack semantics require special care. Assembly remains the authority when the decompiled C-like output seems inconsistent.

#### Interrupt and reset vectors

The following addresses are decoded as big-endian 16-bit words from the last 42 bytes of the image. Source names follow the Motorola K-series vector table, not guesses based on routine contents.

| Vector address | Handler | Source |
|---|---|---|
| `FFD6` | `A694` | SCI |
| `FFD8` | `B6C5` | SPI |
| `FFDA` | `D263` | Pulse accumulator input edge |
| `FFDC` | `D26A` | Pulse accumulator overflow |
| `FFDE` | `D271` | Timer overflow |
| `FFE0` | `BF6B` | Timer IC4/OC5 |
| `FFE2` | `B73F` | Timer OC4 |
| `FFE4` | `D02C` | Timer OC3 |
| `FFE6` | `D02C` | Timer OC2 |
| `FFE8` | `DCCB` | Timer OC1 |
| `FFEA` | `A3E8` | Timer IC3 |
| `FFEC` | `A3B2` | Timer IC2 |
| `FFEE` | `A389` | Timer IC1 |
| `FFF0` | `D299` | Real-time interrupt |
| `FFF2` | `D27F` | IRQ |
| `FFF4` | `D283` | XIRQ |
| `FFF6` | `D287` | SWI |
| `FFF8` | `D22A` | Illegal opcode trap |
| `FFFA` | `CBC8` | COP watchdog reset |
| `FFFC` | `CBC8` | Clock monitor reset |
| `FFFE` | `CBC8` | Reset |

All 21 vector targets lie inside the mapped EPROM. Two compare channels share `D02C`, and the three reset sources share `CBC8`. The vector destinations alone do not establish which interrupt sources are enabled during operation.

The first instructions at the reset entry are particularly revealing:

```asm
CBC8  8E 03 7F   LDS  #$037F
CBCB  BD BC 9D   JSR  $BC9D
CBCE  86 55      LDAA #$55
CBD0  97 3A      STAA $3A
CBD2  86 AA      LDAA #$AA
CBD4  97 3A      STAA $3A
```

`0x037F` is consistent with the top of the default K-series RAM map. The writes of `0x55` followed by `0xAA` to COPRST (`0x003A` at the default register location) implement the documented watchdog-service sequence. This independently corroborates the choice of CPU derivative and reset entry. The purpose of the initial subroutine at `0xBC9D` still requires analysis.

#### Diagnostic and protocol strings

The ROM contains a surprisingly rich set of text strings, including an apparent engineering diagnostic display with internal measurements, state flags and PWM-related fields. Examples below are exact anchors within the supplied binary, at CPU addresses with the `0x8000` base applied (file offset = address − `0x8000`).

| Address | Example | Relevance |
|---|---|---|
| `887F` | `EXIT BCM` | Binary Computer Mode lead |
| `9564` | `Powerware Prestige` | Product identification |
| `A974` | `ROMFAI` | ROM-failure status field |
| `A9F1` | `UTIL_V` | Measurement display; nearby strings include positive/negative rail voltage, input/output current and temperature |
| `AA92` | `PWM_CH1` | Four PWM channels and an inverter/rail-control display |
| `AB3F` | `BOOST_STATE` | Boost/inverter states, UPS time and remaining battery time |
| `D323` | `UPS SERIAL COMMUNICATIONS MENU` | Main terminal configuration menu |
| `D8F8` | `Copyright (c)` | Exide copyright and version 02.13 |
| `E364` | `BATTERY VOLTAGE` | User-visible status output |
| `E8AB` | `BCM LAN` | LAN configuration / binary-mode references |

There are also names for over/undervoltage, ramp-up, synchronization, bypass, battery relay, charger and EEPROM-related states. String cross-references are excellent starting points for locating the formatter, status structure, measured ADC quantities, PWM calculations, fault flags and communications state machine. The internal diagnostic display is distinct from the documented user-facing status menu; its activation method and individual field encodings are not yet known. No service password or undocumented command sequence has been established.

A minimal offline verification script for the image (run from the repository root):

```python
from pathlib import Path
from hashlib import sha256

rom = Path("rom/27c256.bin").read_bytes()
assert len(rom) == 0x8000
print(f"sum16: {sum(rom) & 0xffff:04X}")
print(f"sha256: {sha256(rom).hexdigest()}")
for addr in range(0xFFD6, 0x10000, 2):
    i = addr - 0x8000
    print(f"{addr:04X}: {int.from_bytes(rom[i:i+2], 'big'):04X}")
```

---

## Serial communications and original monitoring software

The manufacturer documentation and the EPROM provide particularly useful complementary information. Unlike many UPS models of the era, this unit has an interactive terminal interface as well as machine-readable modes; no proprietary host software is needed for basic terminal diagnostics.

### Documented terminal interface

See the manufacturer's user guide, printed pp. 45–53. In serial mode the DB-25 connector uses pin 2 for data **to** the UPS, pin 3 for data **from** the UPS and pin 7 for signal ground (directions relative to the UPS). The other pins have mode-dependent functions, including hardware shutdown and network-status signalling. A fully wired standard serial cable is not necessarily suitable. Confirm the active mode and wiring against the guide; use only the three specified serial signals for terminal-only communication. Do not connect TTL UART levels directly to an RS-232 port.

The normal starting setting given in the manual is 2400 baud, 8N1. A terminal sends Ctrl-C to request the configuration menu. Its options include continuous transmission, polled and smart status dumps (Ctrl-E for polling), ASCII and VT100 terminal formats, a printer format, and communications configuration. The ROM includes the corresponding strings and baud selections from 300 to 19200 baud. Some modes are mutually exclusive with the network-contact configuration. Consult the manual rather than changing any settings on an UPS supplying critical equipment; in particular, shutdown control may be exposed through the connector.

For future protocol work, a read-only serial capture of the ASCII/VT100 and polled modes would be a useful baseline, followed by correlating the captured fields with the firmware formatter and SCI interrupt at `0xA694`.

### Binary Computer Mode (BCM) and XCP

One of the most significant external references is Eaton's [XCP Protocol Specification, document 164 700 197 Rev C1 (13 February 2009)](https://networkupstools.org/historic/v2.8.3/protocols/eaton/XCP_Rev_C1_Public_021309.pdf). Section 1.1 explicitly identifies the Prestige series as an earlier **BCM** implementation. The later XCP specification documents framing, commands and data blocks, and is useful as a comparative reference, but it should not be presumed to describe every command of the older firmware 02.13. A local copy of that PDF is stored as [`comm/XCP_Rev_C1_Public_021309.pdf`](./comm/XCP_Rev_C1_Public_021309.pdf).

There is concrete evidence of third-party support:

- [Network UPS Tools — Powerware Prestige 1000VA compatibility report](https://networkupstools.org/ddl/Powerware/Prestige_1000VA.html): a user reported operation with NUT 2.0.4's `bcmxcp` serial driver, firmware **02.07**, and a 240 V nominal model. The captured report contains input/output frequency, battery voltage and charge, estimated runtime and load. The associated dummy-ups data file is linked there.
- [NUT `bcmxcp` driver documentation](https://networkupstools.org/docs/man/bcmxcp.html) and [driver source code](https://github.com/networkupstools/nut/blob/master/drivers/bcmxcp.c) — useful references for byte framing, identification, measurements, alarms and checksums. Compare implementations against actual captures or the ROM rather than assuming full command compatibility. A snapshot of the driver source and a saved NUT manual page are in [`comm/bcmxcp.c`](./comm/bcmxcp.c) and [`comm/BCMXCP.mhtml`](./comm/BCMXCP.mhtml).

The firmware examined in this repository is **02.13**, not the reported 02.07. BCM-related ROM strings and the published device report make this a promising direction, but no live NUT compatibility test has been performed on the unit documented here.

### Legacy Exide / Powerware applications

The Prestige user guide explicitly recommends **OnliNet** or **LanSafe** in its serial data-dump, terminal or printer modes (printer mode preferred), and mentions **OnliSafe** for AS/400-style contacts. These are the historically relevant application names, separate from the original firmware.

- [LanSafe III & FailSafe III manufacturer brochure, circa 2000 (PDF)](https://electronicsandbooks.com/edt/manual/Hardware/P/Powerware/_www/ll%20download.asp-file%3DSFT19FXA%20c20000201%20%5B4%5D.pdf) explicitly lists Prestige 9 among the units bundled with the software. The bundled multi-platform CD is a useful archival target.
- [Powerware Software Suite CD / LanSafe v5 description](https://www.maxpowercorp.com/software_and_connectivity.html) — a period reseller description of the later CD distribution. A saved copy of that page is [`comm/MaxPower Corporation - Software and Connectivity.mhtml`](./comm/MaxPower%20Corporation%20-%20Software%20and%20Connectivity.mhtml).
- [LanSafe 5.11 — reseller download listing](https://secure.ups-trader.co.uk/home/910-lansafe-511-software-download.html) — potential source for a later version. The repository now also contains [`comm/LanSafe_511_win.exe`](./comm/LanSafe_511_win.exe). Installer contents, authenticity and compatibility with this Prestige firmware have not been verified; do not treat the file as a confirmed original disc image.
- [Historical Powerware LanSafe 6 download URLs (forum, 2008)](https://forums.whirlpool.net.au/archive/701437) — original vendor URL patterns for archival searches; these are later releases and their support for Prestige is unconfirmed.

An authentic original OnliNet / OnliSafe installer or Prestige-era Software Suite CD image was not located in the available sources. If one becomes available, inspect version metadata, file hashes, serial-protocol modules and documentation before attempting installation; legacy software should be analysed in an isolated offline VM. NUT and the terminal interface offer practical alternatives for protocol research in the meantime.

Collected communication material currently lives in [`./comm/`](./comm/): XCP PDF, NUT `bcmxcp` source and manual snapshot, LanSafe 5.11 installer, and the MaxPower software page.


---

## Internal photo gallery

A few internal photos to give a visual overview of the hardware and component layout.

### Examined unit, boards removed

These photographs show the **examined unit** with the power board and the piggy-back control board still assembled:

| | |
|---|---|
| [<img src="./_img/IMG_1317.JPG" alt="Examined UPS boards, power side" width="350">](./_img/IMG_1317.JPG) | [<img src="./_img/IMG_1320.JPG" alt="Examined UPS boards, second power-side view" width="350">](./_img/IMG_1320.JPG) |
| [<img src="./_img/IMG_1321.JPG" alt="Examined UPS boards, top view" width="350">](./_img/IMG_1321.JPG) | [<img src="./_img/IMG_1318.JPG" alt="Examined UPS boards, control board edge" width="350">](./_img/IMG_1318.JPG) |
| [<img src="./_img/IMG_1319.JPG" alt="Examined UPS boards, angled control-board view" width="350">](./_img/IMG_1319.JPG) | |

The control board sits along one long edge of the power board. Visible landmarks include the MC68HC11, the labelled 27C256, the RA7606 PLCC, four blue DC-link capacitors, the toroidal magnetics and the large heatsink. Click any thumbnail to open the full-resolution image.

### Older internal views

These earlier photographs mainly show the **power board** and high-power section, plus a previous control-board revision:

| | |
|---|---|
| [<img src="./_img/46172w.jpg" alt="Power board view 1" width="350">](./_img/46172w.jpg) | [<img src="./_img/46173w.jpg" alt="Power board view 2" width="350">](./_img/46173w.jpg) |
| [<img src="./_img/46174w.jpg" alt="Power board view 3" width="350">](./_img/46174w.jpg) | [<img src="./_img/prev_ctlbrd_rev.jpg" alt="Previous control board revision" width="350">](./_img/prev_ctlbrd_rev.jpg) |

### Previous control-board revision

The last photo shows a notable difference compared to the control board currently traced in this project:

- This older revision **does not** have the mysterious IC marked **RA7606** (marked `RAY Y 9525` on the photographed newer board), which is present on the board I’m reverse-engineering now.
- RA7606 may be a custom or application-specific device, but its manufacturer, function and pinout have not been conclusively established. The earlier Fairchild attribution is unverified. A useful next step is comparing the older board routing and the HC11/PWM-related traces on both hardware revisions, without assuming pin-level compatibility.

These photos are mainly for **visual identification of board revisions** and for cross-checking topology while working with the schematics and PCB projects.

---

## Repository layout

```text
_img/
  device.jpg                 – photo of the UPS (front/case)
  IMG_1317.JPG … IMG_1321.JPG – examined unit, boards removed
  46172w.jpg                 – older internal power board photo
  46173w.jpg                 – older internal power board photo
  46174w.jpg                 – older internal power board photo
  prev_ctlbrd_rev.jpg        – photo of previous control-board revision

sch.spl8                     – reverse-drawn schematic (sPlan 8), editable source
sch-all.svg                  – complete combined SVG export, including later designator corrections
sch-all.svg.bak              – previous combined SVG export, before those corrections

power_board/
  mge-pulsar-power-preview.svg – power-stage sheet with compact P1–P11 connector labels
  mge-pulsar-power.svg         – same power-stage sheet with the mating connector drawn in full
  sch_overview.png             – older compact overview of the power-stage topology
  pcb/
    pcb.lay6_2.lay6            – Sprint-Layout 6 project for the power PCB (for reverse only)
    orig/                      – power-board photo templates

control_board/
  mge-pulsar-gate-drivers-preview.svg – four gate-driver channels, compact connector view
  mge-pulsar-gate-drivers.svg         – four gate-driver channels with mating connectors
  mge-pulsar-gate-driver-1.svg        – schematic of driver 1 / T2
  gate_drv_sch.png                    – older single-channel gate-driver drawing
  sch_psu_templ.spl8                  – auxiliary-supply schematic fragment
  pcb_prestigio_ctrl.lay6    – Sprint-Layout 6 project for the control PCB (WIP)
  pano/                      – control-board panoramas and tracing templates
  ai-work/                   – photographic mark-up of drivers, IC pins and discretes

components/                  – local component datasheets and notes
comm/                        – serial-protocol references, NUT bcmxcp snapshot, LanSafe installer

rom/
  27c256.bin                 – raw EPROM (AT27C256) dump, MC68HC11 code

rom_dasm/
  ...                        – Ghidra project for disassembling 27c256.bin
                              (requires ghidra-hc11-lang)

Powerware PRESTIGE User Manual.pdf
README.md                    – this file
prestige-igbt-gate-driver-ru.md – Russian notes on the discrete gate driver

```

## Status

- ✅ Combined schematic – **~90% complete**; page figures are the split sheets `mge-pulsar-power-preview.svg` and `mge-pulsar-gate-drivers-preview.svg`
- 🟡 sPlan source `sch.spl8` – still the editable original; AI designator corrections from the SVG have **not** been copied back yet
- 🟡 Power board PCB tracing – **usable for connectivity / net tracing**, not for fabrication  
- 🟡 Control board PCB – **early tracing / WIP**; photo mark-up of drivers, IC pins and discretes is in `control_board/ai-work/`
- 🟡 Firmware disassembly – **ongoing** (ISRs, main loop, SCI, event/logging system already partially documented; version/checksum and vector table independently verified)
- 🟡 Communications – terminal menus and BCM leads identified; local reference files are in `comm/`; protocol and live compatibility of firmware 02.13 remain to be tested

Contributions (photos, measurements, dumps from other ratings in the **600–1800 VA** range, etc.) are very welcome.

---

## Safety notice

This project deals with:

- **Mains voltage** (230 V AC or similar),
- **High-voltage DC rails** (schematic ±350 V; about 700 V rail-to-rail),
- **60 V battery packs** with significant stored energy.

Working on live UPS hardware is **dangerous** and can be **lethal**.

- Do **not** attempt repairs or modifications unless you understand high-voltage safety.
- Disconnect and isolate all energy sources, including internal and external battery packs; verify absence of hazardous voltage with suitable equipment before touching circuitry. Capacitors may retain charge after disconnection.
- An isolation transformer alone is not sufficient to protect against the split DC link or battery energy. This documentation is not a live-service procedure.
- The information here is provided **for educational and repair/diagnostic purposes only**, with no guarantees.

---

## Trademarks & copyright

- **Powerware**, **Eaton** and any model names (e.g. *Prestige Series 600–1800 VA*) are trademarks of their respective owners.
- This repository contains **reverse-engineered documentation** and a ROM dump for **research, education and repair**.  
  Original firmware and designs remain the intellectual property of their respective owners.
- If you are the rights holder and have concerns about any particular file or detail, please contact the maintainer of this repository.
