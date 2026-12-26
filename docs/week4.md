# Week 4 · Post-layout verification

**8-bit loadable up/down counter** · Kalavakolanu Jaya Siva Vishnu Vamsi

The registered-ZERO counter met the **5 ns clock constraint** in all nine reported timing corners. The RTL and gate-level simulations passed the same five tests. The routed layout passed the design-rule and connectivity checks, including all 19 Tiny Tapeout prechecks.

These results come from [commit fe5878a](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/commit/fe5878ad17185758a85875cf0292a72449dd9f4e) on 25 December 2026. [GDS run 26](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139) used LibreLane 3.1.0 with the sky130A process and top module `tt_um_vishnuvamsi_counter`.

[Demo video · 55 s, MP4](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/raw/main/docs/counter-demo.mp4) · [GDS artifact · tt_submission](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139/artifacts/17857215916) · [GDS run 26](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139)

## Counter block diagram

![Control priority, next-state logic, count feedback and registered flags](counter-blocks.png)

## Pinout

| Signal | Direction | Function |
| --- | --- | --- |
| `clk`, `rst_n`, `ena` | In | Rising edge, synchronous active-low reset, tile enable |
| `ui_in[7:0]` | In | Byte loaded on an enabled LOAD edge |
| `uio_in[0]`, `[1]`, `[2]` | In | RUN, LOAD and DOWN. LOAD has priority over RUN. |
| `uio_in[5:3]` | In | Spare inputs |
| `uo_out[7:0]` | Out | Count after the active edge |
| `uio_out[6]`, `[7]` | Out | ZERO for count 0, WRAP for a boundary crossing. `uio_oe = 8'hC0`. |

The `wrap_and_zero` test loads 254 and increments twice. On the second increment the count rolls to 0 and both flags assert. A pause holds 0 and ZERO but clears WRAP. Counting down from 0 then sets WRAP while ZERO clears. The test checks three full buses, including output enables.

In gate simulation a flip-flop can start at X because its state is unknown until reset. The testbench keeps `rst_n` low for three rising edges before checking the pins. It rejects unresolved X or Z bits at every sample. The [gate-level job](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139/job/160164800696) and [precheck job](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139/job/160164800728) both succeeded.

## Functional checks

The [cocotb suite](../test/test.py) drives inputs on the falling edge of a 1 MHz clock, then checks the count, both flags and the output-enable mask 200 ns after the next rising edge. Both sets of results came from this commit.

| Test | Behaviour checked | [RTL](run-26/rtl.xml) | [Gate level](run-26/gate.xml) |
| --- | --- | :---: | :---: |
| Synchronous reset | Reset takes effect only on a rising edge, even with the project disabled | Pass | Pass |
| Control priority | LOAD wins over RUN, and pause or deselection holds the count | Pass | Pass |
| WRAP and ZERO | Both rollovers, pause after a wrap and a direct load of zero | Pass | Pass |
| Every count and direction | All 256 load values and 512 arithmetic transitions | Pass | Pass |
| Mixed sequence | 256 cycles against a Python reference model, seed 130 | Pass | Pass |

A useful check for the [Week 3 change](week3.md) is the transition from 1 to 0 when counting down. ZERO must rise on that edge while WRAP stays low. On the next decrement the count becomes 255, ZERO clears and WRAP rises. The RTL computes ZERO from the pre-edge count and the requested operation, so the registered flag stays aligned with the updated output.

## Timing after routing

The [timing summary](run-26/timing.txt) covers three interconnect conditions at three process, voltage and temperature points. Setup and hold each have zero failing paths and zero total negative slack. The flow used a propagated clock, 0.25 ns clock uncertainty and 1 ns input and output delays.

| Tightest check | Corner | Arrival (ns) | Required (ns) | Slack (ns) |
| --- | --- | ---: | ---: | ---: |
| [Setup](run-26/setup.txt) | `max_ss_100C_1v60` | 3.844011 | 5.011728 | +1.167717 |
| [Hold](run-26/hold.txt) | `min_ff_n40C_1v95` | 0.536610 | 0.405016 | +0.131594 |

The worst setup path starts at `_185_` (count bit 5) and ends at `_187_` (count bit 7). Its data passes through an OR gate, three compound logic gates and a buffer. For setup, subtracting arrival from required time gives 1.167717 ns. The shortest hold path feeds `_185_` back to itself. For hold, subtracting required time from arrival gives 0.131594 ns.

The 5 ns target corresponds to 200 MHz in static timing analysis. The 1 MHz functional simulations check output values and sequencing. Silicon speed has yet to be measured. The [3 ns experiment](week3.md) still had negative setup slack after the ZERO change.

## Physical checks

