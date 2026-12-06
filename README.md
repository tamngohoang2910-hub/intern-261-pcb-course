# Design Dev Kit Board STM32F407VET6

## Table of Contents

- [Design Dev Kit Board STM32F407VET6](#design-dev-kit-board-stm32f407vet6)
  - [Table of Contents](#table-of-contents)
  - [1. Overview](#1-overview)
  - [2. Hardware Architecture](#2-hardware-architecture)
  - [3. Schematic](#3-schematic)
  - [4. Component Selection](#4-component-selection)
  - [5. Layout](#5-layout)
  - [6. References](#6-references)

## 1. Overview

This is a development kit board for the STM32F407VET6 microcontroller. It integrates an ST-Link programmer (STM32F103C8T6), a USB-UART bridge (CH340C), a character LCD over I2C, a MicroSD slot, a CAN node (MCP2515 + SN65HVD230), an analog joystick and 4 push buttons, plus two IO headers on the board edges.

**Layer count:** 4 layers:

- **Layer 1 (F.Cu – Top):** main components + signal routing, GND copper pour
- **Layer 2 (In1.Cu):** solid GND plane
- **Layer 3 (In2.Cu):** 3V3 power plane, with some power/signal traces
- **Layer 4 (B.Cu – Bottom):** secondary components (decoupling capacitors, ...) + signal routing, GND copper pour

**Illustrations:**

| Layer 1 – F.Cu (Top) | Layer 2 – In1.Cu (GND plane) |
|---|---|
| ![Layer 1 – F.Cu (Top)](images/layer-1-f-cu.png) | ![Layer 2 – In1.Cu (GND plane)](images/layer-2-in1-cu.png) |

| Layer 3 – In2.Cu (3V3 plane) | Layer 4 – B.Cu (Bottom) |
|---|---|
| ![Layer 3 – In2.Cu (3V3 plane)](images/layer-3-in2-cu.png) | ![Layer 4 – B.Cu (Bottom)](images/layer-4-b-cu.png) |

Images captured from the KiCad 3D Viewer.

![Layout](images/layout.png)

**Main specifications:**

| Parameter | Value |
|---|---|
| Input voltage | 5 V via USB-B, or external supply via DC jack (J7) |
| On-board supply | 3.3 V (TPS63001 buck-boost) and an LDO |
| Supported interfaces | SWD (on-board ST-Link), UART (CH340C, USART2), I2C (LCD via PCF8574AT), SPI (MicroSD), CAN (MCP2515 + SN65HVD230), ADC joystick (COM-09032), GPIO (5 push buttons, IO headers) |
| Board size | 100 × 98 mm |
| Layers | 4 |

## 2. Hardware Architecture

**Block diagram:**

```mermaid
flowchart TB
    PROBE["ST-Link probe<br/>STM32F103C8T6"] -- SWD --> MCU
    CH340["CH340C<br/>USB-UART"] -- USART2 --> MCU["STM32F407VET6"]
    MCU -- I2C --> PCF["PCF8574AT"] --> LCD["Character LCD"]
    MCU -- SPI --> SD["MicroSD"]
    JOY["COM-09032"] -- ADC --> MCU
    BTN["4 push buttons"] -- GPIO --> MCU
    CAN["CAN node<br/>MCP2515 + SN65HVD230"]
```

**Overview of each block:**

- **POWER:** input from USB-B (5 V) or the DC jack; the TPS63001 buck-boost converter generates 3.3 V, with a reverse-polarity diode at its input; an additional 3.3 V LDO is fitted.
- **STM32F407VET6:** main MCU (LQFP100), resonator, decoupling capacitors next to the supply pins, two 2.2 µF capacitors on VCAP.
- **On-board ST-Link:** STM32F103C8T6 as the programming probe, with its own USB port, sharing the board's 3V3 rail; 4-pin SWD header (SWDIO, SWCLK, GND, NRST).
- **USB-UART:** CH340C connected to USART2 (PA2/PA3), with ESD protection (USBLC6) on the USB-B port.
- **LCD:** character LCD driven by a PCF8574AT (I2C), with a contrast potentiometer; the LCD is mounted on standoffs above the board.
- **MicroSD:** MicroSD slot over SPI.
- **CAN:** MCP2515 (controller) + SN65HVD230 (transceiver), not wired to the main MCU's pins; the 120 Ω termination resistor is enabled with a jumper.
- **Joystick and buttons:** 2-axis analog joystick read by the ADC (3.3 V supply), 4 push buttons read by GPIO, each with its own debounce capacitor.
- **IO headers:** two header rows on the board edges expose GPIO, power and GND.

## 3. Schematic

The schematic is part of the KiCad project in the `Project` folder.

**Main pin assignments:**

| Function | Pins |
|---|---|
| CH340C (UART) | USART2: PA2 (TX), PA3 (RX) |
| SWD | PA13 (SWDIO), PA14 (SWCLK), NRST |

The full pinout of both IO headers is in the schematic inside the `NgoHoangTam_task_PCB` folder.

## 4. Component Selection

The bill of materials is in the `NgoHoangTam_task_PCB` folder.

Summary of the main components:

| Function | Component (part number) |
|---|---|
| Microcontroller | STM32F407VET6 |
| Programmer (ST-Link) | STM32F103CBT6 |
| USB-UART | CH340C |
| USB protection | USBLC6 |
| 3.3 V buck-boost | TPS63001DRCR |
| LCD I2C expander | PCF8574AT |
| CAN controller | MCP2515 |
| CAN transceiver | SN65HVD230 |
| Input reverse-polarity protection | SS14 |

## 5. Layout

The PCB layout is part of the KiCad project in the `NgoHoangTam_task_PCB` folder.

- **Board size:** 100 × 100 mm
- **Layers:** 4


**Design rules:**

| Item | Value | Notes |
|---|---|---|
| Signal track width | 0.25 mm | |
| Power track width | 0.6 mm - 1.0 mm | 0.6 mm (3V3 track), 1.0 mm (5V track) |
| Via size (drill / pad) | … | Minimum drill 0.3 mm |
| Clearance | 0.2 mm | Default net class |
| Minimum annular ring | 0.1 mm | |

**Layout rules and techniques used:**

- Signal – GND – 3V3 – Signal stackup, with a solid GND plane directly below the Top layer.
- GND pour on both Top and Bottom, tied to the GND plane with stitching vias; isolated copper islands are removed or connected with vias.
- 100 nF decoupling capacitor placed next to each IC supply pin, and 2.2 µF capacitors next to the two VCAP pins.
- Buck-boost converter: inductor and capacitors placed next to the IC, thermal pad connected to GND through thermal vias.
- USB D+/D- routed as a short, parallel pair through the ESD protection device before reaching the CH340C.
- CANH/CANL routed close together and symmetric; the 120 Ω resistor and jumper placed near the CAN connector.
- SWD and SPI lines kept short on the outer layers with a solid GND plane underneath; not routed in the GND layer.
- Resonator placed next to the MCU pins, away from the switching power stage.
- Joystick ADC lines kept away from the power stage, with an input filter capacitor.
- 4 mounting holes at the corners; only low-profile components placed under the LCD.

## 6. References

- STM32F407xx Datasheet – STMicroelectronics
- RM0090 Reference Manual (STM32F405/407/415/417) – STMicroelectronics
- ST-Link/V2 schematic – STMicroelectronics
- TPS63001DRCR Datasheet, Symbol and Footprint - Snap Magic, Texas Instruments
- MCP2515 Datasheet – Microchip
- SN65HVD230 Datasheet – Texas Instruments
- PCF8574 Datasheet – NXP / Texas Instruments
- COM-09032 Datasheet, Symbol and Footprint - Snap Magic