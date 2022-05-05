Each DropBot requires three [40-channel High Voltage Switching Boards](https://github.com/sci-bots/dropbot-40-channel-HV-switching-board.kicad), but before these boards can be added to a DropBot system, we need to flash a bootloader/firmware and assign them a unique ID.

In order to flash the bootloader and firmware, you will need an ISP programmer. You can easily make one using an [Arduino Uno and some jumper wire](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP) or you can purchase a dedicated programmer.

1. Connected the programmer to your computer and identify its COM port number using the Windows Device Manager (launch `Windows Device Manager` from the Windows start menu).
2. Launch a terminal shell (launch `cmd` from the Windows start menu) and add `avrdude` to the system path with the following command:

```sh
set PATH=%PATH%;%LOCALAPPDATA%\MicroDrop\app-3.1.3\app\share\platformio\packages\tool-avrdude
```

3. Download the [hv-switching-board-firmware-v0.10-twiboot.hex](https://github.com/sci-bots/hv-switching-board-firmware/releases/download/v0.10/hv-switching-board-firmware-v0.10-twiboot.hex) and [eeprom-address32.hex](https://github.com/sci-bots/hv-switching-board-firmware/releases/download/v0.10/eeprom-address32.hex) files.
4. In the terminal, change to the directory where the files were saved using the `cd` command, e.g.:

```sh
cd %HOMEPATH%\Downloads
```

5. Connect the ISP programmer to the switching board's ISP header using a 2x3 pin ribbon cable.
6. Run the following command to set the fuses on the microcontroller (making sure to swap the COM port appropriately):

```sh
avrdude -P <com port> -b 19200 -c avrisp -p m328p -v -U lfuse:w:0xEF:m -U hfuse:w:0xD4:m -U efuse:w:0xFD:m
```

7. Run the following command to flash the firmware and EEPROM (again swapping the COM port appropriately):

```sh
avrdude -P <com port> -b 19200 -c avrisp -p m328p -v -e -V -U flash:w:hv-switching-board-firmware-v0.10-twiboot.hex:i -U eeprom:w:eeprom-address<i2c address>.hex:i
```