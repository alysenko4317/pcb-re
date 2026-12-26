# XO PSA-700 / JD0035-Q600W-AC-V1 — Inverter Reverse Engineering

This repository contains reverse-engineering material collected while diagnosing and attempting to repair the inverter board from a PSA-700 power station.

The original repair was unsuccessful, but a substantial part of the inverter circuitry was traced and several useful observations, measurements, and software tools were collected during the investigation.

## Device identification and OEM platform

| Parameter | Identification / advertised value |
|---|---|
| Model | XO PSA-700 (also XO-PSA-700 / PSA-700W) |
| PCB marking | `JD0035-Q600W-AC-V1` |
| PCB date | `20221101` (silkscreen; interpreted as 2022-11-01) |
| Main MCU | HDSC HC32F030J8TA, LQFP48 |
| Isolated HV MCU | CHIPSEA CSU32M11, SOP16 |
| AC output | 700 W, pure sine wave, 220–240 V / 50 Hz (regional version) |
| AC charging | 500 W advertised; reversible inverter |
| Battery | 25.6 V nominal, 24 Ah, 614.4 Wh; 32 × 32700 LiFePO4 cells, 8S4P (advertised, not pack teardown verification) |
| USB-C | PD 100 W advertised |
| DC and solar inputs | DC5521; published limits vary between regional listings |
| Converter switching frequency | Approximately 25 kHz, measured during the investigation |
| HV DC bus | Approximately 400 V (observed) |

The PCB's 600 W designation is a platform identifier, not proof of the continuous output rating. The battery's 192000 mAh marketing figure is expressed at single-cell nominal voltage, not at 25.6 V.

### Strong OEM candidate: WONSLON D-PPS-700

