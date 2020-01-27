This page contains hardware projects that are being discussed and considered to become part of Sinara. These projects range from ideas waiting for further specification and funding to well-advanced physicist-designed projects that haven't been professionally developed/tested yet.  

This page may not be totally up to date so you should also check the [Meta Issues](https://github.com/sinara-hw/RFSOC-AMC/wiki) for latest hardware development discussions and to pitch your own ideas.

# Stamper

Provisional name for a TDC EEM. 

Discussion [here](https://github.com/sinara-hw/meta/issues/9).


# Zapper: HV piezo driver

Discussion [here](https://github.com/sinara-hw/zapper/issues/1).

- Intended use-cases: ?
- Should this be an EEM to provide real-time control?
- Based on https://github.com/JQIamo/hv-piezo-driver and https://arxiv.org/abs/1609.03607
- 0-250V output in present design, higher voltages with minor modification.
- < 100uV RMS (1 Hz - 100kHz)
- All digital, no external analog input
- Sensible output current limit to avoid excessive power dissipation (means this design will have limited BW when driving large signals into large capacitive loads). 

Possible improvements:
- Existing design has onboard MCU which handles frontpanel interactions (pushbutton rotary encoder; SPDT switch; LCD display). I2C exposed on backplane. Probably remove all of this and just provide an ethernet interface.
- remove MCU and control DAC directly over SPI (AD5663R; 16bit) or swap for better DAC.
- Add onboard fast DAC to drive analog modulation input
- Add more channels (how many? what connectors to use?)


# Ingester
- Fast uTCA ADC
- >=100MSPS. 1GSPS?
- 8 channels?

# Blaster
- 12 GSPS SAWG RTM card for direct microwave synthesis for sc qubits ([issue #183](https://github.com/m-labs/sinara/issues/183))
- Details [here](https://github.com/sinara-hw/sinara/wiki/Blaster)
- Development of [RFSOC-AMC](https://github.com/sinara-hw/RFSOC-AMC/wiki) has overlap. Details [here](https://github.com/sinara-hw/RFSOC-AMC/issues/1)

# Thermometer: Temperature Logger

- Non-real time (?)
- Eurocard size
- Controlled via ethernet: RJ45 jack on front panel; microprocessor (same rust/smoltcp stack as IonPack?); simple, SCPI-like text-based interface
- Same power connector/power supply as Kasli (connector on front panel)
- Same EEPROM as EEMs for serial number, etc
- Maybe combine with temperature controller board
- what kind of sensor: 10k thermistor? PT100? DS1820
- What accuracy/stability?
- 4+ inputs

# Laser diagnostics

- Port Oxford WaND to Kasli. (Old version here https://github.com/ljstephenson/wand/)
- Multi channel laser diagnostics 
- Multiple lasers connected via a multi-mode fiberised optical switch (switch controlled via ethernet by Kasli)
- Digitises Optical Spectrum Analyser outputs (OSA)
- Logs wavelength on wavemeter
- Simple feedback loops to lock laser to wavemeter
- Nice GUI
- Detect lasers starting to go multi-mode?


# Driver: Laser diode current controller

https://github.com/sinara-hw/meta/issues/37


# Simple RF Amplifier

- Details [here](https://github.com/sinara-hw/meta/issues/50)

# Aux Power Supply

- Details [here](https://github.com/sinara-hw/meta/issues/48)

# 3U PSU

- Details [here](https://github.com/sinara-hw/meta/issues/47)