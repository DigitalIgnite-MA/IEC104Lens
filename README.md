<p align="center">
  <img src="resources/com/digitalignite/iec104lens/res/logo_720.png" alt="DIGITAL IGNITE" width="320">
</p>

<h1 align="center">IEC104Lens</h1>

<p align="center">
  <b>IEC 60870-5-104 master, frame analyser and signal checker for Windows</b><br>
  A free tool by <a href="https://www.di-morocco.com">DIGITAL IGNITE</a>
</p>

---

## About

**IEC104Lens** is a **free tool developed by DIGITAL IGNITE to help engineers test industrial protocols**, in
this case **IEC 60870-5-104**.

It acts as a **controlling station (master)**. It connects to an RTU, gateway or substation controller, sends
every IEC 104 command, shows all the data it receives, and explains every frame **byte by byte**. It also checks
an expected signal list against what the outstation really sends. It is meant for SCADA, RTU and gateway
engineers, FAT/SAT and commissioning teams, and OT security assessors.

![Master](docs/master.png)

## Features

### IEC 104 controlling station
- Link handling: **STARTDT / STOPDT / TESTFR**, N(S)/N(R) sequence numbers, **k / w** flow control and the
  **t0, t1, t2, t3** timers (all configurable)
- Optional general interrogation and/or clock synchronization after STARTDT
- Standard field sizes: COT 2 octets, common address 2 octets, IOA 3 octets

### Live point database
- Every monitoring type **1-40**: single and double points, step positions, bitstrings, normalized / scaled /
  float measurements, integrated totals, protection events, with or without CP24/CP56 time tags
- Value, **quality** (OV, BL, SB, NT, IV), **CP56 time tag**, cause of transmission and update count for every
  point
- Filter, plus export to **Excel (.xlsx)** or CSV

### Commands: every IEC 104 command type
| Type | Commands |
|---|---|
| 45 / 58 | Single command (with or without time tag) |
| 46 / 59 | Double command |
| 47 / 60 | Regulating step command |
| 48 / 61, 49 / 62, 50 / 63 | Set-point: normalized, scaled, short float |
| 51 / 64 | Bitstring of 32 bits |
| 100 | Interrogation (station, groups 1-16) |
| 101 | Counter interrogation (with freeze / reset) |
| 102 | Read |
| 103 | Clock synchronization |
| 104 / 107 | Test command |
| 105 | Reset process |
| 106 | Delay acquisition |
| 110 / 111 / 112 | Parameter of measured value |
| 113 | Parameter activation |
| any | Raw ASDU (e.g. file transfer 120-127) |

- **Direct execute, select, execute, or a full select-before-operate sequence** (the execute step is sent
  automatically after a positive ACTCON)
- Qualifiers (QU, QL, QOI, QCC, QRP, KPA…), deactivation (COT 8) and the **test bit**
- The outstation's replies are followed and shown: ACTCON positive or negative, ACTTERM, unknown type, cause,
  common address or IOA

### Frame analysis and explanation
- Every APDU explained **field by field**: APCI, I/S/U control field, type identification, VSQ (SQ/N), cause of
  transmission (P/N, T), originator, common address, IOA, values, qualifiers and time tags
- Bytes colour-coded by field, with a tooltip on each byte
- Consistency checks: APDU length, sequence numbers, VSQ count, invalid qualifiers, negative confirmations
- A **frame decoder** page for APDUs pasted in hex (for example from Wireshark)

![Frame decoder](docs/frame-decoder.png)

### Signal list check (FAT / SAT)
- Import the expected signal list from **Excel (.xlsx)** or CSV: IOA, type, description, optional common address
- Live comparison: **received**, **not received**, **type mismatch**, **not in list**
- Types with and without time tag count as the same signal (e.g. M_SP_NA_1 / M_SP_TB_1)
- Save a template, and export the comparison to Excel or CSV

![Signal list](docs/signal-list.png)

> ⚠️ **Use with care:** commands go to the outstation you are connected to and can operate real switchgear.
> Check the common address, IOA and command before sending. Select-before-operate adds a confirmation step from
> the outstation; the test bit (T = 1) asks the outstation not to act.

## Installation

1. Download the latest `IEC104Lens-x.y.z.msi` from the [Releases](../../releases) page.
2. Run the installer (Next → Next → Install). Administrator rights are needed to install into *Program Files*.
3. Start **IEC104Lens** from the Start menu (group *DIGITAL IGNITE*) or the desktop shortcut.

**Requirements:** Windows 10 or 11, 64-bit. The Java runtime is included in the installer.

## Quick start

1. Enter the outstation IP address, port (2404) and common address, then click **Connect**.
2. STARTDT is sent automatically, then a general interrogation; the **Points** table fills in.
3. Pick a command on the left, set the IOA and value, choose the mode and click **Send command**.
4. Click any frame in **Frames** to see it explained byte by byte.
5. **Signal list** page: click **Import list…** to compare your expected signals with what was received.

## About DIGITAL IGNITE

DIGITAL IGNITE builds software for industrial and power-utility environments: OT/ICS cybersecurity, substation
automation and energy tools. IEC104Lens is part of a family of free tools for testing industrial protocols,
alongside **IEC850Lens** (IEC 61850) and **ModbusLens** (Modbus TCP).

| | |
|---|---|
| 🌐 Website | [www.di-morocco.com](https://www.di-morocco.com) |
| ✉️ Email | [contact@di-morocco.com](mailto:contact@di-morocco.com) |
| 💼 LinkedIn | [linkedin.com/company/digitignite](https://www.linkedin.com/company/digitignite/) |
| ▶️ YouTube | [@DIGITALIGNITE-MA](https://www.youtube.com/@DIGITALIGNITE-MA) |

---

<p align="center">© 2026 DIGITAL IGNITE. All rights reserved.</p>
