# 位置服务命令（ohos-location）
<!--Kit: Location Kit-->
<!--Subsystem: Location-->
<!--Owner: @liu-binjun-->
<!--Designer: @liu-binjun-->
<!--Tester: @mhy123456789-->
<!--Adviser: @RayShih-->

`ohos-location` 是位置服务提供的命令行工具（CLI），支持查询和控制系统位置开关，以及获取设备的缓存位置或实时位置。工具安装路径为`/system/bin/cli_tool/executable/ohos-location`，自API版本26.0.0起支持，执行结果以JSON格式返回。

调用方式详见[实现CLI调用](cli-invocation-guide.md)，权限申请详见[申请CLI访问权限](cli-permission-guide.md)。返回结果的公共封装字段（`type`、`status`、`data`、`errCode`、`errMsg`、`suggestion`）遵循[CLI命令规范](cli-command-specification.md#数据返回规范)。

子命令与权限速查表如下：

| 子命令 | 功能 | 所需权限 |
| -------- | -------- | -------- |
| help | 查看工具或子命令帮助 | 无 |
| is-enabled | 查询位置开关状态 | 无 |
| enable | 开启位置开关 | ohos.permission.cli.CONTROL_LOCATION_SWITCH |
| disable | 关闭位置开关 | ohos.permission.cli.CONTROL_LOCATION_SWITCH |
| get-last-approximate-location | 获取缓存粗略位置 | ohos.permission.APPROXIMATELY_LOCATION |
| get-last-precise-location | 获取缓存精确位置 | ohos.permission.LOCATION、ohos.permission.APPROXIMATELY_LOCATION |
| get-current-approximate-location | 获取当前粗略位置 | ohos.permission.APPROXIMATELY_LOCATION |
| get-current-precise-location | 获取当前精确位置 | ohos.permission.LOCATION、ohos.permission.APPROXIMATELY_LOCATION |

## 位置信息字段说明

`get-last-approximate-location`、`get-last-precise-location`、`get-current-approximate-location`、`get-current-precise-location`执行成功时，`data`字段为一个位置信息对象，字段说明如下：

| 字段 | 类型 | 说明 |
| -------- | -------- | -------- |
| latitude | number | 纬度，单位：度（°），取值范围 `-90`~`90`，仅支持 WGS-84 坐标系。正值表示北纬，负值表示南纬。 |
| longitude | number | 经度，单位：度（°），取值范围 `-180`~`180`，仅支持 WGS-84 坐标系。正值表示东经，负值表示西经。 |
| altitude | number | 椭球高（相对 WGS-84 椭球面的高度），单位：米（m）。 |
| accuracy | number | 水平精度，单位：米（m）。 |
| speed | number | 速度，单位：米/秒（m/s）。 |
| direction | number | 航向，单位：度（°），取值范围 `0`~`360`。 |
| timeStamp | number | 位置时间戳（UTC，自 Unix 纪元起的毫秒数），单位：毫秒（ms）。 |
| timeSinceBoot | number | 自本次开机到获取位置成功经过的时间，单位：纳秒（ns）。 |
| isFromMock | number | 是否来自模拟位置。`0`：否；`1`：是。 |
| sourceType | number | 定位结果来源。`1`：GNSS；`2`：NETWORK（网络定位）；`3`：INDOOR（室内高精度定位）；`4`：RTK（室外高精度定位）。 |
| altitudeAccuracy | number | 高度精度，单位：米（m）。 |
| speedAccuracy | number | 速度精度，单位：米/秒（m/s）。 |
| directionAccuracy | number | 航向精度，单位：度（°），取值范围 `0`~`360`。 |
| uncertaintyOfTimeSinceBoot | number | 从开机到获取位置所经过的时间的不确定度，单位：纳秒（ns）。 |

## 查看帮助命令（help）

### 场景介绍

用于查看工具整体帮助或单个子命令帮助。

### 命令格式

```bash
# 查看工具整体帮助
ohos-location --help

# 查看指定子命令帮助
ohos-location <command> --help
```

未指定任何命令直接执行`ohos-location`时，默认输出工具整体帮助。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；本命令不涉及`ohos.permission`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| command | string | 否 | 子命令名称。缺省时显示工具整体帮助；填写时显示该子命令的详细帮助。 |
| --help | flag | 否 | 显示工具整体帮助或指定子命令的帮助信息。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| INVALID_COMMAND | 未知的子命令名称。该错误码为工具级错误码（help命令专用），无ERR_前缀。 | 执行`ohos-location --help`查看可用子命令。 |

### 示例代码

查看工具整体帮助：

```bash
ohos-location --help
```

查看子命令帮助：

```bash
ohos-location get-current-approximate-location --help
```

## 查询位置开关状态（is-enabled）

### 场景介绍

用于判断当前用户下位置服务是否已经开启。

### 命令格式

```bash
ohos-location is-enabled
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；本命令不涉及`ohos.permission`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示`is-enabled`子命令的帮助信息。 |

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回字段 | 说明 |
| -------- | -------- |
| isEnabled | `true`：位置开关已开启；`false`：位置开关已关闭。 |

### 错误码

本命令无业务错误码。参数非法或位置服务异常时返回公共错误码，返回结果字段详见[CLI命令规范](cli-command-specification.md#数据返回规范)。

### 示例代码

```bash
ohos-location is-enabled
```

成功输出示例：

```json
{
  "type": "result",
  "status": "success",
  "data": {
    "isEnabled": true
  }
}
```

## 启用位置开关（enable）

### 场景介绍

用于开启设备的位置开关，可指定多用户场景下的系统账号ID。若位置开关已开启，再次执行本命令仍返回成功，`isEnabled`固定为`true`（幂等）。

### 命令格式

```bash
ohos-location enable [--userId <userId>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请[ohos.permission.cli.CONTROL_LOCATION_SWITCH](../security/AccessToken/permissions-for-system-apps-user.md#ohospermissionclicontrol_location_switch)权限（权限级别为system_core，授权方式为用户授权，支持通过ACL跨级别申请），权限申请与配置详见[申请CLI访问权限](cli-permission-guide.md)。
- **参数约束**：`--userId`取值范围为`-1`或`0`~`999`。由于参数值不能以连字符（`-`）开头，传入`-1`时需使用`--userId=-1`格式。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --userId | integer | 否 | 系统账号ID，取值范围 `-1` 或 `0`~`999`，默认 `-1` 表示当前用户。支持`--userId <userId>`和`--userId=<userId>`两种传参格式；传入 `-1` 时使用`--userId=-1`。 |
| --help | flag | 否 | 显示`enable`子命令的帮助信息。 |

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回字段 | 说明 |
| -------- | -------- |
| isEnabled | 操作完成后的位置开关状态，固定为 `true`。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--userId`超出有效范围（小于 `-1` 或大于 `999`）。 | 使用 `-1` 或 `0`~`999` 范围内的整数；传入 `-1` 时使用`--userId=-1`格式。 |
| ERR_INVALID_ARGUMENTS | 参数格式异常，如`--userId`不是整数或缺少参数值。 | 检查参数格式，确保`--userId`后传入整数。 |
| ERR_LOC_ENABLE_FAIL | 开启位置开关失败。 | 检查位置服务是否正常、权限是否满足。 |

### 示例代码

```bash
# 为当前用户开启位置开关
ohos-location enable

# 为指定用户开启位置开关
ohos-location enable --userId 100
```

成功输出示例：

```json
{
  "type": "result",
  "status": "success",
  "data": {
    "isEnabled": true
  }
}
```

## 禁用位置开关（disable）

### 场景介绍

用于关闭设备的位置开关，可指定多用户场景下的系统账号ID。若位置开关已关闭，再次执行本命令仍返回成功，`isEnabled`固定为`false`（幂等）。

### 命令格式

```bash
ohos-location disable [--userId <userId>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请[ohos.permission.cli.CONTROL_LOCATION_SWITCH](../security/AccessToken/permissions-for-system-apps-user.md#ohospermissionclicontrol_location_switch)权限（权限级别为system_core，授权方式为用户授权，支持通过ACL跨级别申请），权限申请与配置详见[申请CLI访问权限](cli-permission-guide.md)。
- **参数约束**：`--userId`取值范围为`-1`或`0`~`999`。由于参数值不能以连字符（`-`）开头，传入`-1`时需使用`--userId=-1`格式。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --userId | integer | 否 | 系统账号ID，取值范围 `-1` 或 `0`~`999`，默认 `-1` 表示当前用户。支持`--userId <userId>`和`--userId=<userId>`两种传参格式；传入 `-1` 时使用`--userId=-1`。 |
| --help | flag | 否 | 显示`disable`子命令的帮助信息。 |

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回字段 | 说明 |
| -------- | -------- |
| isEnabled | 操作完成后的位置开关状态，固定为 `false`。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--userId`超出有效范围（小于 `-1` 或大于 `999`）。 | 使用 `-1` 或 `0`~`999` 范围内的整数；传入 `-1` 时使用`--userId=-1`格式。 |
| ERR_INVALID_ARGUMENTS | 参数格式异常，如`--userId`不是整数或缺少参数值。 | 检查参数格式，确保`--userId`后传入整数。 |
| ERR_LOC_DISABLE_FAIL | 关闭位置开关失败。 | 检查位置服务是否正常、权限是否满足。 |

### 示例代码

```bash
# 为当前用户关闭位置开关
ohos-location disable

# 为指定用户关闭位置开关
ohos-location disable --userId 100
```

成功输出示例：

```json
{
  "type": "result",
  "status": "success",
  "data": {
    "isEnabled": false
  }
}
```

## 获取缓存粗略位置（get-last-approximate-location）

### 场景介绍

用于获取系统最后一次缓存的模糊位置（精确度约为5公里）。本命令读取缓存结果，不发起实时定位请求；返回结果的新鲜度取决于系统最近一次定位的时间。

### 命令格式

```bash
ohos-location get-last-approximate-location
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请[ohos.permission.APPROXIMATELY_LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionapproximately_location)权限（权限级别为normal，授权方式为用户授权）。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示`get-last-approximate-location`子命令的帮助信息。 |

### 返回结果说明

返回结果中`data`字段为一个位置信息对象，字段说明详见[位置信息字段说明](#位置信息字段说明)。

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_LOC_GET_LAST_LOCATION_FAIL | 获取缓存位置失败。 | 确认位置开关已开启、权限已授予、位置服务正常，且系统中已有缓存定位结果。 |

### 示例代码

```bash
ohos-location get-last-approximate-location
```

成功输出示例：

```json
{
  "type": "result",
  "status": "success",
  "data": {
    "latitude": 39.9042,
    "longitude": 116.4074,
    "altitude": 50.5,
    "accuracy": 10.0,
    "speed": 0,
    "direction": 0,
    "timeStamp": 1704067200000,
    "timeSinceBoot": 123456789,
    "isFromMock": 0,
    "sourceType": 1,
    "altitudeAccuracy": 0,
    "speedAccuracy": 0,
    "directionAccuracy": 0,
    "uncertaintyOfTimeSinceBoot": 0
  }
}
```

## 获取缓存精确位置（get-last-precise-location）

### 场景介绍

用于获取系统最后一次缓存的精确位置（精确度可达米级）。本命令读取缓存结果，不发起实时定位请求；返回结果的新鲜度取决于系统最近一次定位的时间。

### 命令格式

```bash
ohos-location get-last-precise-location
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需同时申请[ohos.permission.LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionlocation)和[ohos.permission.APPROXIMATELY_LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionapproximately_location)权限（权限级别均为normal，授权方式均为用户授权）。`ohos.permission.LOCATION`无法单独申请。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示`get-last-precise-location`子命令的帮助信息。 |

### 返回结果说明

返回结果中`data`字段为一个位置信息对象，字段说明详见[位置信息字段说明](#位置信息字段说明)。

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_LOC_GET_LAST_LOCATION_FAIL | 获取缓存位置失败。 | 确认位置开关已开启、权限已授予、位置服务正常，且系统中已有缓存定位结果。 |

### 示例代码

```bash
ohos-location get-last-precise-location
```

成功输出示例：

```json
{
  "type": "result",
  "status": "success",
  "data": {
    "latitude": 39.9042,
    "longitude": 116.4074,
    "altitude": 50.5,
    "accuracy": 5.0,
    "speed": 0,
    "direction": 0,
    "timeStamp": 1704067200000,
    "timeSinceBoot": 123456789,
    "isFromMock": 0,
    "sourceType": 1,
    "altitudeAccuracy": 0,
    "speedAccuracy": 0,
    "directionAccuracy": 0,
    "uncertaintyOfTimeSinceBoot": 0
  }
}
```

## 获取当前粗略位置（get-current-approximate-location）

### 场景介绍

发起一次实时定位请求，获取模糊位置（精确度约为5公里），并在`--timeout`指定的超时时间内阻塞等待结果。超时仍未获取到结果时返回定位失败。

### 命令格式

```bash
ohos-location get-current-approximate-location [--priority <accuracy|speed>] [--timeout <ms>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请[ohos.permission.APPROXIMATELY_LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionapproximately_location)权限（权限级别为normal，授权方式为用户授权）。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --priority | string | 否 | 定位优先级：`accuracy`（精度优先，默认）或`speed`（速度优先）。其他取值按`accuracy`处理。 |
| --timeout | integer | 否 | 等待定位结果的超时时间（毫秒），取值范围 `1000`~`10000`，默认 `2000`。 |
| --help | flag | 否 | 显示`get-current-approximate-location`子命令的帮助信息。 |

### 返回结果说明

返回结果中`data`字段为一个位置信息对象，字段说明详见[位置信息字段说明](#位置信息字段说明)。

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--timeout`超出 `1000`~`10000` 范围。 | 调整`--timeout`取值至 `1000`~`10000`。 |
| ERR_INVALID_ARGUMENTS | 参数格式异常，如`--timeout`不是整数或缺少参数值。 | 检查参数格式，确保`--timeout`后传入整数。 |
| ERR_LOC_GET_CURRENT_LOCATION_FAIL | 启动定位失败，或等待定位结果超时。 | 确认位置开关已开启、权限已授予、位置服务正常，并适当增大`--timeout`。 |

### 示例代码

```bash
# 使用默认参数（accuracy、2000ms）
ohos-location get-current-approximate-location

# 精度优先、等待 5 秒
ohos-location get-current-approximate-location --priority accuracy --timeout 5000

# 速度优先
ohos-location get-current-approximate-location --priority speed --timeout 3000
```

成功输出示例：

```json
{
  "type": "result",
  "status": "success",
  "data": {
    "latitude": 39.9042,
    "longitude": 116.4074,
    "altitude": 50.5,
    "accuracy": 10.0,
    "timeStamp": 1704067200000,
    "timeSinceBoot": 123456789,
    "isFromMock": 0,
    "sourceType": 1,
    "speed": 0,
    "direction": 0,
    "altitudeAccuracy": 0,
    "speedAccuracy": 0,
    "directionAccuracy": 0,
    "uncertaintyOfTimeSinceBoot": 0
  }
}
```

失败输出示例：

```json
{
  "type": "result",
  "status": "failed",
  "errCode": "ERR_LOC_GET_CURRENT_LOCATION_FAIL",
  "errMsg": "Failed to get current location.",
  "suggestion": "Check whether the location switch is enabled, the permission is granted, and the location service is running properly."
}
```

## 获取当前精确位置（get-current-precise-location）

### 场景介绍

发起一次实时定位请求，获取精确位置（精确度可达米级），并在`--timeout`指定的超时时间内阻塞等待结果。超时仍未获取到结果时返回定位失败。

### 命令格式

```bash
ohos-location get-current-precise-location [--priority <accuracy|speed>] [--timeout <ms>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需同时申请[ohos.permission.LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionlocation)和[ohos.permission.APPROXIMATELY_LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionapproximately_location)权限（权限级别均为normal，授权方式均为用户授权）。`ohos.permission.LOCATION`无法单独申请。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --priority | string | 否 | 定位优先级：`accuracy`（精度优先，默认）或`speed`（速度优先）。其他取值按`accuracy`处理。 |
| --timeout | integer | 否 | 等待定位结果的超时时间（毫秒），取值范围 `1000`~`10000`，默认 `2000`。 |
| --help | flag | 否 | 显示`get-current-precise-location`子命令的帮助信息。 |

### 返回结果说明

返回结果中`data`字段为一个位置信息对象，字段说明详见[位置信息字段说明](#位置信息字段说明)。

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--timeout`超出 `1000`~`10000` 范围。 | 调整`--timeout`取值至 `1000`~`10000`。 |
| ERR_INVALID_ARGUMENTS | 参数格式异常，如`--timeout`不是整数或缺少参数值。 | 检查参数格式，确保`--timeout`后传入整数。 |
| ERR_LOC_GET_CURRENT_LOCATION_FAIL | 启动定位失败，或等待定位结果超时。 | 确认位置开关已开启、权限已授予、位置服务正常，并适当增大`--timeout`。 |

### 示例代码

```bash
ohos-location get-current-precise-location --priority accuracy --timeout 5000
```

成功输出示例：

```json
{
  "type": "result",
  "status": "success",
  "data": {
    "latitude": 39.9042,
    "longitude": 116.4074,
    "altitude": 50.5,
    "accuracy": 5.0,
    "timeStamp": 1704067200000,
    "timeSinceBoot": 123456789,
    "isFromMock": 0,
    "sourceType": 1,
    "speed": 0,
    "direction": 0,
    "altitudeAccuracy": 0,
    "speedAccuracy": 0,
    "directionAccuracy": 0,
    "uncertaintyOfTimeSinceBoot": 0
  }
}
```
