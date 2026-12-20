# Keyboard, joysticks and mice

All these settings are in the **Input** menu and in **Window → Settings → Input settings**.

## The keyboard

### The CPC's keyboard language

Choose **UK**, **French** or **Spanish**. This is the CPC's own keyboard (its legends and the characters it types), not your PC's.

### The layout

- **CPC layout**: each PC key presses the CPC key in the same place. Use this for games. The CPC keys with no PC key in the same place are in [Keyboard shortcuts](Keyboard-Shortcuts).
- **PC layout**: each PC key types its character on the CPC. For example Shift+2 on a UK PC types `"` and the program presses the CPC keys that give `"`. Use this to type BASIC and text.

### Arrow keys as joystick

With **Arrow keys as joystick** on, the cursor keys are the joystick, and Ctrl and Alt are its fire buttons. Switch it off to use the cursor keys, CONTROL and COPY as the CPC's own keys.

You can choose other keys. **Input → Joysticks and buttons...** opens the settings, and the table is under **Arrow keys as joystick** (the name is **Keys as joystick** when you use your own keys):

- **Set**, then press a key: that key replaces the keys of the line. **Add** gives the line one more key. **Clear** removes its keys. **Defaults** puts back the arrow keys, Ctrl and Alt. Esc stops the wait for a key.
- A key is on one line only. A key that you take off the joystick is a normal CPC key again.
- The function keys, Esc and the keys that are shortcuts of the program cannot be joystick keys.
- If Ctrl is a fire button, Ctrl with a letter can still be a shortcut (Ctrl+R resets the machine). Do not use such a letter for a direction.
- The keys are for CPC joystick 1. An [input movie](Snapshots-Save-Slots-and-Timeline#input-movies) needs the same keys when you play it.

## The on-screen CPC keyboard

**Input → On-screen CPC keyboard** (or **Window → CPC keyboard**) shows the keyboard of the 464, 664, 6128 or Plus, drawn from photographs of the real machines, with UK, French or Spanish legends.

- A key lights while the CPC sees it pressed (from your PC keyboard, a script or the window).
- **Click** a key to press it.
- **Right-click** a key to hold it down (for example SHIFT or CONTROL). Right-click it again to release it.

## Joysticks and joypads

**Input → Joysticks and buttons...** opens the joystick settings.

- For each CPC joystick, choose the controller: the keyboard joystick, or a joypad or joystick connected to your PC. Controllers can be connected and removed while the program runs.
- **Redefine** each direction and button: select the CPC input, select **Set**, then press the button or move the stick. **Add** gives one CPC input a second PC button. **Clear** removes the assignment. **Defaults** puts back the default map.
- Each controller keeps its own map (by its device id), so a pad that you connect again gets its map back.
- On a Plus or a GX4000, a joystick can be **Digital** or **Analogue (Plus)**: analogue uses the Plus analogue port. **Centre all** sets the analogue centre again.

## Mouse interfaces

**Input → Mouse interface**:

| Choice | What it is |
|---|---|
| None | No mouse interface |
| AMX mouse | On the joystick port (the AMX Mouse and its software) |
| Kempston mouse | The Kempston mouse interface |
| MultiPlay, port A or B | TotO's MultiPlay, its mouse on port A or B |

- Click the picture to give the PC mouse to the CPC mouse. **F12** or the middle mouse button gives it back.
- The mouse interfaces are off while a Symbiface II or III is fitted, because the Symbiface has its own PS/2 mouse (refer to [SYMBiFACE II and III](SYMBiFACE-II-and-III)).

## Lightguns and light pen

**Input → Lightgun and light pen**: **Trojan Light Phazer**, **Gunstick**, **West Phaser** or **Light pen**.

Choose the gun that the game needs. A game does not see a different gun, or it thinks that the trigger is a joystick's fire button.

| Choice | How it works | Examples |
|---|---|---|
| Trojan Light Phazer | The CRTC's light pen input gives the position | Operation Wolf |
| Gunstick | The joystick port shows if the picture is bright at the aim | |
| West Phaser | The joystick port shows when the beam passes the aim | Crazy Shot |
| Light pen | The CRTC's light pen input (R16 and R17), as the dk'tronics pen. The joystick port stays free | Programs that read R16 and R17 |

- Aim with the PC mouse over the picture. The left button is the trigger. For the light pen, hold the left button to put the pen on the screen.
- The gun sees the light of the picture under the mouse, as a real gun sees the beam, so games that test for the light work.
