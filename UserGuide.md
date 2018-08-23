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
 - [Program electrode actuation](#program-electrode-actuation)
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
  a) **PBS + 0.1% Tetronic 90R4:** aqueous “wash buffer” solution.  
  b) **Propylene glycol:** our preferred liquid for testing and demonstrations. It has a much lower evaporation rate relative to water which means that you can manipulate droplets for several hours before they become too small. It also has low surface tension making it easy to load into reservoirs and split. Finally, in our experience, chips tend to last longer using propylene glycol relative to aqueous solutions (e.g., we experience less surface degradation and electrolysis). **Note:** propylene glycol is more viscous than water, so it tends to move more slowly.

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

## Program electrode actuation

| Action             |                                                                                                                                       | _(click for full-size image)_                                   |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Actuate electrodes | Click with left mouse button to toggle electrode on/off.                                                                              | [![Actuate electrodes][actuate-electrodes]][actuate-electrodes] |
| Draw route         | Click and drag to draw route following mouse cursor.                                                                                  | [![Draw route][draw-route]][draw-route]                         |
| Draw mix           | End a route at the starting point to draw a mixing route/cycle.                                                                       | [![Draw mix][draw-mix]][draw-mix]                               |
| Auto route         | Hold `<alt>`, click on source electrode, and release on target electrode to automatically find a route between the source and target. | [![Auto route][auto-route]][auto-route]                         |
| Adjust layer alpha | The alpha/opacity of each layer (e.g., connections, electrode shapes, labels) can be adjusted independently.                          | [![Adjust layer alpha][adjust-layer-alpha]][adjust-layer-alpha] |

### Actuation parameters

| Parameter                    | _Description_                                           |
|------------------------------|---------------------------------------------------------|
| ![Duration (s)][duration]    | Length of time (in seconds) to apply each actuation     |
| ![Voltage (V)][voltage]      | Actuation voltage (in RMS voltage)                      |
| ![Frequency (Hz)][frequency] | Actuation frequency (in Hz)                             |

[duration]: program-electrode-actuation/duration.png
[voltage]: program-electrode-actuation/voltage.png
[frequency]: program-electrode-actuation/frequency.png
[volume-threshold]: program-electrode-actuation/volume-threshold.png

### _Route_ parameters

| Parameter                           | _Description_                                                                                                             |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| ![Repeat duration][repeat-duration] | Number of seconds to loop _cyclic_ routes                                                                                 |
| ![Route repeats][route-repeats]     | Number of _times_ to loop _cyclic_ routes                                                                                 |
| ![Trail length][trail-length]       | Number of consecutive electrodes to actuate along route,<br />e.g., trail length of 2: ![Trail length example][trail-length-2] |

[repeat-duration]: program-electrode-actuation/repeat-duration.png
[route-repeats]: program-electrode-actuation/route-repeats.png
[trail-length]: program-electrode-actuation/trail-length.png
[trail-length-2]: program-electrode-actuation/trail-length-2.gif

### Notes

 - Electrodes actuations are only applied to DropBot when either:  
   a) realtime mode is enabled (see below; note that _duration is ignored_); or  
   b) protocol is run by pressing the "play" button.
 - _**Routes**_ are only executed when the protocol is run by pressing the "play" button.
   - Actuation duration is applied for _each_ actuation along route.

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

[![][microdrop-youtube-playlist]][dispense-move-mix-and-split-screencasts]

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
[actuate-electrodes]: program-electrode-actuation/actuate-electrodes.gif
[draw-route]: program-electrode-actuation/draw-route.gif
[draw-mix]: program-electrode-actuation/draw-mix.gif
[auto-route]: program-electrode-actuation/auto-route.gif
[adjust-layer-alpha]: program-electrode-actuation/adjust-layer-alpha.gif
[microdrop-youtube-playlist]: program-electrode-actuation/microdrop-youtube-playlist.png
