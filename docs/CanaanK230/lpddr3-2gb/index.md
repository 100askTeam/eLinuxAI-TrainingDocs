---
title: 进阶 LPDDR3 2GB 核心板 系统开发
slug: /CanaanK230/LPDDR3-2GB-CoreBoard-Uboot
exclude_boards: [AIMaix, CanMV_EVB]
---

本核心板与 CanMV V2 仅 DDR 配置不同。请使用本页的 LPDDR3 2GB 镜像，其他硬件资料、上手指南和开发示例均可参考 [CanMV V2 开发资料](../../CanaanK230-Boards/CanMV_V2/index.md)。

## 下载 CanMV 镜像

[下载 LPDDR3 2GB 核心板专用 MicroPython 镜像（nncase v2.11.0，ZIP）](https://dl.100ask.net/Hardware/MPU/DshanPIxCanMV/LPDDR3-2GB/CanMV-K230_DONGSHANPI_micropython_local_nncase_v2.11.0_LPDDR3_2GB.img.zip)

下载后解压 ZIP，使用其中的 `.img` 文件烧录。[eMMC 烧录步骤](../part1/04-UpdateEMMCsystem.md)

## 自行编译镜像

- [CanMV / RT-Smart：切换 DDR 配置并编译镜像](./canmv.md)
- <span id="linux-2gb"></span>[Linux 单系统：下载并应用 2GB 适配补丁](./linux.md)

## 核心板实物图

<div className="row text--center">
  <figure className="col col--4 margin-horiz--none">
    <a href={require('./images/k230-front.jpg').default}>
      <img src={require('./images/k230-front.jpg').default} alt="核心板正面，可见 K230 芯片和 MCore-K230-PSH V1.2 丝印" />
    </a>
    <figcaption>正面</figcaption>
  </figure>
  <figure className="col col--4 margin-horiz--none">
    <a href={require('./images/k230-back.jpg').default}>
      <img src={require('./images/k230-back.jpg').default} alt="核心板背面的 PCB 走线和定位孔" />
    </a>
    <figcaption>背面</figcaption>
  </figure>
  <figure className="col col--4 margin-horiz--none">
    <a href={require('./images/k230-angled.jpg').default}>
      <img src={require('./images/k230-angled.jpg').default} alt="从斜上方观察核心板正面和板边焊盘" />
    </a>
    <figcaption>斜视图</figcaption>
  </figure>
</div>
