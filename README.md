# Smart Industrial Monitoring System

**Repository status: Documentation scaffold — firmware and validation evidence pending.**

A proposed embedded condition-monitoring platform for industrial equipment using an STM32F103 sensor-acquisition controller and an ESP32 wireless telemetry controller.

> **Implementation transparency:** This repository currently records the intended project scope and conceptual architecture based on the available project specification. Firmware source, verified wiring, KiCad design files, dashboard exports, test logs and measured results have not yet been supplied. The architecture below must not be interpreted as evidence that the complete system is operational.

## Objectives

- Acquire equipment and environmental measurements from multiple sensors.
- Organise embedded firmware into modular components.
- Explore real-time task management using FreeRTOS.
- Transfer monitoring data between embedded subsystems.
- Publish telemetry over Wi-Fi using MQTT.
- Visualise received measurements using Node-RED.
- Develop a custom ESP32-oriented sensor PCB using KiCad.

## Proposed hardware

| Component | Intended function | Evidence status |
|---|---|---|
| STM32F103 Blue Pill | Primary sensor-acquisition controller | To be verified |
| ESP32 development board | Wi-Fi and MQTT telemetry | To be verified |
| ACS712 | Electrical current measurement | To be verified |
| MAX31855 + K-type thermocouple | Temperature measurement | To be verified |
| MPU6050 | Acceleration and vibration-related measurements | To be verified |
| DHT22 | Ambient temperature and humidity | To be verified |
| Power modules and battery | Power conversion and supply | Exact wiring and ratings pending |

## Proposed software and tools

- Embedded C
- STM32CubeIDE
- FreeRTOS
- Arduino IDE / ESP32 toolchain (where used)
- UART, SPI, I2C and ADC (as actually implemented)
- MQTT and HiveMQ
- Node-RED
- KiCad

## Conceptual system architecture

```text
Current / Temperature / Motion / Environment Sensors
                         |
                         v
                STM32F103 Controller
              (acquisition and processing)
                         |
                 UART (to verify)
                         |
                         v
                   ESP32 Controller
                  (Wi-Fi telemetry)
                         |
                        MQTT
                         |
                         v
                    MQTT Broker
                         |
                         v
                    Node-RED UI
               (visualisation / alerts)
```

This is a conceptual architecture, not a verified wiring diagram. Confirm each connection and data path against the actual firmware and circuit before treating it as the final implementation.

## Condition monitoring vs. predictive maintenance

The listed sensors can support **condition monitoring**. Predictive maintenance requires a validated method to estimate developing faults or remaining useful life. Unless such an algorithm is implemented and evaluated, prediction will remain future work rather than a completed feature.

## Implementation checklist

- [ ] STM32 source code added and buildable
- [ ] ESP32 source code added and buildable
- [ ] Actual wiring and pin mapping documented
- [ ] FreeRTOS tasks, priorities and timing documented from source
- [ ] STM32–ESP32 message format documented (if applicable)
- [ ] MQTT topics and payload schema documented
- [ ] Node-RED flow export added (if implemented)
- [ ] KiCad schematic and PCB project added
- [ ] Hardware photographs added
- [ ] Sensor calibration and test logs added
- [ ] Measured results and limitations documented

## Repository layout

```text
firmware/
  stm32/          # STM32 source and project configuration
  esp32/          # ESP32 source and project configuration
hardware/
  schematics/     # Verified schematics and pin maps
  pcb/            # Native KiCad project and manufacturing outputs
dashboard/        # Node-RED flow exports and dashboard assets
docs/             # Architecture, scope and design notes
tests/            # Test procedures, raw logs and measured results
```

## Reproducibility

Build and hardware setup instructions will be added after the exact development-board revisions, toolchain versions, pin assignments, wiring and firmware dependencies are confirmed.

## Author

**Prateek Raj** — [@r3xyverse-max](https://github.com/r3xyverse-max)

## Attribution and academic integrity

This repository is an independently maintained project record. Any code, diagram, design or text adapted from another author or repository must retain appropriate attribution and licence notices. Do not represent third-party work as original implementation.
