# pfu-mars-firmware

Reconstructed sources of the "PFU Mars" document scanner, Fujitsu *fi 6750, 6770a, 6770*, SDC 0P00, MDC 0N00 (Aug 8th 2014).

| Folder | Controller | MCU | Compiler |
|---|---|---|---|
| `sdc/` | scanner controller: host interface (SCSI, USB), image path, calibration, operator panel | Renesas SH7144 (SH-2) | Hitachi SuperH C compiler 5.1 |
| `mdc/` | mechanics controller: motors, sensors, paper feed, imprinter | Renesas H8S/2312 | Hitachi H8S, H8/300 C compiler 4.0 |

## Building

There is no build system here. The sources need the original Renesas toolchains:

- SDC `shc -cpu=sh2 -optimize=0 -include=include` (the two C files of `lib/` with `-optimize=1`),
  `asmsh -cpu=sh2`, the linker with `link/boot.sub` and `link/app.sub`, the librarian with
  `link/rtlib.sub`. Every file names its sections itself.
- MDC `ch38 -cpu=2000a:24 -optimize=0 -speed`, `asm38`, the linker with `link/boot.sub` and
  `link/app.sub`; the section options of single files are in the comments of those two files.

The firmware binary is created by linking the two programs and combining them into one S-record image.

## Addresses

The sources follow the link. Section starts, ends and cross references are symbols. What stays
a number: the hardware's addresses (on-chip registers, external devices, flash sectors), the
addresses one program knows of the other (they are linked apart; marked in the sources and in
the `DEFINE` lines), and in the SDC a few second names inside another file's object
(`DEFINE` lines in `sdc/link/`).

## Flatbed noise mitigation
The flatbed CCD has a design flaw: It creates 1-pixel line patterns, especially noticeable in 600 dpi scans as moire artifacts and tiny lines. The culprit is a spread spectrum [crystal oscillator](https://www.mouser.com/datasheet/2/137/SG-9001CA_en-1670351.pdf). Spread spectrum creates noise that reaches the analog circuitry. Luckily, spread spectrum can be disabled with the following procedure. Open the flatbed cover and remove the carriage and its shielding on the underside. Locate the oscillator and desolder resistor R30. Place the same resistor on the empty R29 pads and solder it. Now, spread spectrum is disabled and the analog frontend should work cleanly without line artifacts.
![CCD PCB modification](spread-spectrum-ccd.avif)

## Stray light mitigation
The flatbed lens assembly has a design flaw: Scans of dark originals show a lighter band in the middle. It's caused by lamp light that reaches the CCD sensor via a stray path, through the gap above the lens barrel at the upper edge of the CCD board's bracket. Cover the gap with black tape, leaving the lens and the screw holes clear, so that light reaches the sensor only through the lens.

![The CCD board's bracket in the flatbed carriage, board removed: lamp light shines through the gap above the lens barrel](stray-light-cause.avif)

![A dark sheet scanned before the fix, levels stretched: the lighter band across the middle](stray-light-effect.avif)
