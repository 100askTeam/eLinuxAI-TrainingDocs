---
title: CanMV / RT-Smart：切换 LPDDR3 2GB 配置
sidebar_label: CanMV / RT-Smart
sidebar_position: 1
exclude_boards: [AIMaix, CanMV_EVB]
---

本教程适用于使用 `k230_canmv_dongshanpi` 板级代码的 LPDDR3 2GB 核心板。以下命令在 Linux 编译机上执行。

## 1. 检查 SDK

首次编译，按[官方指南](https://www.kendryte.com/k230_canmv/zh/main/userguide/how_to_build.html)从 [GitHub](https://github.com/canmv-k230/manifest) 或 [Gitee](https://gitee.com/canmv-k230/manifest) 同步 SDK，选择与底板匹配的配置。已有 SDK 时直接进入目录：

```bash
cd ~/canmv_k230
board=src/uboot/uboot/board/kendryte/k230_canmv_dongshanpi
ls "$board/canmv_ddr_init_1866_2g.c"
grep -n 'CANMV_DONGSHANPI_LPDDR3_1866_2G' "$board"/{Kconfig,Makefile}
```

确认源文件存在，且 `Kconfig` 和 `Makefile` 均有匹配项。

## 2. 切换到 2GB 配置

1. 在 SDK 根目录运行 `make menuconfig`。进入 **Uboot Configuration**，取消勾选 **Uboot Use Prebuilt Binaries**，保存退出。
2. 运行 `make uboot-menuconfig`。按 `/` 搜索 `CANMV_DONGSHANPI_LPDDR3_1866_2G`，定位到 **DDR Type And Frequency**。
3. 选中 **k230 canmv dongshanpi ddr3 1866 2G**，保存退出。SDK 会将选择写入当前板型的 U-Boot 配置文件。

## 3. 编译并检查镜像

```bash
make uboot-clean && make
```

编译成功后，在本次板型的输出目录检查 U-Boot 配置：

```bash
sdk_conf=$(sed -n 's/^CONFIG_BOARD_CONFIG_NAME="\(.*\)"$/\1/p' .config)
grep '^CONFIG_CANMV_DONGSHANPI_LPDDR.*=y' "output/$sdk_conf/uboot/.config"
```

应只显示 `CONFIG_CANMV_DONGSHANPI_LPDDR3_1866_2G=y`。若日志提示使用预编译 U-Boot，返回第 2 步关闭预编译选项。

## 4. 烧录并检查启动

1. 备份板上文件，根据编译日志找到本次生成的完整镜像，按启动介质烧录。[eMMC 烧录步骤](../part1/04-UpdateEMMCsystem.md)
2. 接串口，重新上电，确认系统进入 CanMV。若启动日志显示 DRAM 容量，核对是否为 2GB。`gc.mem_free()` 仅显示 MicroPython 堆的空闲空间。
