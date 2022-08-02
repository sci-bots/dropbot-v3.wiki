# Bill of materials

<table>
<tr>
<th>Custom orders</th>
<th>Commercially available</th>
<th>3D printed / machined</th>
</tr>
<tr>

<td valign = "top">

| Item | Count |
|:-|:-:|
| [Control board](https://github.com/sci-bots/dropbot-control-board.kicad/releases) | 1 |
| [Front panel](https://github.com/sci-bots/dropbot-front-panel.kicad/releases) | 1 |
| [Switching boards](https://github.com/sci-bots/dropbot-40-channel-HV-switching-board.kicad/releases) | 3 |
| [Pogo pin board](https://github.com/sci-bots/dropbot-120-channel-pogo-pin-board.kicad/releases) | 1 |
| [Test board](https://github.com/sci-bots/dropbot-120-channel-test-board.kicad/releases) | 1 |
| [Enclosure](https://github.com/sci-bots/dropbot-v3/tree/main/hardware/Enclosure) | 1 |

</td><td valign = "top">

| Item | Count |
|:-|:-:|
| [JST SM 2-pin connector](https://www.amazon.com/Connector-VANDESAIL-Female-Adapter-Electrical/dp/B076HLQ4FX) | 1 |
| [Power barrel connector Jack 2.10mm](https://www.digikey.ca/en/products/detail/tensility-international-corp/54-00063/6206244) | 1 |
| [3.3V step down regulator](https://www.pololu.com/product/2857) | 1 |
| [Heat shrink tubing (2mm)](https://www.creatroninc.com/product/heat-shrink-tubing-black/) | ~ 1cm |
| [Kapton tape](https://www.digikey.com/en/products/detail/3m-tc/1-2-5-5413/2649780) | ~ 70cm |
| [Micro USB jumper](https://www.amazon.ca/gp/product/B01MZBI13F) | 1 |
| [USB cable A Male to B Male](https://www.digikey.ca/product-detail/en/cnc-tech/102-1030-BL-00100/1175-1096-ND/3064827) | 1 |
| [Power supply](https://www.pololu.com/product/1468) | 1 |
| [Webcam](https://www.amazon.ca/dp/B085TFF7M1) | 1 |
| [Magic arm](https://www.smallrig.com/smallrig-universal-magic-arm-with-small-ball-head-2163.html) | 1 |
| [Neodymium magnet, 1/4" thick, 3/8" OD](https://www.mcmaster.com/5862K117/) | 2 |
| [Rubber feet](https://www.amazon.ca/dp/B00AJP7L7Q/) | 4 |
| [M3x16mm 388-252](https://www.mcmaster.com/91292A115/) | 4 |
| [M3x6mm 388-A12-1K](https://www.mcmaster.com/91290A111/) | 6 |
| [M3x0.50 hex nut 156-010](https://www.mcmaster.com/98676A100/) | 6 |
| [M3 M/F hex standoff 12mm](https://www.digikey.ca/en/products/detail/keystone-electronics/24338/1532139?s=N4IgTCBcDaIMwDYC0YAsc4A4kDkAiIAugL5A) | 2 |
| [M3 F/F hex standoff 12mm](https://www.digikey.ca/product-detail/en/keystone-electronics/24434/36-24434-ND) | 2 |
| [M3 M/F hex standoff 10mm](https://www.digikey.ca/product-detail/en/keystone-electronics/24337/36-24337-ND) | 2 |
| [Self tapping screws #6 x 3/8" ](https://www.mcmaster.com/93878A146/) | 3 |
| [M4x20mm, 90 Degree Countersink, black steel screw](https://www.mcmaster.com/91294a196/) | 4 |


</td><td valign = "top">

| Item | Count |
|:-|:-:|
| [Device spacer]() | 4 | Machined / 3D printed |
| [Base plate](https://github.com/sci-bots/dropbot-v3/blob/main/docs/step%20files/inner%20parts/base%20plate%20v6%20v7.step) | 1 | Machined / 3D printed |
| [Base plate standoff]() | 1 | Machined / 3D printed |
| [Chip guide](https://github.com/sci-bots/dropbot-v3/blob/main/docs/step%20files/inner%20parts/Chip%20Guide%20-%20W115.809%20x%20D92.555%20x%20H3.175%20mm%20v8%20v7.step) | 1 | Machined / 3D printed |
| [Switching board bracket (L)]() | 1 | Machined / 3D printed |
| [Switching board bracket (R)]() | 1 | Machined / 3D printed |
| [Webcam mount]() | 1 | Machined / 3D printed |

</td></tr> </table>


# Assembly instructions
## Preparing the boards
### Front panel
The front panel is the board connecting the internals of the instrument to the power.
Before it can be used, it needs to be fitted with a power jack, this is a 2-step process:
1. Solder the JST cable to 12V and GND in P10.
2. Solder the other part of the JST cable to the power jack.

Once, this is done, connect the 3.3V step down regulator in U2.
<br>
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_193446776.jpg" width="600">

If necessary, cut any metal pins sticking out the back of the board and cover it in kapton tape to electrically insulate it from the enclosure.

### Control board
#### Hardware
Plug the operational amplifier into the connector in U11.
<br>
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_194418311.jpg" width="400">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_194158249.jpg" width="400">

#### Firmware (teensy chip)
Connect the control board to the computer via USB.
Navigate to `%LOCALAPPDATA%\MicroDrop\app-3.1.3\app` and run `dropbot-upload.exe`.

### High voltage switching board
Flash the firmware onto the switching boards as described [here](https://github.com/sci-bots/dropbot-v3/wiki/Flashing-firmware-to-the-40-channel-high-voltage-switching-boards).

### Reinforcing the structural stability
In order to prevent certain elements of the boards from coming loose or losing connection to the board, you can secure them using a hot glue gun.
#### Front panel
Apply glue to where the JST cable connects to the board as well as all around the mode choke.<br>
Make sure you leave space to plug the boards as shown in the picture below.

<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_193456522.jpg" width="800">

#### Control board
Pull thermistor F1 up to distance it from capacitor C4 and apply glue to its base to hold it in place.
| Pull away from C4 | Glue in place to hold it |
|-|-|
| <img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_195502854.jpg" width="400"> | <img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_195521033.jpg" width="400"> |

## Connecting the boards
### Writing i<sup>2</sup>c addresses and UUIDs
| Board | i<sup>2</sup>c address | UUID |
| - | :-: | - |
| Control board | 31 | Pre-programmed |
| Switching board | 32-34 | User-defined |
| Pogo pin board | 80 | User-defined |
| Front panel | 81 | User-defined |

#### Setup
In order to write the i<sup>2</sup>c addresses and UUIDs, a minimal setup is required.
1. Plug the control board into connector P1 on the front panel.
2. Plug one of the switching boards into connector P2 on the front panel.
3. *Optional - The control board and switching board can be screwed together to help keep them connected*.
4. Assemble the pogo pin cover as described [here](#enclosure) and plug it into connectors P3, P5 and P7 on top of the front panel.
5. Connect the power supply and plug the setup via USB.

<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_201907967.jpg" width="400">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_202124240.jpg" width="400">

#### High voltage calibration
Open the [MicroDrop environment prompt](https://github.com/sci-bots/microdrop/wiki/Setting-up-MicroDrop-development-environment) and navigate to the `notebook` directory inside the MicroDrop install folder:
```
cd %LOCALAPPDATA%\MicroDrop\app-3.1.3\app\notebook
```
Start `jupyter-notebook` then open and run the `calibrate_hv` notebook:
* Cells 2 and 3 should be run in a loop until the error is below 1%.
* Make sure the max voltage is at least 140V.

#### Assign UUIDs
Now open the `assign_uuid` notebook and write a UUID in cell 3 then run the notebook.
```
uuid_ = uuid.UUID('<Write UUID here>')
assign_uuid(uuid_, i2c_address=81)
```
*Note: The UUID can be changed later, it just has to be set to prevent `get_info()` from throwing an error.*

### Assembling the complete board stack

First, the control board and three switching boards need to be assembled together.

Position the high voltage switching boards with i<sup>2</sup>c address 32 and screw it to the brackets using two 6mm M3 screws at the bottom and two 10mm M3 M/F hex standoffs on top.
<br>
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_201659748.jpg" width="500">

Position the high voltage switching boards with i<sup>2</sup>c address 33 and screw it to the previous board using two 12mm M3 M/F hex standoffs.
<br>
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_202619290.jpg" width="500">

Position the last switching board (i<sup>2</sup>c address 34) and screw it to the board below using two 12mm M3 F/F hex standoff.
<br>
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_202700260.jpg" width="500">

Position the control board above and screw it to the stack of switching boards using two 6mm M3 screws.
<br>
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_202731747.jpg" width="500">

Once your stack of boards is assembled, it can be connected to the front panel.
<br>
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/Front%20panel%20with%20labels.jpg" width="500">

## Enclosure
### Main body
1. Start by disconnecting the power jack from the 2-pin connector and affix it to the dedicated circular opening on the side of the enclosure.
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_192803067.jpg" height="200" width="250">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_192556464.jpg" height="200" width="250">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_192655716_crop.jpg" height="200" width="250">
<br>

2. Place the [stack of boards](#assembling-the-complete-board-stack) you assembled previously inside the enclosure and use three 3/8 self tapping screws  to secure it to the enclosure through the holes in the switching board brackets.
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200211801.jpg" width="682">

| Socket 1 | Socket 2 | Socket 3 |
| - | - | - |
|<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200231355_circle.jpg" width="200">|<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200255853_circle.jpg" width="200">|<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200302027_circle.jpg" width="200">|
|<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200440907_circle.jpg" width="200">|<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200446743_circle.jpg" width="200">|<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200449386_circle.jpg" width="200">|

3. Reconnect the power jack to the front panel and tuck the JST cable inside the space between the front panel and the control board.
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200458087.jpg" width="341">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200805728.jpg" width="341">

### Cover
1. Apply kapton tape to the inside of the cover with which the pogo pin board is going to be in contact.
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_191101488.jpg" width="400">

2. Place four 16mm M3 screws in the cover (one in each of the inner holes) and slide the pogo pin board onto the screws.

| Exterior | Interior |
| - | - |
| <img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_192048481.jpg" width="300"> | <img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_192108247.jpg" width="300"> |

3. Place one cylindrical spacer on each of the screws.
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_192134964.jpg" width="400">

4. Position the slide guide on top of the pogo pin board with the flat side facing away from it.
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_192148848.jpg" width="400">

5. Place a M3 hex nut in each of the nut traps on the base plate then attach it to the cover by screwing the four M3 screws into the nuts.
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_191921106.jpg" width="400">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_191140310.jpg" width="400">

### Closing the case
Finally, close the instrument by connecting the pogo pin board (cover) to the front panel (main body) and seal the instrument with four 20mm M4 screws.

<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200628198.jpg" width="250">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200736182.jpg" width="250">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/jpg/Assembly%20pictures/PXL_20220801_200901990.jpg" width="250">


# Testing procedure
For all testing steps, connect the DropBot to a 12V power supply and then plug it to a computer via USB.<br>
Insert the [test board](https://github.com/sci-bots/dropbot-v3/wiki/DropBot-Test-Board) into the chip guide before starting the testing procedure.

## Initial testing
Launch MicroDrop and make sure your DropBot is connected properly (green background).

<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/MicroDrop%20screenshots/DropBot%20status%20-%20green.png" width="400">


Click `Tools`, then `DropBot` and `Run all on-board self-tests`.

<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/MicroDrop%20screenshots/Tools.png" width="200">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/MicroDrop%20screenshots/Tools%20 - Dropbot.png" width="200">
<img src="https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/MicroDrop%20screenshots/Tools%20 - Dropbot - Tests.png" width="200">


*Note: You can also run a specific test only by clicking `On-board self-tests` and selecting one from the list.* 

MicroDrop will generate a report once all tests are completed. Make sure to check that:
* The measured and target voltages match (linear curve) and have a RMS error below 1%
* No shorts were detected
* All 120 channels pass with capacitance values roughly following a normal distribution centered around 10pF

![](https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/results-summary_1.png) |  ![](https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/results-summary_2.png)
:-:|:-:
![](https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/results-summary_3.png) |  ![](https://github.com/sci-bots/dropbot-v3/blob/main/docs/images/png/results-summary_4.png)

## Stress test
Once you confirmed you DropBot is functional, it is important to verify that it can sustain prolonged use.
To this end, open the [MicroDrop environment prompt](https://github.com/sci-bots/microdrop/wiki/Setting-up-MicroDrop-development-environment) and navigate to the `notebook` directory inside the MicroDrop install folder:
```
cd %LOCALAPPDATA%\MicroDrop\app-3.1.3\app\notebook
```
Start `jupyter-notebook` then open and run the `stress_test` notebook.
This notebook will run for several hours and can cause your DropBot to get quite hot, make sure no flammable material is in contact with the instrument and do not let the test run unattended.

*Note: This test can be stopped at any time and does not produce a report upon completion.*