---
sidebar_position: 4
---

# Common commands

## 1. Basic compilation commands {#1基础编译命令}

| Order                                                        | Explanation                    |
| ----------------------------------------------------------- | ----------------------- |
| source tools/get_download_url.sh && make prepare_sourcecode | Download toolchain and prepare source code |
| make CONF=k230_canmv_dongshanpi_defconfig prepare_memory    | Configuration board-level model            |
| make CONF=k230_canmv_dongshanpi_defconfig                   | Compile SDK                 |



## 2. All commands are parsed {#2所有命令解析}

| Order                                      | Explanation                                                         |
| ----------------------------------------- | ------------------------------------------------------------ |
| make CONF=k230_canmv_dongshanpi_defconfig | Compile dshanpi-canmv development board configuration, which will compile firmware to generate the corresponding configuration        |
| make                                      | Build all k230 SDK configurations                                       |
| make prepare_sourcecode                   | Download and prepare source code                                               |
| make little-core-opensbi                  | Build k230 small core opensbi                                        |
| make big-core-opensbi                     | Build k230 Large Core opensbi                                        |
| make mpp-apps                             | Build sample code for mpp kernel driver user api lib and k230               |
| make rt-smart                             | Build mpp rtsmart kernel, userapps and opensbi                       |
| make rt-smart-kernel                      | Build the rtsmart kernel                                              |
| make rt-smart-apps                        | Build rtsmart user applications                                      |
| make cdk-kernel                           | Build CDK kernel code                                              |
| make cdk-kernel-install                   | Installing the compiled product of the CDK kernel to rt-smart and rootfs                    |
| make cdk-user                             | Build CDK user code                                              |
| make cdk-user-install                     | Install CDK user compiled products on rt-smart and rootfs                    |
| make uboot                                | Build the k230 uboot code with defconfig                                |
| make uboot-menuconfig                     | The uboot menu, select save to save to output/xxx_defconfig/little/uboot/.config |
| make uboot-savedefconfig                  | Save the uboot configuration tooutput/xxx_defconfig/little/uboot/defconfig |
| make uboot-rebuild                        | Rebuild k230 uboot                                               |
| make uboot-clean                          | Run clean in the k230 uboot build directory, run make uboo-reputation to build all source code |
| make linux                                | Build k230 Linux code with defconfig                                |
| make linux-rebuild                        | Rebuild k230 Linux kernel                                           |
| make linux-menuconfig                     | Linux kernel Menufonig, select Save to save tooutput/xxx_defconfig/little/linux/.config |
| make linux-savedefconfig                  | Save Linux kernel configuration tooutput/xxx_defconfig/little/linux/defconfig |
| make linux-clean                          | Clean the Linux kernel build directory, run make linux-restart to build all source code |
| make buildroot                            | Build k230 buildroot with defconfig                                |
| make buildroot-rebuild                    | Rebuild k230 buildroot                                           |
| make buildroot-menuconfig                 | k230 Menufonig of buildroot, choose to save tooutput/xxx_defconfig/little/buildroot-ext/.config |
| make buildroot-savedefconfig              | Save the buildroot configuration tosrc/little/buildroot-ext/configs/xxx_defconfig |
| make buildroot-clean                      | Clean the k230 buildroot build directory, after which make buildroot-reputation will fail because the build directory does not exist. Run buildroot to build; |
| make build-image                          | Build a image of the k230 rootfs                                          |





