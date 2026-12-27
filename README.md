# VirtualT 2000

**A 2026 fork of [VirtualT](https://sourceforge.net/projects/virtualt/), Ken Pettit's emulator
for the Tandy Model 100, 102 and 200, NEC PC-8201/8300, Olivetti M10 and Kyotronic KC-85.**

VirtualT is the best way to run Model T software without the hardware: an 8085 emulation that runs
the real ROMs, the LCD, the keyboard, the clock, RAM files, printer and serial port, plus an
IDE, a debugger and a remote-control socket. This fork keeps all of that and makes it build
and run well on a current Mac, talk raw binary to a host serial port, keep its RAM between
runs, and be driven completely from scripts. It is the emulator half of
[FujiM100](https://github.com/dillera/FujiM100), which connects a Model 100 to a
[FujiNet](https://fujinet.online/) ([fujinet-nio](https://github.com/fujinet-nio/fujinet-nio))
over RS-232.

## What's new in this fork (2026)

All of it is on the default branch, `fujim100-macos`, on top of upstream v1.8.

| Change | Why |
|--------|-----|
| **Builds on Apple Silicon** with Homebrew FLTK 1.4 (see Build) | upstream's Mac makefile path expects old Xcode tools |
| **Raw host serial** (`cfmakeraw` when the port opens) | binary protocols (SLIP / FujiBus) were mangled by the default line discipline |
| **FLTK only on the GUI thread** (`Fl::check()` / `Fl::wait()` kept off the socket and emulation threads) | AppKit on macOS aborts when the UI is touched from another thread, which killed any socket `key` or `reset` |
| **Shifted punctuation types correctly on macOS** | FLTK 1.4 reports Shift+' as `"` etc., so those keys typed nothing; `VT_KEYDEBUG=1` logs key events |
| **RAM persists**: autosave every 30 s (`VT_AUTOSAVE_SECS`, 0 = off) and a clean save on SIGTERM/SIGINT or `terminate` | files and programs survive a restart, a crash or a kill |
| **stdin console stops at EOF** | VirtualT can run in the background (`< /dev/null`) without flooding its log |
| **SIGPIPE ignored** | a socket client that disconnects mid-reply no longer kills the emulator |
| **`lcd_dump` socket command**: the 240x64 LCD as `#` and `.` read from the controllers' RAM | tests can check graphics, not only the text mirror |

`master` mirrors upstream SourceForge (`git.code.sf.net/p/virtualt/code`), so each change
here stays a small, reviewable diff against the original.

## Build

macOS (Apple Silicon, Homebrew):

```sh
brew install fltk
make -j8 LIBFILES='-lstdc++ $(FLTKLIB) -L/opt/homebrew/lib -lm -lpthread' \
         LDFLAGS='-L/opt/homebrew/lib'
```

The override is needed because the makefile's Mac branch keys off `/Developer/Tools/Rez`,
and `fltk-config` can point at a stale libpng path. The result is `./virtualt` (and the
`vt_client` socket client). Linux and the other platforms build as upstream does
(`make`, see `doc/build.html`); the fork's changes are portable C/C++, but only macOS is
exercised daily.

## Run

```sh
./virtualt                 # the GUI
./virtualt -p 20000        # with the remote-control socket on TCP 20000
```

Run it from this folder (the ROMs are in `ROMs/`). Settings live in
`~/Library/Preferences/virtualt./virtualt.prefs` on macOS. The ones that matter for serial
work: `Path` (this folder, so no folder chooser pops up), `ComMode:3` (Other host port),
`ComOther:/path/to/device` (a tty or a PTY symlink), `ComIgnoreFlow:1`.

RAM is kept in `M100/RAM.bin` (per model). Stop it with `terminate` on the socket or SIGTERM
so the last changes are saved; a SIGKILL loses up to the last autosave.

## Remote control

With `-p PORT`, every feature is scriptable over a plain TCP text socket
(`nc localhost 20000`, `vt_client`, or a few lines of Python). One client at a time;
commands are lines of up to about 128 characters; `radix` (10 or 16) is sticky.

| Area | Commands |
|------|----------|
| Machine | `status`, `reset`, `cold_boot`, `model m100`, `speed 2.4 \| friendly \| max`, `terminate` |
| Files | `load FILE` (into the RAM file system; drops to MENU), `kill FILE` |
| Keyboard | `key "Text" enter`, `key f1`, `key esc`, `key ctrl+c` |
| Memory, I/O | `read_mem ADDR N`, `write_mem ADDR B B B...`, `string ADDR`, `in PORT`, `out PORT,V` |
| Screen | `lcd_mon on` (events as text is written), `screen_dump`, `lcd_dump` (pixels) |
| Debugger | `halt`, `run`, `step N`, `step_over N`, `regs`, `read_reg`, `write_reg A=xx`, `dis ADDR N`, `x` |
| Breakpoints | `set_break ADDR`, `set_break ADDR ram write` (watchpoint), `list_break`, `clear_break ADDR` |

A breakpoint or watchpoint that fires shows in `status` as `event, break, PC=...`. Example:
find what overwrites address 8E00:

```
radix 16
set_break 8E00 ram write
run
status            -> event, break, PC=BD99
regs
```

On the Model 100 the ROM mirrors the text screen at `FE00` (8 lines of 40), so
`read_mem FE00 320` is a text screenshot; graphics programs leave it blank, which is what
`lcd_dump` is for.

## Things worth knowing

- `RIM` returns bit 3 inverted compared with a real 8085 (VirtualT's interrupt mask bit 3
  means "disabled"). Code that re-enables interrupts only "if they were on" leaves them off
  here: always `EI` after a `DI` section.
- Keys (from the window and the socket) are applied inside the RST 7.5 interrupt. A
  program that runs with interrupts off never sees a key, and a socket `key` waits for it.
- `step_over` can land in the ROM's timer interrupt; breakpoints are steadier for following
  a program.
- A program that crashes into system RAM can leave a `RAM.bin` that hangs every later boot.
  Move `M100/RAM.bin` aside to start from a fresh machine.

## Used by FujiM100

[FujiM100](https://github.com/dillera/FujiM100) runs its whole Model 100 test bench through
this fork: VirtualT's serial port is a PTY to a POSIX fujinet-nio, and Python tests load the
FujiNet driver and kernel, type into BASIC, launch apps (5 Card Stud, an ISS tracker,
weather with icons) and check the LCD pixel for pixel over the socket.

## Credits and license

VirtualT is © Ken Pettit and contributors, under the BSD-style license in the source
headers. Upstream: <https://sourceforge.net/projects/virtualt/>. The changes in this fork
are offered under the same terms and are written to be easy to send upstream.
