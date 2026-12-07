# STM32L452 camera and sensor platform

![System diagram: USB host and custom STM32L452 communicating with camera, SRAM, proximity sensor, OLED, and a separate GPS daughterboard](../assets/stm32.svg)

## Problem

Get a camera, sensors, and memory working together on a custom microcontroller board without making the diagnostics unresponsive.

## Design

The STM32L452 provides USB CDC for a bench shell. SPI connects the camera and external SRAM; I²C connects the proximity sensor and OLED. A separate CAN daughterboard is intended to provide GPS. I moved the firmware to four FreeRTOS tasks so acquisition and diagnostics could be exercised together.

## Bench results

| Check | Result at the FreeRTOS checkpoint |
| --- | --- |
| USB diagnostic shell | Responsive during bench testing |
| Proximity sensor | Streaming readings verified |
| External SRAM | Tested on the custom board |
| Camera | JPEG capture verified |
| GPS via CAN | Daughterboard disconnected during this run |
| Wireless image transfer to 8051 display | End-to-end path not yet verified |

The proximity output is a raw optical reading, not a calibrated distance. The bench result establishes the on-board capture path, not a complete wireless demo.

[Back to the portfolio](../README.md)
