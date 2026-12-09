# Digital Bread-Board Trainer Simulator

### ▶ [Open the simulator — atishaysingla.github.io/Digital-bread-board-trainer](https://atishaysingla.github.io/Digital-bread-board-trainer/)

It's free and runs in your browser, with nothing to install and no sign-up. It works best on a laptop or desktop.

---

A virtual digital bread-board trainer for practising the experiments of a digital logic lab. Learn where every wire goes, which pins power each chip and how the outputs should behave, before you sit at the real trainer.

## Get started in 1 minute

1. **[Open the simulator](https://atishaysingla.github.io/Digital-bread-board-trainer/)**. A short welcome tour explains the basics.
2. In the **Lab** panel on the right, pick an experiment and click **Load reference** to see a working circuit.
3. Click **Practice & verify** to wire it yourself. A checklist ticks off each connection, and **Verify circuit** tells you if it works.
4. Switch on **Exam mode** when you're ready to practise without any hints.

## What's on the board

- **Trainer panel:**
  - power: fixed DC supply (+5 V, 0, −5 V), variable DC supply, power switch, TTL/CMOS mode switch
  - inputs: 16 data switches, two debounced pulsers, a clock generator (1 Hz – 1 MHz)
  - outputs: 16 bi-colour LED indicators, a two-digit seven-segment display with BCD decoders, a logic probe
- **Breadboard:** two terminal blocks with power rails. Hover any hole to see which holes it is connected to and everything wired to it.
- **4-channel oscilloscope (add-on):** switch it on from the left panel to see timing diagrams of counters and shift registers.
- **37 TTL chips:** 7400, 7402, 7404, 7408, 7410, 7411, 7420, 7427, 7432, 7486, 74266, 7483, 74283, 7485, 74151, 74153, 74157, 74155, 74138, 74139, 74147, 74148, 7474, 7476, 7473, 74112, 74175, 74279, 7490, 7493, 74161, 74163, 74193, 7495, 74194, 74164 and 74165. Each has a pinout sheet.

## Behaves like real hardware

- A chip does nothing until its VCC and GND pins are wired.
- An unconnected TTL input reads as logic 1.
- Two outputs fighting on the same wire are flagged as a short circuit.
- Wrong power, reversed supply or 15 V in CMOS mode burns the chip.
- The **Faults** tab explains what is wrong.

## Lab experiments covered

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
- **Practice & verify:** a live checklist of every connection. Verify checks the truth table, or runs a step-by-step behaviour test for flip-flops, counters and shift registers.

## Handy tools

- **Easy wiring:** click a socket or hole and then another, or press, drag and release. Clicking a chip pin puts the wire in a free hole of the same strip. Wires colour themselves by what they connect.
- **Truth table:** builds the full table of whatever you have wired.
- **Handheld logic probe:** touch any point to read 0 or 1.
- **Full screen:** one click, or press F.
- **Auto-save:** your circuit stays in your browser between visits.

| Key | Action | Key | Action |
|---|---|---|---|
| W | Wire tool | L | Show logic levels |
| I | Place IC | F | Full screen |
| P | Logic probe | ? | Help and shortcuts |
| R | Remove tool | Ctrl+Z / Ctrl+Y | Undo / redo |
| Esc | Cancel | Delete | Delete selection |

## Run it offline

Download `index.html` from this repository and open it in any modern browser. The whole app is that one file.

## Disclaimer

This is an independent educational project. It is not made by, endorsed by, or affiliated with any trainer kit manufacturer.
