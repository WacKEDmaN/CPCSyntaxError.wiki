# Machines and ROMs

The **Machine** menu and the **Machine** window choose the computer and its chips. A change of model, RAM or CRTC starts the machine again.

## Model

**Machine → Model**:

| Model | Command-line id |
|---|---|
| CPC 464 | `cpc464` |
| CPC 664 | `cpc664` |
| CPC 6128 | `cpc6128` |
| 464 Plus | `cpc464plus` |
| 6128 Plus | `cpc6128plus` |
| GX4000 | `gx4000` |

The Plus and the GX4000 start from their system cartridge, or from the Plus ROM files when they are in the ROM folder (refer to [Installation and first start](Installation-and-First-Start)).

## RAM

**Machine → RAM**: 64 KB (as sold for the 464 and 664), 128 KB, then 256, 320, 512, 576 KB, and in 512 KB steps up to 4160 KB (64 KB + 4 MB).

- On a GX4000, the choice is 64 KB (as sold) or 128 KB (the RAM mod). With 128 KB, 128K software runs as on a 6128 Plus.
- On a Plus, the RAM above 128 KB can be:
  - **Expansion: a classic board**: a board on the expansion port, as sold for the CPC. It does not know about the ASIC: with its RAM paged in at &4000 and the ASIC page in, a write goes to both.
  - **Expansion: an internal upgrade**: RAM added inside the Plus. It behaves as the Plus's own RAM (a write under the ASIC page goes to the ASIC only).

## Video chips

### CRTC

**Machine → Video chips → CRTC**:

| Type | Chip |
|---|---|
| 0 | HD6845S / UM6845 |
| 1 | UM6845R (1-A) |
| 2 | MC6845 |
| 3 | ASIC (Plus) |
| 4 | Pre-ASIC (the cost-down CPC) |
| 5 | UM6845R (1-B, RFD#10) |

Each type has its own rules, from the *Amstrad CPC CRTC Compendium* by Longshot, checked with the SHAKER test suite and photographs of real machines. Demos that use CRTC tricks show the same picture as on a real machine with that chip.

### Gate Array

**Machine → Video chips → Gate Array** (a classic CPC only):

| Part | Machines |
|---|---|
| 40010 | Most 6128s, later 464s and 664s. The reference part. |
| 40007 | Early 464s, some 6128s. Its decoder is 1/16 µs ahead at a mode change. |
| 40008 | Mostly 664s. The same timing as the 40007. |

On a Plus or with CRTC type 3 or 4, the ASIC (40489 or 40226) is the Gate Array: there is no separate part to choose.

## Z80

**Machine → Z80**:

- **NMOS Z80A**: the part that every CPC, Plus and GX4000 had. Use this.
- **CMOS Z84C00**: a replacement part. `OUT (C),0` writes &FF on it, not 0. Most music players use that instruction, so on this part their music goes wrong and the tape motor relay clicks, as on a real CPC with a CMOS Z80.

## ROMs

The **ROMs** window (also **Machine → ROMs**) shows the firmware of the machine and the expansion ROM slots.

- **Lower ROM (OS)**, **ROM 0 (BASIC)** and **ROM 7 (disc DOS)**: **Replace** takes another ROM file, **Default** goes back to the ROM of the model. ROM 7 can be AMSDOS, or ParaDOS, ROMDOS and others for more disc formats.
- **Expansion ROM slots 1 to 15** (and more): **Fit** puts a ROM file in the slot, **Clr** empties it.
- A ROM file can be 16 KB, or a file with a 128-byte AMSDOS header (the header is removed).
- The ROMs that you choose are saved in `cpcse.ini` and come back at the next start. If a file is gone, the status line says which.
- On a Plus, an expansion ROM in a slot below 128 answers in place of the cartridge's page for that number (ROMDIS), as a ROM board on the expansion port does.

Some expansions bring their own ROMs (for example the M4 Board, or the SYMBiFACE III SD card ROM banks). Refer to [Expansions](Expansions).

## Reset, pause and speed

- **Machine → Reset** (Ctrl+R) and the **Reset machine** button in the Machine window: power off and on.
- **Machine → Pause** (Ctrl+P).
- **Machine → Speed**: 25%, 50%, 100%, 200%, 400%. **Unlimited speed** runs as fast as your computer can.

## Movies

**Machine → Movie** records and plays input movies. Refer to [Snapshots, save slots and the timeline](Snapshots-Save-Slots-and-Timeline).
