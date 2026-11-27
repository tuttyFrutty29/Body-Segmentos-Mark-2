<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a Binary-Coded Decimal (BCD) to 7-segment display decoder designed using Wokwi logic gates for Tiny Tapeout. It takes a 4-bit binary input (`ui_in[3:0]`), representing decimal digits from `0` to `9` (`0000` to `1001`), and translates it into 7 individual output signals (`uo_out[6:0]`) corresponding to segments `a` through `g` to visually display the number.

## How to test

1. Apply a 4-bit binary value (from `0000` to `1001`) to the input pins `ui_in[0]` through `ui_in[3]`, where `ui_in[0]` is the least significant bit (LSB) and `ui_in[3]` is the most significant bit (MSB).
2. Observe the outputs `uo_out[0]` through `uo_out[6]`, which drive segments `a`, `b`, `c`, `d`, `e`, `f`, and `g` respectively.
3. Verify that the illuminated segments match the expected decimal digit (0–9) for each binary combination.

## External hardware

7-segment LED display (using the standard Tiny Tapeout demo board 7-segment display or an external common-cathode 7-segment display connected to `uo_out[6:0]`).
