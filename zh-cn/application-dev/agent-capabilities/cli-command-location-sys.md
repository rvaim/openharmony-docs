# 位置服务命令 （ohos-location）（仅对系统应用开放）
<!--Kit: Location Kit-->
<!--Subsystem: Location-->
<!--Owner: @liu-binjun-->
<!--Designer: @liu-binjun-->
<!--Tester: @mhy123456789-->
<!--Adviser: @RayShih-->

`ohos-location` 是位置服务提供的命令行工具，用于查询位置开关、启用/禁用位置开关、获取缓存位置以及获取当前位置。本文档按子命令说明调用方式、约束、参数、返回字段、错误码与示例。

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
