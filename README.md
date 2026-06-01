# 7.DESIGN-AND-SIMULATION-OF-UVM-SCOREBOARD-AND-ENVIRONMENT-PG_UVM_LAB
## EXPERIMENT – 7 DESIGN AND SIMULATION OF UVM SCOREBOARD AND ENVIRONMENT
## AIM
To design and simulate a UVM scoreboard and environment and verify outputs of a faulty DUT.
## THEORY
Scoreboard
•	Compares expected and actual DUT outputs. 
•	Detects mismatches/errors. 
Environment
•	Contains agent and scoreboard. 
•	Connects all UVM components. 
A faulty DUT intentionally produces incorrect outputs to verify scoreboard operation.
## PROGRAM
UVM Scoreboard and Environment (exp7.sv)
`include "uvm_macros.svh"
import uvm_pkg::*;
```
interface adder_if;

  logic [3:0] a,b;
  logic [4:0] sum;

endinterface


// Faulty DUT
module faulty_adder(
  input [3:0] a,
  input [3:0] b,
  output [4:0] sum
);

assign sum = a + b + 1;

endmodule


class transaction extends uvm_sequence_item;

  rand bit [3:0] a,b;
  bit [4:0] sum;

  `uvm_object_utils(transaction)

  function new(string name="transaction");
    super.new(name);
  endfunction

endclass


class my_scoreboard extends uvm_component;

  `uvm_component_utils(my_scoreboard)

  function new(string name, uvm_component parent);
    super.new(name,parent);
  endfunction

  task check(transaction tr);

    bit [4:0] expected;

    expected = tr.a + tr.b;

    if(expected == tr.sum)
      `uvm_info("SCOREBOARD","PASS",UVM_NONE)
    else
      `uvm_error("SCOREBOARD",
      $sformatf("FAIL Expected=%0d Actual=%0d",
      expected,tr.sum))

  endtask

endclass


module top;

  adder_if vif();

  faulty_adder dut(
    .a(vif.a),
    .b(vif.b),
    .sum(vif.sum)
  );

  initial begin

    vif.a = 5;
    vif.b = 3;

    #10;

    if(vif.sum != (vif.a + vif.b))
      $display("Scoreboard Detected DUT Error");

    #10 $finish;

  end

endmodule
```
## COMPILATION
vcs -sverilog -ntb_opts uvm exp7.sv -o simv
./simv
## RESULT
Thus, UVM scoreboard and environment were designed successfully and DUT errors were verified.



