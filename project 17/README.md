# ROM using Verilog

## Overview

This project implements a Read-Only Memory (ROM) using Verilog HDL.

The ROM has:

- 3-bit address input
- 8-bit data output
- 8 memory locations

Each address stores a predefined 8-bit data value.

## Memory Organization

| Address | Data |
|--------|------|
| 000 | 00001111 |
| 001 | 00110011 |
| 010 | 01010101 |
| 011 | 10101010 |
| 100 | 11110000 |
| 101 | 11001100 |
| 110 | 11111111 |
| 111 | 00000000 |

## Files

| File | Description |
|------|-------------|
| `rom.v` | ROM design code |
| `rom_tb.v` | Testbench |
| `README.md` | Project documentation |

## Working

The address input selects a particular memory location.

For example:

- Address `000` gives data `00001111`
- Address `011` gives data `10101010`
- Address `110` gives data `11111111`

The data is read based on the address provided.

## Simulation

The testbench checks all 8 memory locations and displays the address and corresponding data.

### Expected Output

```text
Address=000 → Data=00001111
Address=001 → Data=00110011
Address=010 → Data=01010101
Address=011 → Data=10101010
Address=100 → Data=11110000
Address=101 → Data=11001100
Address=110 → Data=11111111
Address=111 → Data=00000000