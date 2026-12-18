# 电源管理命令（ohos-powerManager）

<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->

## 简介

ohos-powerManager是OpenHarmony提供的电源管理CLI（Command Line Interface，命令行界面）工具，用于系统级电源状态控制，包括设备休眠、唤醒、电源模式切换和息屏超时管理。该工具封装PowerMgrClient（inner_api）接口，提供电源状态控制能力。所有命令均要求系统调用方身份，并根据命令类型需要对应权限。该工具执行结果输出为JSON格式，并提供详细的错误码、错误原因和解决建议。ohos-powerManager的安装路径为`/system/bin/cli_tool/executable/ohos-powerManager`。

## 环境要求

- **设备限制**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **权限要求**：所有命令要求系统调用方身份。suspend、wakeup、override-screen-off-time、restore-screen-off-time命令需要`ohos.permission.POWER_MANAGER`权限；set-power-mode命令需要`ohos.permission.POWER_OPTIMIZATION`权限。
- **系统服务**：依赖电源管理服务（powermgr进程）。

## help

查看帮助信息和所有子命令。

支持以下两种命令格式：

```bash
# 方式一
ohos-powerManager help [command]

# 方式二
ohos-powerManager --help
```

指定`command`时可查看该子命令的详细帮助信息。

## 休眠命令（suspend）

### 场景介绍

suspend命令用于使设备休眠并关闭屏幕，适用于需要主动让设备进入低功耗状态的场景。支持立即休眠模式。

### 命令格式

```bash
ohos-powerManager suspend [--immediately]
```

`--immediately`为可选flag参数，指定时立即休眠设备，不指定时按默认行为休眠。命令执行成功后，返回休眠命令名称、触发原因和是否立即休眠的信息。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。需要`ohos.permission.POWER_MANAGER`权限。
- **参数约束**：`--immediately`为可选参数。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --immediately | flag | 否 | 立即休眠设备，不经过默认延迟。 |
| --help | flag | 否 | 显示suspend子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | 权限被拒绝。 | 确保调用方具有`ohos.permission.POWER_MANAGER`权限。 |
| ERR_CONNECTION_FAIL | 连接电源服务失败。 | 检查powermgr进程是否正常运行。 |
| ERR_FREQUENT_FUNCTION_CALL | 功能调用过于频繁。 | 等待一段时间后重试。 |

### 示例代码

- 默认休眠：

    ```bash
    ohos-powerManager suspend
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"command":"suspend","reason":"application","immediately":false}}
    ```

- 立即休眠：

    ```bash
    ohos-powerManager suspend --immediately
    ```

## 唤醒命令（wakeup）

### 场景介绍

wakeup命令用于唤醒设备并点亮屏幕，适用于从休眠状态恢复设备的场景。支持自定义唤醒详情描述。

### 命令格式

```bash
ohos-powerManager wakeup [--detail <string>]
```

`--detail`为可选参数，用于指定唤醒详情描述。命令执行成功后，返回唤醒命令名称、触发原因和详情信息。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。需要`ohos.permission.POWER_MANAGER`权限。
- **参数约束**：`--detail`为可选参数，值为字符串类型。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --detail | string | 否 | 唤醒详情描述，如`user pressed power key`。 |
| --help | flag | 否 | 显示wakeup子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | 权限被拒绝。 | 确保调用方具有`ohos.permission.POWER_MANAGER`权限。 |
| ERR_CONNECTION_FAIL | 连接电源服务失败。 | 检查powermgr进程是否正常运行。 |
| ERR_FREQUENT_FUNCTION_CALL | 功能调用过于频繁。 | 等待一段时间后重试。 |

### 示例代码

- 默认唤醒：

    ```bash
    ohos-powerManager wakeup
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"command":"wakeup","reason":"application","detail":"cli-call"}}
    ```

- 自定义详情唤醒：

    ```bash
    ohos-powerManager wakeup --detail "user pressed power key"
    ```

## 设置电源模式命令（set-power-mode）

### 场景介绍

set-power-mode命令用于设置设备电源模式，支持普通模式（normal）和省电模式（powerSave）切换，适用于需要调整设备功耗策略的场景。

