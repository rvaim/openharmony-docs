# 电池管理命令（ohos-batteryManager）

<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->

## 简介

ohos-batteryManager是OpenHarmony提供的电池管理CLI（Command Line Interface，命令行界面）工具，用于查询电池容量百分比、电池总电量和剩余电量。该工具通过BatteryService（SA 3302，进程：powermgr）查询电池状态，提供只读查询能力，不支持写操作。所有命令均为纯同步调用。该工具执行结果输出为JSON格式，并提供详细的错误码、错误原因和解决建议。ohos-batteryManager的安装路径为`/system/bin/cli_tool/executable/ohos-batteryManager`。

## 环境要求

- **设备限制**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **权限要求**：capacity命令无权限要求，可直接执行；total-energy和remain-energy命令要求系统调用方身份（系统应用），但不涉及`ohos.permission`权限声明。
- **系统服务**：依赖电池服务（BatteryService，SA 3302，进程：powermgr）。

## help

查看帮助信息和所有子命令。

支持以下两种命令格式：

```bash
# 方式一
ohos-batteryManager help [command]

# 方式二
ohos-batteryManager --help
```

指定`command`时可查看该子命令的详细帮助信息。

## 查询电池容量命令（capacity）

### 场景介绍

capacity命令用于查询电池容量百分比，取值范围为0-100，适用于需要获取当前电池剩余电量比例的场景。

### 命令格式

```bash
ohos-batteryManager capacity
```

该命令不接受任何参数。命令执行成功后，返回电池容量百分比值。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。无权限要求。
- **参数约束**：该命令不接受任何参数，传入额外参数将返回错误。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示capacity子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ARG_INVALID | 传入多余参数。 | 该命令不接受参数，请使用`ohos-batteryManager capacity`。 |
| ERR_BATT_SERVICE_UNAVAILABLE | 电池服务不可用。 | 检查powermgr进程是否正常运行：`ps -ef \| grep powermgr`。 |

### 示例代码

- 查询电池容量：

    ```bash
    ohos-batteryManager capacity
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"capacity":85}}
    ```

- 传入多余参数（错误场景）：

    ```bash
    ohos-batteryManager capacity extra_arg
    ```

    输出示例：

    ```json
    {"type":"result","status":"failed","errCode":"ERR_ARG_INVALID","errMsg":"Unexpected argument for 'capacity' command. This command takes no arguments.","suggestion":"Usage: ohos-batteryManager capacity"}
    ```

## 查询电池总电量命令（total-energy）

### 场景介绍

total-energy命令用于查询电池总电量，单位为mAh，适用于需要获取电池满电容量的场景。

### 命令格式

```bash
ohos-batteryManager total-energy
```

该命令不接受任何参数。命令执行成功后，返回电池总电量值。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。要求系统调用方身份。
- **参数约束**：该命令不接受任何参数，传入额外参数将返回错误。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示total-energy子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ARG_INVALID | 传入多余参数。 | 该命令不接受参数，请使用`ohos-batteryManager total-energy`。 |
| ERR_BATT_SERVICE_UNAVAILABLE | 电池服务不可用。 | 检查powermgr进程是否正常运行：`ps -ef \| grep powermgr`。 |

### 示例代码

- 查询电池总电量：

    ```bash
    ohos-batteryManager total-energy
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"totalEnergy":4000}}
    ```

## 查询电池剩余电量命令（remain-energy）

### 场景介绍

remain-energy命令用于查询电池剩余电量，单位为mAh，适用于需要获取当前电池实际剩余电量的场景。

### 命令格式

```bash
ohos-batteryManager remain-energy
```

该命令不接受任何参数。命令执行成功后，返回电池剩余电量值。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。要求系统调用方身份。
- **参数约束**：该命令不接受任何参数，传入额外参数将返回错误。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示remain-energy子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ARG_INVALID | 传入多余参数。 | 该命令不接受参数，请使用`ohos-batteryManager remain-energy`。 |
| ERR_BATT_SERVICE_UNAVAILABLE | 电池服务不可用。 | 检查powermgr进程是否正常运行：`ps -ef \| grep powermgr`。 |

### 示例代码

- 查询电池剩余电量：

    ```bash
    ohos-batteryManager remain-energy
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"remainEnergy":3200}}
    ```

## 通用错误码

除上述各命令特定错误码外，工具启动阶段还可能返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_NO_COMMAND | 未指定命令。 | 运行`ohos-batteryManager --help`查看可用命令。 |
| ERR_UNKNOWN_COMMAND | 未知命令。 | 运行`ohos-batteryManager --help`查看可用命令。 |

- 未指定命令（错误场景）：

    ```bash
    ohos-batteryManager
    ```

    输出示例：

    ```json
    {"type":"result","status":"failed","errCode":"ERR_NO_COMMAND","errMsg":"No command specified.","suggestion":"Run 'ohos-batteryManager --help' for available commands."}
    ```

- 未知命令（错误场景）：

    ```bash
    ohos-batteryManager unknown
    ```

    输出示例：

    ```json
    {"type":"result","status":"failed","errCode":"ERR_UNKNOWN_COMMAND","errMsg":"Unknown command: 'unknown'.","suggestion":"Run 'ohos-batteryManager --help' for available commands."}
    ```

电池信息相关API的详细说明请参见[@ohos.batteryInfo](../reference/apis-basic-services-kit/js-apis-battery-info.md)。
