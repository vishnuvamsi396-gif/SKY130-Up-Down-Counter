# 8-bit loadable up/down counter

**Kalavakolanu Jaya Siva Vishnu Vamsi** · SKY130A · Tiny Tapeout 1×1 tile

[Demo video · 55 s, MP4](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/raw/main/docs/counter-demo.mp4) · [GDS artifact · tt_submission](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139/artifacts/17857215916) · [GDS run 26](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139)

[Open the layout viewer](https://vishnuvamsi396-gif.github.io/SKY130-Up-Down-Counter/) · [View the static layout](docs/run-26/layout.png) · [Run the tests](test/README.md) · [Check GitHub Actions](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions)

The counter loads any byte, counts up or down, and holds its value when paused. Load 254 and count up twice to see the difference between the two flags. At 255 both are low. At 0 both are high. Pause for one clock and ZERO stays high while WRAP clears.

## Project reports

| Week | Work | Evidence |
| --- | --- | --- |
| 1 | [RTL and verification](docs/week1.md) | Pin assignments, expected waveform and five cocotb tests |
| 2 | [Synthesis and layout](docs/week2.md) | Original cell counts, routing results and layout views |
| 3 | [Timing analysis](docs/week3.md) | Clock sweep and the effect of registering ZERO |
| 4 | [Post-layout verification](docs/week4.md) | Matched RTL and gate tests, timing, DRC, LVS and layout from run 26 |

## Block diagram

![Counter control and datapath](docs/counter-blocks.png)

## Pinout and operation

On the rising clock edge, active-low reset takes priority over all controls. Otherwise, `ena` enables the project. LOAD takes priority over RUN. With RUN high, DOWN selects decrement when high and increment when low.

| Pins | Purpose |
| --- | --- |
| `ui_in[7:0]` and `uo_out[7:0]` | Parallel load data and current count |
| `uio_in[2:0]` | DOWN, LOAD and RUN, respectively |
| `uio_out[7:6]` | WRAP and ZERO, respectively. The output enable mask is `0xC0`. |

[Verilog source](src/project.v) · [Pin map](info.yaml) · [Operating instructions](docs/info.md) · [Test code](test/test.py)

## Build results

For [commit fe5878a](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/commit/fe5878ad17185758a85875cf0292a72449dd9f4e), all five tests passed at both RTL and gate level. The 5 ns implementation target met timing across nine corners. The functional tests use a 1 MHz clock. [GDS run 26](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions/runs/51807185139) passed all 19 Tiny Tapeout prechecks.

![Routed SKY130 counter tile from GDS run 26](docs/run-26/layout.png)

The final design has 115 synthesized cells, 141 placed cells excluding fill and tap, and 8.5723% core utilisation. Worst setup slack is +1.167717 ns and worst hold slack is +0.131594 ns. See the [pinout, test results and next experiment](docs/week4.md) and [3D layer view](docs/routing-3d.png). The next step is to constrain the board interfaces and sweep intermediate clock periods between 3 and 5 ns.

GitHub may require sign-in to download the GDS artifact. The [saved reports](docs/run-26/) include the cell counts, timing paths, DRC, LVS and simulation evidence.

## Design history

The starting point was an [imported counter design](https://github.com/mastanshaik-cmyk/SKY130-Up-Down-Counter) based on the [Tiny Tapeout Verilog template](https://github.com/TinyTapeout/ttsky-verilog-template). The timing report documents the change from a combinational ZERO output to a registered flag. See the [license](LICENSE).
