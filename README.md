# R1BBIT
R1BBIT is the easy way for kids and beginners to control real hardware

R1BBIT Boards – Detailed Overview
Common Features (All Boards)

All R1BBIT boards can:

Work via USB Type-C with Windows and macOS computers through the Google Chrome browser, and also connect directly to a smartphone with full access through the mobile app. The smartphone powers the device during this connection.

Include a built-in programming language similar to BASIC, combining the power of a full modern language, complete mathematical functionality, and extremely simple syntax. It is easy for beginners and children to understand.

Feature a UART port for connecting an ESP32 module, enabling access to our cloud service: https://cloud.r1bbit.com/
. Internet connectivity allows full remote control from anywhere in the world via the R1BBIT mobile app or cloud platform.

Support Bluetooth modules via UART for local smartphone control without cloud services.

Work with the R1BBIT mobile app via direct USB connection.

Be powered through USB Type-C.

Exchange variable values between devices over Wi-Fi, enabling coordinated operation within a unified ecosystem.

Provide multiple +3.3V and +5V power outputs.

Include OUT pins for controlling external devices according to user program logic.

Support PWM outputs with user-selectable frequencies.

Include an I²C interface for displays and sensors.

Provide ADC inputs for analog signal processing and voltage measurements.

Support 1-Wire sensors such as DHT20/21, up to 8 DS18B20 temperature sensors, air quality sensors, and more.

Include non-volatile flash memory to store up to 30 variables that remain available after power restoration (useful for calibration data, access codes, etc.).

Feature Autostart, automatically running programs when power is restored.

Use a protected internal code interpreter — user errors cannot damage hardware, freeze the system, or cause communication loss. Programs can be stopped, corrected, and restarted within seconds.

R1BBIT Mobile App

A full native application providing:

Light and Dark themes

Code editor with syntax highlighting and built-in command reference

Ability to save, load, and use built-in example programs

Terminal window for live data output

Full language reference documentation

Widget panel (8+ widget types) for displaying and sending variable values

Graph widget for time-based data visualization (15 minutes to several weeks)

Firmware update capability for connected boards

ESP32 Wi-Fi configuration

Push notifications triggered directly from user code

Available in 5 languages (EN, ES, FR, DE, RU)

Connection via USB-C, Bluetooth, Wi-Fi Direct, and Cloud over Internet

Cloud Platform

Provides the same core tools as the mobile app:

Light/Dark themes

Cloud code editor

Terminal

Documentation window

Widgets and graphs

Firmware updates

Remote notifications

All boards include ESD and over-voltage protection

Board Differences
🟣 R1BBIT ONE (Flagship)

Most powerful and universal board:

SPI display interface (including capacitive touch via I²C)

4 high-voltage relays (up to 250V AC / 10A)

USB-PD module for adjustable output voltages

External power input: +8V to +50V DC

Direct support for up to 4 servo motors (9g)

RS-485 interface

11 OUT pins + 8 ADC inputs

2 DAC outputs

🔵 R1BBIT MINI (Mid-range)

SPI display support with touch

2 high-voltage relays (250V / 10A)

External power: +8V to +50V DC

11 OUT pins + 6 ADC inputs

🟢 R1BBIT NANO (Compact Universal)

SPI display support with touch

6 OUT pins + 6 ADC inputs

🟡 R1BBIT PICO (Entry Level)

Includes only the base functionality described in the common features section.

The R1BBIT Ecosystem

The core value of the project is the R1BBIT Ecosystem, which includes:

Mobile App

Cloud Platform

4 programmable boards

Support for 100+ devices initialized with a single command

Boards can control almost any hardware with wired external control: motors, gates, stepper motors with precise positioning, automation systems, and more.

All internet-connected boards can exchange data with each other. For example, temperature readings from multiple locations can be processed in scripts, displayed, logged for months or years, or used to trigger notifications and reports (hourly, daily, weekly averages, etc.).

Millions of automation scenarios are possible.
