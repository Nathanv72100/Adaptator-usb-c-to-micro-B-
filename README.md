# USB-C to Micro-USB Type-B Adapter

A compact USB 2.0 adapter PCB that connects a **USB-C receptacle** to a
**Micro-USB Type-B plug**. It is intended for legacy USB 2.0 devices that
need to be connected to a USB-C host, charger, or cable.

> The USB-C connector is used in USB 2.0 / 5 V mode only. This board is not a
> USB Power Delivery, USB 3.x, or fast-charging protocol converter.

## Features

- USB-C receptacle to Micro-USB Type-B plug
- USB 2.0 data lines routed: `D+` and `D−`
- 5 V power routed from USB-C `VBUS`
- USB-C configuration-channel termination resistors
- Small two-layer PCB designed for direct adaptation

## Electrical design

| USB-C signal | Micro-USB signal | Function |
| --- | --- | --- |
| `VBUS` | `VBUS` | 5 V power |
| `D+` | `D+` | USB 2.0 differential data |
| `D−` | `D−` | USB 2.0 differential data |
| `GND` | `GND` | Ground |
| `CC1` | 5.1 kΩ to GND | USB-C sink/device identification |
| `CC2` | 5.1 kΩ to GND | USB-C sink/device identification |

The two 5.1 kΩ resistors (`R1` and `R2`) present the USB-C **Rd** pull-downs.
They tell a USB-C source that this adapter is a power sink, allowing it to
provide the default 5 V on `VBUS`.

## Intended use

Use this adapter to connect a Micro-USB Type-B device to a USB-C port while
retaining USB 2.0 charging and data functionality, for example with older
development boards, accessories, and embedded devices.

## Limitations and safety notes

- Designed for the default USB-C 5 V power path; it does **not** negotiate USB
  Power Delivery voltages.
- USB 3.x SuperSpeed pairs are not routed.
- The USB-C source must supply 5 V; this adapter is not intended to source
  power to another USB-C device.
- Before manufacturing, verify the footprint, connector mechanical fit,
  copper clearances, and D+/D− routing rules against the exact connector
  datasheets.
- Observe the current limit of the connected USB-C source and the Micro-USB
  connector. The board itself does not add active over-current protection.

## Hardware overview

The PCB places the USB-C receptacle at one end and the Micro-USB Type-B plug
at the other. The USB 2.0 signals are routed between the connectors, with the
two CC resistors placed close to the USB-C connector.

## Bill of materials

| Reference | Description | Value / part |
| --- | --- | --- |
| `USB2` | Micro-USB Type-B connector | `MICRO-ZD-102PWB` or compatible footprint |
| `USB3` | USB-C receptacle | `GT-USB-7100A` or compatible footprint |
| `R1`, `R2` | Resistors | 5.1 kΩ |

## Manufacturing checklist

1. Run schematic electrical-rule checks and PCB design-rule checks.
2. Confirm `D+` and `D−` are continuous and are not swapped.
3. Confirm both `CC1` and `CC2` have a 5.1 kΩ pull-down to ground.
4. Inspect connector orientation in the 3D view and on the fabricated board.
5. Test with a current-limited USB-C source before attaching valuable devices.

