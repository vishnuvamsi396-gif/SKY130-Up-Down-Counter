# 8-bit loadable up/down counter

**Week 2 · Synthesis, place and route · Kalavakolanu Jaya Siva Vishnu Vamsi**

Based on an imported counter design. See the [Week 2 report](docs/week2.md) for the flow results and layout views.



This Verilog counter loads an 8-bit value, counts up or down, and holds its value when paused. Reset is active low and synchronous. The ZERO output shows when the count is zero. WRAP marks the cycle when the count crosses from 255 to 0 or from 0 to 255.

The design fits one 1x1 Tiny Tapeout tile.

## Week 1 files

| File | Purpose |
| --- | --- |
| [docs/week1.md](docs/week1.md) | Pinout, example waveform and test results |
| [src/project.v](src/project.v) | Synthesizable counter RTL |
| [test/test.py](test/test.py) | Five cocotb tests |
| [info.yaml](info.yaml) | Module name, source file, tile size and pin assignments |
| [docs/info.md](docs/info.md) | Operating instructions for the Tiny Tapeout datasheet |

[Run the RTL tests](test/README.md) · [View GitHub Actions](https://github.com/vishnuvamsi396-gif/SKY130-Up-Down-Counter/actions) · [Tiny Tapeout template](https://github.com/TinyTapeout/ttsky-verilog-template)

## Physical design flow
Synthesis maps RTL to a gate-level netlist of SKY130 standard cells. Floorplanning defines the core area, pin locations and power distribution. Placement arranges cells in rows while considering timing and congestion. Clock-tree synthesis builds a buffered clock network to reach sequential cells with controlled skew. Routing connects cells and pins through metal and vias. DRC checks layout geometry against manufacturing rules; LVS compares extracted layout connectivity with the intended netlist.
