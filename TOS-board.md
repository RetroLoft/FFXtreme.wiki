# The TOS upgrade board

With this board you are able to:
* use four different TOS versions on your Atari ST. (e.g. TOS 1.0, 1.2 and 1.4 plus EmuTos)
* choose the TOS version from your keyboard with [Control][Alternate] and [F1]..[F4]

> **You have to desolder two TOS roms or ROM sockets from your mainboard!**

> **You will need a programmer to program your EEPROMs**

[Download the TOS upgrade board Eagle and Gerber files](https://github.com/Fbeen/FFXtreme/raw/master/hardware/TOS%20upgrade%20board.zip)

## Assembling the TOS upgrade board
1. Place the round header pins in a breadboard, lay the pcb over the pins and solder all pins. Make sure that the pins are straight so that they will fit in your Atari ST mainboard. The pins must be placed at the backside of the pcb!
3. Solder the 74HCT86N in the right direction as indicated.
4. Solder the two 32 pin sockets for the EEPROM HI and EEPROM LO.
5. Solder the 2x4 (D8-D15) connector with 90 degrees bended pins
7. Solder the 1x2 (RS0-RS1) connector with 90 degrees bended pins
2. Solder the two 0.1 pF capacitors C1 and C2.
9. Desolder the IC sockets or ROMs HI-0 and LO-0 from your Atari ST mainboard.
10. Place the TOS upgrade board into the mainboard LO-0 pads. Don't place the board upside down! (See images)
11. Solder the TOS upgrade board on the mainboard. Solder eight wires from the D0 .. D8 pads at the HI-0 ROM position (See images)

## Flashing the TOS roms
You now can connect your USB2TTL device to JP4. Just follow the [Firmware programming](https://github.com/keirf/flashfloppy-osd/wiki/Firmware-Programming) section of Keir Fraser but use the firmware file from this project. [Download firmware](https://github.com/Fbeen/FFXtreme/releases/download/v1.9/FFXtreme-v1.9.zip)

## Wiring
Follow the [wiring secion](https://github.com/Fbeen/FFXtreme/wiki/wiring). Connections are:
* **ROML** to RS0
* **ROMH** to RS1
