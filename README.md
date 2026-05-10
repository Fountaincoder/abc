![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# ABC Temporal Coincidence Detector

A synchronous single-bit **temporal coincidence detector** implemented in Verilog for [Tiny Tapeout](https://tinytapeout.com).

On each rising clock edge it classifies two input signals (X1, X2) and sets registered output flags:

| Condition | Output |
|-----------|--------|
| Only X2 high | **A** (`uo[0]`) |
| Only X1 high | **B** (`uo[1]`) |
| Both X1 and X2 high | **C1** (`uo[2]`) and **C2** (`uo[3]`) |

All outputs are zero while reset is asserted and hold their value when `ena` is deasserted.

- [Read the project datasheet](docs/info.md)

## Pinout

| Pin | Direction | Signal |
|-----|-----------|--------|
| `ui[0]` | Input | X1 |
| `ui[1]` | Input | X2 |
| `uo[0]` | Output | A — only X2 high |
| `uo[1]` | Output | B — only X1 high |
| `uo[2]` | Output | C1 — coincidence |
| `uo[3]` | Output | C2 — coincidence |

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that makes it easier and cheaper than ever to get your digital designs manufactured on a real chip. To learn more, visit https://tinytapeout.com.

## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Join the community](https://tinytapeout.com/discord)
- [Submit your design](https://app.tinytapeout.com/)
