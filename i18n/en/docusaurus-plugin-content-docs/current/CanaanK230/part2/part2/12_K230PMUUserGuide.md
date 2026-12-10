---
sidebar_position: 12
---

# K230 PMU user guide

## 1. Functional introduction {#1-功能介绍}

The PMU module provides six input and two output ports, each of which functions as follows:

1. INT0 is used by default as switch key, support long press on, long press off event reporting, over long force shutdown, power level or edge event reporting, support shake, two long press time can be assigned
2. INT1 supports level or edge detection, edge count detection, both support trigger start and report event, support de-shake, edge count value can be matched (recommended not to open both detection modes at the same time, edge detection function will be overridden)
3. INT2 supports level or edge detection, supports trigger start and report events, supports de-shake
4. INT3 supports level or edge detection, supports trigger start and report events, supports de-shake
5. INT4 supports level or edge detection, supports trigger start and report events (edge detection recommended)
6. INT5 supports level or edge detection, supports trigger start and report events (edge detection recommended)
7. OUTPUT0 for control PMIC
8. OUTPUT1 not yet used

The PMU module also provides 64Byte log storage, of which the last 4Bytes are used by the drive, leaving the remaining 60Bytes for the user.

## 2. User control {#2-用户控制}

Users can control the PMU via device tree and sysfs, which configures the PMU at system startup via device tree, and dynamic configuration of the PMU via sysfs after startup

### 2.1 PMU device tree configuration {#21-pmu设备树配置}

```
pmu: pmu@0x91000000 {
    compatible = "kendryte, k230-pmu";
    reg = <0x0 0x91000000 0x0 0xb0>;
    interrupt-parent = <&intc>;
    interrupts = <175>;
    status = "disabled";
    /*
    int0 {
        force-powerdown-value = <320000>;
        power-event-value = <96000>;
        debounce-value = <256>;
        type = <IRQ_TYPE_EDGE_RISING>;
        wakeup;
        event;
    };
    int1 {
        debounce-value = <256>;
        edge-cnt-type = <IRQ_TYPE_EDGE_RISING>;
        edge-cnt-value = <1>;
        edge-cnt-wakeup;
        edge-cnt-event;
        type = <IRQ_TYPE_EDGE_RISING>;
        wakeup;
        event;
    };
    int2 {
        debounce-value = <256>;
        type = <IRQ_TYPE_EDGE_RISING>;
        wakeup;
        event;
    };
    int3 {
        debounce-value = <256>;
        type = <IRQ_TYPE_EDGE_RISING>;
        wakeup;
        event;
    };
    int4 {
        type = <IRQ_TYPE_EDGE_FALLING>;
        wakeup;
        event;
    };
    int5 {
        type = <IRQ_TYPE_EDGE_RISING>;
        wakeup;
        event;
    };
    rtc {
        alarm-wakeup;
        alarm-event;
        tick-wakeup;
        tick-event;
    };
    */
};
```

Main field meaning:

- `force-powerdown-value` Extra long forced shutdown time
- `power-event-value` Long press on and long press off event time
- `debounce-value` Go shake the time
- `type` Detection type, supports rising line, falling line, high level, low level
- `wakeup` I'm not sure.
- `event` Enabling Event Reporting
- `edge-cnt-type` Detection type, supports rising and falling lines
- `edge-cnt-value` Edge count value

All times in (UTC+1)1/32768(seconds), for example 327680 represents 10 seconds

### 2.2 PMU file control {#22-pmu文件控制}

PMU sysfs is located in `/sys/devices/platform/soc/91000000.pmu`, the document is structured as follows:

