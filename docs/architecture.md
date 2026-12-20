# System Architecture

## Overview

20Cs-Enose combines a 20-channel MOS gas-sensor subsystem with local control and host-based acquisition.

## Power

- The system accepts 12 V from an adapter or 2S LiPo battery.
- A buck converter generates the 5 V rail.
- An LDO converts 5 V to 3.3 V for digital electronics.
- Heater stages are driven from the 5 V side.

## Sensor and Heater Subsystem

The sensor arrays use programmable heater control. A DAC provides a control voltage; P-MOSFET and op-amp stages convert that control into heater drive. The exact DAC channels, MOSFET devices, heater resistances, and operating voltages should be recorded when schematics and bill-of-materials files are published.

## Acquisition Subsystem

Sensor outputs are routed by multiplexers and conditioned by voltage-divider circuitry. A 16-bit ADC digitizes the selected channels. The MCU coordinates the DAC, sensor multiplexer, ADC, and communication timing.

## Interfaces

- **SPI:** MCU-to-DAC communication.
- **I2C:** MCU-to-ADC communication.
- **UART:** MCU-to-host communication.
- **BLE/Wi-Fi:** wireless control and telemetry.
- **HMI:** display and status buzzer.

## Software Boundary

The MCU is responsible for real-time switching and sampling. The host CPU should be responsible for storage, visualization, calibration, feature extraction, and optional machine-learning inference.
