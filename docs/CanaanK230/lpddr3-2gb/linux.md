---
title: Linux 单系统：下载并应用 LPDDR3 2GB 适配补丁
sidebar_label: Linux 单系统
sidebar_position: 2
exclude_boards: [AIMaix, CanMV_EVB]
---

适用于使用东山派 `k230_canmv_dongshanpi` 板级代码的 LPDDR3 1866 2GB 核心板。补丁基于 Linux SDK `fc6cc21`（U-Boot 2022.10）。第 1～3 步在 Linux 编译机的同一终端执行。

## 1. 下载补丁并进入 SDK

1. [下载 Linux 2GB 适配补丁包（ZIP）](https://dl.100ask.net/Hardware/MPU/DshanPIxCanMV/LPDDR3-2GB/dongshanpi-linux-lpddr3-2gb.zip)，保存到编译机的 `~/Downloads/`。
2. 进入 Linux SDK 根目录。首次使用时，从 [GitHub](https://github.com/kendryte/k230_linux_sdk) 或 [Gitee](https://gitee.com/kendryte/k230_linux_sdk) 克隆源码，按仓库 README 安装工具链。
3. 解压并应用板级支持补丁：

```bash
patch_dir="$HOME/k230-2gb-patch"
unzip ~/Downloads/dongshanpi-linux-lpddr3-2gb.zip -d "$patch_dir"
patch1="$patch_dir/0001-linux-dongshanpi-lpddr3-2gb.patch"
git apply --check "$patch1" && git apply "$patch1"
```

若 `--check` 报错，先核对 SDK 版本及补丁是否已应用。

## 2. 按板型启用 2GB

**标准东山派配置**使用第二个补丁。在 SDK 根目录执行：

```bash
sdk_conf=k230_canmv_dongshanpi_defconfig
patch2="$patch_dir/0002-enable-standard-dongshanpi-2gb.patch"
git apply --check "$patch2" && git apply "$patch2"
```

**V3 等使用独立配置的底板**只用第一个补丁，按以下步骤选用 2GB：

1. 在 `buildroot-overlay/configs/` 查到实际板型文件名，输入下列命令并按提示填写。

   ```bash
   read -rp '输入板型配置文件名（含 _defconfig）：' sdk_conf
   overlay=buildroot-overlay/boot/uboot/u-boot-2022.10-overlay
   uboot_board=$(sed -n 's/^BR2_TARGET_UBOOT_BOARDNAME="\(.*\)"$/\1/p' "buildroot-overlay/configs/$sdk_conf")
   printf '%s\n' "$overlay/configs/${uboot_board}_defconfig"
   ```

2. 打开命令输出的 U-Boot 配置文件，确认含有 `CONFIG_TARGET_K230_CANMV_DONGSHANPI=y`。
3. 将原 DDR 选项替换为 `CONFIG_CANMV_DONGSHANPI_LPDDR3_1866_2G=y`。若原配置采用默认 DDR，直接添加这一行。

## 3. 编译并检查镜像

首次编译执行 `make "$sdk_conf"` 选板。已有配置时，执行 `cat .last_conf`，核对板型与 `$sdk_conf` 一致后再编译。

```bash
make uboot-dirclean && make
```

编译成功后，确认第一条检查输出 2GB 配置，第二条找到对应的 SPL 目标文件：

```bash
out="output/$sdk_conf"
grep '^CONFIG_CANMV_DONGSHANPI_LPDDR.*=y' "$out/build/uboot-2022.10/.config"
find "$out/build/uboot-2022.10/spl" -name 'gen_canmv_ddr_1866_2g.lex.o'
```

## 4. 上板检查内存

1. 备份板上文件，从 `$out/images/` 选取本次生成、与启动介质匹配的完整镜像烧录。[eMMC 烧录步骤](../part1/04-UpdateEMMCsystem.md)
2. 接串口，重新上电，核对启动日志中的 DRAM 容量。登录开发板后执行：

```bash
dmesg | grep -iE 'Memory:|reserved memory|cma:'
grep '^MemTotal:' /proc/meminfo
```

`MemTotal` 是 Linux 可管理的内存，通常小于物理容量。若启动日志显示 2GB，而 Linux 仍只识别原容量，检查设备树的内存范围、保留区及 `/proc/cmdline` 中的 `mem=` 限制。
