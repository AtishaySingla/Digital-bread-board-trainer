# Digital Bread-Board Trainer Simulator

A virtual digital bread-board trainer that runs in your browser. Practise the experiments of a digital logic lab — where every wire goes, which pins power each chip, how the outputs should behave — before you sit at the real trainer.

## What's on the board

- **Trainer panel:** fixed DC supply (+5 V, 0, −5 V), variable DC supply, power switch, TTL/CMOS mode switch, 16 data switches, 16 bi-colour LED indicators, two debounced pulsers, a clock generator (1 Hz – 1 MHz), a two-digit seven-segment display with BCD decoders, and a logic probe.
- **Breadboard:** two terminal blocks with power rails. Hover any hole to see which holes it is connected to and everything wired to it.
- **4-channel oscilloscope (add-on):** switch it on from the left panel when you need it. It has time/div, trigger, autoset and a frequency readout, for timing diagrams of counters and shift registers.
- **37 TTL chips:** 7400, 7402, 7404, 7408, 7410, 7411, 7420, 7427, 7432, 7486, 74266, 7483, 74283, 7485, 74151, 74153, 74157, 74155, 74138, 74139, 74147, 74148, 7474, 7476, 7473, 74112, 74175, 74279, 7490, 7493, 74161, 74163, 74193, 7495, 74194, 74164 and 74165. Each has a pinout sheet.

## Behaves like real hardware

- A chip does nothing until its VCC and GND pins are wired.
- An unconnected TTL input reads as logic 1.
- Two outputs fighting on the same wire are flagged as a short circuit.
- Wrong power, reversed supply or 15 V in CMOS mode burns the chip.
- The **Faults** tab explains what is wrong.

## Lab experiments

1. Logic gates: NOT, AND, OR, NAND, NOR, XOR, XNOR
2. Gate-level minimisation (two-level and multi-level)
3. Adders and subtractors
4. Code converters: binary ↔ Gray, BCD → Excess-3
5. NAND-only, NOR-only and minimum-gate designs
6. Multiplexers and de-multiplexers
7. Encoders and decoders
8. 4-bit × 4-bit binary multiplier
9. Parallel adder and accumulator
10. Flip-flops: S-R, D, J-K, T
11. Counters: ripple, decade, synchronous, up/down, parallel load
12. Shift registers: SISO, SIPO, PISO, PIPO, universal

Each experiment comes with:

- **Theory and wiring steps.**
- **Load reference:** a working circuit to study wire by wire.
- **Practice & verify:** the board clears and a live checklist ticks off each connection as you make it. Verify then checks your truth table, or runs a step-by-step behaviour test for flip-flops, counters and shift registers.
- **Viva questions** with answers.

## Study tools

- **Exam mode:** hides hover hints, logic levels, pinouts, fault checks and checklists, like the real exam.
- **Truth table:** builds the full table of whatever you have wired.
- **Handheld logic probe:** touch any point to read it.
- **Show logic levels:** colours every wire end by its value.
- **Easy wiring:** click a socket or hole and then another, or press, drag and release. Clicking a chip pin or a used hole puts the wire in a free hole of the same strip. Wires colour themselves by what they connect.
- **Full screen:** one click (or F) gives the board the whole screen.
- **Auto-save:** your circuit is saved automatically in your browser.

## Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| W | Wire tool | L | Show logic levels |
| I | Place IC | F | Full screen |
| P | Logic probe | ? | Help and shortcuts |
| R | Remove tool | Ctrl+Z / Ctrl+Y | Undo / redo |
| Esc | Cancel | Delete | Delete selection |

## Running it

The whole app is a single `index.html` file with no dependencies to install: open it in any modern browser.

## Disclaimer

This is an unofficial educational project. It is not made by, endorsed by, or affiliated with any trainer manufacturer; the board layout is reproduced only so students can practise on a familiar panel.
