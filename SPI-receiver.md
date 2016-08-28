# SPI receiver

This port has the following restrictions:
- operates exclusively as a slave SPI (no master capability) ;
- only receives data (MISO signal isn't implemented) ;
- processes only 5-byte messages.

It is made of a 40-bit shift register that acts as serial-in parallel-out.
The parallel output is splitted into two buses:
- a 8-bit wide "control" bus ; and
- a 32-bit wide "data" bus.

### INTERFACE:

<img src="https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/SpiRx40_Entity.png" width="200">

The SPI signals are limited to the clock (SCK) and the slave input (MOSI). The slave output is not implemented (receive function only). The "slave select" (SS) is not used at the level (will be used downstream).

The parallel output is splitted into the two above said buses:
- ctrlout[7..0]
- dataout[7..0]

### OPERATION:

This unit is strictly made of a sole shift register clocked by the SPI clock (SCK) (see complete ![VHDL code](https://github.com/Art-ut-Kia/MultiClocks/blob/master/Source-Files/SpiRx40.vhd) ):

<img src="https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/SpiRx40_Vhdl_Core.png" width="300">

### VALIDATION:

