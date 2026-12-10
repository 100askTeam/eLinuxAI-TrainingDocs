---
sidebar_position: 9
---

# Port K230 power management

## 1. Overview {#1-概述}

The k230 platform power management framework is divided into big core power management and little core power management, two core independent controls. Big core (rt-smart) mainly controls CPU1, AI module, display module, multimedia module, etc., little core (linux) mainly controls CPU0, etc. After the chip is powered up, by default all power domains and clock are enabled, in order to reduce power consumption, the following power domains and clock are turned off at the uboot-spl stage:

1. KPU power supply, KPU clk, KPU aclk
2. VPU power supply, VPU clk, VPU aclk, VPU cfgclk
3. DPU power supply, DPU clk, DPU aclk, DPU pclk
4. DISP power supply,disp clk
5. mclk

At the same time, each device driver is responsible for the corresponding clock and power domain management, when the user turns on the device, the driver should open the power domain and clock, when the user turns off the device, the driver should close the clock and power domain. For devices that do not support power domain management, only clock control is needed.

## 2. Big core power control {#2-大核功耗控制}

### 2.1 Introduction to the control framework {#21-控制框架介绍}

#### 2.1.1 Power management domain {#211-电源管理域}

Big core power control is focused on several power management domains:

1. CPU1
2. KPU
3. DPU
4. VPU
5. DISP

Each power management domain can set the frequency separately, CPU1 and KPU also support DVFS, and other power management domains only support setting frequency. Power management domain support frequency is built-in driver, users can change according to their actual scenario.

#### 2.1.2 Control strategy {#212-控制策略}

Power consumption control policies can be set separately for each power management domain, divided into four policies:

1. Manual mode, user can call interface in program to manually configure frequency
2. Performance mode, locking maximum frequency
3. Power-saving mode, locking low frequency
4. Automatic mode, automatically switching frequency according to load (supports CPU1 only)

#### 2.1.3 Thermal protection {#213-热保护}

Power consumption control supports two-level thermal protection, the first level is frequency limitation of the module after exceeding a specified temperature, and the second level is forced module power off after exceeding a specified temperature, both levels support user configuration.

#### 2.1.4 Power and clock {#214-电源和时钟}

Power consumption control supports manual power-up and clock control for each power management domain, and users generally do not need to call it manually, the device driver turns on power and clock when the device is used, and turns off power and clock when the device is turned off.

#### 2.1.5 CPU1

CPU supports 4 strategies: `手动模式`、`性能模式`、`省电模式`、`自动模式`

CPU1 power optimization for current door lock and dictionary pen POC is mainly still using manual mode, the user sets high frequency before the computational high program section, and set low frequency after running. For multi-process or multi-threaded applications, each application can lock the minimum running frequency. You can adjust the application to achieve optimum power consumption by viewing the cpu statistics information.

#### 2.1.6 KPU

KPU supports three strategies: `手动模式`、`性能模式`、`省电模式`

KPU power consumption control is mainly called through nncase by adjusting KPU frequencies and switching power clocks `kd_mpi_pm_runtime_runstage` The interface informs the current operational phase of the KPU, and users can control the clock and power of each module through the various stages, for example, when AI uses KPU, the KPU clock can be turned on and the clock can be turned off immediately after use (AI2D clock control is automatically controlled by default by hardware). Users can also manually set the frequency of the KPU according to the actual scenario, if the model requires high frame rate, set the maximum frequency, if the frame rate is not required or can meet the demand, set the lower frequency to reduce power consumption.

#### 2.1.7 DPU

Reference KPU

#### 2.1.8 VPU

Reference KPU

#### 2.1.9 DISPLAY

Display relevant parts, built-in several frequency combinations, such as 60fps, 30fps, etc., set at startup according to different scenarios, not supporting adjusting frequency during running, only supporting off clock and off power domain

### 2.2 Use {#22-使用方式}

Power management framework enables by default, all domains initially `手动模式` The frequency is the initial default value of the system and does not affect the original system functionality.

#### 2.2.1 Using manual mode {#221-使用手动模式}

