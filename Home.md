# Key Fob Jammer

## Solution To Prevent Unauthorized Access To Vehicles And Other Electronic Locks

### Introduction

The Key Fob Jammer is an innovative gadget designed to disrupt signals from car keys and wireless remote keys, such as garage keys. Utilizing components like the ESP8266 and RF 435MHz Transmitter, this device offers a solution to prevent unauthorized access to vehicles and other electronic locks.

- **Product Name:** Key Fob Jammer
- **Product Version:** v 1.0
- **Author:** [Hacker Nowful](https://github.com/HackerNowful)
- **Source:** [Key Fob Jammer Repository](https://github.com/HackerNowful/key-fob-Jammer)
- **License:** [MIT License](https://github.com/HackerNowful/key-fob-Jammer/blob/main/LICENSE.txt)

First of all, Thank you so much for purchasing or making this device and for being my loyal customer. You are awesome! You are entitled to get free lifetime updates to this product + exceptional support from the author directly.

This documentation is to help you regarding to make your own key-fob jammer device. Please go through the documentation carefully to understand how you can make this key-fob jammer.

### Requirements

You will need the following components and software to build this device:

1. ESP8266 Flasher (eg: [Flasher](https://github.com/HackerNowful/key-fob-Jammer/tree/main/Win64))
2. ESP8266 (eg: NODE MCU or D1 MINI)
3. RF 435MHz Transmitter (eg: [FileZilla](https://filezilla-project.org/download.php?type=client))

``**Disclaimer:** This Key Fob Jammer is provided as an open-source project, and its use and distribution are governed by the terms of the applicable open-source licenses. As the creator of this device and its associated documentation, neither I nor HYPESEC INFOTECH LLP accept any responsibility or liability for the misuse or unintended consequences of the Key Fob Jammer.``

### Supported Devices

This software is written for the ESP8266. There are plenty of development boards available, all you need to do is choose one. The ESP8285, which is basically just an ESP8266 with embedded flash memory, is also supported. The ESP32 is not supported!

#### NODE MCU & D1 MINI
This is the recommended board for beginners that want to learn more about electronics and programming.<br><br>
<img src="https://github.com/HackerNowful/key-fob-Jammer/blob/main/img/nodemcu.jpg" alt="Flasher Image" width="500" height="300"><br>


The NodeMCU is an open source project and there are many companies producing it. The most known one is Amica. There is also a Lolin NodeMCU v3 but don’t get confused by any version number.<br><br>
![Flasher Image](https://raw.githubusercontent.com/HackerNowful/key-fob-Jammer/main/img/esp8266all.webp)<br><br>
I always recommend the Wemos d1 mini because it also has the same esp8266 12e chipset and it's very compact as well.

If you go for the NodeMCU I always recommend the v1.0 (might be sold under a different version number). It’s the board from Amica. It is cheap, breadboard friendly and uses the cp2102, a better alternative to the old CH340 USB to serial chip.

Please note that the quality of those boards can vary a lot! They are produced very cheaply and you can get them for around 300 RS - 500 RS from Amazon and other Chinese based sellers. So don’t pay too much for them!

### Setup & Installation

#### ESP8266 Flasher

Espressif has an official GUI tool for Windows. It has a lot of options and can be used for the ESP8266, ESP8285 and ESP32. You can find it on Espressif’s download page [here](https://www.espressif.com/en/support/download/other-tools).

You can get that flasher on our [Key-Fob Jammer source file](https://github.com/HackerNowful/key-fob-Jammer).

#### Firmware Download

You can download the firmware and flasher on our [GitHub page](https://github.com/HackerNowful/key-fob-Jammer).

#### Flashing the firmware bin file
<br><br>
![Flasher Image](https://raw.githubusercontent.com/HackerNowful/key-fob-Jammer/main/img/image.avif)
<br>
1. Select the COM port,
2. Go to config and select your Key_Fob_Jammer_with_d1_mini.bin file at 0x000000 .
3. Go back to Operation and click Flash.

#### Web-Flasher

If you can't flash the firmware via flasher or you don't have a flasher, use our [Web-Flash](https://pandapod.hypesecinfotech.com/Web-flash/). Follow the instructions on that Web-Flasher page.

### Circuit Connection
<br><br>
![Flasher Image](https://github.com/HackerNowful/key-fob-Jammer/blob/main/img/Circuit.png)<br><br>

| RF Transmitter Pin | D1 Mini Pin |
| ------------------ | ----------- |
| GND                | GND         |
| VCC                | 5V          |
| DATA               | D2          |

Connect the GND pin of the RF Transmitter to the GND pin on the D1 Mini.

Connect the VCC pin of the RF Transmitter to the 5V pin on the D1 Mini.

Connect the DATA pin of the RF Transmitter to the D2 pin on the D1 Mini.

### Usage

With the completion of this project, you have successfully assembled a 435MHz RF Jammer using the ESP8266 microcontroller. The device automatically starts jamming upon powering on, providing an effective solution to prevent unauthorized access to vehicles and electronic locks. Future enhancements may include additional features such as logging, notifications, or remote monitoring capabilities, enabling further customization and versatility. This documentation serves as a comprehensive guide for understanding the Key Fob Jammer's construction, functionality, and potential applications.

[<img src="https://img.youtube.com/vi/lkF6L5o2oXc/maxresdefault.jpg" width="500" height="300">](https://www.youtube.com/watch?v=lkF6L5o2oXc)



### Development

If you have any problem with the code or any suggested changes, DM [@contribute@hypesecinfotech.com](mailto:contribute@hypesecinfotech.com).

Please visit our [GitHub page](https://github.com/HackerNowful) for more projects.

### Copyright and License

Code released under the [MIT License](https://github.com/HackerNowful/key-fob-Jammer/blob/main/LICENSE.txt).
