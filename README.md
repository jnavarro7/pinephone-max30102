# PinePhone Max30102 Pulse Oximeter Board

Pulse oximeter and heart-rate sensor board for PinePhone.

## Overview

This sensor board features the MAX30102 pulse oximeter and heart-rate sensor, designed to attach to the I²C interface exposed on the Pogo Pin expansion port in the back of the PinePhone. The interface is numbered as `i2c-3` in multiple operating systems.

To expose power and interfaces on the pogo pins, use my other design: [PinePhone Flex Breakout Board](https://github.com/jnavarro7/pinephone_flex_breakout_board).

[![Buy from Pine64](https://assets.pine64.com/gh-badge/5108.png)](https://pine64.com/product/pinephone-flex-break-out-board/)

## Block Diagram

![Block Diagram](/support_files/images/block_diagram.JPG)

## Assembly Mockup

![Assembly Mockup](/support_files/images/pinephone_assembly_mockup.jpg)

## Sensor Details

The **MAX30102** is a high-performance photodetector with single-chip solution for pulse oximetry:
- **Datasheet**: [Analog Devices MAX30102 PDF](https://www.analog.com/media/en/technical-documentation/data-sheets/max30102.pdf)
- **System Diagram**: `/support_files/images/system_diagram.JPG`

### I²C Addresses

| Address Type | Value | Description |
|--------------|-------|-------------|
| Write | 0xAE | Standard I²C write address |
| Read | 0xAF | Standard I²C read address |

## Component Placement

- **Revision 1**: Completed placement with proper component positioning
- **U4 (MAX30102)**: Positioned at board bottom for user accessibility during assembly; index finger placement provides ergonomic access to the sensor chip

![Board Top](/support_files/images/board.JPG)
![Board Bottom](/support_files/images/board_bottom.JPG)

## EDA Tools

- **DipTrace** — Designed and exported using DipTrace 4.3

## Ordering

To order test boards via OSHPark: [Shared Project](https://oshpark.com/shared_projects/6M6yBA50)

## License

Released under the Creative Commons Attribution 4.0 License: https://creativecommons.org/licenses/by/4.0/