### 命令格式

```bash
ohos-powerManager set-power-mode --mode <mode>
```

`--mode`为必填参数，指定目标电源模式。命令执行成功后，返回设置命令名称和目标模式。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。需要`ohos.permission.POWER_OPTIMIZATION`权限。
- **参数约束**：`--mode`为必填参数，取值必须为`normal`或`powerSave`。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --mode | string | 是 | 电源模式，可选值为`normal`（普通模式）或`powerSave`（省电模式）。 |
| --help | flag | 否 | 显示set-power-mode子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | 权限被拒绝。 | 确保调用方具有`ohos.permission.POWER_OPTIMIZATION`权限。 |
| ERR_CONNECTION_FAIL | 连接电源服务失败。 | 检查powermgr进程是否正常运行。 |
| ERR_POWER_MODE_TRANSIT_FAILED | 电源模式切换失败。 | 检查当前设备状态是否支持目标模式切换。 |
| ERR_PARAM_INVALID | 无效参数。 | 确保`--mode`取值为`normal`或`powerSave`。 |

### 示例代码

- 设置普通模式：

    ```bash
    ohos-powerManager set-power-mode --mode normal
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"command":"set-power-mode","mode":"normal"}}
    ```

- 设置省电模式：

    ```bash
    ohos-powerManager set-power-mode --mode powerSave
    ```

## 覆盖息屏超时命令（override-screen-off-time）

### 场景介绍

override-screen-off-time命令用于覆盖系统默认的息屏超时时间，适用于需要临时调整屏幕关闭时长的场景。

### 命令格式

```bash
ohos-powerManager override-screen-off-time --time <timeout_ms>
```

`--time`为必填参数，指定息屏超时时间。命令执行成功后，返回设置命令名称和超时时间。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。需要`ohos.permission.POWER_MANAGER`权限。
- **参数约束**：`--time`为必填参数，必须为正整数，单位为毫秒。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --time | int | 是 | 息屏超时时间，单位为毫秒，必须为正整数。如30000表示30秒。 |
| --help | flag | 否 | 显示override-screen-off-time子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | 权限被拒绝。 | 确保调用方具有`ohos.permission.POWER_MANAGER`权限。 |
| ERR_CONNECTION_FAIL | 连接电源服务失败。 | 检查powermgr进程是否正常运行。 |
| ERR_PARAM_INVALID | 无效参数。 | 确保`--time`为正整数。 |
| ERR_WRITE_OPERATION_FAILED | 写操作失败。 | 检查电源服务状态后重试。 |

### 示例代码

- 覆盖息屏超时为30秒：

    ```bash
    ohos-powerManager override-screen-off-time --time 30000
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"command":"override-screen-off-time","timeout":30000}}
    ```

- 覆盖息屏超时为5分钟：

    ```bash
    ohos-powerManager override-screen-off-time --time 300000
    ```

## 恢复息屏超时命令（restore-screen-off-time）

### 场景介绍

restore-screen-off-time命令用于恢复系统默认的息屏超时时间，适用于取消之前通过override-screen-off-time命令设置的覆盖值的场景。

### 命令格式

```bash
ohos-powerManager restore-screen-off-time
```

该命令不接受任何参数。命令执行成功后，返回恢复命令名称。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。需要`ohos.permission.POWER_MANAGER`权限。
- **参数约束**：该命令不接受任何参数，传入额外参数将被忽略。
- **前置依赖**：建议先执行过override-screen-off-time命令。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示restore-screen-off-time子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | 权限被拒绝。 | 确保调用方具有`ohos.permission.POWER_MANAGER`权限。 |
| ERR_CONNECTION_FAIL | 连接电源服务失败。 | 检查powermgr进程是否正常运行。 |

### 示例代码

- 恢复默认息屏超时：

    ```bash
    ohos-powerManager restore-screen-off-time
    ```

    输出示例：

    ```json
    {"type":"result","status":"success","data":{"command":"restore-screen-off-time"}}
    ```

电源管理相关API的详细说明请参见[@ohos.power](../reference/apis-basic-services-kit/js-apis-power.md)。
