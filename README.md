# RISC-V 5-Stage Pipelined Processor

A 5-stage pipelined processor for a subset of the RISC-V RV32I instruction set, built in Verilog and Quartus block diagrams for an Altera Cyclone V FPGA. Final project for ECE 473 Computer Architecture and Organization. It passed all 9 benchmark programs used to test the processor.

## Hardware and tools

- Board: Terasic DE0-CV with an Altera Cyclone V FPGA (5CEBA4F23C7)
- Quartus Prime Lite (the projects were last saved in versions 20.1 and 21.1)
- Verilog for the modules, Quartus block diagram files (`.bdf`) for the top level

## Pipeline

| Stage | Modules |
| --- | --- |
| Instruction fetch | `program_counter`, `PC_incr`, `instructionmem` |
| Instruction decode | `decode`, `register` (register file), `controller`, `data_hazard` |
| Execute | `ALU` |
| Memory | `datamem` |
| Write back | The result goes back to the register file |

The pipeline registers between the stages are `P1_IFID`, `P2_IDEX` (with `P2_IMM_IDEX` for the immediate), `P3_EXMEM` and `P4_MEMWB`.

- **Data hazards:** `data_hazard` compares the source registers of the instruction in decode with the destination registers of the instructions in execute and memory, and the controller stalls the pipeline when they match. There is no forwarding.
- **Control hazards:** branches are resolved in execute. A taken branch loads the new PC and flushes the IF/ID, ID/EX and EX/MEM registers.

## Supported instructions

| Type | Instructions |
| --- | --- |
| R-type | ADD, SUB, AND, OR, XOR, SLL, SRL, SRA, SLT, SLTU |
| I-type arithmetic | ADDI, ANDI, ORI, XORI, SLLI, SRLI, SRAI, SLTI, SLTIU |
| Load and store | LW, SW |
| Branch | BEQ, BNE, BLT, BGE |
| Jump | JAL, JALR |
| Upper immediate | LUI, AUIPC |

Data memory is word-addressed, so the byte and halfword loads and stores (LB, LH, LBU, LHU, SB, SH) are not implemented. Neither are BLTU, BGEU, FENCE, ECALL or EBREAK.

## Benchmarks

The processor passed all 9 benchmark programs used to test it in the course. The benchmark programs themselves are not in this repo.

## What is in this repo

| File | What it is |
| --- | --- |
| `reg_mem.qpf`, `reg_mem.bdf` | The processor's Quartus project and top-level block diagram. The top level also has a VGA output block (`VGA_BLOCK`) connected to the data memory. |
| `VGADEMO.qpf`, `VGADEMO.bdf` | A separate Quartus project for the VGA character display (`char_engine`, `VGA_BLOCK`) |
| `*.v` | The modules listed above, the instruction definitions (`riscv_defs.v`), clock dividers (`clk_div`) and Quartus memory IP |
| `milestone1test.asm` | Test program for R-type and I-type arithmetic |
| `milestone_1d_DataHazard.asm` | Test program with back-to-back dependent instructions for the hazard logic |
| `riscv_rv32i_program.asm` | A program that uses the whole RV32I base set, including instructions this design does not implement |
| `ins.mif`, `data.mif` | The instruction and data memory images the processor loads |

## Build

1. Open `reg_mem.qpf` in Quartus Prime Lite.
2. The memory IP loads `ins.mif` (in `instructionmem.v`) and `data.mif` (in `datamem.v`) from `VGA_Demo_V1.6/VGA_DEMO/` folders that are not in this repo. Point both at the copies at the top level of this repo.
3. Compile, then program the DE0-CV from the Quartus Programmer.
