---
sidebar_position: 2
---

# K230 nncase FAQ

## 1. Installation `whl` Package error {#1-安装-whl包出错}

### 1.1 `xxx.whl is not a supported wheel on this platform.`

- A: Upgrade pip `pip install --upgrade pip`

------

## 2. Compile the model error {#2编译模型时报错}

### 2.1 `System.NotSupportedException: Not Supported *** op: XXX`

- A: The anomaly indicates `XXX` The operator is not supported yet, can be found at [nncase Github Issue](https://github.com/kendryte/nncase/issues) The current directory is not available. `***_ops.md` The documentation, you can see the operators that are already supported in each inference framework. `XXX` Belongs to `FAKE_QUANT`、`DEQUANTIZE`、`QUANTIZE` Equally quantify the operators that indicate that the current model is a quantified model, `nncase` This model is not currently supported, please compile using floating point model `kmodel`。

### 2.2 `System.IO.IOException: The configured user limit (128) on the number of inotify instances has been reached, or the per-process limit on the number of open file descriptors has been reached`

- A: Use `sudo gedit /proc/sys/fs/inotify/max_user_instances` Modify 128 to a larger value.

### 2.3 `RuntimeError: Failed to initialize hostfxr.` or `RuntimeError: Failed to get hostfxr path.`

- A: You need to install dotnet-sdk-7.0, not in `anaconda` Installation in virtual environment.

  - Linux:

    ```
    sudo apt-get update
    sudo apt-get install dotnet-sdk-7.0
    ```

    

    If the error still occurs after installation, configure `dotnet` Environmental variables.

    ```
    export DOTNET_ROOT=/usr/share/dotnet
    ```

    

  - Windows: Please refer to the official Microsoft documentation.

### 2.4 `The given key 'K230' was not present in the dictionary`

- A: You need to install ntsase -kpu

  - Linux：`pip install nncase-kpu`

  - Windows: on [Nncasegentub tags interface](https://github.com/kendryte/nncase/tags) Download the corresponding version of the whl package, and then install it using pip.

    > Before you can install nncase-kpu, check nncase and then install the nncase-kpu that corresponds to nncase.

    ```
    > pip show nncase | grep "Version:"
     Version: 2.8.0
    (Linux)  > pip install nncase-kpu==2.8.0
    (Windows)> pip install nncase_kpu-2.8.0-py2.py3-none-win_amd64.whl
    ```

    

------

## 3. inference errors {#3-推理时报错}

### 3.1 `nncase.simulator.k230.sc: not found`

Or:

> - `"nncase.simulator.k230.sc: Permision denied."`
> - `"Input/output error."`

- A: Add nncase installation path to `PATH` Environment variable, and check for consistency between nncase and nncase-kpu versions, and if not, install the same Python package `pip install nncase==x.x.x.x nncase-kpu==x.x.x.x`。

  ```
  root@a52f1cacf581:/mnt# pip list | grep nncase
  nncase                       2.1.1.20230721
  nncase-kpu                   2.1.1.20230721
  ```

  

------

## 4. k230 development board inference error {#4-k230开发板推理时报错}

### 4.1 `data.size_bytes() == size = false (bool)`

- A: Input data is incorrect when inference, and does not match the model input node shape, type. When compiling the model configured prior processing related parameters, the model input node shape and type information will be updated accordingly. Please use the model compiled configured `input_shape`、`input_type` Input data is generated for reference.

### 4.2 `std::bad_alloc`

- A: This is usually caused by memory allocation failure, which can be checked as follows.
  - Checks whether the generated kmodel exceeds the current system memory
  - Checking an app for memory leaks

### 4.3 `terminate:Invalid kmodel`

Loading `kmodel` The code throws the custom exception when it is as follows.

```
interp.load_model(ifs).expect("Invalid kmodel");
```



- A: In the absence of other problems, due to compilation `kmodel` The current nncase version does not match the current SDK version, press [SDK, nncase](https://www.kendryte.com/k230/zh/dev/03_other/K230_SDK_nncase版本对应关系.html) and as appropriate [Update nncase running time library tutorial](https://www.kendryte.com/k230/zh/dev/03_other/K230_SDK更新nncase运行时库指南.html) Solved.