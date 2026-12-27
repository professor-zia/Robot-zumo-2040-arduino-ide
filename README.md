# Robot-zumo-2040-arduino-IDE

Note: The following repositories and documents have been forked into THIS repository for easy reference.

Is zumo rp2040 supported in arduino IDE?

Yes, the Pololu Zumo 2040 robot can be programmed using the Arduino IDE, though it requires a community-created board package and library rather than official Pololu Arduino support.

https://www.pololu.com/docs/0J87/all

Out of the box, Pololu designs and supports the Zumo 2040 primarily for MicroPython and C/C++ via the Raspberry Pi Pico SDK. However, because it runs on the Raspberry Pi RP2040 microcontroller, you can easily set it up in the Arduino IDE using third-party tools.

https://github.com/pololu/zumo-2040-robot/blob/master/README.md

How to Set It Up in Arduino IDE

Install the RP2040 Board Core. In the Arduino IDE, add the Earle Philhower arduino-pico board manager URL in your preferences and install the Raspberry Pi Pico/RP2040 board package. When compiling and uploading, select Raspberry Pi Pico (or a generic RP2040 board) as your target board.

https://learn.adafruit.com/using-raspberry-pi-pico-pico-2-with-arduino/rp2040-arduino-ide-setup

https://github.com/earlephilhower/arduino-pico

https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
    
Install the Community Zumo 2040 Library. Because Pololu's official Zumo32U4 library only works with older AVR-based Zumo models, you will need the community-ported PololuZumo2040 library by Adam Green on GitHub. You can download it as a ZIP file and add it via Sketch > Include Library > Add .ZIP Library.

https://github.com/adamgreen/zumo-2040-arduino-library

https://github.com/pololu/zumo-32u4-arduino-library

Install Required Dependencies. Through the Arduino Library Manager, search for and install Pololu's official PololuOLED and Pushbutton libraries, which the community Zumo 2040 library relies on.

https://github.com/adamgreen/zumo-2040-arduino-library#dependencies
    
Upload via BOOTSEL Mode. Because the Zumo 2040 ships preloaded with MicroPython firmware, you may need to put the board into USB mass-storage (BOOTSEL) mode for your very first Arduino sketch upload.

https://www.reddit.com/r/raspberrypipico/comments/11zkx9a/is_this_board_compatible_with_arduino_ide/
    
(Note: For official pinouts, schematics, and hardware specs while writing custom Arduino code, you can reference the Pololu Zumo 2040 User's Guide.)
