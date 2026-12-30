# Issue 149: .bmpload breaks ULA transparency

`.bmpload` sets ULA palette entry $18 (bright black paper) to $E3 so that Layer 2 shows through. $E3 is only the default
transparent colour. After `PALETTE OVER 0` the transparent colour is 0, and $E3 is shown as magenta.

The patch reads the current transparent colour from NextReg $14 and uses that, both at the normal end and after a file error.

## Files
- `bmpload.patch`: apply in the tbblue tree with `git apply`.
- `bmpload.asm`: the patched source. Build with `sjasmplus bmpload.asm` (1.24.1 used here).
- `BMPLOAD`: the built command, 1557 bytes. Goes in `/dot`.
- `test/`: a test program (`test149.bas`, listing in `test149.txt`), picture and expected screens.

## Tested
In the ZEsarUX emulator with NextZXOS 2.10a. **Not yet tested on a real Next.**

| Case | shipped | patched |
|---|---|---|
| `PALETTE OVER 0` | magenta | picture |
| `PALETTE OVER 28` | magenta | picture |
| default transparent colour | picture | same picture |
| missing file after `PALETTE OVER 0` | magenta | no magenta |

The unpatched source builds to exactly the shipped `BMPLOAD`.

## Run the test
Copy the patched command to `/dot/BMPLOAD2`, and `test149.bas` and `test149.bmp` to the root of the card. Start `test149.bas` from
the Browser. The first key runs the installed `.bmpload`, the second runs `.bmpload2`.

![left: shipped, right: patched](test/expected.png)
