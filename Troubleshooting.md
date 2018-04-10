<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Unable to connect to DropBot from MicroDrop](#unable-to-connect-to-dropbot-from-microdrop)
  - [What should I do if I encounter a DropBot connection error?](#what-should-i-do-if-i-encounter-a-dropbot-connection-error)
  - [Potential causes of DropBot connection failure](#potential-causes-of-dropbot-connection-failure)
    - [12V power supply not connected or not functioning (i.e., `NoPower` error)](#12v-power-supply-not-connected-or-not-functioning-ie-nopower-error)
    - [Mismatch between MicroDrop plugin version and DropBot firmware](#mismatch-between-microdrop-plugin-version-and-dropbot-firmware)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Unable to connect to DropBot from MicroDrop

When launching MicroDrop, a warning dialog is displayed if a connection to the DropBot cannot be established.

For example:  
![DropBot connect error](troubleshooting/warning-could-not-connect.png)

## What should I do if I encounter a DropBot connection error?

Before launching MicroDrop:

 - **If you are running Windows 7**, you will need to install [this driver](teensy-driver) before connecting the DropBot.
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


[dm]: https://support.microsoft.com/en-us/help/4026149/windows-open-device-manager
[teensy-driver]: https://www.pjrc.com/teensy/serial_install.exe
