# general
The FPGA logic is made of 8 clock generators associated with an SPI bus receiver:

![FPGA logics](https://github.com/Art-ut-Kia/MultiClocks/blob/master/Wiki-Illustrations/FPGA_Logics.png)

Each clock generator is made of:
- One 32-bit counter that counts from 0 to N-1 (N is tunable from 2 to 2^32-1
- One 32-bit comparator that outputs a logical "1" as long as its "Cnt" input is lower or equal to its "M" input. The output is further clocked with a D flip-flop.
- Two 32-bit D flip-flops that store the values of "N" and "M".

The SPI receiver is made of:
- a 40-bit shift register (the shift occurs at each rising edge of SCK signal);
- a 4 toward 16 decoder.

Each time a message reception is complete (i.e. on the rising edge of the SS signal), the 4 LSBs of the 1st byte are decoded to generate the 16 exclusive signals that act as enable inputs for the 32-bit D flip-flops.
The effect is that the relevant D flip-flop is triggered to store the data present in the latest 4 bytes of the message.

The [top level Xilinx ISE schematic](https://raw.githubusercontent.com/Art-ut-Kia/MultiClocks/master/Wiki-Illustrations/FpgaMainNode.png) of the FPGA logic is very close from the above principle block-diagram:

![Xilinx top schematic](https://raw.githubusercontent.com/Art-ut-Kia/MultiClocks/master/Wiki-Illustrations/FpgaMainNode.png)

One can notice some complementary gates:

![decoder detail](https://raw.githubusercontent.com/Art-ut-Kia/MultiClocks/master/Wiki-Illustrations/DecoderDetail.png)