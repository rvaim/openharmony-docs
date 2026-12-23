# 位置服务命令 （ohos-location）
<!--Kit: Location Kit-->
<!--Subsystem: Location-->
<!--Owner: @liu-binjun-->
<!--Designer: @liu-binjun-->
<!--Tester: @mhy123456789-->
<!--Adviser: @RayShih-->

`ohos-location` 是位置服务提供的命令行工具，用于查询位置开关、启用/禁用位置开关、获取缓存位置以及获取当前位置。本文档按子命令说明调用方式、约束、参数、返回字段、错误码与示例。

## 查看帮助命令（help）

### 场景介绍

用于查看工具整体帮助或单个子命令帮助。

### 命令格式

```bash
ohos-location help
ohos-location <command> --help
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| command | string | 否 | 子命令名称。缺省时显示总帮助；填写时显示该子命令的详细帮助。|

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| INVALID_COMMAND | 未知的子命令名称。该错误码为工具级错误码（help命令专用），无ERR_前缀。 | 执行`ohos-location help`查看可用子命令。 |

### 示例代码

```bash
ohos-location --help
ohos-location get-current-approximate-location --help
```

---

## 查询位置开关状态（is-enabled）

### 场景介绍

用于判断当前用户下位置服务是否已经开启。

### 命令格式

```bash
ohos-location is-enabled
```

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示 `is-enabled` 子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| isEnabled | `true`：位置开关已开启；`false`：位置开关已关闭。 |

### 错误码

正常路径不做业务错误返回；参数错误参考公共错误码。

### 示例代码

```bash
ohos-location is-enabled
```

成功输出示例：

```json
{"type":"result","status":"success","data":{"isEnabled":true}}
```

---

## 启用位置开关（enable）

### 场景介绍

用于开启设备的位置开关，可指定多用户场景下的用户 ID。

### 命令格式

```bash
ohos-location enable [--userId <id>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。执行本命令需申请`ohos.permission.cli.CONTROL_LOCATION_SWITCH`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --userId | integer | 否 | 系统账号ID，获取系统账号ID可参考[查询所有已创建的系统账号](../basic-services/account/manage-os-account-sys.md#查询所有已创建的系统账号) |
| --help | flag | 否 | 显示 `enable` 子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| isEnabled | 操作完成后的位置开关状态，固定为 `true`。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--userId` 超出有效范围（大于 999） | 系统账号ID，获取系统账号ID可参考[查询所有已创建的系统账号](../basic-services/account/manage-os-account-sys.md#查询所有已创建的系统账号) |
| ERR_LOC_ENABLE_FAIL | 开启位置开关失败 | 检查位置服务是否正常、权限是否满足 |

### 示例代码

```bash
# 为当前用户开启位置开关
ohos-location enable

# 为指定用户开启位置开关
ohos-location enable --userId 100
```

成功输出示例：

```json
{"type":"result","status":"success","data":{"isEnabled":true}}
```

---

## 禁用位置开关（disable）

### 场景介绍

用于关闭设备的位置开关，可指定多用户场景下的用户 ID。

### 命令格式

```bash
ohos-location disable [--userId <id>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。执行本命令需申请`ohos.permission.cli.CONTROL_LOCATION_SWITCH`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --userId | integer | 否 | 系统账号ID，获取系统账号ID可参考[查询所有已创建的系统账号](../basic-services/account/manage-os-account-sys.md#查询所有已创建的系统账号) |
| --help | flag | 否 | 显示 `disable` 子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| isEnabled | 操作完成后的位置开关状态，固定为 `false`。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--userId` 超出有效范围（大于 999） | 系统账号ID，获取系统账号ID可参考[查询所有已创建的系统账号](../basic-services/account/manage-os-account-sys.md#查询所有已创建的系统账号)  |
| ERR_LOC_DISABLE_FAIL | 关闭位置开关失败 | 检查位置服务是否正常、权限是否满足 |

### 示例代码

```bash
# 为当前用户关闭位置开关
ohos-location disable

# 为指定用户关闭位置开关
ohos-location disable --userId 100
```

成功输出示例：

```json
{"type":"result","status":"success","data":{"isEnabled":false}}
```

---

## 获取缓存粗略位置（get-last-approximate-location）

### 场景介绍

用于获取系统最后一次缓存的大致位置。

### 命令格式

```bash
ohos-location get-last-approximate-location
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。执行本命令需申请`ohos.permission.APPROXIMATELY_LOCATION`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| latitude | 纬度，单位：度（°） |
| longitude | 经度，单位：度（°） |
| altitude | 椭球高（相对 WGS-84 椭球面的高度），单位：米（m） |
| accuracy | 水平精度，单位：米（m） |
| speed | 速度，单位：米/秒（m/s） |
| direction | 航向，单位：度（°） |
| timeStamp | 位置时间戳（自 Unix 纪元起的毫秒数），单位：毫秒（ms） |
| timeSinceBoot | 自本次开机到获取位置成功经过的时间，单位：纳秒（ns） |
| isFromMock | 是否来自模拟位置 |
| sourceType | 定位结果来源 |
| altitudeAccuracy | 高度精度，单位：米（m） |
| speedAccuracy | 速度精度，单位：米/秒（m/s） |
| directionAccuracy | 航向精度，单位：度（°） |
| uncertaintyOfTimeSinceBoot | 位置时间戳不确定度，单位：纳秒（ns） |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_LOC_GET_LAST_LOCATION_FAIL | 获取缓存位置失败 | 确认位置开关已开启、权限已授予、位置服务正常、已有缓存定位结果 |

### 示例代码

```bash
ohos-location get-last-approximate-location
```

成功输出示例：

```json
{"type":"result","status":"success","data":{"latitude":39.9042,"longitude":116.4074,"altitude":50.5,"accuracy":10.0,"speed":0,"direction":0,"timeStamp":1704067200000,"timeSinceBoot":123456789,"isFromMock":0,"sourceType":1,"altitudeAccuracy":0,"speedAccuracy":0,"directionAccuracy":0,"uncertaintyOfTimeSinceBoot":0}}
```

---

## 获取缓存精确位置（get-last-precise-location）

### 场景介绍

用于获取系统最后一次缓存的精确位置。

### 命令格式

```bash
ohos-location get-last-precise-location
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。执行本命令需申请`ohos.permission.LOCATION`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| latitude | 纬度，单位：度（°） |
| longitude | 经度，单位：度（°） |
| altitude | 椭球高（相对 WGS-84 椭球面的高度），单位：米（m） |
| accuracy | 水平精度，单位：米（m） |
| speed | 速度，单位：米/秒（m/s） |
| direction | 航向，单位：度（°） |
| timeStamp | 位置时间戳（自 Unix 纪元起的毫秒数），单位：毫秒（ms） |
| timeSinceBoot | 自本次开机到获取位置成功经过的时间，单位：纳秒（ns） |
| isFromMock | 是否来自模拟位置 |
| sourceType | 定位结果来源 |
| altitudeAccuracy | 高度精度，单位：米（m） |
| speedAccuracy | 速度精度，单位：米/秒（m/s） |
| directionAccuracy | 航向精度，单位：度（°） |
| uncertaintyOfTimeSinceBoot | 位置时间戳不确定度，单位：纳秒（ns） |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_LOC_GET_LAST_LOCATION_FAIL | 获取缓存位置失败 | 确认位置开关已开启、权限已授予、位置服务正常、已有缓存定位结果 |

### 示例代码

```bash
ohos-location get-last-precise-location
```

成功输出示例：

```json
{"type":"result","status":"success","data":{"latitude":39.9042,"longitude":116.4074,"altitude":50.5,"accuracy":5.0,"speed":0,"direction":0,"timeStamp":1704067200000,"timeSinceBoot":123456789,"isFromMock":0,"sourceType":1,"altitudeAccuracy":0,"speedAccuracy":0,"directionAccuracy":0,"uncertaintyOfTimeSinceBoot":0}}
```

---

## 获取当前粗略位置（get-current-approximate-location）

### 场景介绍

发起一次实时定位请求，并在超时时间内等待结果。

### 命令格式

```bash
ohos-location get-current-approximate-location [--priority <accuracy|speed>] [--timeout <Millisecond>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。执行本命令需申请`ohos.permission.APPROXIMATELY_LOCATION`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --priority | string | 否 | 定位优先级：`accuracy`（精度优先，默认）或 `speed`（速度优先）。其他取值按 `accuracy` 处理。 |
| --timeout | integer | 否 | 等待定位结果的超时时间（毫秒），范围 `1000`~`10000`，默认 `2000`。 |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| latitude | 纬度，单位：度（°） |
| longitude | 经度，单位：度（°） |
| altitude | 椭球高（相对 WGS-84 椭球面的高度），单位：米（m） |
| accuracy | 水平精度，单位：米（m） |
| speed | 速度，单位：米/秒（m/s） |
| direction | 航向，单位：度（°） |
| timeStamp | 位置时间戳（自 Unix 纪元起的毫秒数），单位：毫秒（ms） |
| timeSinceBoot | 自本次开机到获取位置成功经过的时间，单位：纳秒（ns） |
| isFromMock | 是否来自模拟位置 |
| sourceType | 定位结果来源 |
| altitudeAccuracy | 高度精度，单位：米（m） |
| speedAccuracy | 速度精度，单位：米/秒（m/s） |
| directionAccuracy | 航向精度，单位：度（°） |
| uncertaintyOfTimeSinceBoot | 位置时间戳不确定度，单位：纳秒（ns） |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--timeout` 超出 `1000`~`10000` 范围 | 调整 `--timeout` 取值 |
| ERR_LOC_GET_CURRENT_LOCATION_FAIL | 启动定位失败 | 确认位置开关已开启、权限已授予、位置服务正常 |
| ERR_INVALID_ARGUMENTS | 入参异常 | 检查命令参数 |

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
{"type":"result","status":"success","data":{"latitude":39.9042,"longitude":116.4074,"altitude":50.5,"accuracy":10.0,"timeStamp":1704067200000,"timeSinceBoot":123456789,"isFromMock":0,"sourceType":1,"speed":0,"direction":0,"altitudeAccuracy":0,"speedAccuracy":0,"directionAccuracy":0,"uncertaintyOfTimeSinceBoot":0}}
```

---

## 获取当前精确位置（get-current-precise-location）

### 场景介绍

发起一次实时定位请求，并在超时时间内等待结果。

### 命令格式

```bash
ohos-location get-current-precise-location [--priority <accuracy|speed>] [--timeout <Millisecond>]
```

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。执行本命令需申请`ohos.permission.LOCATION`权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --priority | string | 否 | 定位优先级：`accuracy`（精度优先，默认）或 `speed`（速度优先）。其他取值按 `accuracy` 处理。 |
| --timeout | integer | 否 | 等待定位结果的超时时间（毫秒），范围 `1000`~`10000`，默认 `2000`。 |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| latitude | 纬度，单位：度（°） |
| longitude | 经度，单位：度（°） |
| altitude | 椭球高（相对 WGS-84 椭球面的高度），单位：米（m） |
| accuracy | 水平精度，单位：米（m） |
| speed | 速度，单位：米/秒（m/s） |
| direction | 航向，单位：度（°） |
| timeStamp | 位置时间戳（自 Unix 纪元起的毫秒数），单位：毫秒（ms） |
| timeSinceBoot | 自本次开机到获取位置成功经过的时间，单位：纳秒（ns） |
| isFromMock | 是否来自模拟位置 |
| sourceType | 定位结果来源 |
| altitudeAccuracy | 高度精度，单位：米（m） |
| speedAccuracy | 速度精度，单位：米/秒（m/s） |
| directionAccuracy | 航向精度，单位：度（°） |
| uncertaintyOfTimeSinceBoot | 位置时间戳不确定度，单位：纳秒（ns） |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--timeout` 超出 `1000`~`10000` 范围 | 调整 `--timeout` 取值 |
| ERR_LOC_GET_CURRENT_LOCATION_FAIL | 启动定位失败 | 确认位置开关已开启、权限已授予、位置服务正常 |
| ERR_INVALID_ARGUMENTS | 入参异常 | 检查命令参数 |

### 示例代码

```bash
ohos-location get-current-precise-location --priority accuracy --timeout 5000
```

成功输出示例：

```json
{"type":"result","status":"success","data":{"latitude":39.9042,"longitude":116.4074,"altitude":50.5,"accuracy":5.0,"timeStamp":1704067200000,"timeSinceBoot":123456789,"isFromMock":0,"sourceType":1,"speed":0,"direction":0,"altitudeAccuracy":0,"speedAccuracy":0,"directionAccuracy":0,"uncertaintyOfTimeSinceBoot":0}}
```