| Check | Result | Interpretation |
| --- | --- | --- |
| [Router and Magic DRC](run-26/drc.txt) | 0 routing errors and 0 Magic errors | The checked shapes meet the rules applied by these tools. |
| [Netgen LVS](run-26/lvs.txt) | Unique match, 149 devices and 171 nets on each side | The extracted layout and reference netlist agree at the cell level. Netgen treats the library cell interiors as black boxes. |
| [Antenna and electrical checks](run-26/metrics.json) | 0 antenna, maximum slew, capacitance or fanout violations | The reported routing and electrical checks passed. |
| [Tiny Tapeout precheck](run-26/precheck.md) | 19 of 19 passed | Includes pin, boundary, layer, power-pin and KLayout checks. |

OpenROAD flagged five unused inputs, `uio_in[3]` through `uio_in[7]`. Pins 3–5 are spare. Pins 6 and 7 drive ZERO and WRAP, so their input paths have no loads. The [RTL](../src/project.v) sets `uio_oe` to `0xC0`. The count of critical disconnected pins was zero.

The [flow configuration](../src/config.json) skips the standalone KLayout DRC and XOR steps. The separate Tiny Tapeout precheck ran its own KLayout checks. OpenROAD used its fallback timing constraints. These results describe the checks run for this tile.

## Layout, area and power

![Top view of the routed counter in its 161 by 111.52 micrometre tile](run-26/layout.png)

[Explore the interactive layout](https://vishnuvamsi396-gif.github.io/SKY130-Up-Down-Counter/) or use the static render above if WebGL is unavailable.

| Measure | Run 26 |
| --- | ---: |
| Tile dimensions | 161.00 × 111.52 µm |
| Synthesized cells and cell area | 115 cells, 887.10 µm² |
| Placed cells excluding fill and tap | 141, including 10 flip-flops |
| Fill and tap cells | 1,434 fill and 225 tap |
| Post-route core utilisation | 8.5723% from `design__instance__utilization` (0.085723) |
| Total physical instances | 1,800 |
| Detailed routing | 2,535 µm of wire and 928 vias |
| [Nominal power estimate](run-26/power.txt) at 25 °C and 1.80 V | 0.3385 mW |

The 10 flip-flops hold eight count bits, ZERO and WRAP. The [earlier layout](week2.md) had nine flip-flops and 124 cells excluding fill and tap. Registering ZERO added one state bit. The remaining cell difference also reflects synthesis, buffering and timing repair under changed clock constraints. The clock network accounts for 40.9% of estimated nominal power. Actual power depends on switching activity and operating conditions.

## Reproducing the checks

1. At [the measured revision](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/tree/fe5878ad17185758a85875cf0292a72449dd9f4e), follow the [RTL test instructions](../test/README.md). The [RTL job](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185117) records the waveform and results.
2. Open [GDS run 26](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139). In `tt_submission`, verify the commit in `commit_id.json` and inspect the GDS, LEF, netlist, parasitics and synthesis statistics. The `gatelevel_test_results` artifact contains the second waveform and test results.
3. In `GDS_logs`, compare `runs/wokwi/final/metrics.json` with the post-route timing summary in `57-openroad-stapostpnr`, Magic report in `64-magic-drc` and LVS report in `68-netgen-lvs`. The [saved evidence](run-26/) includes the first path from each limiting timing report, the static render and the precheck results.

The main lesson from this build is that a counter can return the correct bytes in simulation yet miss a clock constraint. The 3 ns experiment showed that difference. At 5 ns the same functional checks pass and the routed circuit also has positive setup and hold margins.

## 3D layout walkthrough

![Exploded view of SKY130 local interconnect and metal layers 1 to 4](routing-3d.png)

The [captioned demo](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/raw/main/docs/counter-demo.mp4) covers the RTL at 0:00, the rollover sequence at 0:06, cocotb at 0:16, timing at 0:23, physical checks at 0:31 and the 3D layout at 0:38.

The exploded view uses top-level routing polygons from the 5 ns [run 22 design](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/tree/db7cb8c3206661cd97ad45ec85526ea37025c0a7). The [changes up to run 26](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/compare/db7cb8c3206661cd97ad45ec85526ea37025c0a7...fe5878ad17185758a85875cf0292a72449dd9f4e) were documentation only. Cell markers show approximate footprints at the GDS placement origins. Layer gaps are exaggerated for visibility. Vias and cell interiors are omitted. The top view and sign-off figures above are from run 26.

## What I would change next

I would replace the fallback I/O assumptions with board-specific input delays and output loads. I would then rebuild at 4.5, 4.0 and 3.5 ns and compare the worst setup and hold paths at every corner. The first path to investigate is the carry logic from count bit 5 to bit 7. Each trial should repeat the gate tests so that a faster implementation still produces ZERO and WRAP on the correct edge.

## Design history

The project began with an [imported counter](https://github.com/mastanshaik-cmyk/SKY130-Up-Down-Counter) built on the Tiny Tapeout template. The [timing study](week3.md) describes how the zero detector changed. This report covers the revised design and its verification. The [GDS artifact](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139/artifacts/17857215916) requires a GitHub sign-in and expires under GitHub’s retention policy. The checked-in reports remain accessible.
