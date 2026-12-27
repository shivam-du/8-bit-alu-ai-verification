# 8-bit ALU with AI-assisted testbench refinement

This combinational Verilog ALU accepts two unsigned 8-bit operands and a 3-bit opcode. The project compares an [initial AI-generated testbench](Testbench/8_bit_ALU_tb.v) with a [manually refined bench](Testbench/8_bit_ALU_improved_tb.v) that adds boundary cases and random inputs.

[RTL](RTL/8_bit_ALU.v) · [Project report](Reports/8_Bit_ALU_Project_Report.pdf) · [Prompts and assignment](Docs/) · [Vivado results](Images/)

![ALU block diagram](Images/8_bit_ALU_block_diagram.png)

## Reading the output

| Opcode | Operation | 16-bit OutALU | COut |
| --- | --- | --- | --- |
| 000 | A + B | Low byte, zero-extended | Carry |
| 001 | A − B | Low byte, zero-extended | Borrow |
| 010 | A × B | Full product | 0 |
| 011 | A shifted left by one | Preserves bit 8 | A[7] |
| 100 | A shifted right by one | Logical shift | A[0] |
| 101 / 110 / 111 | AND / OR / XOR | Zero-extended result | 0 |

For example, 255 + 1 yields 0 with carry set, while 255 × 255 yields 65,025 with carry clear. A left shift of 128 yields 256 with COut set.

## Compare the two simulations

Run these commands from the repository root with Icarus Verilog installed.

```sh
iverilog -g2012 -s ALU_tb -o initial.vvp RTL/8_bit_ALU.v Testbench/8_bit_ALU_tb.v
vvp initial.vvp
iverilog -g2012 -s ALU_improved_tb -o refined.vvp RTL/8_bit_ALU.v Testbench/8_bit_ALU_improved_tb.v
vvp refined.vvp
```

The first bench applies eight directed vectors. The second applies 18 directed vectors and ten random vectors. Both print outputs for manual inspection. The completion message does not check correctness.

## Vivado 2025.2 results

The [resource report](Images/resource_utilization.png) lists 109 LUTs and 36 I/O pins. The [power estimate](Images/power_utilization.png) is 7.549 W, including 7.441 W dynamic and 0.108 W static. Comparisons require matching activity and I/O assumptions.

[RTL schematic](Images/rtl_design.png) · [Synthesized schematic](Images/synthesised_design.png) · [Refined waveform](Images/improved_op.png)

[Shivam Chaurasiya](https://github.com/shivam-du) · [MIT license](LICENSE)
