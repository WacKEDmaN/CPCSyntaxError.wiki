# Recording

**File → Record** records video and sound, or the sound only. Every frame is recorded, also at unlimited speed.

## Start and stop

- **Video and sound (.mp4)...**, **Video and sound (.avi)...** or **Animated GIF (.gif)...**: the file name is asked first. The menu shows the one for the chosen video format.
- **Sound only (.wav)...**: the sound only.
- **Stop recording**: ends the recording. The program goes on at once; an MP4 is finished in the background.

## Video format

| Format | What it is |
|---|---|
| H.264 MP4 (small; every player) | x264 through [ffmpeg](https://ffmpeg.org). A minute of CPC is some 10 to 30 MB. Needs ffmpeg on your PC (on the PATH, or `ffmpeg=<path>` in `cpcse.ini`). |
| MJPEG (plays in most players) | An AVI where every frame is a JPEG. Windows' own player plays it. About 9 MB a second. No other program is needed. |
| Animated GIF (no sound) | A GIF that repeats. A frame with up to 256 colours is exact (every picture of a classic CPC); one with more colours gets the nearest 256. No other program is needed. |

## Picture

| Choice | What is recorded |
|---|---|
| As shown | As the screen shows it: the GFX9000's picture when it is on the monitor, the two side by side when the GFX9000 has its own picture |
| CPC | The CPC's own picture only |
| GFX9000 | The GFX9000's picture only (its Video9000 mix when it has one), at 4:3 in the CPC's frame |
| Both, side by side | The CPC's picture and the GFX9000's next to it: a frame twice as wide |
| Screen, with its effects | The Screen window's picture as it is drawn, with the CRT effect or the Advanced CRT Filter, at the size it has when the recording starts |

## Screenshots

**File → Save screenshot...** saves the picture as a BMP file.

## From the command line

`--record <file.avi|file.mp4|file.gif|file.wav>` records the whole run in the headless mode, with `--record-format mjpeg|h264|gif` and `--record-source shown|cpc|gfx|both`. `--wav <file>` records the sound of the run. `--gif <file>` captures an animated GIF at the end of the run (`--gif-frames <n>`, `--gif-step <n>`). Refer to [Command line](Command-Line).

## Input movies

To record the inputs (not the picture), so that a run can be played again exactly, use **Machine → Movie**. Refer to [Snapshots, save slots and the timeline](Snapshots-Save-Slots-and-Timeline#input-movies).
