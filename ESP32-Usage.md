# How-to integrate an ESP32 rapidly on MacOS

Starting with Arduino IDE this project targets integration with [Platform IO](https://platformio.org/) as an alternative.

One advantage with Platform IO as a [Visual Studio Code](https://code.visualstudio.com/) extension is code and configuration that can be shared in source code management systems like Github. Your solution then would not depend on tutorials to configure Arduino IDE that rapidly become obsolete or is more or less OS specific.

## Drivers

The sample targets a Wemos Lolin ESP32board with OLED display

* [OLED Driver SSD1306](https://github.com/ThingPulse/esp8266-oled-ssd1306)

### Solving issues with drivers, issues

* [USB-UART CP120x VCP Driver - Use the right cable](https://github.com/nodemcu/nodemcu-devkit-v1.0/issues/2)
* [USB-UART CP120x VCP Driver - Issues with MacOS](http://silabs-prod.adobecqms.net/content/usergenerated/asi/cloud/content/siliconlabs/en/community/groups/interface/forum/jcr:content/content/primary/qna/cp120x_vcp_driverno-G1Bu.social.15.15.html)

## IDEs

### Arduino IDE

* [Arduino Downloads](https://www.arduino.cc/en/main/software)

### Platform IO

* [Platform IO Downloads](https://platformio.org/platformio-ide)
* This cross platform eco system for embedded development comes with [several IDE integrations](https://platformio.org/install/integration), we focus on 
  * [Visual Studio Code](https://code.visualstudio.com/)
  * [Jetbrains CLion](https://www.jetbrains.com/clion)
  * [AWS Cloud 9](https://aws.amazon.com/de/cloud9)

## Resources

There are many simple tutorials to start with an ESP32, partly referencing issues with MacOS, drivers etc.

* [Elektor - ESP32 with OLED](https://www.elektormagazine.de/news/auf-einem-board-esp32-oled)
* Wemos Lolin Board
  * [Fablab Torino about Wemos Lolin Board](https://github.com/FablabTorino/AUG-Torino/wiki/Wemos-Lolin-board-(ESP32-with-128x64-SSD1306-I2C-OLED-display))
  * [Getting started with Wemos Lolin OLED](https://www.hackster.io/johnnyfrx/esp32-with-integrated-oled-wemos-lolin-getting-started-07ac5d)
  * [Platform IO ESP32 Wemos Lolin ](https://docs.platformio.org/en/latest/boards/espressif32/lolin_d32.html)
* [Installing ESP32 Board in Arduino IDE (Windows)](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)
* [Learn ESP32 with Arduino IDE](https://randomnerdtutorials.com/learn-esp32-with-arduino-ide/)
* [NodeMcu vs Esp32 vs esp8266](https://forum.arduino.cc/index.php?topic=616324.0)

## Projects

* [Elektor - My way to IoT](https://www.elektormagazine.de/tags/mein-weg-ins-iot)
* [ESP32 sensor data on OpenSenseMap](https://www.elektormagazine.de/news/esp32-sensordaten-anzeigen-auf-opensensemap)
