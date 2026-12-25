# Week 2: Synthesis, place and route

Project: SKY130 up/down counter
Prepared by: Kalavakolanu Jaya Siva Vishnu Vamsi

## Flow

Synthesis translates the counter RTL into a gate-level netlist mapped to SKY130 standard cells. Floorplanning defines the core and power distribution. Placement arranges cells in rows; clock-tree synthesis distributes the clock; routing connects cells and pins with metal. The resulting layout is exported as GDS and checked before submission.

## Results

The Tiny Tapeout GDS run #2 for commit 394add3 completed successfully. The GDS, precheck, gate-level test and viewer stages were green. Precheck passed 19/19 tests, including Magic DRC, KLayout checks, pins, power, boundary and Verilog syntax. Gate-level tests passed 5/5.

| Metric | Reported value |
| --- | ---: |
| Routing utilisation | 6.041% |
| Wire length | 2430 µm |
| Logic and other cells excluding fill and tap | 119 |
| Fill cells | 4186 |
| Tap cells | 225 |

### Cell usage

| Category | Count |
| --- | ---: |
| Combo logic | 33 |
| Buffer | 28 |
| Misc | 14 |
| AND | 11 |
| OR | 9 |
| NAND | 9 |
| Flip flops | 9 |
| NOR | 4 |
| Multiplexer | 2 |

The expanded linter summary identified Verilator 5.044 and displayed no warning text. This observation is limited to that summary.

## Layout views

The screenshots show the physical layout and a closer view of the standard-cell rows, power rails and routed logic.

![Layout overview](week2-layout.png)

![Standard cells and logic](week2-logic.png)
