# general
![FPGA logics](https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/FPGA_Logics.png)

FPGA logics is organized as 8 clock generators channels plus an SPI interface.
Each clock generator channel is made of:
- One 32-bit counter that counts from 0 to N-1 (N is tunable from 2 to 2^32-1
- One 32-bit comparator that outputs a logical "1" while its "Cnt" input is lower than its "M" input. The output is further clocked with a D-register.
- Two 32-bit D-registers to store the "N" and "M" values.

The SPI interface is made of:
- One 40-bit (5-byte) deep serial to parallel shift register (shifting occurs at each rising edge of SCK signal);
- One 4 to 16 decoder.

Each time a 5-byte SPI message reception is completed (i.e. on the rising edge of the SS signal), the 4 LSBs of the 1st byte are decoded to generate 16 exclusive signals that act as enable inputs for the 32-bit D-registers.
The effect is that the relevant 32-bit D-register is commanded to store the data present in the latest 4 bytes of the message.

[next: FPGA detailed design](https://github.com/Art-ut-Kia/MultiClocks/wiki/FPGA-logics-detailed-design)