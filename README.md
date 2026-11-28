<<<<<<< HEAD
ESP32 Wi-Fi Scanner & Signal Strength Monitoring

Project Overview

This project uses an ESP32 development board to scan nearby Wi-Fi networks and measure their signal strength using RSSI (Received Signal Strength Indicator).

The project is first developed and tested using Wokwi simulation, followed by practical implementation with real ESP32 hardware and an OLED display.

Project Stages

1. ESP32 simulation using Wokwi.
2. Scanning nearby Wi-Fi networks.
3. Displaying Wi-Fi names (SSID).
4. Measuring signal strength using RSSI.
5. Displaying scan results on an OLED.
6. Testing with real ESP32 hardware.

Features

- Nearby Wi-Fi network scanning
- SSID (Wi-Fi name) detection
- RSSI signal strength measurement
- Wi-Fi channel information
- Signal level classification
- OLED display output
- Continuous Wi-Fi scanning

Components Required

- ESP32 Development Board
- 0.96-inch I2C OLED Display (SSD1306)
- Breadboard
- Jumper Wires
- USB Cable
- Laptop / PC

Software & Tools

- Arduino IDE
- Wokwi Simulator
- ESP32 Board Package
- Adafruit SSD1306 Library
- Adafruit GFX Library
- GitHub

OLED Connections

OLED Pin| ESP32 Pin
GND| GND
VDD| 3.3V
SCK (SCL)| GPIO 22
SDA| GPIO 21

Understanding RSSI

RSSI indicates the received Wi-Fi signal strength in dBm.

Example:

- -30 to -50 dBm: Strong
- -51 to -70 dBm: Good
- -71 to -80 dBm: Weak
- Below -80 dBm: Very Weak

These are approximate signal-level categories.

How It Works

1. ESP32 starts the Wi-Fi scanning process.
2. It detects nearby Wi-Fi networks.
3. It reads the SSID, RSSI and channel information.
4. It classifies signal strength.
5. Results are displayed on the OLED and Serial Monitor.

Project Screenshots

Add your project images here:

- Wokwi Simulation
- ESP32 Hardware Setup
- OLED Display Output

Applications

- Wi-Fi signal monitoring
- IoT learning projects
- Wireless network education
- Embedded systems practice

Safety Note

This project only scans and observes Wi-Fi network information. It does not jam, interrupt or interfere with wireless communications.

Author

ECE Student

Future Improvements

- Wi-Fi signal strength graph
- Network sorting by RSSI
- Improved OLED user interface
- Signal monitoring over time

License

This project is intended for educational purposes.
=======
# wifi_scan
>>>>>>> 67d927e520340db27ed811caad18bfacd71784c2
