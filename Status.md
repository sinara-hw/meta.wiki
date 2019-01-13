|   | Board name    | Board description | Board status/activity |  Execution date  | Next activity |
| - | ------------- | ------------      | --------------        | --------------   | --------------|
| 1 | Booster | 8-channel stand-alone RF amplifier | v1.3 proto production | Feb 2019 | tests |
| 2 | Sayma AMC | AMC module with Kintex US FPGA, FMC, RTM and 2 SFPs | v1.2 schematic review |  Feb 2019 | PCB 1.2 review | 3 | [Sayma RTM](https://github.com/sinara-hw/Sayma_RTM/wiki) | RTM module with 8x DAC, 8x ADC, 4 AFE + clock mezzanines| v1.2 schematic review | Feb 2019 | PCB 1.2 review | 
| 4 | Metlino | MCH Tongue 3&4 module with 3 SFPs, 2 VHDCI and Kintex US FPGA|  v1.0 schematic review  |  Feb  2019 | PCB 1.2 review |
| 5 | uTCA micro-chassis | micro-chassis for single AMC + RTM with virtual Xilinx cable via Ethernet | Proto delivered [#412](https://github.com/m-labs/sinara/issues/412)  | Feb 2019 | shipping |
| 6 | [Kasli](https://github.com/sinara-hw/Kasli/wiki) | 3U stand-alone board with Artix FPGA and up to 8 extension modules|  production | Jan 2019  | rev 1.3 review|
| 7 | DIO-BNC | 3U extension module for Kasli/VHDCI breakout with 8 BNC and LVTTL@50Ohm |  production | - | - |
| 8 | Zotino | 3U extension module for Kasli/VHDCI breakout - 32 channel +/- 12V DAC |  production | - | - |
| 9 | DIO-RJ45 |3U extension module for Kasli/VHDCI breakout - 4x RJ45 connectors each with 4 LVDS bidir ports |  production | - | - |
| 10 | DIO_SMA | 3U extension module for Kasli/VHDCI breakout with 8 SMA and LVTTL@50Ohm |  production | - | - |
| 11 | PCB_3U_VHDCI_ breakout | base module for Kasli extensions. Connects to Metlino via VHDCI | production | - | - |
| 12 | Sampler (Novo) |  3U extension module for Kasli/VHDCI breakout with multichannel ADC | production | - | - |
| 13 | PCB_3U_DDS (Urukul) | 3U extension module for Kasli/VHDCI breakout with multiple 1 GS/s DDS |   production | - | - |
| 14 | PCB_I2C_ switch |3U extension module for Kasli/VHDCI breakout with I2C switch | not funded |  | review |
| 15 | PCB_AMC_SATA | adapter between Sayma AMC and several SATA ports. For test purposes and stand-alone operation | tested | -- | no production foreseen |
| 16 | PCB_eRTM15_ Baikal | Clock distribution module for uRFB | schematics and layout done | - | discontinued |
| 17 | PCB_MCH_ mordovia | simple adapter-spacer that connects Metlino with Tongue 1 MCH | proto delivered | Dec 2018 | tests |
| 18 | [BaseMod](https://github.com/sinara-hw/BaseMod/wiki) | AFE for Sayma RTM | v1.1 schematic review | Feb 2019 | v1.1 PCB review |
| 19 | PCB_mezzanine_ analog_template | AFE template/test board for Sayma RTM | testing [#216](https://github.com/m-labs/sinara/issues/216) | -- | no production foreseen |
| 20 | MixMod | upconversion AFE for Sayma RTM | testing [#169](https://github.com/m-labs/sinara/issues/169) | on hold till' Mar 2019 | [planning](https://github.com/sinara-hw/meta/wiki/SaymaAFE#mixmod) |
| 21 | PCB_mezzanine_ clock | clock module for Sayma RTM | prototype tested by Oxford | -- | discontinued |
| 22 | PCB_mezzanine_ clock_template | clock module template/test board for Sayma RTM | proto delivered | -- | no production foreseen |
| 23 | PCB_RTM_ loopback | test module for Sayma AMC GTX characterisation | tested | -- | no production foreseen |
| 24 | 8 CH PA | 8 channel power amplifier with Ethernet interface | production | - |  - |
| 25 | PCB_RTM_SATA | SATA breakout module for Sayma AMC | proto delivered | -- | no production foreseen |
| 26 | Grabber | 3U extension module for Kasli/VHDCI breakout to interface with digital cameras via Camera Link | production | -- | -- |
| 27 | SATA-SFP | media converter | production | - | - |
| 28 | Shuttler | 100-400 MSPS high precision DAC on AMC | R&D in progress | Feb 2019 | schematic review |
| 29 | Thermostat | two channel precise TEC temperature controller | proto production | Feb 2019 | proto delivery |
| 30 | [Banker](https://github.com/sinara-hw/Banker/wiki) | 3U extension module for Kasli/VHDCI breakout: 128 channel 3.3V/5V digital IO with versatile IO extenders |  proto production | Feb 2019 | proto delivery |
| 31 | [Stabilizer](https://github.com/sinara-hw/Stabilizer/wiki) | 3U extension module for Kasli/VHDCI breakout: 2-channel microcontroller servo with EEM and Ethernet based on STM32 CPU |  proto production | Feb 2019 | proto delivery |
| 32 | [Fastino](https://github.com/sinara-hw/Fastino/wiki) | 3U extension module for Kasli/VHDCI breakout: 32-channel, 16bit, 3MS/s per channel DAC card | R&D in progress | June 2019 | schematic review |
| 33 | [Mirny](https://github.com/sinara-hw/mirny/wiki) | 3U extension module for Kasli/VHDCI breakout: 4-channel microwave synthesizer | PCB review | Mar 2019 | proto production |
| 34 | [Humpback](https://github.com/sinara-hw/Humpback/wiki) | 3U extension module for Kasli/VHDCI breakout: General purpose STM32/ESP32/OrangePi/Beaglebone baseboard with FPGA |  proto production | Feb 2019 | proto delivery |
| 35 | [IDC_HD68_Adapter](https://github.com/sinara-hw/IDC_HD68_Adapter/wiki) | IDC to HD68 adaper for Zotino | proto production | Feb 2019 | proto delivery |
| 36 | [CompactPCISerial_EEM_Adapter ](https://github.com/sinara-hw/CompactPCISerial_EEM_Adapter/wiki) | Compact PCI Serial to EEM adapter. Enables utilisation of existing EEM ecosystem in standard CPCIS chassis | R&D in progress | Feb 2019 | schematic review |
