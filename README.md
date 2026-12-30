# Echo Studio OCTAVE fastboot trial

> [!CAUTION]
> **IN TESTING — one OCTAVE test unit completed the v0.1.1 install and answered Kaeru fastboot with `unlock_status: true`.** Normal OS boot and compatibility with other units remain unverified. Run the probe and review all matches before installing.

This project packages an experimental locked-fastboot entrypoint and a prebuilt 2021 preloader / Koboreru / Kaeru fastboot-first chain for one Echo Studio (OCTAVE) test unit. The installer checks shared boot images against the supplied backup, saves the live unit’s BOOT1 identity and every region it may change, tests a reversible cache write, then writes and reads back the boot-chain regions with BOOT0 last. It does not write BOOT1/IDME or RPMB.

**Only the installer ZIP is published here. No full eMMC dump or device backup is included.** Download it from [Releases](https://github.com/davidwatters/echo-studio-octave-fastboot-trial/releases). Its own README has the exact target hashes, write order, and recovery notes.

## Test sequence

On Linux with Python 3.10+, PyUSB, libusb access, and a fresh Action-button stock-fastboot boot:

```bash
python3 diagnose-octave-fastboot.py
```

If USB OUT or IN times out, power-cycle before another test. A timeout alone cannot identify eMMC damage. When the command path responds, use a fresh boot for each step:

```bash
python3 octave_install.py probe --out ./probe-backup-001
# power-cycle into fresh Action-button fastboot
python3 octave_install.py install --out ./install-backup-001
# power-cycle, then check the result
python3 octave_install.py verify
```

**Install writes eMMC.** A failure after partial boot-chain writes may require chip-off recovery. Keep the unit's original full backup and the installer-created backup directory. Flash readback alone is not proof of an unlocked bootloader; `verify` must report Kaeru and `unlock_status: true` from the live device.

## Run logs

Every `probe`, `install`, and `verify` run saves a separate UTC timestamped log in `./octave-logs/`. The log records the full console output, checks, writes, errors, and final `RUN_END status=PASS` or `RUN_END status=FAIL`. The terminal shows green checks and red crosses when it supports color. Use `--log-dir ./my-logs` after the subcommand to choose another directory.



## Current status

- Installer archive, included image hashes, slot-B patch, and write/readback flow passed offline checks against the test-unit dump.
- The test unit's backed-up active `lk_a` exactly matches the stock 2023 OCTAVE LK image.
- One test unit completed a live v0.1.1 install: all target writes passed readback, and `verify` reported Kaeru v2.0.0, `unlock_status: true`, and the 2021 preloader.
- BOOT1 was backed up and remained unchanged. This result verifies unlocked fastboot on that unit; normal OS boot has not been tested.

## Credits

- **[bboe](https://github.com/bboe)** — the locked-fastboot MEMS entrypoint.
- **Saint** — the partition reader used to inspect and back up the target.
- **[David Watters](https://github.com/davidwatters)** — final OCTAVE assembly, installer integration, and successful device result.
- **[amonet-koboreru](https://github.com/R0rt1z2/amonet-koboreru)** — the original preloader exploit by Roger Ortiz and Ben Grisdale (MIT).
- **[kaeru](https://github.com/R0rt1z2/kaeru)** — the original LK payload by KAERU Labs, S.L.: Roger Ortiz, Mateo De la Hoz, and Shomy (AGPL-3.0-or-later).

