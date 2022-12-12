# FlashFloppy upgrade board

With this board you are able to:
* place your OSD board inside the FlashFloppy case
* Easy connect your wires through the backside of your FlashFloppy case using Dupont cables
* Easy connect your OLED LCD
* Easy connect your USB2TTL while programming your firmware

The resistors that are needed can be solderd on the pcb. 

> **You have to saw out a little corner from your FlashFloppy board and to desolder the four pins of your display out connector!**

[Download FlashFloppy upgrade board Eagle and Gerber files](https://github.com/Fbeen/FFXtreme/raw/master/hardware/FlashFloppy%20board.zip)

## Assembling the FlashFloppy upgrade board
1. Solder the four 4K7 resistors R1, R2, R3 and R4.
2. Solder the 500 Ohm potentiometer on R5
3. Solder a 270 ohm resitor on R6
4. Solder the diode on D1, be carefull to place it in the right direction!
5. Solder the two connectors with 20 pins each. Use straight headers and solder the shorter pins.
6. Solder the connectors JP2, JP4 and JP5 with straight pins
7. solder the connectors JP1 and JP3 with 90 degrees bended pins
8. Place the STM32F103C8T6 over the pin rows with the USB connector on the "USB" side as indicated on the pcb and solder all the pins.
9. Desolder the four pins on the FlashFloppy pcb that connect your FlashFloppy to the Display.
10. Place the FlashFloppy PCB over the six pins of JP5 and solder them.

## Programming the STM32F103C8T6 
You now can connect your USB2TTL device to JP4. Just follow the [Firmware programming](https://github.com/keirf/flashfloppy-osd/wiki/Firmware-Programming) section of Keir Fraser but use the firmware file from this project. [Download firmware](https://github.com/Fbeen/FFXtreme/releases/download/v1.9/FFXtreme-v1.9.zip)

## Wiring
Follow the [wiring secion](https://github.com/Fbeen/FFXtreme/wiki/wiring). Connections are:
* **VSYN** Vertical sync
* **CSYN** Horizontal sync
* **RGB** Red, green or blue
* **MONO** Monochrome video
* **KCLK** Monochrome on/off
* **KBRX** Keyboard RX pin
