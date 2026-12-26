# 星闪管理命令（ohos-nearlinkControl）（仅对系统应用开放）
<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @CCCZKing-->
<!--Designer: @lilong32; @CCCZKing-->
<!--Tester: @zhangjiaji111-->
<!--Adviser: @zhang_yixin13-->

星闪管理命令，支持启用和禁用星闪（NearLink）功能，适用于控制星闪开关的场景。

## 启用星闪命令（enable）

### 场景介绍

enable命令用于启用星闪功能，支持通过--autoConnPolicy参数指定启用后的自动连接策略。适用于需要打开星闪并进行设备自动回连管理的场景。

### 命令格式

```bash
ohos-nearlinkControl enable [--autoConnPolicy <number>]
```

命令执行成功后，星闪功能开启。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.ACCESS_NEARLINK和ohos.permission.MANAGE_NEARLINK权限。
- **设备能力约束**：设备需支持星闪功能，否则命令执行失败并返回ERR_NL_API_NOT_SUPPORT。
- **状态约束**：星闪已开启时，不支持重复执行启用命令。
- **参数约束**：--autoConnPolicy取值仅支持0、1、2，传入其他值返回ERR_NL_INVALID_PARAM。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| ------ | -------- | -------- | -------- |
| --autoConnPolicy | integer | 否 | 自动连接策略，默认值为0。取值说明：0表示AUTO_CONN_GENERAL（默认策略，启用后正常自动回连）；1表示AUTO_CONN_EXCEPT_AUDIO_DEVICES（不回连音频设备）；2表示AUTO_CONN_EXCEPT_USER_DISCONNECTED_DEVICES（不回连用户主动断连的设备）。 |

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| message | 启用结果提示信息，启用成功时为“NearLink enabled successfully, autoConnPolicy: X”，其中X为本次生效的自动连接策略。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------ | -------- | -------- |
| ERR_NL_PERMISSION_DENIED | 权限不足，未申请ohos.permission.ACCESS_NEARLINK或ohos.permission.MANAGE_NEARLINK权限。 | 在module.json5中申请所需权限并确保已授权。 |
| ERR_NL_INVALID_PARAM | 参数无效，例如autoConnPolicy取值不在0~2范围内。 | 检查参数取值，--autoConnPolicy仅支持0、1、2。 |
| ERR_NL_API_NOT_SUPPORT | 设备不支持星闪功能。 | 确认设备支持星闪功能。 |
| ERR_NL_SERVICE_DISCONNECTED | 星闪服务不可用或已断开。 | 确认星闪服务正常运行，可尝试重启设备。 |
| ERR_NL_INTERNAL_ERROR | 星闪服务内部错误。 | 稍后重试或重启设备。 |
| ERR_NL_UNKNOWN | 未知错误。 | 查看errMsg中的具体错误码并检查系统日志。 |
| ERR_NL_INVALID_COMMAND | 命令不存在。 | 使用`ohos-nearlinkControl --help`查看支持的命令。 |

### 示例代码

- 启用星闪（使用默认策略）：

    ```bash
    ohos-nearlinkControl enable
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"NearLink enabled successfully, autoConnPolicy: 0"}}
    ```

- 启用星闪（不回连音频设备）：

    ```bash
    ohos-nearlinkControl enable --autoConnPolicy 1
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"NearLink enabled successfully, autoConnPolicy: 1"}}
    ```

## 禁用星闪命令（disable）

### 场景介绍

disable命令用于禁用星闪功能。适用于需要关闭星闪开关的场景。

### 命令格式

```bash
ohos-nearlinkControl disable
```

命令执行成功后，星闪功能关闭。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.ACCESS_NEARLINK和ohos.permission.MANAGE_NEARLINK权限。
- **设备能力约束**：设备需支持星闪功能，否则命令执行失败并返回ERR_NL_API_NOT_SUPPORT。
- **状态约束**：星闪已关闭时，不支持重复执行禁用命令。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| message | 禁用结果提示信息，禁用成功时为“NearLink disabled successfully”。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------ | -------- | -------- |
| ERR_NL_PERMISSION_DENIED | 权限不足，未申请ohos.permission.ACCESS_NEARLINK或ohos.permission.MANAGE_NEARLINK权限。 | 在module.json5中申请所需权限并确保已授权。 |
| ERR_NL_API_NOT_SUPPORT | 设备不支持星闪功能。 | 确认设备支持星闪功能。 |
| ERR_NL_SERVICE_DISCONNECTED | 星闪服务不可用或已断开。 | 确认星闪服务正常运行，可尝试重启设备。 |
| ERR_NL_INTERNAL_ERROR | 星闪服务内部错误。 | 稍后重试或重启设备。 |
| ERR_NL_UNKNOWN | 未知错误。 | 查看errMsg中的具体错误码并检查系统日志。 |
| ERR_NL_INVALID_COMMAND | 命令不存在。 | 使用`ohos-nearlinkControl --help`查看支持的命令。 |

### 示例代码

- 禁用星闪：

    ```bash
    ohos-nearlinkControl disable
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"NearLink disabled successfully"}}
    ```