Users can refer to the following processes for use `手动模式`:

1. using `kd_mpi_pm_get_profiles` Interface acquires frequency points for power management domain support
2. using `kd_mpi_pm_set_governor` Interface sets the management policy of the power management domain to manual mode
3. using `kd_mpi_pm_set_profile` or `kd_mpi_pm_set_profile_lock` Profile serial number of the interface setting power management domain

#### 2.2.2 Using other modes {#222-使用其它模式}

Users can refer to the following processes for use `性能模式`、`省电模式`、`自动模式`:

1. using `kd_mpi_pm_set_governor` Interface sets the management policy of the power management domain to the corresponding mode

#### 2.2.3 Use of thermal protection {#223-使用热保护}

1. using `kd_mpi_pm_set_thermal_protect` Interface sets thermal protection temperature and decrease frequency serial number, when the temperature exceeds the specified value, decrease frequency to the specified profile
2. using `kd_mpi_pm_set_thermal_shutdown` Interface sets the temperature of the thermal shutdown, when the temperature exceeds the specified value, each power management domain will force power off

#### 2.2.4 Using Custom Frequencies {#224-使用自定义频率}

For example, if you need to change the frequency of the CPU support, you can change `k230_sdk/src/big/mpp/kernel/pm/src/pm_domain_cpu.c` Documents `profiles` Array:

```
static k_pm_profile profiles[] = {
    {1.6e9, 0.8e6},
    {1.188e9, 0.7e6},
    {0.8e9, 0.68e6},
    {0.594e9, 0.66e6},
    {0.4e9, 0.64e6},
    {0.2e9, 0.62e6},
};
```

After modifying the array, the same changes are required for the array under the same document. `set_clock` If the domain supports DVFS, the user also needs to specify the voltage corresponding to each frequency, if not supported, it is unified as the default voltage.

The modification of KPU, DPU, VPU is similar.

*Note:* If you need to use CPU `自动模式` Policy, frequency changes require load conversion table changes `load_table`。

### 2.3 API reference {#23-api-参考}

The framework provides the following APIs:

- [kd_mpi_pm_set_reg](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-reg)
- [kd_mpi_pm_get_reg](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-get-reg)
- [kd_mpi_pm_get_profiles](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-get-profiles)
- [kd_mpi_pm_get_stat](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-get-stat)
- [kd_mpi_pm_set_governor](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-governor)
- [kd_mpi_pm_get_governor](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-get-governor)
- [kd_mpi_pm_set_profile](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-profile)
- [kd_mpi_pm_get_profile](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-get-profile)
- [kd_mpi_pm_set_profile_lock](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-profile-lock)
- [kd_mpi_pm_set_profile_unlock](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-profile-unlock)
- [kd_mpi_pm_set_thermal_protect](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-thermal-protect)
- [kd_mpi_pm_get_thermal_protect](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-get-thermal-protect)
- [kd_mpi_pm_set_thermal_shutdown](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-thermal-shutdown)
- [kd_mpi_pm_get_thermal_shutdown](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-get-thermal-shutdown)
- [kd_mpi_pm_set_clock](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-clock)
- [kd_mpi_pm_set_power](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-power)
- [kd_mpi_pm_runtime_runstage](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-runtime-runstage)

#### 2.3.1 kd_mpi_pm_set_reg

Description

Write registers for expansion or debugging

Syntax

```
int kd_mpi_pm_set_reg(uint32_t reg, uint32_t val);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| reg          | Register address | Input      |
| val          | Register data | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

CMU only, PWR address segment

Example

No

#### 2.3.2 kd_mpi_pm_get_reg

Description

Read registers for expansion or debugging

Syntax

```
int kd_mpi_pm_get_reg(uint32_t reg, uint32_t *pval);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| reg          | Register address | Input      |
| pval         | Register data | Output      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

CMU only, PWR address segment

Example

No

#### 2.3.3 kd_mpi_pm_get_profiles

Description

Gets the profile property of the power management domain

Syntax

