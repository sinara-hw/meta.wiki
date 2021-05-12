Sinara Core Devices (Kasli, Sayma, Metlino) use SFP modules for several purposes.
- Core Device (eg Kasli) to Ethernet switch
- Synchronization of Core Devices via ARTIQ [DRTIO](https://github.com/m-labs/artiq/blob/master/doc/manual/drtio.rst)

# Core Device to Ethernet switch

## SFP to Copper RJ45 (1000BASE-T)

- SFP-GB-GE-T ([fs.com #11773](https://www.fs.com/products/12626.html)) 
- tested with Kasli v1.1

## SFP to SFP
A single mode optical fiber is used for bi-directional communication using two-channel wavelength division multiplexing (BiDi) . The SFP modules at either end of the fiber differ based on the laser diode color and grating configuration. The following are known to work. 
- fiber: SM 9/125 OS2 single-mode simplex fiber patch cable with connectors LC/UPC-LC/UPC (not angle polished) (eg [sf.com p/n SM-LCU-LCU-SX-FS-2M-PVC](https://www.fs.com/products/40435.html))
- 1000Base-X SFP transceiver A: SFP-GE-BX (Tx at 1310 nm Rx at 1490 nm) (eg [sf.com p/n 20184](https://www.fs.com/products/20184.html))
- 1000Base-X SFP transceiver B: SFP-GE-BX (Tx at 1490 nm Rx at 1310 nm) (eg [sf.com p/n 29895](https://www.fs.com/products/29895.html)) | Sayma v1.0 |
- tested with Sayma v1.0

# ARTIQ DRTIO 
[DRTIO](https://github.com/m-labs/artiq/blob/master/doc/manual/drtio.rst) data rate is "2.5Gbps or more" and requires appropriately rated transceivers. So far it is not public knowledge which SPF transceivers are appropriate. This page will be updated when there is a validated transceiver. 

https://forum.m-labs.hk/d/191-drtio-master-satellite-ping-failure

https://forum.m-labs.hk/d/170-errors-on-long-sequences-rtio-unreachable

# Parts that do not work
- SFP-GE-T 10/100/1000BASE-T SFP for Sayma v1.0