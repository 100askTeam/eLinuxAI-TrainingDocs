---
sidebar_position: 1
---

# Hardware overview

The DshanPI-CanMV development board is a RSIC-V AI development board designed by 100ASK for AI application development, mainly for learning how to use the K230 chip of 100ASK for big little core project development and embedded AI application development. The DshanPI-CanMV development board uses the latest generation SoC chip K230 in the Canaan Kendryte® series of AIoT chips. The chip adopts a new multi-isomer unit accelerated computing architecture, integrates two RISC-V high-energy-efficient computing cores, and incorporates a new generation of KPU (Knowledge Process Unit) intelligent computing unit, with multi-precision AI computing power, broadly supports general AI computing framework, and the utilization rate of some typical networks exceeds 70%.

The chip has a wide variety of external interfaces and several dedicated hardware acceleration units for 2D, 2.5D, scalar, vector, graphics, etc., which can accelerate the entire process of computing for a variety of computing tasks such as images, video, audio, AI, etc., and has low latency, high performance, low power consumption, fast startup, high security and many other features.

![K230_block_diagram1](../../../../../../docs/CanaanK230/part1/${images}/K230_block_diagram1.png)



## Detailed introduction {#详细介绍}

DshanPI-CanMV adopts core module + base board design, extending interface rich, to a great extent play the advantage of K230 high performance, can be directly used for various intelligent products development, accelerating product launch.

| Characteristics       | Description                       |
| ---------- | -------------------------- |
| Processor     | Kendryte K230              |
| Memory       | LPDDR3/LPDDR4              |
| Storage       | 8GB/32GB EMMC              |
| Video output   | MIPI display (MIPI DSI)         |
| Video input   | 3-way MIPI camera (MIPI CSI &#42;3) |
| Audio input   | MIC head                    |
| Audio output   | Headphones                       |
| USB interface    | 3-port USB-TypeA               |
| Other connectors | TF card slot · JTAG debugging port     |

| External dimensions             |           |
| -------------------- | --------- |
| DshanPI-K230_BTB_EVB | 92mmx87mm |
| CanMV V2             | 92mmx75mm |
| CanMV V1             | 99mmx92mm |



## Development Board Composition Location {#开发板组成位置}

 This section introduces the key components and location functions of the development board as shown below:

### DshanPI-AIMaix

![image-20260605171745268](../../../../../../docs/CanaanK230/part1/images/image-20260605171745268.png)

### K230_BTB_EVB

![image-20251118145711590](../../../../../../docs/CanaanK230/part1/images/image-20251118145711590.png)

### CanMV V2

![image-20250421101816321](../../../../../../docs/CanaanK230/part1/${images}/image-20250421101816321.png)

![image-20250724101640246](../../../../../../docs/CanaanK230/part1/${images}/image-20250724101640246.png)

### CanMV V1

![image-20240729155648319](../../../../../../docs/CanaanK230/part1/${images}/image-20240729155648319.png)
