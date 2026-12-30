# Issue 149: .bmpload breaks ULA transparency

`.bmpload` sets ULA palette entry $18 (bright black paper) to $E3 so that Layer 2 shows through. $E3 is only the default
transparent colour. After `PALETTE OVER 0` the transparent colour is 0, and $E3 is shown as magenta.

`.bmpload2` is the same command, except that it reads the current transparent colour from NextReg $14 and uses that, both at
the normal end and after a file error. It has its own name so that programs using `.bmpload` are not affected.

## Without a new command
The installed `.bmpload` also works for the program in the issue with one of these changes:

- Keep the default transparent colour, and make bright black paper transparent instead. In line 40, replace `PALETTE OVER 0` with
  `LAYER PALETTE 0,24,455`.
- Or keep `PALETTE OVER 0`, and set bright black paper back to black after loading (Layer 0 selected): `LAYER PALETTE 0,24,0`.

24 is $18. 455 is $E3 written as a 9-bit colour.

## Files
- `BMPLOAD2`: the built command, 1557 bytes. Goes in `/dot`.
- `bmpload2.asm`: its source. Build with `sjasmplus bmpload2.asm` (1.24.1 used here).
- `bmpload2.patch`: adds `src/asm/BMPLOAD2/bmpload2.asm` to the tbblue tree (`git apply`) and shows what differs from `bmpload.asm`.
- `test/`: a test program (`test149.bas`, listing in `test149.txt`), picture and expected screens.

## Tested
- **On hardware:** an N-GO board, core 3.02.00, NextZXOS 2.10. The test program below was run once: `.bmpload` gave magenta,
  `.bmpload2` gave the picture. That is the `PALETTE OVER 0` case only.
- **In the ZEsarUX emulator**, NextZXOS 2.10a: all the cases in this table, and the two workarounds above.

| Case | `.bmpload` | `.bmpload2` |
|---|---|---|
| `PALETTE OVER 0` | magenta | picture |
| `PALETTE OVER 28` | magenta | picture |
| default transparent colour | picture | same picture |
| missing file after `PALETTE OVER 0` | magenta | no magenta |
| `PALETTE OVER 0`, load, then `PALETTE OVER 227` | picture | **picture hidden** |

The original source builds to exactly the shipped `BMPLOAD`.

Known: run without a file name, `.bmpload2` prints the original help text, which says `.bmpload`.

## Run the test
Copy `BMPLOAD2` to `/dot`, and `test149.bas` and `test149.bmp` to the root of the card. Start `test149.bas` from
the Browser. The screen is plain white at first. The first key runs the installed `.bmpload`, the second runs `.bmpload2`.

![left: .bmpload, right: .bmpload2](test/expected.png)
