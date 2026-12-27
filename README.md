# 8-bit ALU with AI-assisted testbench refinement

![HDL:Verilog](https://img.shields.io/badge/HDL-Verilog-125C83) ![Operations:8](https://img.shields.io/badge/Operations-8-08776B) ![Tool:Vivado 2025.2](https://img.shields.io/badge/Tool-Vivado%202025.2-63499E)

This combinational Verilog ALU accepts two unsigned 8-bit operands and a 3-bit opcode. The project compares an [initial AI-generated testbench](Testbench/8_bit_ALU_tb.v) with a [manually refined bench](Testbench/8_bit_ALU_improved_tb.v) that adds boundary cases and random inputs.

[RTL](RTL/8_bit_ALU.v) · [Project report](Reports/8_Bit_ALU_Project_Report.pdf) · [Prompts and assignment](Docs/) · [Vivado results](Images/)

![ALU block diagram](Images/8_bit_ALU_block_diagram.png)

[Design and verification workflow](#design-and-verification-workflow) · [Reading the output](#reading-the-output) · [Verification strategy](#verification-strategy) · [Compare the two simulations](#compare-the-two-simulations) · [Vivado 2025.2 results](#vivado-20252-results)

## Design and verification workflow

The [assignment](Docs/Assignment_Statement.docx) sets the design task. The [prompt record](Docs/AI_Prompts_Used.docx) documents how the simulation stimulus evolved. AI assisted test generation. The hardware itself is a combinational datapath.

![verilog ai design flow](Docs/verilog_ai_design_flow.png)

The ALU assigns defaults to both outputs before selecting an operation. Each input change recomputes the result without waiting for a clock. The 16-bit bus accommodates the full unsigned product, while the arithmetic and shift operations use different conventions for the upper byte.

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

## Verification strategy

![testbench refinement loop](Docs/testbench_refinement_loop.png)

| Scenario | A | B | Expected output | COut |
| --- | ---: | ---: | ---: | ---: |
| Addition with carry | 255 | 1 | 0 | 1 |
| Equal operands, subtraction | 100 | 100 | 0 | 0 |
| Maximum product | 255 | 255 | 65025 | 0 |
| Left shift | 128 | 0 | 256 | 1 |
| Right shift | 1 | 0 | 0 | 1 |

All eight opcodes already appear in the first bench. The refinement adds operand diversity, including cases where checking the low byte alone would miss an error. The extra vectors are stimulus counts, not a measured coverage percentage.

## Compare the two simulations

Run these commands from the repository root with Icarus Verilog installed.

```sh
iverilog -g2012 -s ALU_tb -o initial.vvp RTL/8_bit_ALU.v Testbench/8_bit_ALU_tb.v
vvp initial.vvp
iverilog -g2012 -s ALU_improved_tb -o refined.vvp RTL/8_bit_ALU.v Testbench/8_bit_ALU_improved_tb.v
vvp refined.vvp
```

The first bench applies eight directed vectors. The second applies 18 directed vectors and ten random vectors. Both print outputs for manual inspection. The completion message does not check correctness.

### Original stimulus

![Initial eight directed tests](Images/original_op.png)

### Refined stimulus

![Boundary cases and random vectors](Images/improved_op.png)

Compare the output bus and flag together. The [console capture](Images/tcl_console_op.png) provides a text view of the values. A future scoreboard could check both outputs across all 524,288 operand and opcode combinations automatically.

## Vivado 2025.2 results

The [resource report](Images/resource_utilization.png) lists 109 LUTs and 36 I/O pins. The [power estimate](Images/power_utilization.png) is 7.549 W, including 7.441 W dynamic and 0.108 W static. Comparisons require matching activity and I/O assumptions.

![RTL operation selection](Images/rtl_design.png)

![Vivado synthesized ALU schematic](Images/synthesised_design.png)

| Resource | Used | Available | Utilization |
| --- | ---: | ---: | ---: |
| LUTs | 109 | 20,800 | 0.52% |
| I/O | 36 | 106 | 33.96% |

The 36 pins correspond to 19 input bits and 17 output bits. The reported 62.7 °C junction temperature comes from the power model. No physical temperature measurement is included.

<details>
<summary>Device view, utilization and estimated power</summary>

![device view](Images/device_view.png)

![resource utilization](Images/resource_utilization.png)

![power utilization](Images/power_utilization.png)

</details>

[Shivam Chaurasiya](https://github.com/shivam-du) · [MIT license](LICENSE)
