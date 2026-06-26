# LTE-M-NB-IoT-Wearable-Safety-Button
Self-Employed / Freelance

<img width="1600" height="1039" alt="Image" src="https://github.com/user-attachments/assets/de7ad840-0abe-4915-9ab8-2858229dbd99" />

Wearable LTE-M/NB-IoT safety button PCB with BG95-M3 OpenCPU, dedicated MIA-M10Q GPS, LIS2DW12 IMU fall detection, eSIM, LiPo battery, and Qi wireless charging.


# LTE-M / NB-IoT Wearable Safety Button

This repository presents the hardware design of a compact wearable IoT safety button intended for emergency alerting, GPS tracking, and motion-based event detection. The board is designed around the Quectel BG95-M3 module running in OpenCPU mode, allowing the cellular module to execute the application firmware directly without requiring a separate external MCU.

The system includes LTE-M / NB-IoT connectivity, a dedicated u-blox MIA-M10Q GNSS module for independent GPS tracking, an LIS2DW12 ultra-low-power accelerometer for motion and fall-detection events, a 1NCE MFF2 eSIM, LiPo battery power, Qi wireless charging, an RGB status LED, waterproof alert-button input, and debug/programming pads for development.

The design target is a sealed clip-on wearable device with no external charging ports. Charging is handled through a Qi wireless receiver coil, while LTE and GNSS antennas are implemented as chip antennas on the PCB. The board is intended as a prototype hardware platform for wearable safety, emergency alerting, asset/person tracking, and cellular IoT applications.



## Key Features

- Quectel BG95-M3 LTE-M / NB-IoT / EGPRS module
- OpenCPU architecture with no external MCU
- Dedicated u-blox MIA-M10Q GNSS module
- Independent GPS tracking during LTE transmission
- LIS2DW12 accelerometer for motion and fall detection
- 1NCE MFF2 eSIM support
- Waterproof alert button input
- RGB status LED
- Qi wireless charging receiver
- Single-cell LiPo battery with protection
- 3.3V LDO for peripheral power
- LTE and GNSS chip antennas with 50Ω RF routing
- UART, USB, and debug pads for programming/testing
- Compact 35 × 30 mm, 4-layer PCB target
- Sealed wearable enclosure concept



## Functionality and Usage

The board is designed as a wearable emergency alert button. When the user presses the alert button, the cellular module can send an emergency event with GPS coordinates over LTE-M / NB-IoT to a cloud backend. The dedicated GNSS module provides continuous location data independently from the cellular modem, which is important for live tracking during alert mode.

The LIS2DW12 accelerometer can be used for wake-on-motion, free-fall detection, and impact detection. The RGB LED provides device status feedback such as alert active, network OK, and GPS fix. The LiPo battery and Qi wireless charging system allow the device to remain fully sealed without USB charging ports or exposed contacts.

Possible use cases include:

- wearable emergency alert button
- worker safety tracker
- outdoor safety beacon
- asset/person tracking device
- fall-detection IoT node
- sealed cellular IoT wearable prototype


<img width="832" height="582" alt="Image" src="https://github.com/user-attachments/assets/fc75300c-a331-49a2-902a-ab16beef725f" />
<img width="712" height="612" alt="Image" src="https://github.com/user-attachments/assets/f75dbce8-1d0e-49cb-852e-3c781e7942a4" />
<img width="827" height="709" alt="Image" src="https://github.com/user-attachments/assets/32f4220c-d0ea-4b8b-a583-1f3d58236758" />

## My Role

- Converted the provided system concept into PCB-level design architecture.
- Worked on compact 4-layer wearable PCB planning.
- Integrated BG95-M3 OpenCPU cellular module, MIA-M10Q GNSS, LIS2DW12 IMU, eSIM, LiPo charging, Qi receiver, alert button, and status LED circuitry.
- Planned RF layout considerations for LTE and GNSS chip antennas.
- Designed signal routing for UART, I2C, SIM, USB programming, debug UART, GPIO, and power domains.
- Considered sealed enclosure constraints, wireless charging placement, battery integration, and debug access before enclosure sealing.

