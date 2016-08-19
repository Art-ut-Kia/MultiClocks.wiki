# Counters
Counters have the following interface:
- a clock input: the counter is incremented on each rising edge ;
- a 32-bit wide configuration input. This input holds the maximum count (maxcount[32..0], also named "N" in this wiki);
- a 32-bit wide output. This output holds the conter status, i.e. a value that cycles from 0 to N-1 (count[32..0], also named "Cnt" in this wiki)

<img src="https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/clock32entity.png" width="200">

## detailed design
The following illustration is a graphical representation of the RTL (Register Transfer Level) design:
<img src="https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/count32_detailed.png">

It can be easily paralleled with the [VHDL code](https://github.com/Art-ut-Kia/MultiClocks/blob/master/Source-Files/Count32.vhd):

<img src="https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/count32_vhdl_core.png">

## validation test
The test bench for the 32-bit counter only contains a clock generator. The instance of the UUT (unit under tests) is parametrized with an "N" value of 16 (0xf in hexadecimal). This permits to generate a chronogram that can be read on a screen.
An operational typical value for "N" is 1 million to generate a 100Hz clock. But such a value cannot be reasonably simulated.

Resulting chronogram:

<img src="https://raw.githubusercontent.com/Art-ut-Kia/MultiClocks/master/Wiki-Illustrations/clock32Chronogram.png" width = 1024>

https://raw.githubusercontent.com/Art-ut-Kia/MultiClocks/master/Wiki-Illustrations/clock32Chronogram.png

[[https://raw.githubusercontent.com/Art-ut-Kia/MultiClocks/master/Wiki-Illustrations/clock32Chronogram.png|alt=chronogram]]