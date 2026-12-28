# VLSI Mini Projects

A collection of **32** VLSI and digital hardware design mini-projects implemented in **Verilog HDL** (**74** `.v` files total), complete with simulation waveform screenshots (`.jpg`/`.png`), testbenches (`*_tb.v`), reference PDFs, and test-vector helpers.

## Tech Stack

- **HDL:** Verilog (`*.v`)
- **Verification & Artifacts:** Verilog testbenches, waveform/schematic captures (`.jpg`/`.png`), `.vec` stimulus files, and a Python test-vector generator (`TestGenerator.py` using `bitstring`)
- **Documentation:** `CRC Coding/CRC Coding.pdf`

## Project Catalog

### Adders & Subtractors
- **`32 bit adder/`** — 32-bit ripple/vector adder (`adder32.v`, `adder32_tb.v`)
- **`bcd_adder/`** — Binary-Coded Decimal adder (`bcd_adder.v`)
- **`Carry Select and Carry Look Ahead Adder/`** — `carry_look_ahead_adder.v` and `carry_select_adder.v`
- **`Carry Skip and Carry Save Adder/`** — `carry_skip_adder.v` and `carry_save_adder.v`
- **`Fixed Point Adder and Subtractor/`** — `fixed_point_adder.v` and `fixed_point_subtractor.v`

### Multipliers & Dividers
- **`Array Multiplier/`** — Combinational array multiplier (`array_multiplier.v`)
- **`Booth Multiplication/`** — Booth multiplication algorithm (`booth_multiplication.v`)
- **`Modified Booth Algorithm/`** — Modified Booth multiplier with testbench (`modified_booth.v`, `modified_booth_tb.v`)
- **`Complex Multiplier/`** — Complex number multiplier (`complex_multiplication.v`)
- **`Fixed Point Multiplier and Divider/`** — `fixed_point_multiplier.v` and `fixed_point_divider.v`
- **`Fraction Multiplier/`** — Fractional multiplier with testbench (`fraction_multiplication.v`, `fraction_multiplication_tb.v`)
- **`High Radix Multiplier/`** — High-radix multiplier with testbench (`high_radix_multiplication.v`, `high_radix_mutiplication_tb.v`)
- **`Pipelined Multiplier/`** — Pipelined multiplier with testbench (`pipelined_multiplier.v`, `pipelined_multiplier_tb.v`)
- **`Sequential Multiplier/`** — Structural sequential multiplier (`sequential_multiplication.v`, `adder.v`, `counter.v`, `pipo.v`, `prod1.v`, `SR1.v`, `SR2.v`, `sequential_multiplication_tb.v`)
- **`Shift and Add Binary Multiplier/`** — Shift-and-add binary multiplier (`shift_add_multiplication.v`)
- **`Restoring and Non Restoring Division/`** — Radix-2 and Radix-4 restoring division (`restoring_div_R2.v`, `restoring_div_R4.v`) and Radix-2 non-restoring division (`non_restoring_div_R2.v`)
- **`Binary Divider 16 by 8/`** — Folder with empty placeholder `binary_divider.v`

### IEEE 754 Floating-Point Arithmetic
- **`Floating Point IEEE 754 Addition Subtraction/`** — IEEE 754 floating-point adder/subtractor (`Addition_Subtraction.v`)
- **`Floating Point IEEE 754 Multiplication/`** — IEEE 754 floating-point multiplier (`Multiplication.v`)
- **`Floating Point IEEE 754 Division/`** — IEEE 754 divider (`division.v`), Python test-vector generator (`TestGenerator.py`), and pre-generated vectors (`Test.txt`)

### Shifters, Registers & Memory
- **`Barrel Shifter/`** — 8-bit barrel shifter built from 2:1 muxes (`mux2X1.v`, `barrel_shifter_8bit.v`, `barrel_shifter_8bit_tb.v`)
- **`Universal_Shift_Register/`** — 4-bit universal shift register using D flip-flops and 8:1 muxes (`D_FlipFlop.v`, `Mux_8_to_1.v`, `Universal_shift_reg.v`, `Universal_shift_reg_tb.v`)
- **`FIFO/`** — Synchronous FIFO buffer with testbench (`fifo.v`, `fifo_tb.v`)
- **`dual_address_ram/`** — Dual-address RAM (`dual_address_ram.v`)
- **`dual_address_rom/`** — Dual-address ROM (`dual_address_rom.v`)

### Protocols, Error Detection & Pseudo-Random Generators
- **`I2C and SPI Protocols/`** — `I2C/` (`Master.v`, `Slave.v`, `tbmast.v`) and `SPI/` (`Master.v`, `Slave.v`, `Loopback.v`, `Master_tb.v`, `Loopback_tb.v`)
- **`CRC Coding/`** — Serial and parallel 16-bit and 32-bit CRC encoders with testbenches (`CRC_16_parallel/`, `CRC_16_serial/`, `CRC_32_parallel/`, `CRC_32_serial/`) and `CRC Coding.pdf`
- **`LFSR and CFSR/`** — Linear and chaotic feedback shift registers (`LFSR/lfsr.v`, `LFSR/lfsr_tb.v`, `CFSR/cfsr.v`, `CFSR/cfsr.vec`)

### State Machines, Math & Other
- **`Mealy and Moore State Machine Implementation of Sequence Detector/`** — `mealy.v` and `moore.v`
- **`Logarithm Implementation/`** — Verilog logarithm implementation (`log.v`)
- **`Traffic Light Controller/`** — Traffic light FSM (`traffic_light.v`, `test_commands.v`)
- **`Dice Game/`** — Folder with empty placeholder `dice_game.v`

## Running Simulations

You can simulate any module that includes a testbench using **Icarus Verilog** (`iverilog` / `vvp`), **ModelSim / QuestaSim**, or **Xilinx Vivado**:

```bash
# Example: 32-bit Adder
cd "32 bit adder"
iverilog -o adder32_sim adder32.v adder32_tb.v
vvp adder32_sim
```

```bash
# Example: Universal Shift Register
cd Universal_Shift_Register
iverilog -o usr_sim D_FlipFlop.v Mux_8_to_1.v Universal_shift_reg.v Universal_shift_reg_tb.v
vvp usr_sim
```

To regenerate floating-point division test vectors (requires `pip install bitstring`):

```bash
cd "Floating Point IEEE 754 Division"
python TestGenerator.py
```
