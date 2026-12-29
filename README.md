![Zaid Abdulmohsin, Embedded Systems Engineer, R&D](GitHub_Header.png)

Embedded systems engineer focused on real-time firmware, signal processing and automated hardware testing.

<picture>
  <source media="(max-width: 600px)" srcset="GitHub_Station_Phone.png">
  <img src="GitHub_Station.png" alt="Smart Environment Station, my own project. The aim: room data you can trust, even when a sensor fails. The station measures temperature, humidity, pressure, light, sound and acceleration and shows them on a small display. The firmware checks the data, reports an I²C sensor that gives no valid value for 3 seconds, and keeps working with the others. C++, ESP32 or Arduino Uno, 13 unit tests.">
</picture>

**How it is coded**

- **Structure:** one driver for each sensor, separate from the logic.
- **No waiting:** each read takes the last result and starts the next measurement, so the sound sampling every 5 ms is not interrupted.
- **Data check:** every AHT20 frame is checked with its CRC, and pressure values outside the sensor's range are ignored.
- **Tests:** decoding and fault timing run on a PC, without a board.

## Skills

**Firmware:** C, C++, FreeRTOS, bare metal, ARM Cortex-M, ESP32<br>
**Signals:** FMCW radar, FFT, CFAR, digital filters, tracking, Python, OpenCV<br>
**Interfaces:** I²C, SPI, UART, CAN, USB, MQTT, HTTP<br>
**Test:** LabVIEW, NI TestStand, NI hardware, relays, unit tests, Git, CMake, GDB

I am currently learning embedded Linux and embedded security.

## Contact

[LinkedIn](https://www.linkedin.com/in/zaidabdulmohsin)<br>
Arabic (native), German (C1), English (fluent)
