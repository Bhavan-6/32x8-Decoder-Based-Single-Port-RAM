# 32×8 Decoder-Based Single-Port RAM Using Verilog HDL

## Project Overview
Designed a 32×8 Single-Port RAM using Verilog HDL by combining four 8×8 RAM blocks with a 2:4 decoder for memory bank selection.

## Architecture
- Total memory capacity: 32 × 8 bits
- Four individual 8×8 RAM blocks
- One 2:4 decoder for bank selection
- 5-bit address input
- 8-bit data input and output
- Synchronous read and write operations

## Working Principle
The 5-bit address is divided into two parts:
- Upper 2 bits select one of the four RAM blocks.
- Lower 3 bits select one of the eight locations within the selected block.

The decoder activates the required RAM block, allowing data to be written or read from the selected memory location.

## Modules
- Decoder module
- 8×8 RAM module
- Top-level RAM module
- Verilog testbench

## Tools Used
- Verilog HDL
- EDA Playground / Verilog Simulator

## Key Concepts
- Single-Port RAM
- 2:4 Decoder
- Memory Addressing
- Synchronous Read and Write
- Chip Select
- Read and Write Enable
- Tri-State Logic

## Verification
The design is verified using a Verilog testbench by checking memory write and read operations across all four RAM blocks.

## Applications
- Digital systems
- Memory design
- RTL design practice
- FPGA and V
