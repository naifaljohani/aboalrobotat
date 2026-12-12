> [!WARNING]
> **All the designs are preliminary and not compliance certified. You have been warned.**

## Improvements for the next version

- **Replace the ESP32-S2-SOLO-U module.** Espressif has marked all ESP32-S2-SOLO and SOLO-U variants as End of Life (EOL), so they are not recommended for new designs. Pick a current replacement from [Espressif's module list](https://www.espressif.com/en/products/modules).

- **Replace the MPU-6050 motion sensor.** TDK InvenSense has marked the MPU-6050 as End of Life (EOL), so it is not recommended for new designs. Pick a current replacement from [TDK InvenSense's 6-axis motion sensor list](https://invensense.tdk.com/products/motion-tracking/6-axis/).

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

<table>
<tr>
<td width="33%" align="center"><img src="media/robot_balance_front.jpg" alt="aboalrobotat in the balancing configuration, front view" width="100%"><br>Balancing configuration, front</td>
<td width="33%" align="center"><img src="media/robot_balance_back.jpg" alt="aboalrobotat in the balancing configuration, back view" width="100%"><br>Balancing configuration, back</td>
</tr>
</table>

# aboalrobotat

An open-source, single-board ESP32 robot where the PCB is the chassis. It builds as a 4WD or balancing robot, runs on a USB-C power bank or AA batteries, and is controlled from a smartphone.

- **Lowering the cost** by using existing **power banks** for power and **smartphones** for control, so the kit needs no dedicated battery pack or remote controller
- **Single-board robot** with very minimal assembly: the PCB is the chassis, and the motors and wheels mount straight onto it
- **Open design**: anyone can build, modify and improve their own board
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
