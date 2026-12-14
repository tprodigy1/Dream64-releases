# Dream64

A PAL Commodore 64 emulator for Windows. Started in 2008 and resurrected in 2026 to be cycle exact, so games and demos run as they do on the real machine.

**[Download the latest version](../../releases/latest)**

## Highlights

- **Accurate**: exact CPU, VIC, CIA and 1541 timing, checked with the C64 test program suites
- **Real 1541 drive** emulation, with smart fast loading
- **Drag & drop** a `.d64`, `.g64`, `.crt`, `.prg` or `.t64` to start it (with its `.reu` if any)
- **Clean SID sound**: 6581 and 8580 models
- **Gamepads** (XInput and DirectInput), buttons mappable to any C64 key; the numeric keypad is a joystick too (2, 4, 6, 8 to move, 0 to fire)
- **Virtual keyboard** overlay (Alt+K or the gamepad's BACK button)
- **Configuration per game**: an optional `.ini` per game (joystick port, gamepad buttons, machine model, fast load...) overrides the global `config.ini`
- **Launcher friendly**: every setting is also a command line option (`Dream64 --help`), easy to use from front-ends such as HyperSpin
- **Cartridges** (`.crt`: normal 8K / 16K / Ultimax, Magic Desk, EasyFlash) and **REU** (128 KB to 16 MB)
- **Picture filters**: pixel, smooth, PAL monitor, MMPX, xBR

## Install

1. Download the zip from the [releases](../../releases) (`x64` for 64-bit Windows, `x86` for 32-bit), unzip it anywhere and run `Dream64.exe`. The C64 and 1541 ROMs are included.
2. To change the settings, rename `config.ini.template` to `config.ini` and edit it. Updating later never overwrites your `config.ini`.
3. A game configuration is `gameconfig/<game file name without extension>.ini` (e.g. `gameconfig/Turrican.ini` for `Turrican.d64`); `gameconfig/template.ini` lists every option.

Requires Windows, 64-bit (x64 package) or 32-bit (x86 package). Direct3D 11 by default; Direct3D 12 and Direct3D 9 can be chosen, and without a usable graphics card Dream64 falls back to software rendering.

## Keys

| Key | Action |
|---|---|
| Alt+Enter | Full screen |
| Alt+K | Virtual keyboard |
| Alt+P | Pause / resume |
| Alt+W | Warp (maximum speed) |
| F11 | RUN/STOP |
| F12 | RESTORE |
| Ctrl | Commodore key (C=) |
| Tab | CTRL |

## Known limitations

- Windows only, PAL only (no NTSC yet)
- No real tape emulation (`.tap`)
- Few cartridge formats
- Very basic debugger
- The PAL, MMPX and xBR filters are experimental
- Not the fastest emulator: a recent CPU is recommended

## Version history

See `Readme.txt` in the zip.

## License

Freeware, all rights reserved: free to use and to redistribute as the unmodified archive (see `License.txt` in the zip). The source code is not public.

## Contact

tprodigy1@yahoo.com
