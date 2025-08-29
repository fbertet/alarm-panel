# alarm-panel

Project inspired by this youtube video: https://youtu.be/qzofMR-WtJw?si=PYulEtwfABFObON4&t=1020

![Alarm panel 1](hardware/pictures/alarm_panel_1.jpg)

![Alarm panel 2](hardware/pictures/alarm_panel_2.jpg)


## Hardware

### List of components

* CH1116 1.54" OLED Screen: https://fr.aliexpress.com/item/1005009132302307.html
* MFRC-522 RFID Reader: https://fr.aliexpress.com/item/1005007038131464.html
* Active 5V Buzzer 12x9.5mm: https://fr.aliexpress.com/item/1005007143315059.html
* ESP32 S2 Mini: https://fr.aliexpress.com/item/1005006246777213.html
* WS2812B 144LED/m led-strip: https://fr.aliexpress.com/item/1005007982624217.html
* 24 AWG wires: https://fr.aliexpress.com/item/1005007391168450.html
* 5 M3 8mm torx screws: https://fr.aliexpress.com/item/4000222500869.html
* ELEGOO Matte White PLA: https://www.amazon.fr/ELEGOO-Imprimante-Pr%C3%A9cision-Dimensionnelle-Imprimantes/dp/B0D4Z8QT5T


/!\ As of today, it looks like EspHome is not fully compatible with CH1116 screen.


### Case

The case has to be 3D printed using an FDM printer.
3D models can be found in `hardware/3D Files` directory.


### Wiring

In our case we used 24 AWG wires to make the wiring.

Here are the connections to make:

![Wiring diagram](hardware/wiring/wiring_diagram.png)


### Light leak

To avoid rfid reader and led-strip light leaks through the plastic, we used
old recipees stickers:

![Alarm panel 3](hardware/pictures/alarm_panel_3.jpg)

To fit in the case, some wires have to be soldered on top of the ESP, some
others below the ESP.


## Software

The software part is based on ESPHome.

YAML configuration file to be found in `esphome/` directory.

To flash it on the Lolin S2 Mini, use ESPHome.

First time you'll need to do it with a USB cable and press RST button while
maintaining O button on the board to put the ESP32 in the right mode.

Next times you can use OTA updates :-)

Don't forget to replace tags values in the yaml file.

/!\ As of today it looks like EspHome is not fully compatible with CH1116 screen.
In fact, the two first columns of the screen are displaying noise. We tried
multiple things (Using x_offset, different frequency, ...) but nothing worked.

To gain some time, we finally decided to embrace the bug, displaying a fake
noisy columns on the right of the screen too.
