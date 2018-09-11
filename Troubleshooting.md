<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Unable to connect to DropBot from MicroDrop](#unable-to-connect-to-dropbot-from-microdrop)
  - [What should I do if I encounter a DropBot connection error?](#what-should-i-do-if-i-encounter-a-dropbot-connection-error)
  - [Potential causes of DropBot connection failure](#potential-causes-of-dropbot-connection-failure)
    - [12V power supply not connected or not functioning (i.e., `NoPower` error)](#12v-power-supply-not-connected-or-not-functioning-ie-nopower-error)
    - [Mismatch between MicroDrop plugin version and DropBot firmware](#mismatch-between-microdrop-plugin-version-and-dropbot-firmware)
    - [Can't flash DropBot firmware](#cant-flash-dropbot-firmware)
- [Unable to move liquid](#unable-to-move-liquid)
  - [1. Check that realtime mode is enabled](#1-check-that-realtime-mode-is-enabled)
  - [2. Try increasing the voltage](#2-try-increasing-the-voltage)
  - [3. Check pogo-pin alignment](#3-check-pogo-pin-alignment)
  - [4. Check the top plate](#4-check-the-top-plate)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Unable to connect to DropBot from MicroDrop

When launching MicroDrop, a warning dialog is displayed if a connection to the DropBot cannot be established.

For example:  
![DropBot connect error](troubleshooting/warning-could-not-connect.png)

## What should I do if I encounter a DropBot connection error?

Before launching MicroDrop:

 - Verify USB cable is connected between host computer and DropBot.
 - Upon connection of USB cable, verify at least one serial device is listed in Windows [Device Manager][dm]:  
   ![Device Manager - USB serial device](troubleshooting/device-manager-com-port.png)
 - Verify 12V power supply cable is connected to DropBot.

If difficulty connecting to the DropBot from MicroDrop persists after verifying all of the above items, see below for potential issues.

## Potential causes of DropBot connection failure
 
### 12V power supply not connected or not functioning (i.e., `NoPower` error)

If the 12V power supply is not connected or not functioning, MicroDrop will encounter a `NoPower` exception and will display a `"Warning"` dialog with the message `"Could not connect to control board on port ..."` and a second warning dialog will display the following message (as of DropBot firmware version 1.34.1):

![Check 12V warning](troubleshooting/warning-no-12v-power.png)

The `NoPower` exception is logged to the MicroDrop console window, e.g.:  
    ![image](troubleshooting/log-exception-no-power.png)

**Solution:**

 1. Connect 12V power supply to DropBot.
 2. Ensure power "brick" LED is on.

### Mismatch between MicroDrop plugin version and DropBot firmware

MicroDrop *may* fail to connect to a DropBot if the `dropbot_plugin` version does not match the DropBot firmware version.

To correct this:

 1. Manually update the DropBot MicroDrop plugin to the latest version:  
     ![Manual plugin update](troubleshooting/dropbot-plugin-update.png)
 2. Manually flash DropBot firmware from the Windows Start menu:  
     ![Manually flash DropBot firmware](troubleshooting/flash-dropbot-firmware.png)

### Can't flash DropBot firmware

DropBot v3 is built using the [Teensy 3.2 microcontroller](https://www.pjrc.com/store/teensy32.html). To test that this microcontroller is functioning (independent of MicroDrop), we can try flashing a new firmware using the Arduino IDE.

1. Download and install the [Arduino IDE](https://www.arduino.cc/download_handler.php?f=/arduino-1.8.5-windows.exe).
2. Download and install the [Teensyduino extension](https://www.pjrc.com/teensy/td_141/TeensyduinoInstall.exe).
3. Launch the Arduino IDE.
4. Load the "Blink sketch": "File/Examples/01.Basics/Blink".
5. Select "Teensy 3.2 / 3.1" from the "Tools/Boards" menu.
6. Click the "Upload" button.
7. Once the sketch has compiled and the "Teensy Loader" application pops up, press the "PROG" button on the side of the DropBot with a sharp object (e.g., tweezers, toothpick, pipette tip).
8. You should see a progress bar quickly pop up as the firmware uploads followed by the message "Reboot OK". If so, you've confirmed that you can successfully program your Teensy microcontroller. Leave the "Teensy Loader" window open for the next step.
9. Launch a "MicroDrop environment prompt" from the Windows Start menu and run the command:
```
   python -m dropbot.bin.upload
```
10. Verify that you can connect to the DropBot by running the following command:
```
   python -m dropbot.bin.self_test test
```
11. If the connection is successful, the first line of the output should be something like:
```
   Successfully connected to dropbot on port COMXX
```

# Unable to move liquid

If you are unable to move liquid on your DropBot and it is passing the [hardware diagnostic tests](https://github.com/sci-bots/dropbot-v3/wiki/UserGuide#run-the-on-board-hardware-diagnostic-tests), please try the following steps.

## 1. Check that realtime mode is enabled

Make sure that the "Realtime mode" checkbox is ticked before actuating any electrodes. If this box is not ticked, the DropBot will not apply voltage to any of the electrodes.

![image](db3-120-kit/enable-realtime-mode.gif)

## 2. Try increasing the voltage

80V is a conservative default to avoid damaging chips, but you may require a higher voltage depending on the dielectric thickness and the liquid you are trying to move. Try increasing the voltage in steps of 10V (up to a maximum of 140V). You can adjust the default voltage under `Options\dropbot_plugin\Default voltage`.

## 3. Check pogo-pin alignment

Check that you have good alignment between the pogo-pins and the contact pads on the device. You may need to make adjustment the chip position if the alignment is off.

![image](troubleshooting/pogo-pin-alignment.png)

## 4. Check the top plate

Check that there is a good connection across the top plate. To do this, you will need to remove the chip from the DropBot and use a multimeter to measure the conductivity between the two test points (x's) on the following image. It should be < 100 Ohms.

![image](troubleshooting/top-plate-connection.png)

[dm]: https://support.microsoft.com/en-us/help/4026149/windows-open-device-manager
[teensy-driver]: https://www.pjrc.com/teensy/serial_install.exe
