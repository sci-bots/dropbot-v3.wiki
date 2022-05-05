Each DropBot requires three [40-channel High Voltage Switching Boards](https://github.com/sci-bots/dropbot-40-channel-HV-switching-board.kicad), but before these boards can be added to a DropBot system, we need to flash a bootloader/firmware and assign them a unique ID.

1. Add `avrdude` to the system path with the following terminal command:

```sh
set PATH=%PATH%;%LOCALAPPDATA%\MicroDrop\app-3.1.3\app\share\platformio\packages\tool-avrdude
```

2. Download the [hv-switching-board-firmware-v0.10-twiboot.hex](https://github.com/sci-bots/hv-switching-board-firmware/releases/download/v0.10/hv-switching-board-firmware-v0.10-twiboot.hex) and [eeprom-address32.hex](https://github.com/sci-bots/hv-switching-board-firmware/releases/download/v0.10/eeprom-address32.hex) files.
3. In the terminal, change to the directory where you downloaded the files using the `cd` command, e.g.:

```sh
cd %HOMEPATH%\Downloads
```

4. Run the following command to set the fuses on the microcontroller (making sure to swap the COM port appropriately):

```sh
avrdude -P <com port> -b 19200 -c avrisp -p m328p -v -U lfuse:w:0xEF:m -U hfuse:w:0xD4:m -U efuse:w:0xFD:m
```

5. Run the following command to flash the firmware and EEPROM (again swapping the COM port appropriately):

```sh
avrdude -P <com port> -b 19200 -c avrisp -p m328p -v -e -V -U flash:w:hv-switching-board-firmware-v0.10-twiboot.hex:i -U eeprom:w:eeprom-address<i2c address>.hex:i
```