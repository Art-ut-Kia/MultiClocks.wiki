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

[https://raw.githubusercontent.com/Art-ut-Kia/MultiClocks/master/Wiki-Illustrations/clock32Chronogram.png](full screen)
