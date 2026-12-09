# Running mangoDOOM in a simulator

mangoDOOM runs unmodified on [breadfruit](https://github.com/foxboxxx/breadfruit)'s
MangoPi MQ Pro model (QEMU with the D1 patch series). The picture is in the
workbench's HDMI pane, and the keyboard drives a simulated Adafruit Joy
Bonnet: the stick is an ADS1015 at `0x48` and the buttons are GPIO switches.

## Quick start

With an up-to-date breadfruit master checked out at `~/projects/pipi` (it
needs `demo/mangodoom/` and MangoPi patch 0012) and its QEMU rebuilt
(`tools/build-qemu.sh --link`):

```sh
cd doomgeneric
make clean && make ARCH='-march=rv64gc -mabi=lp64' sim
```

or, with an ELF you already have:

```sh
~/projects/pipi/bf --board mangopi_mq_pro \
    --script ~/projects/pipi/demo/mangodoom/joybonnet.bread doomgeneric.elf
```

`BREADFRUIT=/path/to/breadfruit make ... sim` points at another checkout.

| Key | Joy Bonnet | In DOOM |
| --- | --- | --- |
| `w` `a` `s` `d` or arrows | stick | move / turn, menu up and down |
| Space or `z` | A | fire |
| `x` | X | use (doors, switches) |
| Enter | SELECT | Enter (menu select) |
| Tab | START | Esc (open the menu) |

Wait for the title, then press Enter for the menu. Each key holds its button
for 500 ms because a terminal reports no key-up, and holding a key repeats it.
If a menu press is missed during a screen wipe, press it again. Esc returns
to the workbench console, and `keys on` resumes.

## Building for the simulator

- **ISA.** The simulated C906 has no vector unit, so build with
  `ARCH='-march=rv64gc -mabi=lp64'`. The default `rv64gcv` flags plus
  `-ftree-vectorize` can emit RVV instructions.
- **Toolchain.** Use the CS107E `riscv64-unknown-elf` toolchain. Its newlib
  headers provide the `stdio.h`, `math.h` and so on that the DOOM sources
  include.
- **CS107E library.** `joybonnet.c` calls `i2c_new(addr, I2C_REG_16BIT)`,
  the two-argument form. Newer CS107E trees take only an address and set the
  register width with `i2c_config_device_settings`, so build against a
  CS107E checkout from before that change (for example commit `af530c4`,
  August 2025). The alternative is porting `joybonnet.c` to the new call.
- **Data.** `doom_wad.c`/`doom_wad.h` (the WAD as a C array) and
  `doom_theme.h` (the theme music) are not in this repository. Copy them
  into `doomgeneric/` from the CS107E course tree
  (`extras/tests/doom/doomgeneric/doomgeneric/`).

## What the simulator does not model

- The ILI9341 SPI LCD: only the HDMI path draws. Until the HDMI switch, the
  SPI log shows the LCD writes NACKed.
- Audio output: the theme music reaches the simulated I2S2 bridge, but no
  device plays it.
