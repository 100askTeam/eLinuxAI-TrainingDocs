---
sidebar_position: 3
---
# Capture frames at different resolutions

Hardware requirements:

- DshanPI-CanMV Development Board
- GC2093 camera
- Type-C data cable 

Development environment:

- Ubuntu20.04

Location of the information: `09_RTSmart+Linux双系统资料\02_多媒体应用示例源码\02_sample_vicap_100ask` 


## 1. Modifying the source code {#1修改源码}

```
    k_u16 out_width = 640;
    out_width = VICAP_ALIGN_UP(out_width, 16);
    device_obj[cur_dev].out_win[cur_chn ].width = out_width;


    k_u16 out_height = 640;
    // out_height = VICAP_ALIGN_UP(out_height, 16);
    device_obj[cur_dev].out_win[cur_chn].height = out_height;
```

Specifies the output resolution, which will save the image at that resolution.



## 2. Operational effectiveness {#2运行效果}

Post-run input `d` The image of the specified resolution can be obtained.

![image-20241022142650896](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241022142650896.png)

