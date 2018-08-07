# DropBot v3 User Guide

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

 - [DropBot DB3-120 kit](#dropbot-db3-120-kit)
 - [Install MicroDrop](#install-microdrop)
 - [Connect DropBot](#connect-dropbot)
 - [Run the on-board hardware diagnostic tests](#run-the-on-board-hardware-diagnostic-tests)
 - [Attach the Webcam](#attach-the-webcam)
 - [Insert a DMF chip](#insert-a-dmf-chip)
 - [Align webcam video to device drawing](#align-webcam-video-to-device-drawing)
 - [Load liquid onto the chip](#load-liquid-onto-the-chip)
 - [Dispense, move, mix, and split droplets](#dispense-move-mix-and-split-droplets)
 - [DMF chip specifications and sample mask](#dmf-chip-specifications-and-sample-mask)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## DropBot DB3-120 kit

[<img align="right" src="db3-120-kit/db3-120-kit-small.png" />](db3-120-kit/db3-120-kit.png)

You should have received the following items with your DropBot kit (see
[here](db3-120-kit/db3-120-kit.png) for a larger image):

1. DropBot DB3-120 instrument
2. +12V power supply
3. [Test board](/sci-bots/dropbot-v3/wiki/DropBot-Test-Board)
4. USB A/B cable
5. 3x DMF chips
6. Device spacer
7. Webcam
8. Webcam holder
9. Test tubes containing:  
  a) **PBS + 0.1% Tetronic 90R4:** This is a common aqueous “wash buffer” solution.  
  b) **Propylene glycol:** This is our preferred liquid for testing and demonstrations. Proylene glycol has a high boiling point which means that it won’t evaporate as fast as aqueous liquids (i.e., you can move droplets for several hours before evaporation becomes a problem). It also has low surface tension making it easy to load into reservoirs and split. Finally, in our experience, DMF chips tend to last longer using propylene glycol relative to aqueous solutions (e.g., we experience less surface degradation and electrolysis). **Note:** propylene glycol is more viscous than water, so it tends to move more slowly.

## Install MicroDrop

[**MicroDrop**][latest-microdrop] is a Windows app for programming and
controlling the **DropBot** and the latest release can be downloaded
**[here][latest-microdrop]**.

**MicroDrop** currently supports **Windows 10.**

## Connect DropBot

 1. Plug **+12V power supply** into **wall outlet**.
 2. Connect **+12V power supply** to **DropBot**.
 3. Connect **USB cable** between **PC** and **DropBot**.

[![DropBot power and USB](db3-120-kit/dropbot-power-usb.small.png)](db3-120-kit/dropbot-power-usb.png)


## Run the on-board hardware diagnostic tests

<img align="right" src="diagnostics/run_all_tests.gif" style="height: 320px; padding-left: 20px;" />

Once you have [**MicroDrop installed**](#install-microdrop) and have
[**connected the DropBot**](#Connect-Dropbot), the next thing you will want to
do is test that your hardware arrived in a working state:

 1. Launch `MicroDrop` from the `Windows Start` menu.
 2. From the `Tools\DropBot` menu, select `Run all on-board self-tests`.

**Note:** If you have any trouble connecting to the DropBot, please see the [[Troubleshooting]] guide.

The software will pop up a wizard showing you how to [insert the test
board](DropBot-Test-Board#loading-dropbot-test-board) into your DropBot.
These tests confirm that:

 1. The high-voltage source is working.
 2. The feedback-sensing circuit is working.
 3. There are no short-circuits on any of the actuation channels.
 4. All actuation channels are functional.

See below for an [example report][example-test-report]:

[![Example test report](diagnostics/dropbot-example-diagnostics-report.png)][example-test-report]

## Attach the Webcam

Attach the **webcam** to the **DropBot** as shown below:

![Webcam holder installation](db3-120-kit/webcam-holder-installation.gif)

**Note:** For (optional) advanced control over webcam settings (e.g., fixed
focus), download the **[Logitech Webcam Software][logitech-sw]** from the
**[Logitech C920 support page][c920-support]**.

## Insert a DMF chip

The following steps are illustrated in the figure below (see
[here](db3-120-kit/insert-chip.png) for a larger image):

 1. **Pick up DMF chip** by edges, being careful not to touch the surface.
 2. **Insert DMF chip** into front of DropBot, and;
 3. ...**push forward** until it hits the back of the **chip guide**.
 4. **Insert device spacer** *under* the **chip guide** surface.
 5. **Push device spacer** in as far as possible.

[![](db3-120-kit/insert-chip.small.png)](db3-120-kit/insert-chip.png)

## Align webcam video to device drawing

See [this screencast](https://www.youtube.com/watch?v=XI_j5jalSiQ) demonstrating how to register the webcam video to align with the device drawing in the DMF device user interface.

## Load liquid onto the chip

To load liquid on the DMF chip:

 1. **Enable realtime mode**. This allows you to control the actuation state of electrodes by left-clicking on electrodes in the device view.  
    ![Enable realtime mode](db3-120-kit/enable-realtime-mode.gif)
 2. **Actuate a reservoir electrode** [using the MicroDrop software][load-liquid] by left-clicking on it with your mouse. Note that you may need to adjust the voltage depending on the liquid and the chip. Generally, it is best to start with a low voltage (e.g., 80-90V) and increase it as necessary. Using too high of a voltage can reduce the lifetime of the chip.
    [![Load liquid screenshot](db3-120-kit/load-liquid-screenshot.png)][load-liquid]
 3. **Manually pipette ~6 uL of liquid** at the **edge of the top plate** over the reservoir electrode.  
    ![Load liquid onto the chip](db3-120-kit/load-liquid.gif)

**Note:** Liquids must have a sufficiently low surface tension to be loaded into reservoirs (e.g., the surface tension of pure water is too high to be drawn between the two hydrophobic plates). You can lower surface tension by adding surfactants (e.g., Tetronic 90R4). Reducing the surface tension also makes it easier to dispense/split drops.

## Dispense, move, mix, and split droplets

Try out the basic droplet operations (dispense, move, mix, and split) by following along with [this video playlist][dispense-move-mix-and-split-screencasts].

## DMF chip specifications and sample mask

The [DropBot `DB3-120` kit](#dropbot-db3-120-kit) includes sample DMF chips
with a 90-pin electrode array configuration.

  ![Sci-Bots 90-pin array v3](db3-120-kit/sci-bots-90-pin-array-v3.png)

**More of these chips are available for sale from Sci-Bots (please contact
sales@sci-bots.com for a quote).**

**Note:** custom chips may also be used with the DropBot `DB3-120` system.
Please see the [[DropBot DB3-120 chips]] specifications for more information.

[latest-microdrop]: https://github.com/sci-bots/microdrop/releases/latest
[teensy-driver]: https://www.pjrc.com/teensy/serial_install.exe
[example-test-report]: diagnostics/dropbot-example-diagnostics-report.docx
[c920-support]: http://support.logitech.com/en_us/product/hd-pro-webcam-c920/downloads
[logitech-sw]: https://download01.logi.com/web/ftp/pub/video/lws/lws280.exe
[load-liquid]: https://www.youtube.com/watch?v=rteuugabQeg
[dispense-move-mix-and-split-screencasts]: https://www.youtube.com/playlist?list=PLIt-zp-hJBUE_vrqJAru6HLWtXAPULHTL