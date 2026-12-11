# CPCSyntaxError user documentation

CPCSyntaxError is an emulator of the Amstrad CPC 464, 664 and 6128, the 464 Plus and 6128 Plus, and the GX4000. It has a debugger, an assembler, a C compiler front end, a BASIC editor and many expansions.

This wiki tells you how to use each part of the program. The pages follow the order of the menus.

> **New in 0.23.0:** the Albireo's USB mouse takes your PC's mouse (for SymbOS, put it in [Albireo 1](Expansions#albireo)), and recording to an [animated GIF](Recording#video-format).

> **New in 0.22.0:** the Ultraboost preview runs the card's new firmware and has new programs (DARK BASE, SPEEDWAY). Read [Ultraboost preview](Ultraboost-Preview).

> **New in 0.21.0: debugging for every expansion.** The **Devices** tab of the Expansion port window, every ROM and RAM bank in the Memory window, your own keys, and `&` as hex in the assembler. Read [Debugger](Debugger#the-devices-tab) and [Keyboard shortcuts](Keyboard-Shortcuts#change-the-keys). The logo has the **SHAKER seal of approval**.

> **New in 0.20.0: a preview of the Ultraboost card.** The Ultraboost is a CPC expansion card on an RP2350B that is not built yet. CPCSyntaxError runs the card's own firmware code, so you can write programs for it now. Read [Ultraboost preview](Ultraboost-Preview).

## Start here

- [Installation and first start](Installation-and-First-Start): download, ROMs, the first start, where the settings go.
- [The interface](The-Interface): the windows, the menus, docking, full screen.
- [Keyboard shortcuts](Keyboard-Shortcuts): all the keys.

## The machine

- [Machines and ROMs](Machines-and-ROMs): the models, RAM, CRTC, Gate Array, Z80, ROM slots, speed, reset.
- [Keyboard, joysticks and mice](Keyboard-Joysticks-and-Mice): the CPC keys, joypads, mouse interfaces, lightguns, the on-screen keyboard.
- [Video and monitor](Video-and-Monitor): monitor sets, the tube, holds, scaling, the CRT effect, the Advanced CRT Filter, the GFX9000 screen.
- [Audio](Audio): the sound sources, volumes, machine noises.

## Media

- [Discs and the DSK editor](Discs-and-the-DSK-Editor): drives, image formats, writes, the DSK editor.
- [Tapes](Tapes): the tape deck, fast loading, instant loading, turbo, recording.
- [Cartridges and CRO files](Cartridges-and-CRO-Files): CPR, CRO, CRO groups, the CRO editor.
- [Snapshots, save slots and the timeline](Snapshots-Save-Slots-and-Timeline): SNA files, quick save slots, going back in time, input movies.

## Expansions

- [Expansions](Expansions): an overview, and the smaller expansions.
- [M4 Board](M4-Board): the SD card folder, DSK images, WiFi.
- [SYMBiFACE II and III](SYMBiFACE-II-and-III): mouse, clock, IDE, the SF3 sound card, USB stick, SD card, WiFi, OLED.
- [GFX9000](GFX9000): the V9990 graphics card, its screen, the Video9000.

## Tools

- [Debugger](Debugger): CPU, breakpoints, watchpoints, back in time, chips, memory, logic analyser, expansion port, profiler.
- [Assembler](Assembler): RASM, syntax modes (WinAPE too), programs in tabs, run to cursor.
- [C programs](C-Programs): SDCC, CPCtelera, z88dk.
- [BASIC window](BASIC-Window): list, edit and put back BASIC programs.
- [Cheats, graphics finder and printer](Cheats-Graphics-Finder-and-Printer).
- [Recording](Recording): video, sound, screenshots.

## Automation

- [Command line](Command-Line): every option, the headless screenshot mode.
- [External debugging](External-Debugging): GDB server for DeZog, command API, `cpcse-ctl`, auto-reload, TRSE.
- [CSL scripts](CSL-Scripts): CPC Script Language and SSM screenshots.

## Help

- [Settings, files and folders](Settings-Files-and-Folders): `cpcse.ini`, the layout, the folders the program uses.
- [Troubleshooting and crash reports](Troubleshooting-and-Crash-Reports): known problems, what to do when it crashes.
