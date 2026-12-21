# 振动器控制工具（ohos-vibratorControl）

<!--Kit: Sensor Service Kit-->
<!--Subsystem: Sensors-->
<!--Owner: @maan4-->
<!--Designer: @maan4-->
<!--Tester: @maan4-->
<!--Adviser: @maan4-->

振动器控制工具，支持启动预置振动效果和查询预置振动效果是否受支持，适用于闹钟、通知提醒、充电提示等需要设备触觉反馈的场景。该工具仅支持预置振动效果，不支持自定义振动。工具安装路径为`/system/bin/cli_tool/executable/ohos-vibratorControl`。

## 启动振动命令（startVibrator）

### 场景介绍

startVibrator命令用于触发一次预置振动效果，适用于为设备交互提供触觉反馈的场景。由于不同设备支持的预置效果不同，执行本命令前建议先通过[isSupportEffect](#查询振动效果支持命令issupporteffect)命令确认目标效果受设备支持。

### 命令格式

```bash
ohos-vibratorControl startVibrator --effectId <string>
```

命令执行成功后，设备以指定预置效果开始振动。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请[ohos.permission.VIBRATE](../security/AccessToken/permissions-for-all.md#ohospermissionvibrate)权限（权限级别为normal，授权方式为系统授权）。
- **效果约束**：仅支持预置振动效果，不支持自定义振动；效果是否受支持以设备实际情况为准。
- **参数约束**：--effectId为必填参数，最长256个字符，取值不能以连字符（-）开头。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --effectId | string | 是 | 预置振动效果ID，如haptic.clock.timer。支持`--effectId <value>`和`--effectId=<value>`两种传参格式。 |

常用预置效果ID如下表所示，实际支持情况以设备为准，建议先通过[isSupportEffect](#查询振动效果支持命令issupporteffect)命令查询。

| 效果ID | 说明 |
| -------- | -------- |
| haptic.clock.timer | 计时器振动。 |
| haptic.notice.success | 成功提醒振动。 |
| haptic.notice.fail | 失败提醒振动。 |
| haptic.notice.warning | 警告提醒振动。 |
| haptic.charging | 充电振动。 |
| haptic.long_press.light | 长按轻度振动。 |
| haptic.long_press.medium | 长按中度振动。 |
| haptic.long_press.heavy | 长按重度振动。 |
| haptic.effect.hard | 硬振动。 |
| haptic.effect.soft | 软振动。 |
| haptic.effect.sharp | 锐利振动。 |

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| effectId | 实际启动振动的效果ID。 |
| status | 振动状态，取值为"vibrating"，表示已开始振动。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_VIB_ARG_MISSING | 缺少必填参数--effectId。 | 参考命令帮助：ohos-vibratorControl startVibrator --help。 |
| ERR_VIB_ARG_TOO_LONG | effectId超过256个字符上限。 | 提供较短的效果ID。 |
| ERR_VIB_START_FAILED | 启动振动失败，如效果不受设备支持。 | 先通过isSupportEffect命令查询该效果是否受支持。 |

### 示例代码

- 启动预置振动：

    ```bash
    ohos-vibratorControl startVibrator --effectId haptic.clock.timer
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"effectId":"haptic.clock.timer","status":"vibrating"}}
    ```

- 参数缺失时输出示例：

    ```json
    {"type":"result","status":"failed","errCode":"ERR_VIB_ARG_MISSING","errMsg":"Missing required parameter: --effectId","suggestion":"Run 'ohos-vibratorControl startVibrator --help' for usage details"}
    ```

## 查询振动效果支持命令（isSupportEffect）

### 场景介绍

isSupportEffect命令用于查询指定的预置振动效果是否受设备支持，返回布尔型查询结果。可在执行[startVibrator](#启动振动命令startvibrator)命令前调用，以确认目标效果可用。

### 命令格式

```bash
ohos-vibratorControl isSupportEffect --effectId <string>
```

命令执行成功后，返回指定效果的受支持状态。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；本命令无权限要求。
- **参数约束**：--effectId为必填参数，最长256个字符，取值不能以连字符（-）开头。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --effectId | string | 是 | 待查询的预置振动效果ID，如haptic.clock.timer。支持`--effectId <value>`和`--effectId=<value>`两种传参格式。 |

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| effectId | 查询的效果ID。 |
| isSupported | 效果是否受设备支持，true表示受支持，false表示不受支持。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_VIB_ARG_MISSING | 缺少必填参数--effectId。 | 参考命令帮助：ohos-vibratorControl isSupportEffect --help。 |
| ERR_VIB_ARG_TOO_LONG | effectId超过256个字符上限。 | 提供较短的效果ID。 |
| ERR_VIB_QUERY_FAILED | 查询效果支持情况失败。 | 检查效果ID格式后重试。 |

### 示例代码

- 查询预置效果是否受支持：

    ```bash
    ohos-vibratorControl isSupportEffect --effectId haptic.clock.timer
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"effectId":"haptic.clock.timer","isSupported":true}}
    ```

- 查询不支持的效果输出示例：

    ```json
    {"type":"result","status":"success","data":{"effectId":"haptic.custom.effect","isSupported":false}}
    ```

## help

查看工具帮助信息，包括命令列表、参数说明和示例；也可查看指定子命令的详细帮助。

```bash
# 查看通用帮助
ohos-vibratorControl --help
ohos-vibratorControl help

# 查看子命令帮助
ohos-vibratorControl startVibrator --help
ohos-vibratorControl isSupportEffect --help
```

查看不存在的子命令帮助时，返回ERR_VIB_INVALID_COMMAND错误码，处理建议为运行`ohos-vibratorControl --help`查看可用命令列表。
