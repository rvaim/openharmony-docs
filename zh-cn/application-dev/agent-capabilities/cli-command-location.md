# 位置服务命令 （ohos-location）
<!--Kit: Location Kit-->
<!--Subsystem: Location-->
<!--Owner: @liu-binjun-->
<!--Designer: @liu-binjun-->
<!--Tester: @mhy123456789-->
<!--Adviser: @RayShih-->

## 概述

`ohos-location` 是位置服务提供的命令行工具，用于查询位置开关、启用/禁用位置开关、获取缓存位置以及获取当前位置。本文档按子命令说明调用方式、约束、参数、返回字段、错误码与示例。

## 通用说明

### 命令格式

```bash
ohos-location <subcommand> [options...]
```

- 参数与选项之间使用**空格**分隔（如 `--userId 100`、`--timeout 5000`），不使用 `--key=value` 形式。
- 每个子命令均支持 `--help` 查看自身帮助，例如：

```bash
ohos-location is-enabled --help
```

- `ohos-location help`、`ohos-location --help`、`ohos-location -h` 输出整体帮助（纯文本，非 JSON）。

### 输出格式

命令结果统一输出到标准输出（stdout），为单行 JSON。调用方应先按 `type` 字段区分日志与最终结果：

- `type = "log"`：过程日志，可忽略；
- `type = "result"`：最终结果，`status` 为 `success` 或 `failed`。

成功：

```json
{"type":"result","status":"success","data":{}}
```

失败：

```json
{"type":"result","status":"failed","errCode":"<错误码>","errMsg":"<错误信息>","suggestion":"<处理建议，可能为空>"}
```

日志：

```json
{"type":"log","level":"info","message":"..."}
```

### 约束与权限

- **开放对象限制**：本工具面向系统侧/系统 CLI 使用，不支持非系统权限的第三方应用发起定位请求；开放对象以实际白名单配置为准。
- **设备与权限要求**：设备需支持位置服务能力，且位置服务正常运行。
- **权限（来自 `config.json`）**：
  - 工具整体声明：`ohos.permission.MANAGE_SECURE_SETTINGS`、`ohos.permission.CONTROL_LOCATION_SWITCH`、`ohos.permission.APPROXIMATELY_LOCATION`、`ohos.permission.LOCATION`；
  - `enable` / `disable`：`ohos.permission.cli.CONTROL_LOCATION_SWITCH`；
  - 获取位置类命令：粗略位置 `ohos.permission.APPROXIMATELY_LOCATION`，精确位置 `ohos.permission.LOCATION`。
- **数据约束**：位置开关状态仅针对当前用户（`enable`/`disable` 可通过 `--userId` 指定用户）。

### 公共错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_UNKNOWN_COMMAND | 未知子命令 | 使用 `ohos-location --help` 查看可用命令 |
| ERR_ARG_INVALID | 参数缺失或取值非法 | 检查参数取值是否在允许范围内 |

---

## 查看帮助命令（help）

### 场景介绍

用于查看工具整体帮助或单个子命令帮助。

### 命令格式

```bash
ohos-location help
ohos-location <subcommand> --help
```

### 约束限制

- 输出为纯文本（`[INFO] ...`），非 JSON 格式。

### 参数说明

无。

### 返回字段说明

无（纯文本）。

### 错误码

无。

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

### 约束限制

- 仅返回当前用户下的位置开关状态，不支持指定 `--userId`。
- 需要位置服务正常运行。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示 `is-enabled` 子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| data.isEnabled | `true`：位置开关已开启；`false`：位置开关已关闭。 |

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

- 需要 `ohos.permission.cli.CONTROL_LOCATION_SWITCH` 权限。
- `--userId` 取值 `-1` 或 `0`~`999`；`-1`（默认）表示当前用户，大于 `999` 返回参数错误。
- 需要位置服务正常运行。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --userId | integer | 否 | 目标用户 ID，范围 `-1` 或 `0`~`999`，默认 `-1` 表示当前用户。 |
| --help | flag | 否 | 显示 `enable` 子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| data.isEnabled | 操作完成后的位置开关状态，固定为 `true`。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--userId` 超出有效范围（大于 999） | 使用 `-1` 或 `0`~`999` 之间的用户 ID |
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

- 需要 `ohos.permission.cli.CONTROL_LOCATION_SWITCH` 权限。
- `--userId` 取值 `-1` 或 `0`~`999`；`-1`（默认）表示当前用户，大于 `999` 返回参数错误。
- 需要位置服务正常运行。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --userId | integer | 否 | 目标用户 ID，范围 `-1` 或 `0`~`999`，默认 `-1` 表示当前用户。 |
| --help | flag | 否 | 显示 `disable` 子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| data.isEnabled | 操作完成后的位置开关状态，固定为 `false`。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--userId` 超出有效范围（大于 999） | 使用 `-1` 或 `0`~`999` 之间的用户 ID |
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

