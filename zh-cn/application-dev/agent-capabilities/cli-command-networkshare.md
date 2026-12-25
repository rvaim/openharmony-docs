# 网络共享管理工具（ohos-networkShare）

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

网络共享管理工具，支持查询设备是否支持网络共享、查询当前网络共享状态，以及启动和停止指定类型的网络共享（WiFi热点、USB共享、蓝牙共享），适用于管理设备网络共享的场景。该工具仅限系统调用者使用，不支持普通应用调用。可通过`ohos-networkShare --help`查看工具支持的全部子命令。

## 查询设备是否支持网络共享命令（is-supported）

### 场景介绍

is-supported命令用于查询当前设备是否支持网络共享能力。

### 命令格式

```bash
ohos-networkShare is-supported
```

命令执行成功后，返回当前设备是否支持网络共享。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.cli.GET_HOTSPOT权限。
- **调用者约束**：仅系统调用者可用，不支持普通应用调用。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| supported | 设备是否支持网络共享。true表示支持，false表示不支持。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_NET_INTERNAL_ERROR | 1.权限不足。<br>2.非系统调用者调用。<br>3.查询设备是否支持网络共享失败。 | 1.申请ohos.permission.cli.GET_HOTSPOT权限。<br>2.确认由系统进程调用本命令。<br>3.确保设备支持网络共享能力后重试。 |

### 示例代码

- 查询设备是否支持网络共享：

    ```bash
    ohos-networkShare is-supported
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"supported":true}}
    ```

## 查询网络共享状态命令（is-sharing）

### 场景介绍

is-sharing命令用于查询当前设备是否处于网络共享状态，共享状态包含WiFi热点、USB共享和蓝牙共享。

### 命令格式

```bash
ohos-networkShare is-sharing
```

命令执行成功后，返回当前是否处于网络共享状态。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.cli.GET_HOTSPOT权限。
- **调用者约束**：仅系统调用者可用，不支持普通应用调用。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| sharing | 当前是否处于网络共享状态。true表示共享中，false表示未共享。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_NET_INTERNAL_ERROR | 1.权限不足。<br>2.非系统调用者调用。<br>3.查询网络共享状态失败。 | 1.申请ohos.permission.cli.GET_HOTSPOT权限。<br>2.确认由系统进程调用本命令。<br>3.稍后重试。 |

### 示例代码

- 查询网络共享状态：

    ```bash
    ohos-networkShare is-sharing
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"sharing":true}}
    ```

## 启动网络共享命令（start）

### 场景介绍

start命令用于启动指定类型的网络共享。

### 命令格式

```bash
ohos-networkShare start --type <wifi|usb|bluetooth>
```

命令执行成功后，指定类型的网络共享被启动。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.cli.SET_HOTSPOT权限。
- **调用者约束**：仅系统调用者可用，不支持普通应用调用。
- **参数约束**：`--type`为必选参数，取值仅支持`wifi`、`usb`、`bluetooth`。

### 参数说明

| 参数名 | 说明 |
| ------ | ---- |
| `--type <type>` | 必选，网络共享类型。取值：wifi（WiFi热点）、usb（USB共享）、bluetooth（蓝牙共享）。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少必选参数`--type`。 | 提供`--type`参数，例如：ohos-networkShare start --type wifi。 |
| ERR_ARG_INVALID | 参数值无效。 | 确认`--type`取值为wifi、usb或bluetooth。 |
| ERR_NET_INTERNAL_ERROR | 1.权限不足。<br>2.非系统调用者调用。<br>3.启动网络共享失败。 | 1.申请ohos.permission.cli.SET_HOTSPOT权限。<br>2.确认由系统进程调用本命令。<br>3.检查设备是否支持该共享类型后重试。 |

### 示例代码

- 启动WiFi热点共享：

    ```bash
    ohos-networkShare start --type wifi
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"Network sharing started successfully","type":"wifi"}}
    ```

## 停止网络共享命令（stop）

### 场景介绍

stop命令用于停止指定类型的网络共享。

### 命令格式

```bash
ohos-networkShare stop --type <wifi|usb|bluetooth>
```

命令执行成功后，指定类型的网络共享被停止。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.cli.SET_HOTSPOT权限。
- **调用者约束**：仅系统调用者可用，不支持普通应用调用。
- **参数约束**：`--type`为必选参数，取值仅支持`wifi`、`usb`、`bluetooth`。

### 参数说明

| 参数名 | 说明 |
| ------ | ---- |
| `--type <type>` | 必选，网络共享类型。取值：wifi（WiFi热点）、usb（USB共享）、bluetooth（蓝牙共享）。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少必选参数`--type`。 | 提供`--type`参数，例如：ohos-networkShare stop --type wifi。 |
| ERR_ARG_INVALID | 参数值无效。 | 确认`--type`取值为wifi、usb或bluetooth。 |
| ERR_NET_INTERNAL_ERROR | 1.权限不足。<br>2.非系统调用者调用。<br>3.停止网络共享失败。 | 1.申请ohos.permission.cli.SET_HOTSPOT权限。<br>2.确认由系统进程调用本命令。<br>3.确认指定类型的网络共享处于开启状态后重试。 |

### 示例代码

- 停止WiFi热点共享：

    ```bash
    ohos-networkShare stop --type wifi
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"Network sharing stopped successfully","type":"wifi"}}
    ```
