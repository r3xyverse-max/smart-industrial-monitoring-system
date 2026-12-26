# Project Scope and Evidence Register

## Working title

Smart Industrial Monitoring and Predictive Maintenance System using STM32, ESP32, FreeRTOS and MQTT.

## Intended objectives

1. Acquire electrical, thermal, motion-related and environmental measurements.
2. Process sensor data on an embedded controller.
3. Transfer data to a wireless controller, if this link is part of the final implementation.
4. Publish telemetry using MQTT.
5. Display measurements through a monitoring dashboard.
6. Design a supporting sensor PCB in KiCad.

## Components listed in the initial project specification

- STM32F103 Blue Pill
- ESP32 development board
- ACS712 current sensor
- MAX31855 interface and K-type thermocouple
- MPU6050 accelerometer/gyroscope
- DHT22 temperature/humidity sensor
- 18650 cell, TP4056, MT3608, LM2596 and supporting power circuitry
- Active buzzer and supporting components

The presence of a component in this list does not establish that it was wired, calibrated or tested. Update each status only when evidence is available.

| Item | Intended use | Status | Evidence to add |
|---|---|---|---|
| STM32F103 | Main controller | Not verified | Board photo and firmware |
| ESP32 | Wireless telemetry | Not verified | Board photo and firmware |
| ACS712 | Current sensing | Not verified | Calibration method and readings |
| MAX31855 + K-type | Temperature sensing | Not verified | Wiring and comparison test |
| MPU6050 | Motion/vibration sensing | Not verified | Sampling and configuration details |
| DHT22 | Ambient conditions | Not verified | Readings and validation |
| FreeRTOS | Concurrent task management | Not verified | Task definitions from source |
| MQTT / HiveMQ | Telemetry | Not verified | Broker logs and topic schema |
| Node-RED | Dashboard | Not verified | Flow export and screenshots |
| KiCad PCB | Custom PCB design | Not verified | Native project and design renders |

## Required implementation evidence

### Firmware
- Complete STM32 and ESP32 source projects.
- Build instructions and exact toolchain versions.
- Pin mapping and peripheral configuration.
- FreeRTOS task definitions, priorities, stack sizes and periods.
- Error handling and serial logs.

### Communication
- STM32-to-ESP32 interface and message framing.
- MQTT broker configuration without credentials or secrets.
- Topic names and example payloads.
- Reconnection and failure-handling behaviour.

### Hardware
- Actual schematic and wiring diagram.
- Native KiCad project files.
- PCB revision, layer count and design-rule-check output.
- Hardware photographs, if assembled.

### Validation
- Test procedure, date and setup.
- Raw sensor readings and calibration references.
- MQTT and dashboard evidence.
- Known limitations and failed tests.

## Claims policy

Do not claim a fabricated or tested PCB without evidence. Do not claim a working RTOS architecture, end-to-end MQTT operation, prediction accuracy, sensor accuracy, latency, throughput or reliability unless supported by source code and measurements.
