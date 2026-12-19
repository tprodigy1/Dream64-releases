# Dream64

A PAL Commodore 64 emulator for Windows. Started in 2008 and resurrected in 2026 to be cycle exact, so games and demos run as they do on the real machine.

**[Download the latest version](../../releases/latest)**

## Highlights

- **Accurate**: exact CPU, VIC, CIA and 1541 timing, checked with the C64 test program suites
- **Real 1541 drive** emulation, with smart fast loading
- **Drag & drop** a `.d64`, `.g64`, `.crt`, `.prg`, `.t64` or `.zip` to start it (with its `.reu` if any)
- **Save states**: save and load the whole C64 at any moment, with quick save / quick load
- **Screenshots**: PNG files in the `screenshots` folder
- **Clean SID sound**: 6581 and 8580 models
- **Gamepads** (XInput and DirectInput), buttons mappable to any C64 key; the numeric keypad is a joystick too (2, 4, 6, 8 to move, 0 to fire)
- **Virtual keyboard** overlay (Alt+K or the gamepad's BACK button)
- **Settings window**: every setting, for the current session, for all games or for the current game only
- **Configuration per game**: an optional `.ini` per game (joystick port, gamepad buttons, SID and CIA models, fast load...) overrides the global `config.ini`
- **Launcher friendly**: every setting is also a command line option (`Dream64 --help`), easy to use from front-ends such as HyperSpin
- **Cartridges** (`.crt`: normal 8K / 16K / Ultimax, Magic Desk, EasyFlash) and **REU** (128 KB to 16 MB)
- **Picture filters**: pixel, smooth, PAL monitor, MMPX, xBR

## Install

1. Download the zip from the [releases](../../releases) (`x64` for 64-bit Windows, `x86` for 32-bit), unzip it anywhere and run `Dream64.exe`. The C64 and 1541 ROMs are included.
2. To change the settings, open **Emulator > Settings**: choose *Running configuration* (this session only), *Global* (saved to `config.ini`) or *This game* (saved to `gameconfig/<file name>.ini`). Updating later never overwrites your `config.ini`.
3. The files can also be edited by hand: `config.ini.template` and `gameconfig/template.ini` list every option. A game configuration is named after the game file (e.g. `gameconfig/Turrican.ini` for `Turrican.d64`).

Requires Windows, 64-bit (x64 package) or 32-bit (x86 package). Direct3D 11 by default; Direct3D 12 and Direct3D 9 can be chosen, and without a usable graphics card Dream64 falls back to software rendering.

## Keys

| Key | Action |
|---|---|
| Alt+Enter | Full screen |
| Alt+K | Virtual keyboard |
| Alt+P | Pause / resume |
| Alt+S / Alt+L | Quick save / quick load state |
| Alt+C | Screenshot |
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
