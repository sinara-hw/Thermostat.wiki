Thermostat is 2-channel temperature controller EEM based on MAXIM MAX1968 driver , capable of driving 6W into a TEC or resistive heater. Sensor interface is based on AD7172 ADC

# Overview
- **Channel count**: 2
- **Sensor**: 10k NTC thermistor
- **Load (heater/TEC) drive**: up to 6W (+-1.5A with 4V compliance, 2.66 Ohm load for optimal performance)
- **Form factor:** 3U module or stand-alone AL enclosure (Hammond [1455C1202](https://www.hammfg.com/part/1455C1202)). 3U form factor enables 2 modules stacking and sharing Ethernet-UART converter and PoE converter
- **Output connectors**: Sensor and load connect via either terminal block connector on the front panel or via internal 100mil pin-header.
- **Programming interface**: Ethernet accessible via RJ45 connector on the front panel 
- **Power supply**: +12V DC (1.5A max) supplied either by a front-panel barrel connector, via 100mils Zotino connector or PoE (up to 30W).
- **TM4C ARM Cortex M4F CPU**


# Comments
- Idea is to make this board as advanced version of [Thermostat_Thorlabs](https://github.com/sinara-hw/thermostat_thorlabs/wiki)
- 1 LED per channel to indicate if the temperature is in range . Also have a single power LED.
- unique ID chip for TM4C and identification purposes.


### 2 channel 3U version
![2 channel 3U version](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%203U_2.PNG)

### 2 channel stand-alone version
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_1.PNG)
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_2.PNG)