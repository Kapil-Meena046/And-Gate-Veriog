# And-Gate-Veriog
An AND gate is a basic digital logic gate. It has two inputs (A and B) and one output (Y).  The output is HIGH (1) only when both inputs are HIGH (1).


1. Language Used
We use Verilog HDL (Hardware Description Language) to design and simulate digital circuits such as logic gates, counters, registers and communication protocols.
The .sv extension represents SystemVerilog, an extended version of Verilog.

2. Why Do We Use Two Files?
We separate hardware design and testing into two files.
- design.sv – Contains the actual hardware logic (AND gate).
- testbench.sv – Applies inputs and checks whether the hardware produces the correct output.

3. Important Basic Concepts
- timescale 1ns/1ps – Defines simulation time unit and precision; helps control simulation delays.
- reg – Used for signals assigned inside procedural blocks.
- wire – Used to connect signals between modules.
- $dumpfile and $dumpvars – Generate and record signal data for waveform viewing in EPWave.
- pass_count and fail_count – Count successful and failed test cases.


