# 显示状态管理命令（ohos-displayManager）

<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->

## 简介

ohos-displayManager是OpenHarmony提供的显示状态管理CLI（Command Line Interface，命令行界面）工具，用于设置显示设备亮度。该工具封装DisplayPowerMgrClient内部接口，提供亮度调节能力，支持连续调节模式。该工具要求系统应用身份运行，不涉及`ohos.permission`权限声明。该工具执行结果输出为JSON格式，并提供详细的错误码、错误原因和解决建议。ohos-displayManager的安装路径为`/system/bin/cli_tool/executable/ohos-displayManager`。

## 环境要求

- **设备限制**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **权限要求**：本工具要求系统应用身份（系统调用方身份），不涉及`ohos.permission`权限声明。
- **系统能力**：依赖SystemCapability.PowerManager.DisplayPowerManager。

## help

查看帮助信息和所有子命令。

支持以下两种命令格式：

```bash
# 方式一
ohos-displayManager help [command]

# 方式二
ohos-displayManager --help
```

指定`command`时可查看该子命令的详细帮助信息。

## 设置亮度命令（set-brightness）

### 场景介绍

set-brightness命令用于设置显示设备亮度，支持连续调节模式，适用于需要调整屏幕亮度的场景。

### 命令格式

```bash
ohos-displayManager set-brightness --value <value> [--continuous]
```

`--value`为必填参数，指定目标亮度值。`--continuous`为可选flag参数，启用连续调节模式。命令执行成功后，返回设置结果。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。要求系统应用身份。
- **参数约束**：`--value`为必填参数，必须为整数；`--continuous`为可选参数。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --value | int | 是 | 目标亮度值，如128、100、255。 |
| --continuous | flag | 否 | 启用连续调节模式。 |
| --help | flag | 否 | 显示set-brightness子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_PARAM_INVALID | 无效参数。 | 确保`--value`为有效整数亮度值。 |
| ERR_PERMISSION_DENIED | 权限被拒绝。 | 确保以系统应用身份运行。 |
| ERR_CONNECTION_FAIL | 连接显示电源管理服务失败。 | 检查系统服务是否正常运行。 |

### 示例代码

- 设置亮度为128：

    ```bash
    ohos-displayManager set-brightness --value 128
    ```

- 设置亮度为100并启用连续调节模式：

    ```bash
    ohos-displayManager set-brightness --value 100 --continuous
    ```

- 设置亮度为255并启用连续调节模式：

    ```bash
    ohos-displayManager set-brightness --value 255 --continuous
    ```

显示亮度管理相关API的详细说明请参见[@ohos.brightness](../reference/apis-basic-services-kit/js-apis-brightness-sys.md)。
