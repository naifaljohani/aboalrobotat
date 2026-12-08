> [!WARNING]
> **All the designs are preliminary and not compliance certified. You have been warned.**

## Improvements for the next version

- **Replace the ESP32-S2-SOLO-U module.** Espressif has marked all ESP32-S2-SOLO and SOLO-U variants as End of Life (EOL), so they are not recommended for new designs. Suggested replacements:

  | Module | Fit | Notes |
  |--------|-----|-------|
  | **ESP32-S2-SOLO-2U-N4R2** (recommended) | Drop-in | Same pin layout (41 pins) and same size (18 × 19.2 mm) as the current SOLO-U-N4R2, with 4 MB flash, 2 MB PSRAM and an external antenna connector. Uses the newer ESP32-S2 chip revision v1.0, so check the ESP-IDF / Arduino core version. |
  | ESP32-S2-SOLO-2U-N4 / -N16 | Drop-in | Same footprint, without PSRAM (4 MB or 16 MB flash). |
  | ESP32-S2-SOLO-2-N4R2 | Same pinout, longer module | PCB antenna version: 18 × 25.5 mm with an antenna keep-out zone at the board edge, so the footprint and layout need updating. |
  | ESP32-S3 modules (e.g. ESP32-S3-WROOM-1 / -1U) | Redesign | Dual-core and adds Bluetooth LE, but a different pinout, so the schematic and layout must be redone. |

- **Use V-grooving (V-scoring) instead of holes** to separate the break-away parts of the board. The current version uses rows of perforation holes (mouse bites), which leave rough edges after snapping; V-grooves give a cleaner, straighter break.

<p align="center">
  <img src="media/pcb_3d.gif" alt="aboalrobotat PCB 3D view" width="600">
</p>

<table>
<tr>
<td width="33%" align="center"><img src="media/robot_front.jpg" alt="aboalrobotat 4WD robot powered by a USB-C power bank" width="100%"><br>4WD robot running from a USB-C power bank</td>
<td width="33%" align="center"><img src="media/robot_angle.jpg" alt="aboalrobotat main board with the top plate" width="100%"><br>Main board with the top plate</td>
<td width="33%" align="center"><img src="media/robot_back.jpg" alt="aboalrobotat with the AA battery holder" width="100%"><br>AA battery option</td>
</tr>
</table>

# aboalrobotat

An open-source learning platform for basic robotics concepts, based on the ESP32.

- **Lowering the cost** by leveraging students' own **power banks** for power and their **smartphones** for control, so the kit needs no dedicated battery pack or remote controller
- **Single-board robot** with very minimal assembly: the PCB is the chassis, and the motors and wheels mount straight onto it
- **Open design students can use themselves**: because the design is open, students can build their own board and keep practicing in their free time, outside the classroom
- Builds a **4WD robot** and a **balancing robot**
- Uses basic DC motors
- Powered by **AA batteries** or a **USB-C power bank**
- Programmed over **USB-C**

## License

| Part | License |
|------|---------|
| Hardware design files (`altium/`: Altium schematics, PCB layout, project outputs) | [CERN Open Hardware Licence v2 – Permissive (CERN-OHL-P-2.0)](LICENSE) |

Copyright (c) 2024-2026 naifaljohani

## Use of AI

AI tools were used for documentation only. The hardware design (schematics,
PCB layout) was not AI-assisted.
