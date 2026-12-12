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




- `timescale 1ns/1ps    // Sets simulation time unit to 1ns and precision to 1ps.
                      // Important: Controls how simulation delays are measured.

module and_gate (     // Defines a hardware module named and_gate.
    input A,          // Declares the first input signal.
    input B,          // Declares the second input signal.
    output Y          // Declares the output signal.
);
assign Y = A & B; // Implements AND operation; Y is 1 only when A and B are both 1.
endmodule              // Marks the end of the module.


`timescale 1ns/1ps    // Sets simulation time unit and precision.

module tb_and_gate;   // Defines the testbench module.

   reg A;            // reg allows the testbench to assign values to input A.
    reg B;            // reg allows the testbench to assign values to input B.
    wire Y;           // wire receives the output from the AND gate.

  integer pass_count; // Stores the number of successful test cases.
    integer fail_count; // Stores the number of failed test cases.

   and_gate uut (    // Creates an instance of the AND gate (Unit Under Test).
        .A(A),        // Connects testbench A to design input A.
        .B(B),        // Connects testbench B to design input B.
        .Y(Y)         // Connects design output Y to testbench Y.
    );

  initial begin     // Executes the testbench instructions once at simulation start.

  $dumpfile("and_gate.vcd"); // Creates a VCD file to save waveform data.
       $dumpvars(0, tb_and_gate); // Records signal changes for EPWave.

   pass_count = 0; // Initializes successful test counter.
        fail_count = 0; // Initializes failed test counter.

  A = 0; B = 0;  // Applies first input combination.
        #10;            // Waits for 10ns.
        check_result(0);// Checks whether output is 0.

   A = 0; B = 1;  // Applies second input combination.
        #10;
        check_result(0);

   A = 1; B = 0;  // Applies third input combination.
        #10;
        check_result(0);

   A = 1; B = 1;  // Applies fourth input combination.
        #10;
        check_result(1);

  $display("PASS = %0d", pass_count); // Displays successful tests.
        $display("FAIL = %0d", fail_count); // Displays failed tests.

   $finish; // Stops the simulation.
    end

 task check_result; // Defines a reusable task to verify the output.
        input expected; // Receives the expected output value.
        begin
            if (Y === expected) begin // Checks actual output against expected output.
                $display("PASS: A=%b B=%b Y=%b", A, B, Y);
                pass_count = pass_count + 1; // Increments PASS counter.
            end
            else begin
                $display("FAIL: A=%b B=%b Y=%b", A, B, Y);
                fail_count = fail_count + 1; // Increments FAIL counter.
            end
        end
    endtask

endmodule // Ends the testbench module.