```
int kd_mpi_pm_get_profiles(k_pm_domain domain, uint32_t *pcount, k_pm_profile *pprofile);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| domain       | Power management domain | Input      |
| pcount       | Number of attributes   | Input/output |
| pprofile     | Property       | Output      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

1. &#42;pcount maximum value is 128
2. If pcount is 0, returns the number of profiles in the power management domain, pprofile is not used
3. *Returns the specified number of profiles if pcount is greater than 0 or less than a specified value. pprofile cannot be empty and must be greater than*pcount
4. *Returns the maximum profile number and the maximum profile attribute if pcount is greater than a certain value. pprofile cannot be empty and must be greater than* Maximum pcount value
5. profile is ordered in descending order, with number 0 representing the highest frequency and the higher number, the lower frequency

Example

No

#### 2.3.4 kd_mpi_pm_get_stat

Description

Get statistical information for power management domains

Syntax

```
int kd_mpi_pm_get_stat(k_pm_domain domain);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| domain       | Power management domain | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

1. Currently only supports CPU power management domain

Example

No

#### 2.3.5 kd_mpi_pm_set_governor

Description

Set Management Policies for Power Management Domains

Syntax

```
int kd_mpi_pm_set_governor(k_pm_domain domain, k_pm_governor governor);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| domain       | Power management domain | Input      |
| governor     | Management strategy   | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.6 kd_mpi_pm_get_governor

Description

Access management policies for power management domains

Syntax

```
int kd_mpi_pm_get_governor(k_pm_domain domain, k_pm_governor *pgovernor);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| domain       | Power management domain | Input      |
| pgovernor    | Management strategy   | Output      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.7 kd_mpi_pm_set_profile

Description

Sets the current profile serial number of the power management domain

Syntax

```
int kd_mpi_pm_set_profile(k_pm_domain domain, int32_t index);
```

Parameters

| **Parameter name** | **Description**    | Input/output |
| ------------ | ----------- | --------- |
| domain       | Power management domain  | Input      |
| index        | profile serial number | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

1. Only supports settings in manual mode
2. Support negative numbers, e.g. -1 represents the penultimate profile, -2 represents the penultimate profile
3. Negative numbers outside the range will be restricted to the first profile
4. Positive numbers outside the range are restricted to the last profile

Example

No

#### 2.3.8 kd_mpi_pm_get_profile

Description

Gets the current profile serial number of the power management domain

Syntax

```
int kd_mpi_pm_get_profile(k_pm_domain domain, int32_t *pindex);
```

Parameters

| **Parameter name** | **Description**    | Input/output |
| ------------ | ----------- | --------- |
| domain       | Power management domain  | Input      |
| pindex       | profile serial number | Output      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.9 kd_mpi_pm_set_profile_lock

Description

Set the lowest profile serial number for the power management domain

Syntax

```
int kd_mpi_pm_set_profile_lock(k_pm_domain domain, int32_t index);
```

Parameters

| **Parameter name** | **Description**    | Input/output |
| ------------ | ----------- | --------- |
| domain       | Power management domain  | Input      |
| index        | profile serial number | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

