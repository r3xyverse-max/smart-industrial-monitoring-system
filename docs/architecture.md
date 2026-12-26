# Conceptual System Architecture

## Proposed data path

1. Sensors produce electrical or digital measurements.
2. The STM32F103 is the proposed acquisition and local-processing controller.
3. A serial link such as UART may transfer formatted readings to the ESP32; confirm this against the actual implementation.
4. The ESP32 may publish readings over Wi-Fi to an MQTT broker.
5. Node-RED may subscribe to relevant topics for visualisation and alerting.

## Interfaces to document

| Device or link | Candidate interface | Details to verify |
|---|---|---|
| ACS712 to controller | ADC | ADC channel, reference voltage and calibration |
| MAX31855 to controller | SPI | Chip select, clock mode and wiring |
| MPU6050 to controller | I2C | Address, bus speed and register configuration |
| DHT22 to controller | Single-wire digital | GPIO and timing implementation |
| STM32 to ESP32 | UART (proposed) | Baud rate, framing and packet format |
| ESP32 to broker | Wi-Fi + MQTT | Broker endpoint, topics, QoS and reconnect logic |

## Engineering checks

- Confirm logic-voltage compatibility between boards and modules.
- Verify supply voltage and current requirements against the exact module datasheets.
- Document battery protection, grounding and power-path design. Do not infer safe wiring from a high-level block diagram.
- Use sensor-specific calibration and validation procedures.
- Record actual RTOS task configuration from source code rather than estimating it.
