# Week 2: Synthesis, place and route

Project: SKY130 up/down counter
Prepared by: Kalavakolanu Jaya Siva Vishnu Vamsi

## Flow

Synthesis maps the counter RTL to a gate-level netlist of SKY130 standard cells. Floorplanning defines the core and power distribution. Placement arranges cells in rows; clock-tree synthesis distributes the clock; routing connects cells and pins with metal. The layout is exported as GDS and checked using DRC, layout and netlist checks.

## Run results

GDS run #8 used commit `731584f` with top module `tt_um_vishnuvamsi_counter`. GDS, precheck and gate-level test completed successfully. Precheck passed 19/19 tests; the gate-level test passed 5/5. The viewer deployment job failed due to a concurrent GitHub Pages deployment; a later deployment served the renamed model.

A later run, #11 at commit `a77a982`, succeeded in all four jobs: GDS, precheck, gate-level test and viewer. It reported the same routing utilisation and wire length shown below.

| Metric | Result |
| --- | ---: |
| Routing utilisation | 5.394% |
| Wire length | 2234 µm |
| Standard cells excluding fill and tap | 124 |
| Fill cells | 1427 |
| Tap cells | 225 |

| Cell category | Count |
| --- | ---: |
| Buffer | 38 |
| Combo logic | 31 |
| Misc | 14 |
| NAND | 13 |
| NOR | 13 |
| Flip-flops | 9 |
| OR | 3 |
| Multiplexer | 2 |
| AND | 1 |

## Observed warnings

The GDS log noted that DISPLAY was unset, so GUI features were unavailable, and OpenROAD reported STA-1171 for `default_fanout_load=0`. Magic reported duplicate instances in two SKY130 IO library cells (`sio_hotswap_latch` and `sio_res_weak`) and ignored the extras. The precheck log noted a Nix search-path download error and fell back to the environment bash; the job nevertheless passed. These are observed messages, not an exhaustive warning audit.

## Layout views

![Top-down layout of the renamed counter](week2-layout-new.png)

![Closer view of the counter layout](week2-logic-new.png)
