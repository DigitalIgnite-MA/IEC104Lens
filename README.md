# IEC104Lens

**IEC 60870-5-104 for Windows** · Free tool by [DIGITAL IGNITE](https://www.di-morocco.com)

IEC104Lens compares an expected SCADA signal list with the points received from an RTU, gateway or substation controller. During factory and site acceptance tests (FAT/SAT), use it to identify missing points, unexpected addresses and type mismatches.

[Download the latest Windows installer](../../releases/latest) · [All releases](../../releases) · [Quick start](#quick-start) · [Features](#features)

## Installation

**System requirements** — Windows 10 or 11 (64-bit).

1. Open the [latest release](../../releases/latest) and download the **IEC104Lens** file ending in `.msi` under **Assets**.
2. Run the installer and follow the prompts.
3. Open **IEC104Lens** from the Windows Start menu.

## Quick start

1. Enter the test outstation address, TCP port (normally `2404`) and common address. Click **Connect**.
2. After **STARTDT**, review the **Points** table. If automatic general interrogation is enabled, the client requests the station data.
3. Open **Signal list** and select **Import list…**. Choose an Excel or CSV file containing the expected signals.
4. Review the comparison. Select a frame in **Frames** to inspect its type, cause of transmission and information object address (IOA).
5. Export the comparison to Excel or CSV for the test record.

**Working with equipment** — Control commands can operate real switchgear. Use a test outstation for training and verify the common address, IOA and command before any authorized operation.

## Features

| Tool | What you can check |
| --- | --- |
| **Controlling station** | STARTDT, STOPDT, TESTFR, send and receive sequence numbers, flow control windows `k` and `w`, and timers `t0` through `t3`. |
| **Points** | Values, quality flags, time tags, causes of transmission and update counts. Filter and export the table to Excel or CSV. |
| **Frames** | Inspect I, S and U frames, the APCI control fields, ASDU type, addresses, qualifiers, values and timestamps. |
| **Frame decoder** | Paste a hexadecimal APDU for a byte-by-byte explanation. |
| **Signal list** | Save a template, import expected signals and export the comparison as `.xlsx` or CSV. |

### How signal matching works

Include the **IOA**, **type** and **description** in each row. Add the **common address** when needed. The comparison treats time-tagged and untagged variants of the same signal type as equivalent, such as `M_SP_NA_1` and `M_SP_TB_1`.

| Result | Meaning |
| --- | --- |
| **Received** | The expected signal arrived with a matching type. |
| **Not received** | The expected signal has not arrived during the test. |
| **Type mismatch** | The address matches, but the received type differs from the expected type. |
| **Not in list** | The station sent a point absent from the imported list. |

### Monitoring and commands

- **Monitoring** — Inspect single and double points, step positions, bitstrings, measured values, integrated totals and protection events. Review quality flags and CP24 or CP56 time tags where present.
- **Commands** — The master supports single, double and regulating step commands, setpoints, bitstrings, interrogation, counter interrogation, reads, clock synchronization and parameter functions.
- **Command feedback** — Follow direct or select-before-operate exchanges. Review positive and negative activation confirmations, termination messages and addressing errors.
- **Consistency checks** — Review APDU lengths, sequence numbers, object counts, qualifiers and negative confirmations.

## About DIGITAL IGNITE

DIGITAL IGNITE develops software for substation automation, energy management and industrial cybersecurity.

Other free protocol tools from DIGITAL IGNITE include **ModbusLens** (Modbus TCP), **IEC850Lens** (IEC 61850), and **DNP3Lens** (DNP3).

[Website](https://www.di-morocco.com) · [contact@di-morocco.com](mailto:contact@di-morocco.com) · [LinkedIn](https://www.linkedin.com/company/digitignite/) · [YouTube](https://www.youtube.com/@DIGITALIGNITE-MA)

---

© 2026 DIGITAL IGNITE. All rights reserved.
