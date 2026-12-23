# IPEM NBIoT | ESP32C5 ATM90E36 SIM7070G GPRS IoT LTE-M GNSS Mains Power Energy Monitor

<!-- ditronix-project-overview -->
IPEM NB-IoT combines ESP32-C5 and ATM90E36 energy monitoring with a SIM7070G cellular modem for installations needing remote connectivity.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/ipem-nb-iot/) · [Code docs](https://docs.ditronix.net/code/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/) · [Board devices](https://docs.ditronix.net/projects/ipem-nb-iot/Board-Devices-and-Functions) · [Schematics](https://docs.ditronix.net/projects/ipem-nb-iot/Schematic-Diagrams) · [Board updates](https://docs.ditronix.net/projects/ipem-nb-iot/Updates) · [Discussions](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Metering | ATM90E36 voltage, current, power and energy measurements. |
| Cellular | SIM7070G supports NB-IoT, LTE-M and GPRS, subject to network availability. |
| Local interfaces | RS-485 and SPI/I²C display expansion. |
| Sensors | CT clamp or Rogowski inputs with installation-specific configuration. |
| Development | Firmware examples and board setup guides. |
<!-- /ditronix-project-at-a-glance -->

## Reference documents

- [ATM90E36 register reference](https://ditronix.github.io/projects/ipem-nb-iot/ATM90E36-Registers)

[CT Clamps](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values)

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**



![IPEM NBIoT Preview](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/blob/main/Images/IPEM%20NBIoT-%20Overview.png)

![IPEM NB-IoT prototype board](Images/IPEM%20NB-IoT%20Proto.png)

[Learn more about NB-IoT](https://ditronix.github.io/projects/ipem-nb-iot/What-is-NB%E2%80%90IoT.html)

![LTE-M NB-IoT ](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/blob/main/Images/LTE-M%20NB-IoT%20Logo.png)

## Welcome to IPEM NB-IoT

The new **IPEM NB-IoT** STEM board has arrived and in final test.
![IPEM NB-IoT Pre-Production](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/blob/main/Images/IPEM%20NB-IoT%20Proto.png)

**IPEM NB-IoT**  is a self-contained, powerful ATM90E36 based, Smart Home and Industry Automation, Real-Time  [Mains Power Energy Monitor](https://ditronix.github.io/projects/ipem-nb-iot/What-is-NB%E2%80%90IoT.html)  Board, and Kit. No soldering required.

**Home | Industry | Housing | Educational | Farming | Agriculture | Solar | Energy**

### NB-IoT Technology

The  **IPEM NB-IoT**  incorporates the SIM7070G, which is a compact, low-power, global multi-band cellular module, supporting NB-IoT, Cat-M (LTE-M), and GPRS (2G) technologies.

### Supported Protocols

Protocols supported include: TCP, UDP, HTTP, HTTPS, TLS, DTLS, FTP, PING, LWM2M, COAP and MQTT

### SIM:

Two SIM type are supported (Single active SIM, electronically switched):

 - Nano SIM Socket (Ejector Hinged Lid)
 - eSIM (ST4SI2M0020TPIFW System on a Chip - SoC GSMA Secure M2M industrial applications)

### RF Connections:

Three SMA Female RF connectors are provided:

 - SIM7070G RF Antenna GPRS (LTE/Cellular 850, 900, 1800, 1900 MHz)
 - SIM7070G RF Antenna GNSS (GPS/GNSS ~ 1.5-1.6 GHz)
 - ESP32-C5 RF Antenna (Wi-Fi BT 2.4 and 5 GHz))
 
### USB Ports:
 - Type C - ESP32-C5 UART  (Firmware Updates, Debugging, Diagnostics)
 - Type C - SIM7070G UART (Firmware Updates, Debugging, Diagnostics)

### Integrated GNSS for Satellite Navigation

The SIM7070G also includes a GNSS receiver for GPS, GLONASS, Galileo and BeiDou, Satellite positioning.


### ATM90E36A

-   The accurate  **[Atmel ATM90E36](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-46004-SE-M90E36A-Datasheet.pdf)**  is used for Enhanced Poly-Phase High-Performance Wide-Span Energy Metering, with fast SPI data communications to an Espressif  **ESP32-C5 MCU**.
    
-   The board can  **safely monitor a range of mains AC circuits**, from Single phase, Split or Dual phase (such as USA), and both types of Three phase, Star and Delta. Full 50 Hz and 60 Hz.

### ATM90E32 Variant
An ATM90E32AS version of **IPEM NB=IoT** could be provided, if required.  

### SIM7070G AT Commands

The  **IPEM NB-IoT**  SIM7070G is controlled via a comprehensive set of AT commands. This makes firmware development easier by handling complex network protocols internally.

Control of the SIM7070G is straight forward using Arduino IDE, or PlatformIO.

### Standalone or Integrated Remote

**IPEM NB-IoT**  has been designed to easily monitor, and offer a flexible interface too, a whole range Mains AC Power installations.

The  **IPEM NB-IoT**  is a 'standalone board', where its ESP32-C5, interfaces with ESPHome firmware (as an example).. If preferred, you could easily send MQTT messages. As it is ESP based, it will just power up and work. No waiting to boot up.

**IPEM NB-IoT**  can run locally, such as via Home Assistant, Domoticz etc., or via an IoT remote service, or gateway to your system. It is totally down the user as to which option is taken.

Firmware is typically developed for example, using Arduino IDE, PlatformIO (VS Code), ESP-IDF or ESPHome. Other local/remote platforms which have been used for other IPEM boards also include LabVIEW and Zabbix. Using the NB-IoT integration, MQTT type messages could be integrated locally, or remotely, or both.

### RS485

The  **RS485**  port allows interfacing to other local or remote sensors and monitors.

Using the  [RS485 interface](https://ditronix.github.io/projects/ipem-plus/RS-485.html), messages could also be sent locally over a 'twisted pair', up to typical maximum distance of 1,200 meters (4000 feet). This is ideal for local hard wired installations where multiple  **IPEM NB-IoT**  boards, and other RS485 devices, could sit on the same multi-point network.


### Configuration and Functionality

Configuration has been designed to be flexible but as easy as possible to implement using jumpers.

Fast SPI interface between the ESP32-C5 and the ATM90E36A. This facilitates real-time mains energy measurements.

Using its 2.4GHz and 5GHz Wi-Fi, Thread and Zigbee ESP32-C5 radio module, you can use  **IPEM NB-IoT**  to connect to a whole range of Smart Monitoring applications and projects.

Extending further, the built-in GPRS NB-IoT GSM radio opens up long range and fully remote monitoring.

### How does the Power Energy Monitor Work?

A power energy monitor is a device that safely samples the  [AC Voltage, and Current flow](https://ditronix.github.io/projects/ipem-nb-iot/What-is-a-Power-Energy-Monitor.html), from one, or more, electrical phases, and from this, derives a range of accurate mains power measurements which can then be used for smart metering, or energy monitoring purposes.

These individual measurements can then be extrapolated into a range of useful real-time data such as total RMS Power, Active, Re-Active Power, Harmonic Power, Power Factor, Phase Angles, Frequency, etc.

This real-time data can then be sent via Wi-Fi, NB-IoT, or RS485, through to IoT Home and Industrial Energy Monitoring systems like  [Home Assistant](https://www.home-assistant.io/docs/energy/).

### Voltage and Current Monitoring

Flexible monitoring of both AC Voltage and AC Current is important for any installation.

The below links go into more detail of these options.

[AC Voltage Monitoring](https://ditronix.github.io/projects/ipem-nb-iot/AC-Mains-Voltage-Sense-Input.html)

[AC Current Monitoring](https://ditronix.github.io/projects/ipem-nb-iot/AC-Current-and-Power-Monitoring.html)

### IPEM Continuity

Following in the footsteps of the original popular  [IPEM boards](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor), this  **IPEM NB-IoT**  is the latest in IoT Mains Energy Monitoring for Home and Industry Automation.

**IPEM NB-IoT**  is a self-contained ESP32-C5 based IoT monitoring board. Ideal for local, or remoting, monitoring requirements.

**IPEM NB-IoT**  connectivity allows Wi-Fi connections to 2.4GHz or 5GHz, with Bluetooth, Thread and Zigbee. In addition, you may also use the inbuilt NB-IoT GPRS SIM7070G.

## [Compare Mains Power IoT Energy Monitors](https://ditronix.net/pages/compare-mains-power-energy-monitors)

## *Preview*
![PREVIEW of IPEM NB-IoT in DIN Enclosure Accessories](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20Plus%20in%20DIN%20Enclosure%20(Accessories).png)

## User Interface

**IPEM NB-IoT** has been designed to interface the [Display User Panel](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD)

## Overview

### Built to Reliably Stand-Alone, with Instant Power Up and Low Power

**IPEM NB-IoT** includes the latest upgraded Espressif ESP32-C5, which has all the many features of the ESP32-C5, but with the dual band 2.4 GHz and 5 GHz Wi-Fi. Bluetooth, Thread and Zigbee. 

The ESP32-C5 MCU enables the **IPEM NB-IoT** to run as a low power, reliable, self-contained monitoring board.   Ideal for local or remoting monitoring requirements.  Powered from local DC or AC.

### Current Monitoring and Interfaces
Expanding the mains current sensors, either CT Clamps, or Rogowski Current Transformers, maybe connected. This allows for **IPEM NB-IoT** to be used for both lower current Home systems and Industrial or commercial installations, which require higher current monitoring in hundreds of Amps.

![IPEM Plus Current Monitors](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20Plus%20-%20Current%20Monitoring.png)


 - The accurate **[Atmel ATM90E36](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-46004-SE-M90E36A-Datasheet.pdf)** is used for Enhanced Poly-Phase High-Performance Wide-Span Energy Metering, with fast SPI data communications to an Espressif **ESP32-C5 MCU**.
 - The board can **safely monitor a range of mains AC circuits**, from Single phase, Split or Dual phase (such as USA), and both types of Three phase, Star and Delta. Full 50 Hz and 60 Hz.
 - An onboard accurate **16bit ADC** allows for monitoring of DC voltages up to 80V.
   
 - The **RS485** port allows interfacing to other local or remote sensors and monitors.
   
 - A **galvanically isolated OPTO output** can be used to safely connect or drive a range of external systems or devices.
   
 - Two **expansion ports**, SPI and I2C, facilitate an optional display panel
 
 -  **MicroSD card**, for buffering or logging data.  This is mounted in the display panel.
   
 - The **IPEM NB-IoT** has been designed to be compact, with an option to fit into a **DIN enclosure**, for cabinet or rack installations.
   
 ### Safety First
As with all our boards, safety is paramount, with AC sensing being from lower voltage inputs, through galvanically isolated mains transformers. Examples are bell transformers. This allows the **IPEM NB-IoT** to fully safely function at voltages below 20V.  

## AC Monitoring
All AC Mains is safely and galvanically isolated using a low voltage transformer.  Examples are bell transformers.

### Supports AC Monitoring Around The [World](https://en.wikipedia.org/wiki/Mains_electricity_by_country)

-   **Europe and UK** which typically is 230 V @ 50 Hz
    -   With ranges around 216 V to 253 V
    
-   **USA and Canada** which typically is 120 V or 230 V @ 60 Hz
    -   With ranges around 114 V to 126 V

-   **Japan** which typically is 100 V @ 50 Hz or 60 Hz
    -   Eastern Japan is 50 Hz, and Western Japan is 60 Hz
-   **World** typically is 220V-240 V @ 50 Hz

### Where can IPEM NB-IoT be used?

The IPEM  NB-IoT board may be used in a number of projects and installations such as:

-   Homes
    
-   Education
    
-   Offices
    
-   Commercial
    
-   Factories
    
-   Farms
    
-   EV Charging
    
-   Smart Metering
    
-   Greenhouses
    
-   Factories
    
-   Industry
    
-   Solar Farms
    
-   Wind Farms
    
-   Off Grid Systems

- Remote and/or Hill Top Sites

## Purchase

Check the DitroniX website for IPEM NB-IoT board availability and compatible accessories, including the optional DIN enclosure and display panel. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Updates

-   26-06-30 - Boards in final test prior to going to production, early September.
-   26-06-06 - Boards in Proto Production.  Estimated availability end of June.  Delayed to due to final test and IPEM S3-AI.
-   26-05-30 - The IPEM NB-IoT proto manufacture will be early June. Full production hopefully late June.
-   26-05-04 - Proto Production boards stage, in preparation for the Manufacture in June 2026.
-   26-04-22 - SIM7000G changed to SIM7070G.  This provides full compatibility but with improved specification.
-   26-04-18 - Target Manufacture June 2026
-   26-04-18 - Project Information Review
-   26-04-02 - In Beta Development 
-   26-04-01 - Project Launched

## Preliminary Information and Spec to follow 

[Feature List Comparison](https://ditronix.net/pages/compare-mains-power-energy-monitors)

### Availability

**IPEM NB-IoT, along with the optional Display Board and DIN enclosure, will be available for purchase in June 2026.**

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Documents/) for hardware documentation | [Issues](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](Documents/Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://ditronix.github.io/projects/ipem-nb-iot/) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

Tags: 	1-3 Phase, 2.4GHz, 3P3W, 3P4W, 5-20V DC Input, 5GHz, NB-IoT, NBIoT, 90E36, ADC, Agriculture, atm90e36, Bluetooth, Board, Delta, Digital Temperature Sensor, DIN Enclosure, Display, DMX, DMX512, Educational, EEPROM, Energy Monitor, ESP32-C5, ESP32C5, Expansion Interface, Farming, Galvanic Isolated Output, Home, Home Assistant, Housing, I2C Interface, Industrial, Industry, Inputs, IoT, ipem, IPEM NB-IoT, JST 12W 1mm, JST 6W 1mm, JST SH, GPRS, Mains Monitoring, MicroSD, OLED, Opto Isolator, Poly-Phase Metering, Remote Monitoring, RGB WS2812, RS-485, RS485, RTC, SDK, Smart Home, Smart Industrial, Solar, Solar Farm, SPI Interface, Star, STEM, SIM7070G, Tactile Button, Thread, TMP102, Type C, UART, User Panel, Wi-Fi, Wi-Fi 6, WS2811, WS2812, Zigbee

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Repository folders

- [Code](Code/) — firmware and examples.
- [Documents](Documents/) — schematics, datasheets, guides, diagrams, jumper illustrations and certification.
- [Images](Images/) — product photographs and branding.

The Wiki and documentation website use the shared files in this repository.
