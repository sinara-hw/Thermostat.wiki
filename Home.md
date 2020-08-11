# Thermostat

2-channel temperature controller.

Design files (schematics, PCB layouts, BOMs) can be found at [Thermostat/Releases](https://github.com/sinara-hw/Thermostat/releases).

## Overview

- **Channel count**: 2
- **Sensor**: 10k NTC thermistors read by [AD7172-2 ADC](https://www.analog.com/en/products/ad7172-2.html)
- **Load (heater/TEC) drive**: up to 8W (+/-2A with 4V compliance) from [MAX1968 drivers](https://www.maximintegrated.com/en/products/power/power-management-ics/high-performance-pmics/MAX1968.html)
- **Form factor:** 3U module or stand-alone enclosure (Hammond [1455C1202](https://www.hammfg.com/part/1455C1202)) 
- **Output connectors**: Sensor and load connect via terminal block connector on the stand-alone enclosure version or via internal 100mil pin-header on the 3U version (can be broken out to a separate front panel with 2xD9, such as [Schroff 30849-750](https://schroff.nvent.com/en/schroff/30849-750)).
- **Programming interface**: Ethernet via RJ45 connector on the front panel. USB via micro USB connector on the front panel.
- **Indicators** 4 front panel LEDs
- **Power supply**: +12V DC (1.7A max) supplied either by a front-panel barrel connector, internal 100mils pin-header, or rear Molex connector (3U version only).  PoE via onboard [30W Silvertel AG5300 module](https://silvertel.com/ag5300/).
- **Microprocessor**: [STM332F427ZI](https://www.st.com/en/microcontrollers-microprocessors/stm32f427zi.html)


# Firmware

[M-Labs repository](https://git.m-labs.hk/m-labs/thermostat)


# Previous Versions

[Thermostat_Thorlabs](https://github.com/sinara-hw/thermostat_thorlabs/wiki): Based on a Thorlabs temperature control module.  The Thorlabs module has a poor tempco and can't drive resistive heaters so that approach was scrapped in favor of this one (see [issue #4](https://github.com/sinara-hw/Thermostat/issues/4)).  

[Thermostat v1](https://github.com/sinara-hw/Thermostat/wiki/v1-Hardware): Prototype version based on a different microprocessor

# Photos

### 2 channel 3U version 
![Thermostat](Thermostat_v2.0_top_small.jpg)
![Thermostat](Thermostat_v2.0_bottom_small.jpg)

### 2 channel stand-alone version
Enclosure is Hammond PN 1455C1202
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_1.PNG)
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_2.PNG)