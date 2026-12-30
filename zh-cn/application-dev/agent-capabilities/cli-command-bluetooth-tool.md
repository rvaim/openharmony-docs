# 蓝牙管理命令（ohos-bluetoothTool）
<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @enjoy_sunshine-->
<!--Designer: @tangjia15-->
<!--Tester: @wangfeng517-->
<!--Adviser: @zhang_yixin13-->

蓝牙管理命令，支持开启、关闭蓝牙以及查询蓝牙状态，适用于蓝牙开关控制和蓝牙状态查询的场景。

## 开启蓝牙命令（enable-bt）

### 场景介绍

enable-bt命令用于开启蓝牙（BLE模式），将蓝牙适配器切换为开启状态。适用于需要在设备上打开蓝牙的场景。

### 命令格式

```bash
ohos-bluetoothTool enable-bt
```

命令执行成功后，蓝牙开启。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.ACCESS_BLUETOOTH权限。
- **服务依赖**：依赖蓝牙服务（BluetoothHostService）正常运行，服务未运行时命令执行失败。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------ | -------- | -------- |
| ERR_BT_ENABLE_FAILED | 开启蓝牙失败，例如蓝牙服务未正常运行、未申请ohos.permission.ACCESS_BLUETOOTH权限或底层开启失败。 | 1.检查蓝牙服务是否正常运行。<br>2.确认已申请ohos.permission.ACCESS_BLUETOOTH权限。<br>3.稍后重试。 |
| ERR_INVALID_COMMAND | 命令不存在。 | 使用`ohos-bluetoothTool --help`查看支持的命令。 |

### 示例代码

- 开启蓝牙：

    ```bash
    ohos-bluetoothTool enable-bt
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"Bluetooth enabled successfully"}}
    ```

## 关闭蓝牙命令（disable-bt）

### 场景介绍

disable-bt命令用于关闭蓝牙，将蓝牙适配器切换为关闭状态。适用于需要关闭蓝牙的场景。

### 命令格式

```bash
ohos-bluetoothTool disable-bt
```

命令执行成功后，蓝牙关闭。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.ACCESS_BLUETOOTH权限。
- **状态约束**：蓝牙处于连接中状态时不支持关闭，命令执行失败。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------ | -------- | -------- |
| ERR_BT_DISABLE_FAILED | 关闭蓝牙失败，例如蓝牙服务未正常运行、蓝牙处于连接中状态或底层关闭失败。 | 1.检查蓝牙服务是否正常运行，并确认当前无蓝牙连接业务。<br>2.稍后重试。 |
| ERR_INVALID_COMMAND | 命令不存在。 | 使用`ohos-bluetoothTool --help`查看支持的命令。 |

### 示例代码

- 关闭蓝牙：

    ```bash
    ohos-bluetoothTool disable-bt
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"Bluetooth disabled successfully"}}
    ```

## 查询蓝牙状态命令（get-state）

### 场景介绍

get-state命令用于查询当前蓝牙开关状态以及经典蓝牙和BLE的启用状态，适用于蓝牙状态诊断场景。

### 命令格式

```bash
ohos-bluetoothTool get-state
```

命令执行成功后，返回蓝牙状态信息。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.ACCESS_BLUETOOTH权限。
- **操作约束**：本命令为只读查询命令，不会修改蓝牙开关状态。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| state | 蓝牙状态名称，取值为STATE_TURNING_ON（正在开启）、STATE_TURN_ON（已开启）、STATE_TURNING_OFF（正在关闭）或STATE_TURN_OFF（已关闭）；状态未知时返回UNKNOWN。 |
| stateCode | 蓝牙状态码，取值为0（正在开启）、1（已开启）、2（正在关闭）或3（已关闭）。 |
| description | 蓝牙状态描述，取值为Enabling、Bluetooth enabled、Disabling或Bluetooth Disabled。 |
| classicBluetooth | 经典蓝牙启用状态，取值为Enabled或Disabled。 |
| ble | BLE启用状态，取值为Enabled或Disabled。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------ | -------- | -------- |
| ERR_INVALID_COMMAND | 命令不存在。 | 使用`ohos-bluetoothTool --help`查看支持的命令。 |

### 示例代码

- 查询蓝牙状态：

    ```bash
    ohos-bluetoothTool get-state
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"state":"STATE_TURN_ON","stateCode":1,"description":"Bluetooth enabled","classicBluetooth":"Enabled","ble":"Enabled"}}
    ```
