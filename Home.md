![Tiny4FSK_Logo](https://github.com/New-England-Weather-Balloon-Society/Tiny4FSK/assets/66796793/ab7b77fc-2d4b-4a5b-8a1d-bdfebb96c139)
# Tiny4FSK - The lightweight Horus Binary tracker built for HABs
**WORK IN PROGRESS** - Please do not rely on this as your only tracking system. Tiny4FSK is still in the R&D phase of development and testing.

**NEW** - KiCAD Schematic and PCB files uploaded (2/13/24). I2C scanning capabilities added.

**STATE** - Breadboard and prototyping has been completed. Schematic has been created and a first draft of the PCB has been created PCBs soon to be ordered.

## What is the Tiny4FSK project?
Tiny4FSK aims to be an ultra-tiny high-altitude tracking system. It runs on 1 AAA battery that can last for ~12 hours. It runs on 4FSK (4-frequency shift keying), which means that is separated tones into 4 separate frequencies. (Figure 1.1). Upon this, it uses the [Horus Binary v2](https://github.com/projecthorus/horusdemodlib/wiki/2---Modem-Details#horus-binary-v1-mode-4-fsk) system, which is a relatively modern system popularly used with [RS41ng](https://github.com/mikaelnousiainen/RS41ng).
## What are High-Altitude Balloons?

High-Altitude Ballooning (HAB) offers a formally structured yet thrilling hobby, launching payloads to near-space (30km) for atmospheric research, breathtaking imagery, and scientific experimentation. While demanding meticulous planning, safety adherence, and technical skill in electronics and mechanics, HAB rewards hobbyists with hands-on engineering challenges and atmospheric understanding.
## Cited Works and Sources
https://github.com/mikaelnousiainen/RS41ng - RS41ng Project

https://github.com/projecthorus/horusdemodlib - Horus Binary modulator and decoder repository

https://www.microchip.com/en-us/product/atsamd21g18 - SAMD21 product page

https://www.silabs.com/wireless/proprietary/ezradiopro-sub-ghz-ics/device.si4063 - Si4063 product page

https://www.u-blox.com/en/product/max-m10-series - MAX-M10 product page

https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280 - BME280 product page

https://www.ti.com/product/TPS61200 - TPS61200 product page

https://www.microchip.com/en-us/product/mcp1700 - MCP1700 product page
## License
Both the software and documentation are under the MIT license, and the hardware will be licensed soon.