A 44-page [WONSLON product catalogue](https://s.globalsources.com/IMAGES/SPL/PDF/386/D9406911006386.pdf) contains the **D-PPS-700 (page 26)**. Its enclosure layout, folding top handle, display, vertically stacked AC outlets, lighting and DC/USB sections closely match the [XO product photograph](https://img.ktc.ua/img/base/1_505/9/458559.jpg). The manufacturer's advertised specifications also match unusually closely: 614.4 Wh, 8S4P 32700 LiFePO4, 700 W AC, 500 W AC charging, 100 W USB-C, and approximately 8.5 kg. Catalogue dimensions of 305 × 210 × 200 mm agree with one XO retailer listing.

- [WONSLON D-PPS-700 catalogue page](https://s.globalsources.com/IMAGES/SPL/PDF/386/D9406911006386.pdf#page=26)
- [Zhongshan Wonslon Technology Co., Ltd., neutral-brand D-PPS-700 listing](https://www.globalsources.com/Portable-power/Power-tool-1198948290p.htm)
- [WONSLON D-PPS-700 Pro, catalogue page 31](https://s.globalsources.com/IMAGES/SPL/PDF/386/D9406911006386.pdf#page=31), a related 700 W / 614.4 Wh model with different enclosure details
- [D-PPS-700 Pro supplier listing](https://www.globalsources.com/Camping-electronic/portable-power-station-1202507780p.htm)
- [S-PPS-700, catalogue page 23](https://s.globalsources.com/IMAGES/SPL/PDF/386/D9406911006386.pdf#page=23), another product in the same advertised power/energy class

The supplier's listing offers a neutral-brand product, strengthening the OEM hypothesis. **WONSLON is a strong candidate for the underlying product platform, not a proven manufacturer of the exact XO PCB.** No photograph showing the JD0035 PCB in a WONSLON unit has been found; do not infer board interchangeability, firmware or BMS compatibility.

### Product documentation

- [XO PSA-700 user manual, PDF (Climagroup mirror)](https://climagroup.ua/storage/app/uploads/public/68f/392/87e/68f39287e7dbd976203019.pdf)
- [XO PSA-700 specifications, including 8S4P configuration](https://www.pappaselectric.gr/product/xo-psa-700-power-station-192000mah-614wh/)
- [XO wholesale catalogue, EAN 6920680834341](https://www.ttaiz.com/product/psa-700-192000mah-614wh-outdoor-lighting-energy-storage-powe-34341?shop=online)
- [XO product photographs and specifications (KTC)](https://ktc.ua/goods/zaryadna_stanciya_xo_psa_700_700w_614wh.html)
- [XO product dimensions and specifications (ALLO)](https://allo.ua/ua/zarjadnye-stancii/zarjadnaja-stancija-xo-psa-700-700-vt-614-vt-god-lifepo4-psa-700.html)

Retailer figures for maximum solar input, charging limits and enclosure dimensions are inconsistent. The documentation is for product identification, not validation of battery charging settings or component limits. No factory service manual, independent exact PCB schematic, or verified public factory firmware dump was located.

## PCB Photos

Component side:

![PSA-700 inverter board — component side](<pcb/IMG_1070_5_FV_FH+micro (351-3-8).jpg>)

Back side:

![PSA-700 inverter board — back side](<pcb/IMG_1068_3-FV_FH+micro (351-3-3).jpg>)

## Schematic

The inverter schematic is available in two forms:

- `inv2.spl8` — the primary editable schematic in **sPlan 8** format;
- `inv2.svg` — an SVG export intended for convenient viewing directly from the repository.

The sPlan file is the main source, and the SVG version is intended to be kept synchronized with it.

![PSA-700 inverter schematic](inv2.svg)

The schematic was reconstructed manually from the PCB, so it should be treated as reverse-engineering work rather than a verified manufacturer schematic.

The traced circuitry includes the inverter power stage, gate-drive circuitry, auxiliary supplies, hardware protection circuitry, and the interfaces around the main MCU and the isolated high-voltage section.

## Repair History

The station arrived after an incomplete previous repair with the inverter still non-functional.

Replacing the **LM393** used in the protection circuitry allowed the inverter to start. After that repair, a 40 W test lamp lit smoothly and then faded out. The primary/PWM and sine-forming signals continued for roughly two seconds; the synchronous-rectifier PWM disappeared much earlier (approximately 0.5 s after start in the original notes). No obvious hardware protection signal was observed during this behavior, which suggested that at least a large part of the power stage was operational but that some internal firmware condition was still not being satisfied.

Further measurements showed that the synchronous-rectifier drive disappeared earlier than the rest of the inverter control signals: the rectifier started, its PWM pulse width increased during startup, and then the MCU stopped driving it while the primary-side converter and sine-forming stage continued briefly before shutdown.

The original repair attempt ended after the main MCU was accidentally damaged during probing. A temporary wire soldered for measurements had a loose end that touched the case of a capacitor charged to battery voltage. This damaged the controller and made further repair of the original board impractical.

Although the repair itself therefore ended unsuccessfully, the reverse-engineering work completed before that point is preserved in this repository.

## Communication and Software Tools

Some additional work was done around the controllers and communication interfaces used by the inverter.

### HC32F030 Flasher

`soft/HC32F030 Flasher`

A UART-based utility for working with the **HC32F030** family MCU used on the board. It is based on the MCU's serial bootloader/ISP interface and can be used for operations such as reading, writing, erasing, verifying, locking, and rebooting supported HC32 devices.

### CHIPSEA UART Reader

`soft/CHIPSEA UART Reader`

A small utility used to capture and inspect the UART communication between the main MCU and the auxiliary **CHIPSEA** MCU located in the isolated high-voltage section.

The observed link uses approximately **2400 baud**, 8N1, with **10-byte packets** transmitted about every 50 ms. The last byte is an XOR checksum over the first nine bytes with constant `0x55` (not a polynomial CRC). The capture utility used a configured baud rate of 2416; nominal protocol speed is approximately 2400 baud.

The auxiliary MCU reports several measurements from the high-voltage section, including the HV ground/reference level, the approximately +400 V rail, current-sense information, and the auxiliary supply voltage, together with a status byte.

More detailed protocol notes and measurements are included in the repository.

#### UART packet format

| Offset (zero-based) | Field | Notes |
|---|---|---|
| 0–1 | HV reference / ground-sense code | CSU32M11 pin 14, unsigned little-endian |
| 2–3 | HV positive-rail code | Pin 15, unsigned little-endian |
| 4–5 | Shunt-current magnitude code | Pin 12 via LM324; 2.5 V = zero; both polarities give positive codes in the experiments |
| 6–7 | Auxiliary supply code | Pin 13, unsigned little-endian |
| 8 | Status flags | See below |
| 9 | XOR checksum | XOR bytes 0–8 and 0x55 |

The recorded voltage calibration is approximately 238–239 counts per volt at the MCU analog input over the measured linear range, not at the actual high-voltage node. Near 4 V the values approach saturation. The current field appears to encode magnitude on both sides of the 2.5 V offset; direction may be conveyed separately or inferred from operating state. Do not assign physical voltage/current units without verifying the analog front end and scale factors.

Observed status flags from pin-forcing tests: 0x04 (auxiliary supply), 0x10 (pin 7 asserted low), 0x20 (pin 6 asserted high), 0x40 (pin 8 asserted low). The physical meaning of all overload-related flags is not completely established. The original log also contains combined states 0x14 and 0x24, consistent with a bit mask.

Offline validation (December 2026): all 14 sample frames pass the XOR check. In the 666-frame forced-error capture, 665 pass; line 36 is invalid (computed 0x64 versus recorded 0x00). Keep the invalid frame in the raw data rather than silently repairing it. A zero status is not proof that the complete inverter is fault-free.

### Panel I²C protocol — new offline result

The original I²C capture (`I2C sniff.txt`) contains 22 parseable records. Every one fits:

```text
[register/command] [payload length] [payload bytes...] [CRC-8]
```

CRC parameters matching **22/22** records:

- Polynomial: 0x07 (MSB first, no input/output reflection)
- Initial value: 0x69
- Final XOR: 0x55
- Input: first two bytes followed by the recorded payload (no final CRC)

```python
def panel_crc8(data: bytes) -> int:
    crc = 0x69
    for value in data:
        crc ^= value
        for _ in range(8):
            crc = ((crc << 1) ^ (0x07 if crc & 0x80 else 0)) & 0xFF
    return crc ^ 0x55

assert panel_crc8(bytes.fromhex("21 01 64")) == 0xAC
assert panel_crc8(bytes.fromhex("22 01 5A")) == 0xAB
assert panel_crc8(bytes.fromhex("00 02 3D 0A")) == 0x56
```

An equivalent parameter pair (init 0x94, xorout 0xA8) fits the same records. The effective initialization may also reflect an unrecorded address or protocol prefix. Only the checksum relationship for these captures is established; additional full bus captures, address/direction and ACK/STOP information are needed to uniquely identify firmware intent.

| Command | Recorded payload examples | Tentative interpretation |
|---|---|---|
| 0x00 | 00 00; 3D 0A | Little-endian 2621 could be 26.21 V if scaled by 100; hypothesis only |
| 0x16 | 00; 08 | Unknown state/flags |
| 0x18 | 02; 03 | Unknown state/control |
| 0x21 | 64; 5A; 64 64; 5A 5A | 100 and 90 decimal; could be percentage-like values |
| 0x22 | 64; 5A | Unknown, similar values |
| 0x1D | 58 02; 71 02 | Little-endian values 600 and 625; units unknown |
| 0x1E | 02 | Unknown |
| 0x15 | 00 00 00 00; 00 08 00 03 | Unknown four-byte payload |
| 0x19 | 00 00 00 00 | Unknown |
| 0x0C | 00 00 00 00 00 00 | Unknown |

The command meaning, slave address, timing and read/write direction remain unresolved. This analysis was performed on saved data only, not on the live power board.

## Architecture Notes

The inverter is a reversible design built around multiple actively switched power stages and controlled primarily by a single MCU. In particular, the same controller drives the primary converter, the MOSFET synchronous rectifier on the transformer secondary, and the output sine-forming stage.

One interesting aspect of this implementation is the synchronous rectifier. There does not appear to be a direct high-speed current-feedback signal from the isolated high-voltage section to the main MCU. Instead, measurements from that section are collected by the auxiliary CHIPSEA MCU and returned over the isolated UART link at roughly 50 ms intervals — far too slowly to participate directly in individual switching decisions at the approximately 25 kHz converter frequency.

This raises an interesting reverse-engineering question about how the firmware determines the correct synchronous-rectifier timing and how it detects loss of the expected operating conditions. The available measurements suggest that the MCU must rely primarily on predetermined switching relationships and slower indirect feedback rather than cycle-by-cycle current sensing through the UART. This is consistent with a common timer timebase: deterministic transformer polarity and gate timing follow from control of both switching stages, not random switching. At 25 kHz, 50 ms corresponds to about 1250 switching cycles. The schematic also shows local protection and fast enable/gate-inhibit paths; UART is not the only possible mechanism for hardware to interrupt switching.

That does not by itself imply that the design is incorrect — this is a production power station and the implementation evidently works in normal units — but it is an unusual and interesting part of the topology worth documenting.

### Circuit blocks identified in the reconstructed SVG

- Battery-side center-tapped transformer primary and push-pull MOSFET stage, with discrete gate-drive circuitry.
- Secondary active full bridge Q5–Q8, approximately 400 V DC bus and separate output/charging H-bridge Q1–Q4 with LC filtering.
- Four EG3113 half-bridge drivers and two CA-IS3740 four-channel isolators (REC and INV). CA-IS3720 is also shown for additional isolated digital signals.
- CSU32M11 acquisition of the four analog quantities, local comparator/protection circuits (LM393 and LM324), and control/enable signal paths. A schematic label is not automatically a verified firmware function.
- AC-input auxiliary flyback supplies using OB25133JPA and transformers marked OB25133-12V and OB25133-30V, plus a low-voltage HX1314G buck regulator.
- Separate AC input/output current and voltage-sense transformer paths. A previous note calls the output feedback a current transformer; the schematic also explicitly shows output voltage sensing via T3 (AC_U_OUT) separately from T2 (AC_I_OUT). Do not conflate them.

#### Component documentation

| Component | Documentation / use |
|---|---|
| HC32F030J8TA | [Manufacturer product and downloads](https://www.xhsc.com.cn/product/1271.html) (English datasheet Rev 2.30, reference manual Rev 2.50, MCU development tools and IAP documentation); [Keil device details](https://www.keil.com/dd2/hdsc/hc32f030j8ta/), [device pack](https://www.keil.arm.com/packs/hc32f030-hdsc/devices/) |
| CSU32M11 | [CHIPSEA product page and programming tools](https://en.chipsea.com/product/details/?id=923&pid=88), [CSU32M10/32M11 user manual including SOP16 pinout, PDF](https://crossic.com/wp-content/uploads/2021/12/CSU32M10_32M11%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C_1630666811648-2.pdf#page=10) |
| EG3113 | [EGMicro gate driver list and datasheet downloads](https://www.egmicro.com/products/filter_drive?category_id=30&lang=en) — 600 V class half-bridge driver; datasheet lists high-active HIN and low-active LIN, relevant when checking gate logic |
| CA-IS3740LW | [Chipanalog CA-IS374x datasheet (PDF)](https://www.chipanalog.com/Public/Uploads/uploadfile/files/20250215/CAIS374xdatasheetVersion1.08.pdf) — four channels in one direction, low default output for L version |
| CA-IS3720 | [Chipanalog CA-IS372x datasheet (PDF)](https://e.chipanalog.com/Public/Uploads/uploadfile/files/20240611/CAIS372xdatasheetVersion1.06en.pdf) |
| OB25133JPA | [On-Bright OB2513x datasheet (PDF mirror)](https://xonstorage.z8.web.core.windows.net/pdf/onbright_ob25133jpa_apr22_xonlink.pdf) — primary-side-regulated auxiliary AC/DC switch |
| HX1314G | [Datasheet (PDF)](https://datasheet.lcsc.com/datasheet/pdf/707d83003ab3125f1fab8b22270ade0f.pdf) — synchronous buck converter |

The CSU32M11 SOP16 pinout identifies pins 12–15 as analog-capable, consistent with the measured channel assignments. Its datasheet is useful for identifying the MCU's programming interface; it is not a dump of the PSA-700 application. CHIPSEA provides CSU-IDE and CSWrite/CSWriter tooling on the product page. No readback of the station's CSU32M11 firmware was obtained.

### Independent repair cases and related sources

| Source | What it adds |
|---|---|
| [Porterlv — XO PSA-700 inverter repair (2023-11-28)](https://www.youtube.com/watch?v=4h2iaSZpFN8) | Independent actual repair/teardown of the exact commercial model. The public description mentions component replacement after owner diagnosis. Exact component IDs not established from the available description. |
| [AMP Service — XO PSA 700 will not charge from 110/220 V (2024-03-21)](https://www.youtube.com/watch?v=aucsLca6J28) | Independent repair of the AC-charging subsystem and internal inspection. Public description states that a failed IC was replaced; exact IC and PCB revision require watching the video. |
| [Remont-Aud — XO PSA-700 DC/AC schematic](https://remont-aud.net/load/drugaja_apparatura/vsjo_ostalnoe/xo_psa_700_skhema_dc_ac_invertora/247-1-0-99387) | Uploaded by kasya-82, August 2026. Almost certainly this project's own schematic, not independent corroboration. Download requires registration and electronics test. |
| Local archive: `posts (gsm.in.ua).pdf` | Project author's March–April 2025 posts, including LM393 repair, locked primary MCU, UART packet layout and calibration. The original URL is not exposed in the supplied PDF. |
| [TI — integrating bidirectional power flow in UPS designs (PDF)](https://www.ti.com/jp/lit/ta/ssztd12/ssztd12.pdf) | Comparative digital bidirectional converter architecture, 48 V / 380 V, not a PSA-700 schematic. |
| [Microchip — digital pure sine wave UPS reference design](https://www.microchip.com/en-us/tools-resources/reference-designs/digital-pure-sine-wave-ups) | Alternative digitally controlled UPS implementation, not firmware for this board. |

### Original controller and firmware

The original forum notes record that the old HC32 responded to its UART ISP bootloader but reported that the device was locked. SWD did not respond. No verified firmware was read. The bundled HC32 flash downloader's upstream appears to be [kicer/hc32flash](https://github.com/kicer/hc32flash) (also visible on the [author profile](https://github.com/kicer)); the Chinese-language `dump.md` is upstream development notes, **not a PSA-700 firmware dump**. The utility lists HC32F030 among supported families but does not mark it as tested in its bundled README.

Avoid lock, unlock, erase and write commands on the replacement original controller when preserving its firmware; the documented unlock operation erases flash. The newly acquired original controller makes continued investigation possible without permanently changing the board for STM32. Its exact firmware version and readout state have not yet been documented.

## Status and follow-up

The original HC32F030 was destroyed during the investigation; the initial repair was unsuccessful. The author subsequently explored an STM32 replacement in a separate repository but has since obtained an original controller. Further work can therefore return to the original architecture rather than rerouting the PCB. That acquisition does not establish that the original board has already been restored or that a readable factory firmware image exists.

- [x] Trace the main inverter circuitry.
- [x] Identify both MCU families and major driver/protection components.
- [x] Decode UART telemetry and checksum; verify archived frames.
- [x] Identify CRC-8 relationship for the archived panel I²C frames.
- [x] Locate independent repair videos, product manual and strong OEM product-family candidate.
- [ ] Record exact MCU marking, controller provenance and firmware revision if available.
- [ ] Resolve I²C register semantics and direction with additional passive captures.
- [ ] Compare known-good controller telemetry with recorded failed-board behavior.
- [ ] Determine whether an OEM-labelled unit contains the same JD0035 board.
- [ ] Obtain independent complete board schematic or verified factory firmware.

Historical STM32 replacement work is kept separately in [STM32-Inverter / Inverter_F030_PSA](https://github.com/alysenko4317/STM32-Inverter/tree/main/Inverter_F030_PSA).

## Safety and scope

Independent reverse-engineering archive, not a factory service procedure. The reversible topology can transfer energy in either direction; hazardous energy can remain on the ~400 V bus even after AC is disconnected. Do not defeat protection interlocks or connect test equipment across unverified isolation domains. The saved-data protocol analysis does not require powering the board.
