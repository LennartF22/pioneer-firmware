# Pioneer AVH/AVIC Firmware Tools

This repository contains tools for building clean firmware images for SD cards
in Pioneer AVH and AVIC head units from a firmware update package. Replacing
the SD card in such a head unit is usually required when it shows a "Software
Error" screen or is bootlooping.

To avoid violating any copyrights, this repository **does not** and
**will not** provide pre-built firmware images. Instead, you will need to
acquire one of the publicly available firmware update packages to build
firmware images yourself.

## Supported Models

For each generation, there are multiple models for different regions of the
world, based on the same hardware platform. All models of the same generation
seem to share the same firmware, which detects the specific model it runs on
by reading some information from the internal NOR flash. Therefore, a firmware
update for the AVH-Z9200DAB (and the resulting firmware image) can also be
used for an AVH-W4500NEX, for example, since they are from the same
generation.

### 2018 AVH Generation (AVH18)

Firmware update downloads:

- [Version 1.08](https://pioneer03.s3.amazonaws.com/firmware/AVH-Z9100BT_DAB_FW_Ver_108.zip)
  (2024, Pioneer EU CDN)
- [Version 1.02](https://www.pioneer.com.au/wp-content/uploads/2020/12/AVH-Z9150BT.zip)
  (2019, Pioneer Australia)
- [Version 1.01](https://www.pioneer.com.au/wp-content/uploads/2018/05/AVH18.zip)
  (2018, Pioneer Australia)

Models:

- AVH-W4400NEX/XNUC
- AVH-Z9100DAB/XNEU5
- AVH-Z9100BT/XNUR
- AVH-Z9150BT/XNRC
- AVH-Z9150BT/XNRI
- AVH-Z9150BT/XNRD
- AVH-Z9190BT/XNID
- AVH-Z9180TV/XNBR

### 2019 AVH Generation (AVH19)

Firmware update downloads:

- [Version 1.07](https://pioneer03.s3.amazonaws.com/firmware/AVH-Z9200BT_DAB_FW_Ver_107.zip)
  (2024, Pioneer EU CDN)

Models:

- AVH-W4500NEX/XNUC
- AVH-Z9200DAB/XNEU5
- AVH-Z9200BT/XNUR
- AVH-Z9250BT/XNRC
- AVH-Z9250BT/XNRI
- AVH-Z9250BT/XNRD
- AVH-Z9290BT/XNID
- AVH-Z9280TV/XNBR

### 2018 AVIC Generation (AVIC18)

**Note:** AVIC models are currently not fully supported and remain untested.
Navigation data on the `/extdata` partition will be missing from the built
image, so navigation will not work, though the head unit should at least boot.

Firmware update downloads:

- [Version 1.06](https://pioneer03.s3.amazonaws.com/firmware/AVIC-Zx10BT_DAB_EU5_FW_VER106.ZIP)
  (2024, Pioneer EU CDN)
- [Version 1.04](https://pioneer03.s3.amazonaws.com/firmware/AVIC-Z910DAB_Z810DAB_EU5_FW_VER104.ZIP)
  (2019, Pioneer EU CDN; only contains 16 GB layout `SNAPSHOT`/`USERDATA`
  images; the `_0`/`_1` files are copies of the 16 GB `_4`/`_5` files)
- [Version 1.03](https://www.pioneer.com.au/wp-content/uploads/2020/12/AVIC-Z710DAB.zip)
  (2019, Pioneer Australia)
- [Version 1.01](https://www.pioneer.com.au/wp-content/uploads/2018/05/AVIC18.zip)
  (2018, Pioneer Australia)

Models:

- AVIC-W8400NEX/XNUC
- AVIC-Z910DAB/XNEU5
- AVIC-Z910DAB/XNAU
- AVIC-Z810DAB/XNEU5
- AVIC-W6400NEX/XNUC
- AVIC-Z710DAB/XNEU5
- AVIC-Z710DAB/XNAU
- AVIC-Z610BT/XNEU5

### 2019 AVIC Generation (AVIC19)

**Note:** AVIC models are currently not fully supported and remain untested.
Navigation data on the `/extdata` partition will be missing from the built
image, so navigation will not work, though the head unit should at least boot.

Firmware update downloads:

- [Version 1.07](https://pioneer03.s3.amazonaws.com/firmware/AVIC-Zx20BT_DAB_EU5_FW_VER107.ZIP)
  (2024, Pioneer EU CDN)
- [Version 1.03](https://pioneer03.s3.amazonaws.com/firmware/AVIC-Z920DAB_Z820DAB_EU5_FW_VER103.ZIP)
  (2019, Pioneer EU CDN)
- [Version 1.02](https://pioneer03.s3.amazonaws.com/firmware/AVIC-Z720DAB_Z620BT_EU5_FW_VER102.ZIP)
  (2019, Pioneer EU CDN)

Models:

- AVIC-W8500NEX/XNUC
- AVIC-Z920DAB/XNEU5
- AVIC-Z920DAB/XNAU
- AVIC-Z820DAB/XNEU5
- AVIC-W6500NEX/XNUC
- AVIC-Z720DAB/XNEU5
- AVIC-Z720DAB/XNAU
- AVIC-Z620BT/XNEU5

### 2020 AVIC Generation (AVIC20)

**Note:** AVIC models are currently not fully supported and remain untested.
Navigation data on the `/extdata` partition will be missing from the built
image, so navigation will not work, though the head unit should at least boot.

Firmware update downloads:

- [Version 1.06](https://pioneer03.s3.amazonaws.com/firmware/AVIC-Zx30BT_DAB_EU5_FW_VER106.ZIP)
  (2024, Pioneer EU CDN)

Models:

- AVIC-W8600NEX/XNUC
- AVIC-Z930DAB/XNEU5
- AVIC-Z930DAB/XNAU
- AVIC-Z830DAB/XNEU5
- AVIC-W6600NEX/XNUC
- AVIC-Z730DAB/XNEU5
- AVIC-Z730DAB/XNAU
- AVIC-Z630BT/XNEU5

## Usage

### Requirements

Since this tool is based on Docker, Docker is the only requirement.

### Preparation

Download a firmware update package for the target generation (see "Supported
Models" section), rename it to `AVH18.zip` or `AVH19.zip` and place it in the
`data/` folder.

### Building

For AVH models, depending on the target generation, run `build-AVH18.sh` or
`build-AVH19.sh`. This first builds the Docker image and then runs it to build
the image. If you are on Windows, you will need to look at what the scripts do
and build/run the image manually (or use WSL).

After the building process finishes with the message `OK`, the built firmware
image will be available as `AVH18.img` or `AVH19.img` in the `data/` folder.

For AVIC models, use `build-AVH18.sh`/`build-AVH19.sh` as a reference and pass
the appropriate target as well as the matching `--lcd-type` and `--sd-type`
options to `builder.py` (run with `--help` for details).

### Final Steps

Use your utility of choice (`dd`, balenaEtcher, ...) to flash the firmware
image to a **brand-name UHS-I SDR104** SDHC/SDXC card large enough to fit the
built image (at least 8 GB for the 8 GB AVH/AVIC layout, or at least 16 GB for
the 16 GB AVIC layout; up to 64 GB has been tested successfully). In practice,
look for a modern card from a reputable brand rated for **more than 50 MB/s**
read speed.

Both requirements are important for "Warp!!" boot:

- **SDR104 support:** Because a replacement SD card has a different ID (CID)
  than the factory card used to capture the "Warp!!" snapshot, Pioneer patched
  the Linux kernel to treat the card on resume as if it were still the same
  card. As a side effect, Linux skips re-querying the card's capabilities and,
  in the UHS-I code path, blindly tries to switch directly to `SDR104` (the
  mode used by Pioneer's factory cards). If an older UHS-I card only supports
  up to `SDR50` (e.g. rated at ~45 MB/s) and rejects `SDR104`, the kernel
  leaves the card stuck at its 400 kHz initialization speed (~120-200 kB/s),
  resulting in very slow boots and a sluggish UI.

- **Brand-name controller:** During "Warp!!" boot, the card goes through a
  spec-compliant but unusual multi-stage initialization across the bootloader,
  the hibernation driver, and Linux resume without a full power cycle. Cards
  with cheap/no-name controllers can fail the mode switch during this sequence
  and end up stuck at initialization speed even if they support `SDR104` in
  normal use.

When using one of the 2024 firmware versions linked above, any compatible
SDHC/SDXC card large enough for the image works for both normal operation and
future firmware updates. When using an older (pre-2024) firmware version, use
an SD card whose actual capacity matches the chosen layout (close to 8 GiB or
16 GiB), as larger or oddly sized cards can cause firmware updates to fail or
leave the system in an inconsistent state. See the "Stuck Firmware Updates"
section below for details.

Finally, install the new SD card into the internal SD card slot of the head
unit, and enjoy the (hopefully) restored head unit.

Note that at every boot attempt, the head unit will add password protection
to the SD card via `CMD42`, if it is not already protected. This means that it
cannot easily be used again using a standard operating system (see the "SD Card
Protection" section below for how to unlock it again), so make sure the new SD
card is correctly flashed with the correct image before attempting to boot the
head unit.

## Common Problems

This section lists some problems that one can run into with Pioneer head units
and gives probable solutions.

### Bootlooping / "Software Error"

If the head unit fails to boot properly and instead is caught in a bootloop or
shows a "Software Error" screen, the internal firmware SD card has likely gone
bad. Follow the instructions in the "Usage" section to flash a new SD card as
a replacement.

### Frequent Crashes / Hang-Ups / Lock-Ups

If the head unit's software is becoming less stable, the internal firmware SD
card is likely in the process of failing. Follow the instructions in the
"Usage" section to flash a new SD card as a replacement.

### Settings Not Saving

If settings or paired devices are lost after a restart of the head unit, the
internal firmware SD card is likely in the process of failing. Follow the
instructions in the "Usage" section to flash a new SD card as a replacement.

Doing a factory reset may be worth a try, but if the SD card has already been
in use for some time, it is unlikely that this will be a long-term fix.

### Slow Boot Process

If the head unit is suddenly taking longer to boot, the internal firmware SD
card is likely in the process of failing. Follow the instructions in the
"Usage" section to flash a new SD card as a replacement.

If the SD card has just been replaced, and "Warp!!" boot now takes much longer
than expected (e.g. 60-90 seconds, with the UI still being sluggish afterwards)
while "NORMAL" boot works much better, the SD card is likely getting stuck at
its 400 kHz initialization speed on resume. Make sure you use a **brand-name**
card rated for > 50 MB/s, as described in the "Final Steps" section above.

If a firmware update of the head unit was recently attempted, and it may not
have been 100% successful, or someone played around with its debug menus,
"Warp!!" boot may be disabled. To confirm it is indeed set to the slow
"NORMAL" instead of the "WARP_BOOT" mode, check the "Set Boot SubMode" menu
of the first debug menu (see "Debug Menu" section below). If "NORMAL" mode
is in fact the current mode (see bottom right corner), select the "WARP_BOOT"
option instead, exit the menu and restart the device. Make sure to **not**
select "CATCH_SNAPSHOT", as it will put the head unit into a bootloop (see
"Stuck in CATCH_SNAPSHOT Mode" below if this has already happened).

In case a glitched firmware update caused "Warp!!" boot to be disabled, it is
probably desirable to replace the SD card with a freshly flashed one, as the
system may be in a weird overall state.

For more details on "Warp!!" boot, check the "General Architecture" section.

### Graphical Glitches During Boot

Same as for the "Slow Boot Process" problem above.

Brief graphical glitches between the initial "Pioneer" screen (without
"Loading ..." on it) and the "Loading ..." screen in conjunction with longer
boot times are a strong indicator that "Warp!!" boot is disabled!

### Stuck Firmware Updates

Initiating a firmware update sets an update flag (and records the update
medium/port) in the BSP on the internal NOR flash and reboots into the
recovery updater (`TestModeR`). Importantly, the head unit always runs the
recovery image that is already on the internal SD card, not the new one from
the update package. Because the BSP boot mode is only cleared after an update
succeeds, any failure in recovery causes the head unit to show "Update Failed!"
and reboot into a loop of retrying the update.

During the pre-write checks in recovery, the screen displays
`Updating ... 0%` and `Version: 0.00 -> 0.00`. The actual version numbers
only appear once the write phase is reached.

#### Failure Modes (Timeouts on the `0.00 -> 0.00` Screen)

Since the failure screen does not display an error code, the duration for
which the `0.00 -> 0.00` screen stays visible before failing indicates the
underlying cause:

- **~12-13 seconds (SD card size/type check failed):**
  After a 1-second initial delay, recovery checks the internal SD card type up
  to 11 times with 1-second intervals between retries before giving up. This
  means either the internal SD card's detected size fell outside the expected
  ranges (see below) or the card could not be read.

- **~50-60 seconds (update medium not found):**
  Recovery waits up to ~50 seconds for the update files to become accessible.
  It only looks on the **exact same medium** (USB port 1, USB port 2 or media
  SD card) that was recorded in the BSP when the update was started.

#### SD Card Size Detection During Updates

Pioneer's AVIC units (at least the 2018-2020 generations) exist with either an
8 GB or a 16 GB partition layout, differing in the size of partition 4
(`/extdata`, where navigation maps are stored). Presumably because "Warp!!"
snapshots restore the kernel's in-memory partition table, Pioneer ships
separate `SNAPSHOT` and `USERDATA` variants for each layout (combined with the
two LCD types, so up to four variants in total). The recovery updater therefore
detects the internal SD card type (8 GB vs. 16 GB) to select the matching
variant:

- **Older firmware versions:**
  The updater checks the total sector count of the **whole SD card**:
  - **8 GB (type 1):** `15,099,494` - `18,454,937` sectors
  - **16 GB (type 2):** `30,198,988` - `36,909,875` sectors

  If the card's size falls outside of both windows, the check fails after
  ~12-13 seconds. This always happens with 32 GB (or larger) cards, and can
  even happen with ~8 GB or ~16 GB cards whose real sector count is too far
  off from 8 GiB or 16 GiB. Furthermore, if a 16 GB card falls into the type 2
  range while running an 8 GB partition layout (all AVH images and some AVIC
  images), AVH updates will skip updating `SNAPSHOT` and `USERDATA` (as AVH
  packages do not include 16 GB variants) and AVIC updates will install the
  wrong 16 GB variants - both resulting in an inconsistent system state.

- **Newer firmware versions (2024 releases):**
  Pioneer changed the check to read the size of **partition 4 (`/extdata`)**
  instead of the whole card (`9,378,201` - `11,462,246` sectors for the 8 GB
  layout; `23,017,881` - `28,133,222` sectors for the 16 GB layout), likely
  because they began using 32 GB cards themselves. With a 2024 recovery image
  on the internal SD card, any SDHC/SDXC card large enough for the image with
  a standard partition layout passes the check.

#### Recovery

- **If failing after ~12-13 seconds:**
  Replace the internal SD card with either:
  - A freshly flashed 2024 firmware image on any compatible SDHC/SDXC card
    large enough for the image, or
  - An older firmware image on an SD card with the correct size (see sector
    counts above).

  Keep the update medium inserted in the original port so that recovery can
  finish the pending update and clear the BSP update flag.

- **If failing after ~50-60 seconds:**
  Make sure the USB drive or media SD card with the update files is inserted
  into the exact same port/slot that was used when starting the update.

When still stuck in the update, other options include clearing the update flag
in the BSP manually via JTAG or modifying the recovery image so that it clears
the flag as soon as it runs, but these are more advanced.

### Stuck in "CATCH_SNAPSHOT" Mode

Selecting "CATCH_SNAPSHOT" in the "Set Boot SubMode" debug menu will cause
the head unit to get stuck in a bootloop. This happens because "CATCH_SNAPSHOT"
triggers a full RAM clear in U-Boot (and later a long pause during shutdown),
which trips watchdogs in the system microcontroller (uCom). During development,
those watchdogs are disabled via a hardware debug connector that is not
populated on retail units.

It is possible to recover from this without JTAG by forcing "EasyRecovery" (which
runs from internal NOR flash) and using a `Harry.Po` file:

1. Remove the internal SD card from the head unit and power it on. Because the
   internal SD card is missing, U-Boot falls back to "EasyRecovery" and
   displays the "Software Error" screen.

2. On a FAT32-formatted USB drive or media SD card, create a file named
   `Harry.Po` in the root directory with the following contents (note that the
   space before `=` is mandatory):
   ```text
   shot =2
   dog =1
   ```

   `shot =2` resets the boot submode back to "WARP_BOOT" (use `shot =0` for
   "NORMAL" boot instead). `dog =1` is optional and writes a decoded dump of
   the NOR BSP to `Harry.out` on the same medium so you can verify that the
   file was processed.

3. Insert the USB drive or media SD card into the head unit while it is
   showing the "Software Error" screen and wait a few seconds.

4. Power off the head unit, reinsert the internal SD card, and power it back
   on.

Note that there is also a workaround that makes it possible to capture custom
"Warp!!" snapshots without the hardware debug connector (allowing fast booting
of modified systems). If you are interested in this, please open an issue on
this repository.

## Miscellaneous

### General Architecture

The models in the "Supported Models" section are based on an i.MX 6 SoC and run
Android (and therefore Linux).

"Warp!!" by Lineo is used to speed up the boot time of the head unit, which
would otherwise be rather long. It works by loading a partially booted
snapshot of the system, which was captured during a regular boot by Pioneer,
into RAM, so that the system does not need to boot "from scratch".

A modified U-Boot build, installed on the internal NOR flash, is used as the
bootloader. It reads some settings from a configuration area ("BSP") in the
flash, which can partially be modified via the debug menu. This, for example,
includes the boot mode (like booting the head unit's normal firmware vs.
booting the firmware updater) and the boot submode.

The boot submode dictates whether "Warp!!" boot is used for the firmware.
Its current status can be checked and modified in the "Set Boot SubMode" menu
of the first debug menu, as described in the "Debug Menu" section below. If
"WARP_BOOT" is selected, "Warp!!" boot is active, as it should be for normal
usage, and if "NORMAL" is selected, "Warp!!" boot is inactive, so the head unit
always boots from scratch, which results in longer boot times, but is needed
when making modifications to the software. Note that the mode for capturing a
new snapshot of the system, "CATCH_SNAPSHOT", should not be selected on a
retail unit without some preparations, as it will cause a bootloop (see "Stuck
in CATCH_SNAPSHOT Mode" above).

Since Pioneer relies on open source software, where licenses usually require
source code to be made available, buyers can request source code for parts
of their products (like U-Boot) via their open source code distribution
service.

### Storage Layout & Mountpoints

The internal SD card (`/dev/block/mmcblk0`) contains raw firmware data before
the first partition: a 11-slot header manifest at offset `0xAF000`, `HIBENDIR`
(the standalone Lineo "Warp!!" hibernation driver that writes and restores the
snapshot), `USERAPI` (a small board-specific hook driver called by `HIBENDIR`),
and the two "Warp!!" snapshots. This is followed by the partitions:

| Partition | Device | Mountpoint / Contents |
|---|---|---|
| p1 | `/dev/block/mmcblk0p1` | Android boot image A (raw) |
| p2 | `/dev/block/mmcblk0p2` | Android boot image B (raw) |
| p3 | `/dev/block/mmcblk0p3` | Extended partition (`p5`-`p9`) |
| p4 | `/dev/block/mmcblk0p4` | `/extdata` (ext4; settings, logs, media, AVIC navigation data) |
| p5 | `/dev/block/mmcblk0p5` | Android recovery image A (raw) |
| p6 | `/dev/block/mmcblk0p6` | Android recovery image B (raw) |
| p7 | `/dev/block/mmcblk0p7` | `/system` (ext4, read-only) |
| p8 | `/dev/block/mmcblk0p8` | `/cache` (ext4) |
| p9 | `/dev/block/mmcblk0p9` | `/data` (ext4; Android user data, settings, logs) |

The internal NOR flash is exposed as three MTD block devices:

| Device | Mountpoint / Contents |
|---|---|
| `/dev/block/mtdblock0` | U-Boot, BSP configuration area, splash images |
| `/dev/block/mtdblock1` | `/mnt/backup_flash` (jffs2; persistent per-unit data) |
| `/dev/block/mtdblock2` | "EasyRecovery" boot image |

Removable media are mounted at the following locations on the booted system:

| Medium | Mountpoint | Symlink |
|---|---|---|
| USB port 1 | `/mnt/udisk` | `/udisk` |
| USB port 2 | `/mnt/udisk1` | `/udisk1` |
| Media SD card | `/mnt/sdcard1` | `/sdcard1` |

### SD Card Protection

Pioneer uses `CMD42` (see SD specification) to add password protection to the
internal firmware SD card. This means that the SD card cannot simply be
accessed from standard operating systems. In fact, it usually will not even be
detected.

By using special tooling or a modified Linux kernel, one can unlock the SD
card and remove the password protection. For a simple solution using a
Raspberry Pi Pico and an SD card breakout board, see
[SD Unlocker](https://github.com/LennartF22/sd-unlocker), which supports
unlocking, clearing the password, and force-erasing `CMD42`-protected cards.

Pioneer uses the following passwords:

- 2018 and earlier models: `LKPFeD4BcVzESR2Y`
- 2019 and possibly later models: `gJ6NK7hSQWKs5Age`

### Debug Menu

**Warning:** Before enabling the debug menu, beware that some options in there
can put the device into an unbootable state. In particular, **do not** select
"CATCH_SNAPSHOT" in the "Set Boot SubMode" menu (if you already did, see
"Stuck in CATCH_SNAPSHOT Mode" above for how to recover without JTAG).

1. Insert a USB drive with a file named `GeAdCKPdjrDgolniDearueeuogdorDys`
   into any of the two USB ports.

2. Switch the audio source to "Source OFF".

3. Touch and hold the middle of the screen for some seconds until a pop-up
   saying that the debug menu has been activated appears.

4. Remove the USB drive.

5. Touch and hold the middle of the screen again until the debug menu opens.

The same procedure can be used to deactivate the debug menu again, so that
critical settings cannot be changed by accident.

There is also a second (less interesting) debug menu, which can be activated
using the same procedure but with a file named
`KamiokarodeBallonyakitoricerveja`.

Credits for the information in this section go to user "asd255" from the
4pda.to forum.

### ADB

ADB can be enabled in the debug menu via the option "ADB On USB". It will
subsequently be available on USB port 1. If you have issues connecting to it,
try rebooting the head unit while already having the USB cable connected.

### Root Shell

The `root-shell/` folder contains a small assembly program for the 32-bit ARM
architecture of the i.MX 6, which is used in the supported models. It uses
the `setuid`, `setgid` and `execve` Linux syscalls for launching the
`/system/bin/sh` shell with root privileges as a normal user, for example via
the ADB shell.

To successfully run the program, the compiled version (see `Makefile`) must be
placed somewhere where the unprivileged user can access it and where the
corresponding mount has neither the `noexec` nor the `nosuid` flag set.

A suitable candidate for this is the `bin/` folder of the system partition of
the firmware image (partition 7). After placing the binary there, the
permissions need to be adjusted as follows:

```sh
chown 0:2000 bin/root-shell
chmod 6754 bin/root-shell
```

However, beware that modifying the system partition is always a bit hacky
when "Warp!!" boot is enabled, because we are externally modifying a
filesystem that effectively is already mounted in the "Warp!!" snapshot,
which could lead to weird stability issues.

Instead, one would ideally perform the following steps to permanently install
the root shell:

1. Disable "Warp!!" boot via the debug menu and remove the SD card from the
   head unit.

2. Add the root shell to the system partition by mounting the partition on a
   computer after unlocking the SD card (or by using a newly flashed one) and
   boot the head unit up again. Booting should take considerably longer now
   due to the disabled "Warp!!" boot.

3. Invoke the root shell via the ADB shell with `/system/bin/root-shell` and
   copy the root shell binary to the `/mnt/backup_flash/` folder, which
   corresponds to `/dev/block/mtdblock1` (internal NOR flash) and is
   independent from the SD card. Remember to adjust the permissions again as
   described above!

4. Restore the original state of the system partition. Since the system
   partition is mounted read-only and there are only minor differences
   compared to the original data, it should be possible to do this by plugging
   a USB drive with the original system partition into the head unit and using
   `dd` via the root shell. Alternatively, unlock and reflash the SD card or -
   if unable to unlock the SD card - use the previously used SD card.

5. Enable "Warp!!" boot again and reboot the head unit. The root shell can
   now be invoked via `/mnt/backup_flash/root-shell`. Note that this only
   works in "WARP_BOOT" mode; in "NORMAL" boot mode, `/mnt/backup_flash` is
   restricted to `0770` permissions and cannot be accessed from the
   unprivileged ADB shell.

### Internal NOR Flash Backup

The internal NOR flash can be backed up by inserting a FAT32-formatted USB
drive (USB port 1 or USB port 2) or media SD card, entering its mountpoint
(`/udisk`, `/udisk1` or `/sdcard1`), and running the following commands in a
root shell:

```sh
dd if=/dev/block/mtdblock0 of=mtdblock0.img
dd if=/dev/block/mtdblock1 of=mtdblock1.img
dd if=/dev/block/mtdblock2 of=mtdblock2.img
sync
```

Only ever write to the internal NOR flash when you know exactly what you are
doing, as this can easily brick the head unit in a way that can only be
recovered by restoring the original contents via JTAG.

### Serial Interface

A serial interface should be available on the yellow RGB input connector. It
runs at 3.3 V and 115200 baud. When looking into the connector, pin 1 is at
the bottom left and pin 2 is at the top left (odd pins on the bottom row, even
pins on the top row). From the head unit's perspective, pin 16 (top row) is RX
(input to the i.MX 6) and pin 17 (bottom row) is TX (output from the i.MX 6).
On the booted system, the serial interface is available under `/dev/ttymxc0`.

Unfortunately, at least on 2019 models, it only provides some limited output
from U-Boot and does not accept input. However, there are some related options
in the debug menu to somewhat change this behavior.
