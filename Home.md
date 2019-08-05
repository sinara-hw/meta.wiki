Sinara is an open-source (CERN OHL v1.2) hardware ecosystem designed by physicists for use in quantum science laboratories largely focused on work with trapped atomic ion qubits. Sinara is designed to work closely with the [ARTIQ](https://m-labs.hk/artiq/) control software. While Sinara and ARTIQ were founded by a particular niche in the experimental physics community, users and contributors from all disciplines are invited to use and contribute to the project. 


***


Control electronics used in many atomic physics laboratories suffers from a number of problems. Control solutions developed in-house by physicists often optimize for lab-specific needs and the publish-or-perish reality of many PIs circumstances. The result is solutions that compromise on architectural design, reproducibility, testing and documentation which translates into systems that are fragile, difficulty to reproduce in other labs and hard to maintain. It also duplicates similar infrastructural work undertaken in other laboratories. Further, the performance and feature set of commercial off the shelf hardware-software solutions is poorly matched to many labs needs (e.g. RF pulse shaping, branching latency). 

To alleviate those problems, Sinara _aims_ to be:

- fully transparent design workflow 
- open source hardware, firmware and unit tests
- simple to use and "turn-key" (we're not quite "turn-key" yet) 
- reproducible 
- flexible and modular
- well tested at the hardware level
- well supported by the ARTIQ control software

Sinara is currently developed by a [collaboration](team) including M-Labs, QUARTIQ, Warsaw University of Technology (WUT), US Army Research Laboratory (ARL), the University of Oxford, the University of Maryland and NIST. The majority of the hardware was designed by WUT. The work was funded by ARL, Duke University, the University of Oxford, and the University of Freiburg.

_Currently, much of this hardware is well tested, commercially available and deployed for routine use in many AMO labs._ Information about the status of the various hardware projects making up Sinara can be found [here](Status). Options for purchasing Sinara hardware can be found [here](Purchasing). 

# Overview

Following the ARTIQ model, a minimal laboratory setup consists of a core device (master) -- typically either a [Metlino](Metlino) or [Kasli](https://github.com/sinara-hw/Kasli/wiki) -- controlling multiple slave devices in real time using the ARTIQ [distributed real-time IO](https://github.com/m-labs/artiq/wiki/DRTIO) (DRTIO) protocol. DRTIO provides both gigabit communication links and time distribution over copper cable or optical fiber. It synchronizes all device clocks, ensuring they have deterministic phase relationships, and enables nanosecond timing resolution for input and output events across all devices in the experiment. More detailed information about communication between devices and time distribution inside Sinara can be found [here](SinaraClocking).

Sinara uses two main form factors for hardware requiring real-time control: microTCA (uTCA) and Eurocard Extension Modules (EEM). Non real-time hardware is typically connected to the host PC using ethernet.

MicroTCA (uTCA) is Sinara's preferred form factor for high performance hardware with high-speed data converters requiring deterministic phase control, such as the [Sayma](Sayma) Smart Arbitrary Waveform Generator (SAWG). Information about uTCA hardware, including a list of parts needed to build a Sinara uTCA crate can be found [here](uTCA). 

EEMs provide a lower cost, simpler platform than uTCA for hardware that requires real-time control, but not bandwidth or complexity of uTCA hardware.

Extension modules connect to a carrier, such as [Kasli](https://github.com/sinara-hw/Kasli/wiki) or the [VHDCI carrier](https://github.com/sinara-hw/VHDCI_Carrier/wiki), which provides power and DRTIO. They are designed to be mounted either in stand-alone enclosures, or in a rack with a carrier, and connect to the carrier via ribbon cable. More details about the extension module standard can be found [here](EEM).

uTCA hardware interfaces with the extension modules either directly, using a [VHDCI carrier](https://github.com/sinara-hw/VHDCI_Carrier/wiki), or indirectly, using a [Kasli](https://github.com/sinara-hw/Kasli/wiki) DRTIO slave.

![Example 1: Metlino as Artiq master](images/overview.png)

To do: add diagrams showing example hardware configurations to give prospective users an idea of how it all works.  e.g:

1. Simple Kasli rack
2. Simple uTCA rack
3. More complex system with uTCA + Kasli. 

## Talks and Posters

* [Greg's NACTI poster](talks/poster_NACTI.pdf)
* [Paweł's master thesis proposal talk](talks/pawel_kasli_mgr2.pdf)
* [Robert's poster](https://quartiq.de/talks/ARTIQ_Sinara.pdf)

## MicroTCA hardware

An overview of uTCA in Sinara can be found [here](uTCA), for more detailed information on specific topics, see the links below. The uTCA hardware is still in beta and not yet fullly supported by ARTIQ. See [this](https://github.com/sinara-hw/meta/wiki/Status) page for status. 

* [_uTCA Chassis_](uTCA_Chassis)
* [_Metlino_](https://github.com/sinara-hw/Metlino/wiki): uTCA MCH (rack master device)
* [_Sayma_](Sayma): 8 channel 2.4GSPS Smart Arbitrary Waveform Generator
* [Sayma analogue front-end mezzanines](SaymaAFE)
* [uTCA misc](uTCAMisc): mainly adapters and test harnesses

## Kasli and extensions

* Information about the Eurocard Extension Module (EEM) standard can be found [here](EEM). 
* Not all PCBs in this section are fully debugged and supported by ARTIQ. See [this](https://github.com/sinara-hw/meta/wiki/Status) page for status. 
* Code for provisioning of Kasli hardware is [here](https://github.com/quartiq/kasli-i2c). 
* Code for testing of Kasli-based crates is [here](https://github.com/m-labs/artiq/blob/master/artiq/examples/kasli/repository/kasli_tester.py).

### Carriers

* [Kasli](https://github.com/sinara-hw/Kasli/wiki)
* [VHDCI carrier](https://github.com/sinara-hw/VHDCI_Carrier/wiki)

### Extension modules
* Code for provisioning of EEM hardware is [here](https://github.com/quartiq/kasli-i2c). 

* [DIO_BNC](https://github.com/sinara-hw/DIO_BNC/wiki): Digital IO on BNCs  
* [DIO_SMA](https://github.com/sinara-hw/DIO_SMA/wiki): Digital IO on SMAs  
* [DIO_RJ45](https://github.com/sinara-hw/DIO_RJ45/wiki): LVDS IO on RJ45s  
* [Zotino](https://github.com/sinara-hw/Zotino/wiki): 32-channel DAC  
* [Sampler](https://github.com/sinara-hw/Sampler/wiki): 8-channel ADC  
* [Grabber](https://github.com/sinara-hw/Grabber/wiki): Camera Framegrabber 
* [Mirny](https://github.com/sinara-hw/Mirny/wiki): Quad Microwave Synthesiser  
* [Urukul](https://github.com/sinara-hw/Urukul/wiki): Quad DDS  
* [Clocker](https://github.com/sinara-hw/Clocker/wiki): Clock Buffer   
* [Thermostat](https://github.com/sinara-hw/Thermostat/wiki): Temp Controller
* [Humpback](https://github.com/sinara-hw/Humpback/wiki): SBC baseboard with FPGA
* [Stabilizer](https://github.com/sinara-hw/Stabilizer/wiki): Dual channel fast servo
* [Banker](https://github.com/sinara-hw/Banker/wiki): FPGA-based 128x GPIO wihh adapters
* [Fastino](https://github.com/sinara-hw/Fastino/wiki): Fast  32-channel DAC

## Support hardware

Other supporting hardware, not requiring real-time control from the ARTIQ master:

* [Booster](https://github.com/sinara-hw/Booster/wiki): RF Power Amplifier

## Adapters and breakout

* [SATA to SFP](https://github.com/sinara-hw/SATA_SFP/wiki)
* [BNC to IDC](https://github.com/sinara-hw/BNC_IDC/wiki)
* [HD68 to IDC](HD68-IDC)
* [BP Adapter](BP-adapter)

## Misc

A list of hardware projects that haven't yet become professionally-designed parts of Sinara can be found [here](PlannedHardware). These projects range from ideas waiting for further specification/funding to well-advanced physicist-designed projects that haven't been professionally developed/tested yet.

# Project structure and development

Development discussions take place on two forums: the GitHub issue trackers for well-defined actionable items; and the [web forum](https://forum.m-labs.hk) for more vague questions, general brainstorming, new hardware proposals, discussions about funding, and so forth.

Two main CAD tools are used for PCB design within Sinara: _Mentor Graphics Xpedition Enterprise_ and _Altium Designer_. Xpedition is preferred for more complex designs, such as the uTCA hardware. Altium is used for simpler designs, in particular those intended to be modifiable by the users (physicists). 

To allow easy sharing of dependencies between projects developed with the same CAD tools, projects are organised first by the CAD tool used, and then by the project hierarchy. Projects developed in Xpedition are stored in the ARTIQ_EE directory, while Altium projects are stored in the ARTIQ_ALTIUM directory.

[![Sinara EEM fleet](images/ARTIQ_Sinara_hardware_tiny.jpg)](images/ARTIQ_Sinara_hardware_small.jpg)

[![Sinara EEM crate](images/ARTIQ_Sinara_hardware_crate_tiny.jpg)](images/ARTIQ_Sinara_hardware_crate_small.jpg)