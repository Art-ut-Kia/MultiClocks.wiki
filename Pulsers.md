# Pulsers
The pulsers have the following interface:
- A 32-bit-wide count input: This output contains the counter status, i.e. a value from 0 to N-1 (count[32..0], also named "Cnt" in this wiki) ;
- A 32-bit-wide configuration input. This input holds the maximum value after which the output change to zero (threshold[32..0], also named "M" in this wiki);
- A clock input: the output changes only on rising edges of this signal (synchonous design);
- A "pulse" output. This output is high as long as the counter content is lower than the threshold value (i.e. N<M)

<img src="https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/pulse32_vhdl_entity.png" width="200">

## detailed design
Graphical representation of the RTL design (Register Transfer Level):

<img src="https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/pulse32_graph_rtl.png" width="400">

Core of the [VHDL code](https://github.com/Art-ut-Kia/MultiClocks/blob/master/Source-Files/pulse32.vhd):
![pulser graphical ](https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/pulse32_vhdl_core.png)

