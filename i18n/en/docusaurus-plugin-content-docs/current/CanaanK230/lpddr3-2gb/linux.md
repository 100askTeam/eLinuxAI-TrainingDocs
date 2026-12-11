---
title: "Linux: Apply the LPDDR3 2GB patch"
sidebar_label: "Linux"
sidebar_position: 2
exclude_boards: [AIMaix, CanMV_EVB]
---

Use this patch for LPDDR3 1866 2GB core modules with the `k230_canmv_dongshanpi` U-Boot board code. It was prepared against Linux SDK revision `fc6cc21` (U-Boot 2022.10). Run steps 1–3 in the same shell on the Linux build host.

## 1. Download and apply the board support patch

1. [Download the Linux 2GB patch package (ZIP)](https://dl.100ask.net/Hardware/MPU/DshanPIxCanMV/LPDDR3-2GB/dongshanpi-linux-lpddr3-2gb.zip) and save it in `~/Downloads/`.
2. Open the Linux SDK root directory. For a new checkout, clone the SDK from [GitHub](https://github.com/kendryte/k230_linux_sdk) or [Gitee](https://gitee.com/kendryte/k230_linux_sdk) and install the toolchain specified in the README.
3. Extract the ZIP and apply the first patch:

```bash
patch_dir="$HOME/k230-2gb-patch"
unzip ~/Downloads/dongshanpi-linux-lpddr3-2gb.zip -d "$patch_dir"
patch1="$patch_dir/0001-linux-dongshanpi-lpddr3-2gb.patch"
git apply --check "$patch1" && git apply "$patch1"
```

If `git apply --check` fails, verify the SDK revision and check whether the changes are already present.

## 2. Enable 2GB for your board

**Standard DongshanPI configuration:** Apply the second patch from the SDK root:

```bash
sdk_conf=k230_canmv_dongshanpi_defconfig
patch2="$patch_dir/0002-enable-standard-dongshanpi-2gb.patch"
git apply --check "$patch2" && git apply "$patch2"
```

**V3 and other boards with a dedicated configuration:** Apply only the first patch, then select 2GB in the board's own U-Boot configuration:

1. Find the Buildroot configuration filename in `buildroot-overlay/configs/`. Enter it when prompted. The command prints the corresponding U-Boot configuration path.

   ```bash
   read -rp 'Board configuration filename (including _defconfig): ' sdk_conf
   overlay=buildroot-overlay/boot/uboot/u-boot-2022.10-overlay
   uboot_board=$(sed -n 's/^BR2_TARGET_UBOOT_BOARDNAME="\(.*\)"$/\1/p' "buildroot-overlay/configs/$sdk_conf")
   printf '%s\n' "$overlay/configs/${uboot_board}_defconfig"
   ```

2. Open that file and confirm it contains `CONFIG_TARGET_K230_CANMV_DONGSHANPI=y`.
3. Replace the selected DDR option with `CONFIG_CANMV_DONGSHANPI_LPDDR3_1866_2G=y`. If the file uses the default DDR selection, add the line.

## 3. Build and verify the image

For a first build, select the board with `make "$sdk_conf"`. For an existing build, check that `cat .last_conf` shows the same board as `$sdk_conf`, then rebuild:

```bash
make uboot-dirclean && make
```

Confirm that the first check prints the 2GB option and the second finds the matching SPL object:

```bash
out="output/$sdk_conf"
grep '^CONFIG_CANMV_DONGSHANPI_LPDDR.*=y' "$out/build/uboot-2022.10/.config"
find "$out/build/uboot-2022.10/spl" -name 'gen_canmv_ddr_1866_2g.lex.o'
```

## 4. Check memory on the board

1. Back up files on the board. Flash the newly built full image for your boot medium from `$out/images/`. See the [eMMC flashing guide](../part1/04-UpdateEMMCsystem.md).
2. Connect the serial console, power-cycle the board and check the reported DRAM size. After Linux starts, run:

```bash
dmesg | grep -iE 'Memory:|reserved memory|cma:'
grep '^MemTotal:' /proc/meminfo
```

`MemTotal` is the memory managed by Linux and is normally smaller than physical DRAM. If the boot log reports 2GB but Linux still sees only the original capacity, check the device tree memory ranges, reserved regions, and any `mem=` limit in `/proc/cmdline`.