1. After the configuration is complete, the current profile may be larger than the configuration value, for example, if other processes set the minimum profile to 1, and the current process set the minimum profile to 2, then the actual profile is 1
2. Other references [kd_mpi_pm_get_profile](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#kd-mpi-pm-set-profile)

Example

No

#### 2.3.10 kd_mpi_pm_set_profile_unlock

Description

Clear the lowest profile serial number of the power management domain

Syntax

```
int kd_mpi_pm_set_profile_unlock(k_pm_domain domain, int32_t index);
```

Parameters

| **Parameter name** | **Description**    | Input/output |
| ------------ | ----------- | --------- |
| domain       | Power management domain  | Input      |
| index        | profile serial number | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.11 kd_mpi_pm_set_thermal_protect

Description

Set Power Management Domain Thermal Protection Down Frequency

Syntax

```
int kd_mpi_pm_set_thermal_protect(k_pm_domain domain, int32_t temp, int32_t index);
```

Parameters

| **Parameter name** | **Description**        | Input/output |
| ------------ | --------------- | --------- |
| domain       | Power management domain      | Input      |
| temp         | Temperature, unit 0.01℃ | Input      |
| index        | profile serial number     | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

1. Thermal protection settings supported only for CPU and KPU power management domains

Example

No

#### 2.3.12 kd_mpi_pm_get_thermal_protect

Description

Get Power Management Domain Thermal Protection Low Frequency Configuration

Syntax

```
int kd_mpi_pm_get_thermal_protect(k_pm_domain domain, int32_t *ptemp, int32_t *pindex);
```

Parameters

| **Parameter name** | **Description**        | Input/output |
| ------------ | --------------- | --------- |
| domain       | Power management domain      | Input      |
| ptemp        | Temperature, unit 0.01℃ | Output      |
| pindex       | profile serial number     | Output      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

1. Thermal protection settings supported only for CPU and KPU power management domains

Example

No

#### 2.3.13 kd_mpi_pm_set_thermal_shutdown

Description

Setting the thermal shutdown temperature

Syntax

```
int kd_mpi_pm_set_thermal_shutdown(int32_t temp);
```

Parameters

| **Parameter name** | **Description**        | Input/output |
| ------------ | --------------- | --------- |
| temp         | Temperature, unit 0.01℃ | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.14 kd_mpi_pm_get_thermal_shutdown

Description

Get the thermal shutdown temperature

Syntax

```
int kd_mpi_pm_get_thermal_shutdown(int32_t *ptemp);
```

Parameters

| **Parameter name** | **Description**        | Input/output |
| ------------ | --------------- | --------- |
| ptemp        | Temperature, unit 0.01℃ | Output      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.15 kd_mpi_pm_set_clock

Description

Set Power Management Domain Clock

Syntax

```
int kd_mpi_pm_set_clock(k_pm_domain domain, bool enable);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| domain       | Power management domain | Input      |
| enable       | Switch       | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.16 kd_mpi_pm_set_power

Description

Setting Power Management Domain Power

Syntax

```
int kd_mpi_pm_set_power(k_pm_domain domain, bool enable);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| domain       | Power management domain | Input      |
| enable       | Switch       | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

No

Example

No

#### 2.3.17 kd_mpi_pm_runtime_runstage

Description

Setup nncase running phase called by nncase runtime

Syntax

```
int kd_mpi_pm_runtime_runstage(k_runtimestage_id stage);
```

Parameters

| **Parameter name** | **Description**   | Input/output |
| ------------ | ---------- | --------- |
| stage        | Operational Phase ID | Input      |

Return value

| Return value | **Description**                                                     |
| ------ | ------------------------------------------------------------ |
| 0      | Success                                                         |
| Nonzero    | Failure. See [Error code](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_PM框架使用指南.html#id14) |

Requirements

- Header files: mpi_pm_api.h
- Library: libpm.a

Notes

1. The PM module incorporates a control strategy, in which `RUNTIMESTAGE_ID_KPU_START` When you turn on the KPU power and clock, `RUNTIMESTAGE_ID_KPU_STOP` The KPU power and clock are turned off when the KPU is shut down, and the user can rewrite this function according to actual needs.

Example

No

### 2.4 Data structure {#24-数据结构}

#### 2.4.1 k_pm_domain

Description

Define Power Management Domains

Definition

```
typedef enum {
    PM_DOMAIN_CPU,
    PM_DOMAIN_KPU,
    PM_DOMAIN_DPU,
    PM_DOMAIN_VPU,
    PM_DOMAIN_DISPLAY,
    PM_DOMAIN_MEDIA,
    PM_DOMAIN_NR,
} k_pm_domain;
```

Members

| **Member name**      | **Description**       |
| ----------------- | -------------- |
| PM_DOMAIN_CPU     | CPU Power Management Domain  |
| PM_DOMAIN_KPU     | KPU Power Management Domain  |
| PM_DOMAIN_DPU     | DPU Power Management Domain  |
| PM_DOMAIN_VPU     | VPU Power Management Domain  |
| PM_DOMAIN_DISPLAY | Display Power Management Domain |
| PM_DOMAIN_MEDIA   | Video Power Management Domain |
| PM_DOMAIN_NR      | Total number of power management domains |

Notes

No

#### 2.4.2 k_pm_governor

Description

Define Power Management Policies

Definition

```
typedef enum {
    PM_GOVERNOR_MANUAL,
    PM_GOVERNOR_PERFORMANCE,
    PM_GOVERNOR_ENERGYSAVING,
    PM_GOVERNOR_AUTO,
} k_pm_governor;
```

Members

| **Member name**             | **Description** |
| ------------------------ | -------- |
| PM_GOVERNOR_MANUAL       | Manual mode |
| PM_GOVERNOR_PERFORMANCE  | Performance mode |
| PM_GOVERNOR_ENERGYSAVING | Energy Saving Mode |
| PM_GOVERNOR_AUTO         | Automatic mode |

Notes

No

#### 2.4.3 k_pm_profile

Description

Defined frequency pair, including frequency and voltage

Definition

```
typedef struct {
    int32_t freq;
    int32_t volt;
} k_pm_profile;
```

Members

| **Member name** | **Description**       |
| ------------ | -------------- |
| freq         | Frequency, unit: Hz |
| volt         | Voltage, unit: uV |

Notes

1. Frequency pairs are arranged in descending order, with number 0 representing the highest frequency and the higher number representing the lowest frequency

#### 2.4.4 k_runtimestage_id

Description

AI2D, KPU, CPU may be used in the AI run process

Definition

```
typedef enum {
    RUNTIMESTAGE_ID_AI2D_START,
    RUNTIMESTAGE_ID_AI2D_STOP,
    RUNTIMESTAGE_ID_KPU_START,
    RUNTIMESTAGE_ID_KPU_STOP,
    RUNTIMESTAGE_ID_CPU_START,
    RUNTIMESTAGE_ID_CPU_STOP,
} k_runtimestage_id;
```

Members

| **Member name**               | **Description**     |
| -------------------------- | ------------ |
| RUNTIMESTAGE_ID_AI2D_START | AI2D starts running |
| RUNTIMESTAGE_ID_AI2D_STOP  | AI2D operation ends |
| RUNTIMESTAGE_ID_KPU_START  | KPU started running  |
| RUNTIMESTAGE_ID_KPU_STOP   | KPU operation ends  |
| RUNTIMESTAGE_ID_CPU_START  | CPU running starts  |
| RUNTIMESTAGE_ID_CPU_STOP   | CPU run ends  |

Notes

No

### 2.5. Error code {#25-错误码}

| **Error code** | **Macro definition**             | **Description**     |
| ------------ | ---------------------- | ------------ |
| 0xa0178003   | K_ERR_PM_ILLEGAL_PARAM | Invalid parameter setting |
| 0xa0178004   | K_ERR_PM_EXIST         | Equipment already exists   |
| 0xa0178005   | K_ERR_PM_UNEXIST       | The device does not exist   |
| 0xa0178006   | K_ERR_PM_NULL_PTR      | Parameter blank pointer   |
| 0xa0178007   | K_ERR_PM_NOT_CONFIG    | Equipment not configured   |
| 0xa0178008   | K_ERR_PM_NOT_SUPPORT   | Operation not supported   |
| 0xa0178009   | K_ERR_PM_NOT_PERM      | Operation not allowed   |
| 0xa017800c   | K_ERR_PM_NOMEM         | Memory allocation failed |
| 0xa0178010   | K_ERR_PM_NOTREADY      | Equipment not ready   |
| 0xa0178011   | K_ERR_PM_BADADDR       | Invalid address     |
| 0xa0178012   | K_ERR_PM_BUSY          | Equipment busy       |

## 3. Little core power control {#3-小核功耗控制}

### 3.1 Introduction to the control framework {#31-控制框架介绍}

Little core control is mainly for CPU0, supports Linux cpu_freq, temperature protection, cooling control.

### 3.1.1 cpu_freq

cpu_freq is the Linux standard, please refer [Kernel documentation](https://www.kernel.org/doc/html/v5.10/cpu-freq/index.html)