```
.
|-- driver -> ../../../../bus/platform/drivers/k230-pmu
|-- driver_override
|-- int0
|   |-- debounce_value
|   |-- event
|   |-- force_powerdown_value
|   |-- power_event_value
|   |-- type
|   `-- wakeup
|-- int1
|   |-- debounce_value
|   |-- edge_cnt_event
|   |-- edge_cnt_type
|   |-- edge_cnt_value
|   |-- edge_cnt_wakeup
|   |-- event
|   |-- type
|   `-- wakeup
|-- int2
|   |-- debounce_value
|   |-- event
|   |-- type
|   `-- wakeup
|-- int3
|   |-- debounce_value
|   |-- event
|   |-- type
|   `-- wakeup
|-- int4
|   |-- event
|   |-- type
|   `-- wakeup
|-- int5
|   |-- event
|   |-- type
|   `-- wakeup
|-- modalias
|-- of_node -> ../../../../firmware/devicetree/base/soc/pmu@0x91000000
|-- pmu
|   |-- pmu_logs
|   |-- pmu_regs
|   |-- pmu_status
|   `-- wakeup_source
|-- rtc
|   |-- alarm_event
|   |-- alarm_wakeup
|   |-- tick_event
|   `-- tick_wakeup
|-- subsystem -> ../../../../bus/platform
`-- uevent
```

Main document functions:

- `pmu/pmu_status` PMU status (read-only)
  - `PMU_RESET` PMU is powered off
  - `SOC_FORCE_PD` SoC is forced power off
  - `SOC_NORMAL_PD` SoC is normally powered off
  - `SOC_RESET` SoC reset
- `pmu/wakeup_source` System alarm source (read-only) INT0, INT1, INT2, INT3, INT4, INT5, RTC_ALARM, RTC_TICK
- `pmu/pmu_logs` User LOG file (binary file, read-write requires 4 byte alignment)
- `pmu/pmu_regs` PMU debugging (binary file, read-write requires 4 byte alignment)
- `int0/force_powerdown_value` Extra long forced shutdown time
- `int0/power_event_value` Long press on and long press off event time
- `int1/edge_cnt_type` Detection type, effective values “rising”, “falling”
- `int1/edge_cnt_value` Edge count value
- `*/debounce_value` Go shake the time
- `*/type` Detection type, effective values “rising”, “falling”, “low”, “high”
- `*/*wakeup` The values are enabled and disabled.
- `*/*event` Event reporting, valid values "enabled", "disabled"

For example, allowing INT1 to rise along the wake-up start:

```
cd /sys/devices/platform/soc/91000000.pmu/int1
echo rising > type
echo enabled > wakeup
```

For example, allowing INT2 to drop along the event report:

```
cd /sys/devices/platform/soc/91000000.pmu/int2
echo falling > type
echo enabled > event
```

### 2.3 PMU incident reporting {#23-pmu事件上报}

PMU reports events using the input subsystem, reporting event code as `EV_KEY` The user can process transactions after receiving the corresponding event. For example, receiving `KEY_POWER` Key value, user can perform shutdown preparation and call `poweroff` Command shutdown

Can be used `evtest` The tool was tested and the event table was as follows:

| Action                     | Key Value    |
| ------------------------ | --------- |
| Long press INT0 to shut down             | KEY_POWER |
| INT0 level or border           | BTN_0     |
| INT1 Level or Edge or Edge Count | BTN_1     |
| INT2 level or edge           | BTN_2     |
| INT3 Level or Edge           | BTN_3     |
| INT4 Level or Edge           | BTN_4     |
| INT5 Level or Edge           | BTN_5     |
| RTC_ALARM                | BTN_6     |
| RTC_TICK                 | BTN_7     |

### 2.4 PMU shutdown control {#24-pmu关机控制}

1. Use `poweroff` Command shutdown
2. Force shutdown by long pressing the INT0 key (not recommended unless the system is down). *Force shutdown after system downtime, which will result in PMU not being awakened*）

## 3. Hardware connection {#3-硬件连接}

When using PMU, you need to set up the EVB board as follows

1. Use jumper cap to connect PIN13 (OUT0) and PIN14 (PW_EN) of J1 interface, making sure to disconnect PIN15 (SYS_SW) and PIN16 (PW_EN)

2. Based on the use of different wake source, using jump wire connect PIN2 (SYS_ON_OFF) to the corresponding PIN, then the key K1 can control the state of INT, press the key for high level, release for low level

   | Awakening Source | PIN  | Labels |
   | ------ | ---- | ---- |
   | INT0   | 1    | INT0 |
   | INT1   | 3    | INT1 |
   | INT2   | 5    | INT2 |
   | INT3   | 7    | INT3 |
   | INT4   | 9    | INT4 |
   | INT5   | 11   | INT5 |

Connection diagram using INT0 as a wake source:

​                               ![top_view](../../../../../../../docs/CanaanK230/part2/part2/${images}/pmu_hw_top_view.jpg) 

![bottom_view](../../../../../../../docs/CanaanK230/part2/part2/${images}/pmu_hw_bottom_view.jpg)

## 4. Notes {#4-注意事项}

1. PMU modules are not enabled in the device tree by default, if needed, enable them in the device tree
2. The PMU module must be awakened by any INT when using it, otherwise the kernel initialization drive will crash