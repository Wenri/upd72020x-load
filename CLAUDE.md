# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`upd72020x-load` is a Linux userspace firmware loader for Renesas uPD720201/uPD720202 USB 3.0 host controllers. Some cards ship with no (or a blank) EEPROM, so the chip's RAM firmware must be uploaded by the OS before Linux can use the controller. The project is two cooperating pieces:

- **`upd72020x-load.c`** → the `upd72020x-load` binary: a low-level tool that drives the chip directly through its PCI configuration space.
- **`upd72020x-check-and-init`** → a Bash wrapper that finds affected controllers and runs the binary for each.

## Build & run

```sh
make                # build ./upd72020x-load (gcc, single translation unit, libc only)
make clean          # remove the binary
CC=clang make       # CC / CFLAGS / LDFLAGS are overridable
```

There is **no automated test suite** — validation is compiling (`make`) and running against real hardware; the binary prints `... PASSED` / `... FAILED` at runtime. Both the binary and the script need **root** (they read/write `/sys/bus/pci/...`).

Run the loader directly — PCI bus/dev/fct are parsed as **hex**:
```sh
./upd72020x-load -u -b 0x02 -d 0x00 -f 0x0 -i K2026.mem   # upload FW to chip RAM (volatile)
./upd72020x-load -r -b 0x02 -d 0x00 -f 0x0 -o dump.bin     # read EEPROM
./upd72020x-load -w -b 0x02 -d 0x00 -f 0x0 -i image.bin    # write EEPROM (discouraged — see Gotchas)
```
Or let the wrapper auto-detect and handle everything: `sudo ./upd72020x-check-and-init`.

The firmware image (`K2026.mem`, gitignored via `*.mem`) is **not** shipped — it must be extracted from the vendor's Windows updater (README documents the exact version and SHA256 hashes).

## Architecture

**All chip I/O is PCI config space.** The binary opens `/sys/bus/pci/devices/0000:BB:DD.F/config` and does everything with `lseek` + `read`/`write` via `pci_cfg_read{16,32}` / `pci_cfg_write{16,32}`. The chip's vendor-specific registers sit at config offsets `0x6C`–`0xFC` (firmware version, ROM info/config, the FW-download and ROM control/status registers, and the `DATA0`/`DATA1` transfer registers). `read_bit`/`write_bit`/`*_bitmask` layer single-bit access on top.

**One transfer engine, two consumers.** `do_upload()` is the core: it streams a file 4 bytes at a time into the alternating `DATA0`/`DATA1` registers, toggling the `SET_DATAx` bits and polling the control/status register. It is parameterized by `ctrl_reg`, so the *same* routine drives both firmware upload (`-u` → `write_firmware`, via `EXT_FW_DLOAD_CTRL_STATUS`) and EEPROM write (`-w` → `write_eeprom`, via `EXT_ROM_CTRL_STATUS`); `test_upload_result()` then polls the result bits. The first two dwords must be committed together before switching to alternating order — a datasheet requirement encoded as `do_upload`'s `i == 1` special case.

**EEPROM parameter table.** When an EEPROM is present, `lookup_rompar()` maps its JEDEC id (from `EXT_ROM_INFO_REG`) to a ROM-parameter value (`0x700`, `0x500`, …) written to `EXT_ROM_CONFIG_REG`. **Adding support for a new EEPROM chip = adding a `case` here** — that is what most recent history does (e.g. MX25L3233F, XT25F04B, "undocumented but working in 0x700 mode").

**Timing is sensitive.** Polling loops use `LOOPNB` / `POLL_US` / `DELAY_US` at the top of the file. The upload routine was rewritten to "strictly comply with datasheet" and delays tightened — be cautious changing these values or `usleep` placement.

**The wrapper** (`upd72020x-check-and-init`): scans `lspci` for `uPD720201|uPD720202`, decides which controllers actually failed to init by grepping `dmesg`, then per device — unbinds the `xhci_hcd` driver (bound xhci interferes with upload and causes `ERROR: SET_DATAx never go to zero`), PCI-`reset`s the device, uploads to RAM only (`-u`, never the EEPROM), `reset`s again, then `remove` + `rescan` so the kernel re-enumerates with working firmware. `UPD72020X_CMD` / `UPD72020X_FW` env vars override loader/firmware paths (defaults assume co-location with the script).

## Deployment

`systemd/` holds two units: `upd72020x-fwload.service` (oneshot at boot, firmware at `/lib/firmware/renesas/K2026.mem`) and `upd72020x-fwload-resume.service` (restarts it after `suspend.target`). The resume unit exists because uploaded firmware lives in **volatile chip RAM** and is lost whenever the card loses power.

## Gotchas

- **`-u` uploads are non-persistent** — chip RAM clears on power loss; re-upload is required after suspend/power-off (hence the resume service).
- **`main()` requires `argc >= 10`** — fewer arguments just prints usage and exits, so an action plus all of `-b/-d/-f` and a file are effectively mandatory.
- **`-w` (EEPROM write) is untested and discouraged** — it reuses `do_upload` but does **not** handle the EEPROM's VSCD/memory layout; don't extend or recommend it without addressing that.
- **Firmware-download lock**: once `FW_DLOAD_LOCK` is set only a power-on-reset clears it; `write_firmware` bails out early in that state.
- **`RESULT_ERROR` is malformed** (`#define RESULT_ERROR (0x0020))` — stray paren). It is currently unused; fix the definition before referencing it.

## Repository / fork

This is a fork: `origin` → `Wenri/upd72020x-load` (push target), `upstream` → `markusj/upd72020x-load` (pull updates from here). The upstream default branch is `master`; local work lives on `main`. The main divergence from upstream is in `upd72020x-check-and-init`: this fork detects failed controllers via kernel-log strings (`FW is not ready/loaded yet.` / `HW is in an error state.` / `firmware failed to download`) rather than upstream's `-110` errno string, and adds PCI-reset steps around the upload.
