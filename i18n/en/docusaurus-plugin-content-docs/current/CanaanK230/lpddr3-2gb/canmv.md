---
title: "CanMV / RT-Smart: Select the LPDDR3 2GB configuration"
sidebar_label: CanMV / RT-Smart
sidebar_position: 1
exclude_boards: [AIMaix, CanMV_EVB]
---

This procedure applies to LPDDR3 2GB modules that use the `k230_canmv_dongshanpi` U-Boot board code. Run the commands on the Linux build host.

## 1. Check the SDK

For a new checkout, follow the [official build guide](https://www.kendryte.com/k230_canmv/en/main/userguide/how_to_build.html) to sync the SDK from [GitHub](https://github.com/canmv-k230/manifest) or [Gitee](https://gitee.com/canmv-k230/manifest). Select the configuration for your carrier board.

```bash
cd ~/canmv_k230
board=src/uboot/uboot/board/kendryte/k230_canmv_dongshanpi
ls "$board/canmv_ddr_init_1866_2g.c"
grep -n 'CANMV_DONGSHANPI_LPDDR3_1866_2G' "$board"/{Kconfig,Makefile}
```

Confirm that the source file exists and that both `Kconfig` and `Makefile` contain the 2GB option.

## 2. Select the 2GB DDR configuration

1. In the SDK root, run `make menuconfig`. Under **Uboot Configuration**, clear **Uboot Use Prebuilt Binaries**, then save and exit.
2. Run `make uboot-menuconfig`. Press `/` to find `CANMV_DONGSHANPI_LPDDR3_1866_2G` and open **DDR Type And Frequency**.
3. Select **k230 canmv dongshanpi ddr3 1866 2G**, save and exit. The SDK saves the selection in the active board's U-Boot configuration.

## 3. Build and check the image

```bash
make uboot-clean && make
```

After the build succeeds, check the U-Boot configuration in the output directory for this board:

```bash
sdk_conf=$(sed -n 's/^CONFIG_BOARD_CONFIG_NAME="\(.*\)"$/\1/p' .config)
grep '^CONFIG_CANMV_DONGSHANPI_LPDDR.*=y' "output/$sdk_conf/uboot/.config"
```

Expect a single matching line, `CONFIG_CANMV_DONGSHANPI_LPDDR3_1866_2G=y`. If the build log says it used a prebuilt U-Boot binary, disable that option in step 2 and rebuild.

## 4. Flash the image and check startup

1. Back up files on the board. Locate the new full image in the build log and flash it to the corresponding boot medium. For eMMC, follow the [eMMC flashing guide](../part1/04-UpdateEMMCsystem.md).
2. Connect the serial console and power-cycle the board. Confirm that CanMV starts. If the boot log reports DRAM capacity, check that it reads 2GB. MicroPython's `gc.mem_free()` reports free heap space only.
