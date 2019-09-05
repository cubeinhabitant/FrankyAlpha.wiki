Welcome to the FrankyAlpha wiki!

This project's goal is to create a basic prop controller. It is designed to be used to control pneumatic cylinders, 12V lights, relays, etc. that you will find in a Halloween haunt.

# Franky 4x4
Franky 4x4 is a prop controller board that provides 4 isolated inputs and 4 solid state outputs. The board uses an Arduino Nano as a processing unit. A breakout cable to a VS1053 board is used to provide audio output and read animation files.

[VS1053 MP3 breakout board with SD card](https://www.geeetech.com/wiki/index.php/VS1053_MP3_breakout_board_with_SD_card) - [Firmware library for Arduino](http://www.billporter.info/2012/01/28/sparkfun-mp3-shield-arduino-library/)

## Arduino Nano Pinout

| Pin | Description         |
|-----|---------------------|
| D3  | Data output 1 (PWM) |
| D5  | Data output 2 (PWM) |
| D9  | Data output 3 (PWM) |
| D10 | Data output 4 (PWM) |
| A0  | Trigger digital 1   |
| A1  | Trigger digital 2   |
| A2  | Trigger digital 3   |
| A3  | Trigger digital 4   |

# Revisions
* [[Rev: A|Rev-A]] _9/2/2019_