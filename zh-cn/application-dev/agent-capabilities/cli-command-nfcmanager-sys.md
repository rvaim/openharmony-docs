# NFC管理命令（ohos-nfcManager）（仅对系统应用开放）
<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @yh1719-->
<!--Designer: @wenxiaolin-->
<!--Tester: @zs_111-->
<!--Adviser: @zhang_yixin13-->

NFC管理工具，支持查询和控制设备NFC功能状态，适用于NFC状态查询、开关控制以及运维巡检等场景。

## 查询NFC状态命令（get-state）

### 场景介绍

get-state命令用于查询设备当前NFC功能状态，返回状态名称及对应的状态码。可用于运维巡检或开关操作后的状态确认。

### 命令格式

```bash
ohos-nfcManager get-state
```

命令执行成功后，返回当前NFC状态。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **状态约束**：NFC服务需处于正常运行状态，否则命令返回错误。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| state | NFC当前状态名称，取值见[NFC状态码说明](#nfc状态码说明)。 |
| code | NFC当前状态对应的数字状态码。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| E_NFC_SA_UNAVAILABLE | NFC服务不可用。 | 检查NFC服务是否正常运行，可使用`ohos-nfcManager is-available`命令验证。 |
| E_NFC_OPERATION_FAILED | NFC操作失败。 | 稍后重试，或检查NFC服务是否正常运行。 |
| E_INVALID_ACTION | 非法的命令操作。 | 检查命令参数是否正确。 |
| E_TIMEOUT | 操作超时（15秒）。 | 稍后重试，或检查NFC服务是否正常运行。 |

### 示例代码

- 查询NFC状态：

    ```bash
    ohos-nfcManager get-state
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"state":"on","code":3}}
    ```

## 开启NFC命令（turn-on）

### 场景介绍

turn-on命令用于开启设备NFC功能。命令触发开启动作后立即返回，实际状态可再次通过[get-state](#查询nfc状态命令get-state)命令查询确认。

### 命令格式

```bash
ohos-nfcManager turn-on
```

命令执行成功后，设备开始开启NFC功能。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **状态约束**：NFC服务需处于正常运行状态，否则命令返回错误。
- **幂等约束**：重复调用不会产生额外副作用，已在开启流程中时重复调用返回当前状态。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| status | 操作状态，开启时返回`turning_on`。 |
| message | 操作结果描述信息，例如`NFC is turning on`。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| E_NFC_SA_UNAVAILABLE | NFC服务不可用。 | 检查NFC服务是否正常运行，可使用`ohos-nfcManager is-available`命令验证。 |
| E_NFC_OPERATION_FAILED | NFC操作失败。 | 稍后重试，或检查NFC服务是否正常运行。 |
| E_INVALID_ACTION | 非法的命令操作。 | 检查命令参数是否正确。 |
| E_TIMEOUT | 操作超时（15秒）。 | 稍后重试，或检查NFC服务是否正常运行。 |

### 示例代码

- 开启NFC：

    ```bash
    ohos-nfcManager turn-on
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"status":"turning_on","message":"NFC is turning on"}}
    ```

## 关闭NFC命令（turn-off）

### 场景介绍

turn-off命令用于关闭设备NFC功能。命令触发关闭动作后立即返回，实际状态可再次通过[get-state](#查询nfc状态命令get-state)命令查询确认。

### 命令格式

```bash
ohos-nfcManager turn-off
```

命令执行成功后，设备开始关闭NFC功能。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **状态约束**：NFC服务需处于正常运行状态，否则命令返回错误。
- **幂等约束**：重复调用不会产生额外副作用，已在关闭流程中时重复调用返回当前状态。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| status | 操作状态，关闭时返回`turning_off`。 |
| message | 操作结果描述信息，例如`NFC is turning off`。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| E_NFC_SA_UNAVAILABLE | NFC服务不可用。 | 检查NFC服务是否正常运行，可使用`ohos-nfcManager is-available`命令验证。 |
| E_NFC_OPERATION_FAILED | NFC操作失败。 | 稍后重试，或检查NFC服务是否正常运行。 |
| E_INVALID_ACTION | 非法的命令操作。 | 检查命令参数是否正确。 |
| E_TIMEOUT | 操作超时（15秒）。 | 稍后重试，或检查NFC服务是否正常运行。 |

### 示例代码

- 关闭NFC：

    ```bash
    ohos-nfcManager turn-off
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"status":"turning_off","message":"NFC is turning off"}}
    ```

## 查询设备NFC支持情况命令（is-available）

### 场景介绍

is-available命令用于检查设备是否支持NFC功能，适用于在执行开关或状态查询前确认设备能力。

### 命令格式

```bash
ohos-nfcManager is-available
```

命令执行成功后，返回设备是否支持NFC。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| available | 设备是否支持NFC，`true`表示支持，`false`表示不支持。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| E_NFC_SA_UNAVAILABLE | NFC服务不可用。 | 检查NFC服务是否正常运行。 |
| E_NFC_OPERATION_FAILED | NFC操作失败。 | 稍后重试，或检查NFC服务是否正常运行。 |
| E_INVALID_ACTION | 非法的action参数。 | 检查命令参数是否正确。 |
| E_TIMEOUT | 操作超时（15秒）。 | 稍后重试，或检查NFC服务是否正常运行。 |

### 示例代码

- 查询设备NFC支持情况：

    ```bash
    ohos-nfcManager is-available
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"available":true}}
    ```

## NFC状态码说明

get-state命令返回的`code`字段与`state`字段对应关系如下：

| 状态码 | 状态名称 | 说明 |
| -------- | -------- | -------- |
| 1 | off | NFC已关闭。 |
| 2 | turning_on | NFC正在开启。 |
| 3 | on | NFC已开启。 |
| 4 | turning_off | NFC正在关闭。 |