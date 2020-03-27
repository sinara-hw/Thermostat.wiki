Thermostat is 2-channel temperature controller

# Overview
- **Channel count**: 2
- **Sensor**: 10k NTC thermistor read by [AD7172-2 ADC](https://www.analog.com/en/products/ad7172-2.html)
- **Load (heater/TEC) drive**: up to 8W (+-2A with 4V compliance) from [MAX1968 driver](https://www.maximintegrated.com/en/products/power/power-management-ics/high-performance-pmics/MAX1968.html)
- **Form factor:** 3U module or stand-alone AL enclosure (Hammond [1455C1202](https://www.hammfg.com/part/1455C1202)). 
- **Output connectors**: Sensor and load connect via either terminal block connector on the stand-alone enclosure version via internal 100mil pin-header on 3U version (can be broken out to a separate front panel with 2xD9, such as [Schroff 30849-750](https://schroff.nvent.com/en/schroff/30849-750)).
- **Programming interface**: Ethernet via RJ45 connector on the front panel 
- **Indicators** 4 front panel LEDs
- **Power supply**: +12V DC (1.5A max) supplied either by a front-panel barrel connector, internal 100mils pin-header, PoE (up to 30W), or rear Molex connector (3U version only).
- **Microprocessor*: [STM332F427ZI](https://www.st.com/en/microcontrollers-microprocessors/stm32f427zi.html)


# Firmware

[M-Labs repository](https://git.m-labs.hk/m-labs/thermostat)
- Idea is to make this board as advanced version of [Thermostat_Thorlabs](https://github.com/sinara-hw/thermostat_thorlabs/wiki)
- 1 LED per channel to indicate if the temperature is in range . Also have a single power LED.
- unique ID chip for TM4C and identification purposes.

# Previous Versions

[Thermostat_Thorlabs](https://github.com/sinara-hw/thermostat_thorlabs/wiki): Based on a Thorlabs temperature control module
[Thermostat v1](https://github.com/sinara-hw/Thermostat/wiki/v1-Hardware): Prototype version based on a different microprocessor

![Thermostat](Thermostat_v1.0_top_small.jpg)

### 2 channel 3U version
![2 channel 3U version](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%203U_2.PNG)

### 2 channel stand-alone version
Enclosure is Hammond PN 1455C1202
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_1.PNG)
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_2.PNG)