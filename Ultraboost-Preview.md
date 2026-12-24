# Ultraboost preview

**New in 0.20.0.** The Ultraboost is an expansion card for the CPC, built on an RP2350B. It is not
built yet. CPCSyntaxError runs the card's own firmware code, so you can write programs for the card
now. Only the card's bus engine and its two cores are replaced by code for the PC.

## What the card has

| What | Where |
|---|---|
| Upper ROMs (built in, or loaded by the CPC) | any ROM number 0-255, selected with `OUT &DFxx` |
| A maths and 3D coprocessor | `&FF40-&FF4F` |
| A ROM manager (load and edit ROMs) | `&FF50-&FF57` |
| Its own V9990 (GFX9000 compatible), with an HDMI output | `&FF60-&FF6F` |
| A test register (reads back the last byte written) | `&FF5E` |
| The card's ID (reads `&55`) | `&FF5F` |
| Its own OPL4, with the sound on HDMI | `&FFC4-&FFC7`, `&FF7E`, `&FF7F` |

The card's own ROM (ROM 5) adds RSX commands: `|GFX`, `|GCLS`, `|GTRI`, `|GDISC`, `|CSIN`,
`|CANVAS`, `|SCREEN` and many more. `|COPRO` and `|UB` list them on the screen.

## Fit the card

- **Settings → Expansions** (or the expansion menu): **Ultraboost (RP2350B, preview)**.
- Command line: `--ultraboost` (and `--ultraboost-roms <folder>` for other ROM files).
- The card's ROMs show after the next reset. Its ROM files are `NN_name.rom` in
  `roms/ultraboost` (NN is the ROM number).
- The card is not for the GX4000 (it has no expansion port).

## The GFX9000 is a separate device

The card has its own V9990. A GFX9000 is a different card with its own V9990. Both use
`&FF60-&FF6F`, as the real boards do, so fit one or the other. The program warns you if both are
fitted. The same is true for the OPL4 card: the Ultraboost has its own OPL4 at the same ports.

## The card on the CPC's bus

The card can stop the Z80 for a moment (1 ms at most each time) and move memory itself. The sound,
the picture and the interrupts of the CPC go on.

- `|BPUT,block,address,n` copies the card's memory into the CPC. `|BGET` copies the CPC's RAM into the card.
- `|BFILL,address,n,byte` fills the CPC's memory.
- `|BUS` says if the card can take the bus.

## The HDMI output

- At power-on and after each reset, the HDMI output shows the card's start-up screen (its logo and
  mascot). The first V9990 write or coprocessor command from the CPC ends it: from then on the
  output shows the card's V9990, as a real V9990 does (black until a program turns its display on).
- `|SCREEN,1` shows the CPC's own screen on the HDMI output (the card rebuilds it from what it sees
  on the bus). `|SCREEN,0` shows the V9990 again.
- With no GFX9000 fitted, the HDMI output is the **video monitor**, with all the settings of the
  GFX9000 monitor:
  - **Video → Ultraboost HDMI monitor**: beside the CPC's screen, in its own screen window (which
    can go onto another display, full screen with F11), or on the one monitor (switched: the HDMI
    picture while it shows the card's V9990 with its display on).
  - The screen look (CRT effect, Advanced CRT Filter, scaling): in the Video menu, under
    "Ultraboost HDMI".
  - Recording: as for the GFX9000 (refer to [Recording](Recording)).
- The **Ultraboost HDMI** window (Window menu) shows the HDMI picture, with the same choices.
- The colours are those of a V9990.

## The HDMI sound

The HDMI output has sound. The emulator plays it with the CPC's sound, and **Audio → Ultraboost HDMI** sets its level.

- **An OPL4** (YMF278B) at `&FFC4-&FFC7`, `&FF7E` and `&FF7F`: 18 FM channels and 24 sample channels. SymbOS and SymAmp look for an OPL4 at these ports. The General MIDI instruments need your own copy of `yrw801.rom` in the `roms` folder.
- **Songs** (MOD and VGM files): insert `examples/ultraboost/music.dsk` and type `RUN"MUSIC"`. Space goes back to the list, N plays the next song, and Esc stops. The card plays the song by itself. For discs of your own songs, refer to `make_disk.py` in `examples/ultraboost`.
- **The scope**: `|GFX:|SCOPE,3` draws the sound on the HDMI screen. 1 is the waves, 2 is the spectrum, 3 is both, and 0 is off.
- **PlayCity**: with no PlayCity fitted, the card plays the sound that a program sends to a PlayCity. With a PlayCity fitted, you hear the PlayCity.
- The CPC's own sound chip is not in this sound, because the emulator plays it already.
- `|CFG,6,0` turns the HDMI sound off, and `|CFG,7,0` turns the start-up jingle off.

## Timing

Each coprocessor command takes the time that it takes on the RP2350. The times were measured on
the card with its own bench. A command starts when the card would start it, so the command queue
fills (the STATUS bits QFULL and HIGH) as on the card. `CPCSE_ULTRABOOST_FAST=1` in the
environment gives an instant card.

## The test and demo discs

`examples/ultraboost/ultraboost.dsk` and `examples/ultraboost/speedway.dsk` are in each package.
`speedway.dsk` has SPEEDWAY (`RUN"SPEEDWAY"`), a race on three tracks. On `ultraboost.dsk`: `RUN"DISC"` gives a menu of the tests,
demos and games (BASIC and machine code). `music.dsk` has the song player, with one original tune. The machine code sources, `ub.inc` (the card's ports and
commands for your own programs) and the source of the card's ROM are in `examples/ultraboost`.

## More

The card's full design document (its hardware, firmware, every command, the measured timings) is
`docs/ultraboost/README.md` in each package.
