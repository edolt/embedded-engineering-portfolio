# Scanning proximity light

![Signal flow from sweeping time-of-flight sensor through Raspberry Pi Pico to PWM lighting, with user inputs and OLED status](../assets/proximity-light.svg)

## Problem

Turn on or brighten a light when an object moves into a configurable area, without requiring one fixed sensor angle.

## Design

This team project uses a Raspberry Pi Pico, a servo-mounted VL53L1X time-of-flight sensor, and a custom KiCad PCB. Three controls set the detection threshold, shutoff delay, and sweep width. A three-position switch selects On, Auto, or Off; an OLED shows status. PWM drives the light output.

## Bench results

We soldered the board and got the system working. The portable USB pack we tried shut off during testing. That makes battery compatibility a separate validation step from whether the sensing and lighting logic work.

The enclosure and sensor head were designed separately from the PCB. The diagram describes the system; it is not a mechanical drawing or proof of printed fit.

[Back to the portfolio](../README.md)
