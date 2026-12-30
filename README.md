# Echo Studio OCTAVE fastboot trial

> [!CAUTION]
> **IN TESTING — no successful install or unlocked-fastboot result has been verified on the target test unit.** Its stock fastboot currently enumerates over USB, but commands time out before the entrypoint starts. Do not run the installer until a fresh-boot probe responds and the exact-match backup completes.

This project packages an experimental locked-fastboot entrypoint and a prebuilt 2021 preloader / Koboreru / Kaeru fastboot-first chain for one Echo Studio (OCTAVE) test unit. The installer checks the live unit against its supplied backup, saves the regions it may change, tests a reversible cache write, then writes and reads back the boot-chain regions with BOOT0 last. It does not write BOOT1/IDME or RPMB.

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

## Current status

- Installer archive, included image hashes, slot-B patch, and write/readback flow passed offline checks against the test-unit dump.
- The test unit's backed-up active `lk_a` exactly matches the stock 2023 OCTAVE LK image.
- The target unit has **not** completed a live install. Its stock fastboot USB commands currently time out.
- The 2021 chain previously reached unlocked Kaeru fastboot on a separate 2019 OCTAVE; that does not establish compatibility with this unit.
