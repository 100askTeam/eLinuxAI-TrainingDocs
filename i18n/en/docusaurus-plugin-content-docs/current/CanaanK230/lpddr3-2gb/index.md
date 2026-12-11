---
title: "Advanced: LPDDR3 2GB Core Module System Development"
slug: /CanaanK230/LPDDR3-2GB-CoreBoard-Uboot
exclude_boards: [AIMaix, CanMV_EVB]
---

The DDR configuration is the only difference between this module and the CanMV V2. Use the LPDDR3 2GB image below. For hardware information, setup instructions, and examples, see the [CanMV V2 documentation](../../CanaanK230-Boards/CanMV_V2/index.md).

## Download the CanMV image

[Download the LPDDR3 2GB MicroPython image (nncase v2.11.0, ZIP)](https://dl.100ask.net/Hardware/MPU/DshanPIxCanMV/LPDDR3-2GB/CanMV-K230_DONGSHANPI_micropython_local_nncase_v2.11.0_LPDDR3_2GB.img.zip)

Extract the ZIP and flash the included `.img` file. See the [eMMC flashing instructions](../part1/04-UpdateEMMCsystem.md).

## Build an image from source

- [CanMV / RT-Smart: Select the DDR configuration and build the image](./canmv.md)
- <span id="linux-2gb"></span>[Linux: Download and apply the 2GB patch](./linux.md)

## Core module photos

<div className="row text--center">
  <figure className="col col--4 margin-horiz--none">
    <a href={require('../../../../../../docs/CanaanK230/lpddr3-2gb/images/k230-front.jpg').default}>
      <img src={require('../../../../../../docs/CanaanK230/lpddr3-2gb/images/k230-front.jpg').default} alt="Front of the core module with the K230 chip and MCore-K230-PSH V1.2 silkscreen" />
    </a>
    <figcaption>Front</figcaption>
  </figure>
  <figure className="col col--4 margin-horiz--none">
    <a href={require('../../../../../../docs/CanaanK230/lpddr3-2gb/images/k230-back.jpg').default}>
      <img src={require('../../../../../../docs/CanaanK230/lpddr3-2gb/images/k230-back.jpg').default} alt="Rear PCB traces and mounting holes" />
    </a>
    <figcaption>Back</figcaption>
  </figure>
  <figure className="col col--4 margin-horiz--none">
    <a href={require('../../../../../../docs/CanaanK230/lpddr3-2gb/images/k230-angled.jpg').default}>
      <img src={require('../../../../../../docs/CanaanK230/lpddr3-2gb/images/k230-angled.jpg').default} alt="Angled view of the components and edge pads" />
    </a>
    <figcaption>Angled view</figcaption>
  </figure>
</div>