用于获取系统最后一次缓存的大致位置，不触发新的定位。

### 命令格式

```bash
ohos-location get-last-approximate-location
```

### 约束限制

- 需要 `ohos.permission.APPROXIMATELY_LOCATION` 权限。
- 依赖位置开关已开启；返回的是缓存结果，可能较旧或为空。
- 不启动实时定位。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| data.latitude | 纬度 |
| data.longitude | 经度 |
| data.altitude | 海拔高度 |
| data.accuracy | 精度（米） |
| data.speed | 速度 |
| data.direction | 航向 |
| data.timeStamp | 位置时间戳 |
| data.timeSinceBoot | 自本次开机到获取位置成功经过的时间（纳秒） |
| data.isFromMock | 是否来自模拟位置 |
| data.sourceType | 定位结果来源 |
| data.altitudeAccuracy | 高度精度 |
| data.speedAccuracy | 速度精度 |
| data.directionAccuracy | 航向精度 |
| data.uncertaintyOfTimeSinceBoot | 位置时间戳不确定度 |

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

用于获取系统最后一次缓存的精确位置，不触发新的定位。

### 命令格式

```bash
ohos-location get-last-precise-location
```

### 约束限制

- 需要 `ohos.permission.LOCATION` 权限。
- 依赖位置开关已开启；返回的是缓存结果，可能较旧或为空。
- 不启动实时定位。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

同 `get-last-approximate-location`，见上文位置字段说明。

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

发起一次实时定位请求，并在超时时间内等待结果；若未拿到实时结果，会回退读取一次缓存位置。

### 命令格式

```bash
ohos-location get-current-approximate-location [--priority <accuracy|speed>] [--timeout <Millisecond>]
```

### 约束限制

- 需要 `ohos.permission.APPROXIMATELY_LOCATION` 权限。
- 依赖位置开关已开启。
- `--timeout` 合法范围 `1000`~`10000` 毫秒，默认 `2000`（以代码实现为准）。
- 每次只请求一次定位结果（`fixNumber = 1`，`timeInterval = 1000`）。
- 当前实现中 `get-current-approximate-location` 与 `get-current-precise-location` 使用同一处理逻辑，精度差异由系统按调用方权限决定。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --priority | string | 否 | 定位优先级：`accuracy`（精度优先，默认）或 `speed`（速度优先）。其他取值按 `accuracy` 处理。 |
| --timeout | integer | 否 | 等待定位结果的超时时间（毫秒），范围 `1000`~`10000`，默认 `2000`。 |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

| 返回字段 | 说明 |
| -------- | -------- |
| data | 定位结果，字段同“获取缓存粗略位置”；若等待超时且无缓存结果，`data` 可能为空。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | `--timeout` 超出 `1000`~`10000` 范围 | 调整 `--timeout` 取值 |
| ERR_LOC_GET_CURRENT_LOCATION_FAIL | 启动定位失败 | 确认位置开关已开启、权限已授予、位置服务正常 |
| ERR_INVALID_ARGUMENTS | 入参异常 | 检查命令参数 |

> 等待超时或定位过程上报错误时，命令不返回失败，而是回退到缓存位置；若缓存也为空，`data` 为空。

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

发起一次实时定位请求，并在超时时间内等待结果；若未拿到实时结果，会回退读取一次缓存位置。

### 命令格式

```bash
ohos-location get-current-precise-location [--priority <accuracy|speed>] [--timeout <Millisecond>]
```

### 约束限制

- 需要 `ohos.permission.LOCATION` 权限。
- 依赖位置开关已开启。
- `--timeout` 合法范围 `1000`~`10000` 毫秒，默认 `2000`（以代码实现为准）。
- 当前实现中与 `get-current-approximate-location` 使用同一处理逻辑，精度差异由系统按调用方权限决定。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --priority | string | 否 | 定位优先级：`accuracy`（精度优先，默认）或 `speed`（速度优先）。其他取值按 `accuracy` 处理。 |
| --timeout | integer | 否 | 等待定位结果的超时时间（毫秒），范围 `1000`~`10000`，默认 `2000`。 |
| --help | flag | 否 | 显示子命令帮助信息。 |

### 返回字段说明

同 `get-current-approximate-location`。

### 错误码

同 `get-current-approximate-location`。

### 示例代码

```bash
ohos-location get-current-precise-location --priority accuracy --timeout 5000
```

成功输出示例：

```json
{"type":"result","status":"success","data":{"latitude":39.9042,"longitude":116.4074,"altitude":50.5,"accuracy":5.0,"timeStamp":1704067200000,"timeSinceBoot":123456789,"isFromMock":0,"sourceType":1,"speed":0,"direction":0,"altitudeAccuracy":0,"speedAccuracy":0,"directionAccuracy":0,"uncertaintyOfTimeSinceBoot":0}}
```
