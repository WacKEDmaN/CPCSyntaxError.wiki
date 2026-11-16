# Cheats, graphics finder and printer

## Cheats

**Tools → Cheats (POKE finder)** finds where a game keeps a value (lives, ammunition, time, energy) and holds it there.

### The wizard

The **Wizard** tab asks only for what you see on the screen.

**A number on the screen:**

1. Type the number that the game shows now.
2. Play until the number changes. Type the new number, then **Search again**.
3. Do step 2 again until one or two places stay. **Show me these** lists them.
4. Select the value that you want, and choose **Hold it there**. The emulator keeps the value there.
5. Play, and tell the emulator: **Yes, it works!**, **No**, or **It went strange**. If it does not work, **No, try the next** tries each place one at a time.
6. **Keep this cheat** adds it to the game's list.

**A bar or a meter** (no number): after each change, tell the emulator **It went down**, **It went up** or **It stayed the same**.

**Type in a POKE**: a POKE from a magazine, then **Add it**.

**Undo the last step** and **Start again** are in each step.

- The search finds all the usual formats at the same time: the value, the value minus one, and BCD. It searches all the RAM, the 128K banks too.

### The Search tab

The same search by hand, for 8-bit and 16-bit values:

- **New search**, then one of: **Is this value**, **Changed**, **Unchanged**, **Went up**, **Went down**, **Changed by this**.
- **Undo** goes back one search.
- **Hold the selected one at this** keeps a result at a value.

### The cheat list

- Each cheat can be on or off. **Delete** removes one.
- The cheats of a game go into a file next to the game: `<game>.pok`. They load with the game, switched off. **Load...**, **Save**, **Save as...** use other files.

## The graphics finder

**Tools → Graphics finder** shows memory as CPC graphics, to find sprites, fonts and screens.

| Setting | Choices |
|---|---|
| Source | CPU memory (as the Z80 sees it), RAM (every bank), Plus sprite RAM (ASIC) |
| Format | Mode 0 (2 pixels a byte, 16 inks), Mode 1 (4 pixels a byte, 4 inks), Mode 2 (8 pixels a byte, 2 inks), Nibbles (2 pixels a byte, high first), Plus sprite (1 pixel a byte, low nibble) |
| Inks | The machine's inks, Plus sprite inks, Greys |
| Address | The first byte. **-1**, **+1**, **-line**, **+line** move it. **Screen** goes to the screen memory. |
| Width (bytes), Height (lines) | The size of one tile. Change them until the graphics line up. |
| Zoom | The size on the screen |
| CPC screen layout | The CPC screen's layout (8 blocks of &800) instead of a tile stored line after line |
| CPC pixel shape | Wide mode 0 pixels and tall mode 2 pixels, as on the monitor |
| Grid | Lines between the tiles |
| Pixel grid | Lines between the CPC pixels, when the zoom makes each pixel 4 screen pixels or more |

Click a tile to select it. Then:

- **Save PNG...** saves it as a picture.
- **Copy as DB** copies it as `db` lines for an assembler.
- **Show in memory** shows its bytes in the Memory window.
- **Copy tile** keeps its bytes; **Paste tile** puts them into the tile selected next (as much as fits).
- **Import PNG...** puts a picture into the tile. Each pixel gets the pen whose ink is nearest; a clear pixel gets pen 0. One picture pixel is one CPC pixel, as **Save PNG...** writes them.

### Drawing

- The **Pens** strip shows the pens of the format, numbered, in the colours of the picture. Click one to draw with it.
- **Right-click a pen** to change its ink: one of the 27 CPC colours, or red, green and blue (0 to 15) on a Plus. It changes the ink as a program does (`OUT &7F00`), so the program can set it again.
- Switch **Draw** on, then choose the tool:
  - **Pen**: draw where the mouse goes.
  - **Line**, **Box**, **Filled box**: from where the button goes down to where it comes up. The shape shows while you drag.
  - **Fill**: the pixels of one pen joined to the one clicked (up, down, left and right), in its tile.
- A right-click on a pixel takes its pen.
- **Ctrl+Z** and **Ctrl+Y** (or **Undo** and **Redo**) undo and redo each stroke, shape, fill, paste and import. A boot or a reset ends the history.

## Printer

Choose the printer in **Expansions → Printer port** (refer to [Expansions](Expansions#the-printer-port)). **Show printer output** (or **Tools → Printer output**) opens the **Printer** window.

- **Text** tab: the printed text. **Save as text...**, **Clear**.
- **Dot-matrix** tab: the printed pages as pictures (with the Epson graphics codes). **Save page as BMP...**, **Save page as SVG...**, **Clear**.
