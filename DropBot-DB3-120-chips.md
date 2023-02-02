# Digital Microfluidic chips for DropBot DB3-120

Sci-Bots sells general-purpose, 90-electrode chips for use with the DropBot
`DB3-120` system (contact sales@sci-bots.com for a quote or visit our [online store](https://shop.sci-bots.com/product/90-pin-array-v3/)). Our chips are made with the following specifications:

## Bottom plate:

* 0.9 mm Soda Lime glass
* High Reflective Chrome electrodes
* Vapour-deposited Parylene-C dielectric coating (6 μm)
* Spin-coated Fluoropel 1101V hydrophobic coating

## Top plate:
* 0.7 mm ITO-coated glass (8-12 ohms/sq)
* Spin-coated Fluoropel 1101V hydrophobic coating

There is a 180 um gap height between top and bottom plates

  ![Sci-Bots 90-pin array v3](db3-120-kit/sci-bots-90-pin-array-v3.png)

## Custom chips

Some users may also be interested in designing custom chips.

### Chip design requirements

The main requirements for chips compatible with the DropBot `DB3-120` are:

 - Bottom plate **MUST** be 76.2 mm wide
 - Pogo pin pads **MUST** match the [example mask](https://sci-bots.com/products/dropbot-chip-template-for-custom-design) relative to the front/top edge of the chip (see [pin mapping][pins] for corresponding channel numbers in the MicroDrop software)
 - Bottom plate **MUST** be **~1+/-0.2 mm** thickness under the pogo pins (top plate may be thicker)
 - Output enable (i.e., `OE`) pad **MUST** be connected to Ground (i.e., `GND`)
   pad in *at least* one corner of the chip (see below).  It is **RECOMMENDED**
   to connect `OE` to `GND` in *all four* corners.

   ![Connect OE to GND](dmf-chips/mapping-with-example-output-enable-to-ground.png)
 - For proper DMF operation with the DropBot, the top plate of your device **MUST** be electrically connected to at least one of the feedback ground pins (i.e. `FB`). 
 - The [DropBot chip design template](https://sci-bots.com/en-ca/products/dropbot-chip-template-for-custom-design) contains an example of electrodes running from the `FB` pin to under the top plate that can be easily connected during device assembly using double sided conductive tape:
 
![Feedback to top plate Connection](https://user-images.githubusercontent.com/28737013/216444937-fbab4552-e0e9-4529-8f2c-4396f73bd5f9.PNG)

 - The conductive tape (Some examples tapes that work well as a double stack: [Copper tape](https://www.digikey.ca/en/products/detail/3m/1182-1-4-x18yd/3863738), [XYZ Conductive tape](https://www.digikey.ca/en/products/detail/9712XYZ/3M156178-ND/3837453?itemSeq=386949111)) will electrically connect the top plate to the `FB` pins while also mechanically holding the top and bottom plates together.

**Note: The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document
are to be interpreted as described in [RFC 2119][rfc2119].**
### Reference chip design

Here is an example mask (click on image to download in AutoCAD `dwg` format):

  [![Example DMF chip mask](dmf-chips/example-mask.png)](https://gitlab.com/sci-bots/90-pin-array.mask/raw/master/sci-bots-90-pin-array.dwg)

Here is the corresponding mapping of DropBot channels to electrodes on the reference mask:

  ![Reference mask channel mapping](https://gitlab.com/sci-bots/90-pin-array.mask/raw/master/channel-mapping.png)

------------------------------------------------

**Please contact support@sci-bots.com for more information.**

[1]: https://github.com/sci-bots/dropbot-v3/wiki/UserGuide#dmf-chip-specifications-and-sample-mask
[dwg]: https://gitlab.com/sci-bots/90-pin-array.mask/raw/master/sci-bots-90-pin-array.dwg
[pins]: https://gitlab.com/sci-bots/dropbot-120-channel-pogo-pin-board.kicad/raw/master/pdf/120-channel%20pogo%20pin%20mapping.pdf
[rfc2119]: https://tools.ietf.org/html/rfc2119
