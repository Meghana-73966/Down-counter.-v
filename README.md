# Down-counter.-v
Verilog Down Counter

Project Overview

A Down Counter is a digital circuit that counts in decreasing order.

For example, a 4-bit down counter counts:

"15 → 14 → 13 → 12 → ... → 2 → 1 → 0 → 15"

When the counter reaches "0", it starts again from "15".
 Features

- 4-bit synchronous down counter
- Reset input
- Counts on every positive clock edge
- Automatically wraps from "0" to "15"
- Designed using Verilog HDL
 Files

File| Description
"README.md"| Project description
"down_counter.v"| Verilog design code
"down_counter_tb.v"| Testbench
"simulation_output.txt"| Expected simulation output
Inputs and Outputs

Signal| Direction| Description
"clk"| Input| Clock signal
"reset"| Input| Resets counter to 15
"count"| Output| 4-bit counter output
 Working

- When "reset = 1", the counter is set to "15".
- When "reset = 0", the counter decreases by "1" on every positive edge of the clock.
- After reaching "0", the counter wraps around to "15".

Counting Sequence

15 → 14 → 13 → 12 → 11 → 10 → 9 → 8
→ 7 → 6 → 5 → 4 → 3 → 2 → 1 → 0
→ 15 → ...
Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave
- GitHub
Applications

Down counters are used in:

- Digital clocks
- Timers
- Frequency dividers
- Digital systems
- Control circuits

Author

meghana
