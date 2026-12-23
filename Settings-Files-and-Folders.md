# Settings, files and folders

## Where the program keeps its files

The program keeps what it writes in its **home folder**:

| System | Home folder |
|---|---|
| Windows, Linux (tar.gz) | Beside the program |
| macOS | Inside `CPCSyntaxError.app` |
| Linux (Flatpak) | `~/.var/app/io.github.wackedman.CPCSyntaxError/data/cpcsyntaxerror` |
| Any | The folder that the `CPCSE_HOME` environment variable names |

Because of this, put the Windows and Linux program in a folder that you can write to.

## The files

| File or folder | What it holds |
|---|---|
| `m4cwd.txt` | The last folder of each M4 SD card. |
| `cpcse.ini` | All the settings: the machine, the ROMs, the expansions, video, audio, input, the open windows, the recent files, the assembler's programs. Saved when the program closes. |
| `cpcse_layout.ini` | The window layout (Dear ImGui's). **Window → Reset layout** puts back the default. |
| `roms/` | The firmware and the ROMs (refer to [Installation and first start](Installation-and-First-Start)) |
| `sounds/` | The drive and keyboard recordings (WAV files you can replace) |
| `states/<program>/` | The quick save slots: a `.sna` file and a picture for each slot |
| `machines/` | The machine profiles (`.cpcmachine` files, refer to [Machines and ROMs](Machines-and-ROMs#machine-profiles)) |
| `recordings/` | The default folder for video and sound recordings |
| `symide/` | The Symbiface IDE drive (default folder) |
| `SF3SD/` | The SYMBiFACE III SD card (default folder) |
| `albireo-sd/`, `albireo-usb/` | The Albireo's SD card and USB stick (default folders) |
| `cache/` | The C build's library cache and temporary files. You can delete it: the next build makes it again. |
| `ls3eeprom.bin` | The LambdaSpeak 3's EEPROM |
| `crash-<date>-<time>-<number>.txt` | A crash report (refer to [Troubleshooting and crash reports](Troubleshooting-and-Crash-Reports)) |

Beside your games:

| File | What it holds |
|---|---|
| `<game>.pok` | The cheats for that game |
| A disc or tape image | The program's writes, when **Media → Save disc and tape writes to their files** is on |

## Settings in cpcse.ini that have no menu

Most settings are in the menus. These are only in `cpcse.ini` (close the program before you edit the file):

| Key | What it is |
|---|---|
| `ffmpeg=<path>` | The ffmpeg program, for H.264 recording and the SYMBiFACE III's AAC, Ogg, FLAC and other formats. Empty: `ffmpeg` on the PATH. |

## Start again with the default settings

Close the program, then move `cpcse.ini` and `cpcse_layout.ini` to another folder (or delete them). The next start uses a CPC 6128 and the default settings.
