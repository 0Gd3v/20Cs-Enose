# 20Cs-Enose

**An open electronic-nose platform for acquiring, conditioning, and analyzing data from 20 metal-oxide semiconductor (MOS) gas sensors.**

> **Project status:** The hardware architecture is available, while firmware, host software, and sensor datasets are planned or may be added incrementally.

## Topics

`electronic-nose` · `gas-sensing` · `mos-sensors` · `embedded-systems` · `sensor-acquisition` · `signal-conditioning` · `adc` · `microcontroller` · `iot` · `environmental-monitoring`

## Overview

20Cs-Enose is a 20-channel gas-sensing system designed to collect measurements from MOS sensor arrays and make the resulting signals available for analysis. An electronic nose combines multiple non-specific gas sensors with a common measurement and control system; the combined response pattern can be used for odor classification, gas detection, and environmental monitoring.

The system is organized around an MCU-based acquisition subsystem, programmable heater control, analog multiplexing, ADC sampling, and a host computer interface.

## System Architecture

```mermaid
flowchart LR
    Power["12 V adapter<br/>2S LiPo"] --> Buck["Buck converter<br/>12 V to 5 V"]
    Buck --> Heater["Heater control modules"]
    Buck --> LDO["LDO regulator<br/>5 V to 3.3 V"]
    LDO --> MCU["MCU"]

    MCU -->|SPI| DAC["DAC"]
    DAC --> Driver["P-MOSFET + op-amp"]
    Driver --> Sensors["20 MOS sensor channels"]

    Sensors --> Mux["Multiplexer"]
    Mux --> Divider["Voltage divider"]
    Divider --> ADC["16-bit ADC"]
    ADC --> MCU

    MCU -->|UART| CPU["Host CPU / PC"]
    MCU -->|I2C| ADC
    MCU --> BLE["BLE + Wi-Fi"]
    MCU --> HMI["HMI screen + buzzer"]
```

## Main Components

| Block | Role |
|---|---|
| 20 MOS sensor channels | Capture gas-dependent changes in sensor resistance or voltage response. |
| Heater control | Controls sensor-array operating temperature through DAC output and P-MOSFET/op-amp drive stages. |
| Multiplexer | Routes analog sensor signals to the shared acquisition circuitry. |
| Voltage divider | Conditions sensor-channel voltages to the ADC input range. |
| 16-bit ADC | Converts conditioned analog signals into digital measurements. |
| MCU | Controls sensing, heater operation, multiplexing, communication, and timing. |
| Host CPU / PC | Provides logging, visualization, data processing, and model development. |
| HMI | Displays status and provides a buzzer and local display interface. |
| BLE + Wi-Fi | Enables wireless control and data transfer. |
| 12 V adapter / 2S LiPo | Supplies the complete system and heater stages. |
| Buck and LDO regulators | Produce regulated 5 V and 3.3 V rails for the acquisition electronics. |

## Data and Measurement Flow

1. The MCU generates heater-control settings through the DAC.
2. P-MOSFET and op-amp stages drive the sensor-array heating elements.
3. The multiplexer selects one or more sensor channels.
4. Each selected channel is scaled by a voltage-divider stage.
5. The 16-bit ADC samples the conditioned signal and returns the result over I2C.
6. The MCU timestamps, organizes, and transmits readings over UART or wireless interfaces.
7. The host software records the measurements and performs visualization, feature extraction, or classification.

## Repository Architecture

The repository separates hardware design, embedded software, host tools, datasets, documentation, and reproducible examples.

```text
20Cs-Enose/
├── assets/         Images, diagrams, logos, and presentation media
├── docs/           Architecture notes and technical documentation
├── hardware/       Schematics, PCB files, BOM, and mechanical drawings
├── firmware/       MCU firmware and embedded sensor-control software
├── software/       Host applications, data tools, analysis, and models
├── data/           Dataset organization and data-format documentation
├── examples/       Minimal end-to-end usage and demonstration examples
├── tests/          Hardware, firmware, software, and data validation
├── LICENSE
└── README.md
```

Detailed folder guidance is provided in each directory's `README.md`. The source directories are placeholders until the corresponding project files are published.

## Getting Started

The first release will include assembly and connection guidance for the following items:

- Sensor-array and heater-connection specifications
- MCU firmware and communication protocol
- ADC and multiplexer configuration
- PC-side acquisition and visualization tools
- Sample datasets and calibration procedures
- Example measurement workflows

Until those files are added, the system description and architecture in [`docs/architecture.md`](docs/architecture.md) serve as the project reference.

## Contributing

Contributions are welcome when code, hardware designs, datasets, or documentation are added. Please keep hardware revisions, calibration data, sensor models, and acquisition settings clearly identified so that measurements remain reproducible.

## License

This project is released under the [MIT License](LICENSE).
