## Code Configuration
User configuration of this tracker is **required**. As this system uses amateur radio, you will need a Technician's level license (US). Configuration file is located in **config.h**. Here are instruction for configuration of these parameters.

`HORUS_ID` - This setting is your Horus ID number. Information on how to get one in next section.

`FSK_FREQ` - This is setting for your preferred TX frequency. If in US, best to keep the same as the PCB is built around 433.200 MHz. Minor modifications in the 70 cm band are fine though.

`FSK_BAUD` - FSK baud rate. No need to change, as most RX station use the baud rate. 

`FSK_SPACING` - FSK spacing in Hz. Once again, most station are set to this value.

`STATUS_LED` - Comment out to disable verbose status LEDs on PCB.

`DEV_MODE` - Comment out for flight mode. Disables Serial and enables deep sleep modes for lower power consumption.

**Everything below these values in the configuration file can go unchanged.** These are pin numbers, and unless you are making your own PCB, leave them be.

`NSS_PIN`- Si4063 SS pin

`RESET_PIN` - Si4063 RST pin

`DIO0_PIN` - Si4063 GPIO0 pin

`DIO1_PIN` - Si4063 GPIO1 pin

`EXTINT` - GPS EXTINT pin for longer packet delays.

`SUCCESS_LED` - Success LED pin.

`ERROR_LED` - Error LED pin.
## How do I get a Horus v2 ID?
If you are going to fly your own payload using Horus Binary, you must get a payload ID allocated for your use. This can be done by  [submitting an issue](https://github.com/projecthorus/horusdemodlib/issues/new/choose)  or a pull request to this repository, or e-mailing VK5QI: vk5qi@rfhead.net

**Do not use the testing (4FSKTEST-V2) payload ID on an actual launch! (ID 256)**