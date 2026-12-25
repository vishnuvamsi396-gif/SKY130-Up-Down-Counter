# Week 3: Timing analysis

The 8-bit up/down counter was built with the SKY130 flow while sweeping CLOCK_PERIOD. Values below come from GDS_logs/runs/wokwi/final/metrics.json and post-PNR STA reports, not estimates. Setup slack is the worst of the nine reported corners in ns; the worst corner in each listed run was max_ss_100C_1v60.

| Variant | Clock period (ns) | Worst setup slack (ns) | Physical instance count | GDS workflow |
| --- | ---: | ---: | ---: | --- |
| Baseline (#16, 0f11fd6) | 20 | +12.092658 | 1776 | Passed |
| Baseline (#18, 6a4b624) | 10 | +4.092657 | 1776 | Passed |
| Baseline (#19, 52d5e12) | 5 | +0.092657 | 1776 | Passed |
| Baseline (#20, 6f3179a) | 3 | -0.927233 | 1767 | Failed |
| Registered zero flag (#21, cc97245) | 3 | -0.481340 | 1798 | Failed |
| Registered zero flag (#22, db7cb8c) | 5 | +1.167717 | 1800 | Passed |

The instance count is design__instance__count from the final metrics, including physical-only instances; it is not the logic-only cell count. For comparison, the 20 ns GDS summary reported 124 cells excluding filler and tap. The 3 ns rows are failed builds and are included to show the timing limit, not as sign-off results.

## Critical path and change

In the unoptimized 3 ns post-PNR `max_ss` report, the worst path starts at DFF `_147_` and ends at `uio_out[6]`, through `_089_` buf_6, `_141_` or4_4 and `_142_` nor2_4. The endpoint is the combinational zero detect, `count == 0`.

At 20 ns the corresponding worst path ran from `_146_` to `uio_out[6]` through `_072_` buf_2, `_141_` or4_1, `_142_` nor2_2 and wire14 buf_6; arrival was 3.657343 ns, required time 15.750001 ns and slack +12.092658 ns.

The zero flag was changed to a register computed from the next count state: reset sets it, load compares ui_in with zero, decrement sets it when count is one, increment sets it when count is 0xff, and hold retains it. This preserves the visible zero indication for the updated count rather than delaying it by a cycle.

At the same 3 ns period and max_ss corner, worst setup slack improved from -0.927233 ns to -0.481340 ns, an improvement of 0.445893 ns. TNS changed from -3.418544 ns to -2.256737 ns, while setup violations rose from 7 to 8. Thus the optimization improved worst slack but did not close timing at 3 ns.

After the change the 3 ns worst path moved to register-to-register: `_180_` to `_178_`, through `_112_` buf_6, `_102_` nand4b_1, max_cap15 buf_6, `_128_` nor3_1, `_129_` a31oi_1, wire14 clkbuf_2 and `_135_` o2111ai_4. Arrival was 3.608259 ns, required 3.126919 ns, slack -0.481340 ns. This is the new bottleneck.

## Validation

The functional test workflow passed for cc97245 and db7cb8c. The test checks the full output bus after reset, loads, increment/decrement and mixed sequences, including all 256 load values. The baseline 5 ns run had zero setup violations at max_ss and its minimum fast-corner hold slack was +0.164299 ns. CLOCK_PERIOD was restored to 5 ns for the registered-zero rebuild (db7cb8c).
## Final passing run

The registered-zero design was rebuilt at 5 ns in GDS run #22 (db7cb8c). Its worst setup slack across nine corners was +1.167717 ns at max_ss_100C_1v60, with zero setup TNS and violations at that corner. The min_ff_n40C_1v95 hold slack was +0.131594 ns with no hold violations there. GDS, precheck, gate-level test, viewer, RTL test and docs workflows passed.

At 5 ns, the unoptimized baseline had +0.092657 ns worst setup slack; the registered-zero run had +1.167717 ns, an improvement of 1.075060 ns. Physical instance count increased from 1776 to 1800. These are separate post-PNR builds, so placement and routing also differ.

![Passing 5 ns GDS workflow](week3-gds-5ns.png)
