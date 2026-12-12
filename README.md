# USB-C to Micro-USB Type-B Adapter

A custom-designed USB-C to Micro-USB Type-B adapter made with **EasyEDA**.

This project provides a compact PCB for connecting a legacy Micro-USB device
to a USB-C port while preserving USB 2.0 power and data connections.

---

## Project Overview

The board uses a USB-C receptacle and a Micro-USB Type-B connector. The USB
2.0 signals (`D+` and `D−`), 5 V power (`VBUS`), and ground are routed directly
between both connectors.

Two 5.1 kΩ resistors are connected from the USB-C `CC1` and `CC2` pins to
ground. They identify the board as a USB-C sink/device and allow a compatible
USB-C source to provide its default 5 V supply.

The project includes:

- A USB-C receptacle.
- A Micro-USB Type-B connector.
- USB 2.0 data routing.
- Two USB-C configuration-channel pull-down resistors.
- A custom-designed PCB.

---

## Main Components
<img width="920" height="131" alt="image" src="https://github.com/user-attachments/assets/f0df3f63-2d7a-4570-899d-1153b5fc6677" />

---

## Project Files

- [adaptateur usb.json](./adaptateur%20usb.json) — EasyEDA schematic.
- [PCB_adaptateur usb.json](./PCB_adaptateur%20usb.json) — EasyEDA PCB design.

---

## Design

The electronic schematic and PCB layout were designed using **EasyEDA**.

The PCB places the USB-C receptacle at one end and the Micro-USB Type-B
connector at the other. The `D+` and `D−` lines are routed between the two
connectors, while `VBUS` and `GND` provide the 5 V power path.

### Signal Connections

| USB-C signal | Micro-USB signal | Function |
| --- | --- | --- |
| `VBUS` | `VBUS` | 5 V power |
| `D+` | `D+` | USB 2.0 data |
| `D−` | `D−` | USB 2.0 data |
| `GND` | `GND` | Ground |
| `CC1` | 5.1 kΩ to GND | USB-C sink identification |
| `CC2` | 5.1 kΩ to GND | USB-C sink identification |
<img width="621" height="322" alt="Capture d&#39;écran 2026-11-18 112029" src="https://github.com/user-attachments/assets/52c471a3-a1e4-46d4-a4d7-c11e903e1603" />

<img width="474" height="608" alt="Capture d&#39;écran 2026-11-18 112316" src="https://github.com/user-attachments/assets/fabb6be8-9344-42ce-83e7-fa3f1936f19a" />

---

## How It Works

1. Connect a USB-C cable or USB-C power source to the board.
2. The 5.1 kΩ resistors on `CC1` and `CC2` identify the adapter as a USB-C
   sink/device.
3. The USB-C source provides its default 5 V supply on `VBUS`.
4. Power, ground, and USB 2.0 data are transferred to the Micro-USB connector.
5. The connected Micro-USB device can charge or communicate using USB 2.0.
<img width="738" height="711" alt="Capture d&#39;écran 2026-11-18 112330" src="https://github.com/user-attachments/assets/731fcd09-0e8d-4ae0-8717-3af66805ebb7" />

---

## Important Notes

- This board uses the default USB-C 5 V power path only.
- It does **not** support USB Power Delivery voltage negotiation.
- It does **not** support USB 3.x SuperSpeed data.
- The connected USB-C source must supply 5 V.
- Verify connector orientation, PCB clearances, and the `D+` / `D−` routing
  before manufacturing.
- Test the adapter with a current-limited power source before using it with
  sensitive equipment.
---
