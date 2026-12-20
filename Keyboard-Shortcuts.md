# Keyboard shortcuts

The keys go to the CPC. The exceptions: a shortcut's key, and all keys while a debugger, assembler or other tool window has the focus. **Help → Keyboard shortcuts** shows these lists in the program.

## Change the keys

**Help → Keyboard shortcuts → Change the keys**: a table of the built-in keys (Reset, Run or pause, the steps, rewind, zero the T / NOP count, the command palette, copy the screen) and every command of the command palette. Click **Set** and press the key, with Ctrl, Shift or Alt if you want them (Esc: no change). **Clear** takes the key away; **Default** gives back the first one. A key that a command has does not go to the CPC. The keys are saved in `cpcse.ini`.

## The machine

| Key | Action |
|---|---|
| Ctrl+Shift+P | The command palette |
| Ctrl+Shift+C | Copy the CPC's screen to the clipboard |
| F11 | Full screen, or back (or double-click the picture). While the GFX9000 screen window has the focus, its own full screen. |
| Ctrl+R | Reset |
| Ctrl+P | Pause or run |
| F10 | The STOP button of the Multiface II |
| F12, middle mouse button | Release the mouse (click the picture to give the mouse to the CPC's mouse) |

## Snapshots and time

| Key | Action |
|---|---|
| Ctrl+1 to Ctrl+9 | Load quick save slot 1 to 9 |
| Ctrl+Shift+1 to Ctrl+Shift+9 | Save quick save slot 1 to 9 |
| Ctrl+Left | One second back on the timeline (hold it to go on) |

## The debugger

| Key | Action |
|---|---|
| F5 | Run or pause, everywhere (in full screen and from a text box too). If a program needs the CPC's f5 key, give "Run or pause" another key. |
| F7 | Step into |
| F8 | Step over |
| Shift+F8 | Step out |
| Shift+F7 | One instruction back |
| Shift+F5 | Run back to the last breakpoint hit |

## The assembler window

| Key | Action |
|---|---|
| F9 | Assemble the program of the tab on show (or build it, for a `.c` program) |
| Ctrl+F9 | Assemble (or build) and run |
| Ctrl+F10 | Run to the cursor's line, past the breakpoints |
| F10, F11, Shift+F11 | Step a C line over, into, out (for a `.c` program) |
| Ctrl+Z, Ctrl+Y or Ctrl+Shift+Z | Undo, redo |
| Ctrl+F, Ctrl+H | Find, find and replace (also in the BASIC window) |
| F3, Shift+F3 | The next match, the match before |
| F12, Ctrl+click | Go to the definition of the name under the cursor |
| Ctrl+/ | A comment on or off for the selected lines |
| Tab, Shift+Tab | Move the selected lines in, out |

## The graphics finder

| Key | Action |
|---|---|
| Left button | Draw with the pen and the tool (Draw on), or select a tile |
| Right button | Take the pen of a pixel; on a pen, change its ink |
| Ctrl+Z, Ctrl+Y | Undo, redo a stroke, a shape, a fill, a paste or an import |
| Mouse wheel | A row of tiles (Shift: a byte; Ctrl: the zoom) |

## CPC keys with no PC key in the same place

In the CPC layout (refer to [Keyboard, joysticks and mice](Keyboard-Joysticks-and-Mice)):

| CPC key | PC key |
|---|---|
| CLR | Delete |
| DEL | Backspace |
| COPY | Left Alt |
| The CPC's `[` key | The key under Esc, left of 1 |
| The CPC's `\` key | `\`, and on a UK keyboard also the key left of Z |
| f0 to f9, f. and the small ENTER | The numeric keypad, or F1 to F10 |

With joystick emulation on, the cursor keys, Ctrl and Alt are the joystick. Switch it off (**Input → Arrow keys as joystick**) to use them as the CPC's cursor keys, CONTROL and COPY. You can also [choose other keys](Keyboard-Joysticks-and-Mice#arrow-keys-as-joystick).
