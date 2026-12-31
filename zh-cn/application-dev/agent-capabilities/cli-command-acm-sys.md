# 系统账号管理命令（ohos-acm）（仅对系统应用开放）

<!--Kit: Basic Services Kit-->
<!--Subsystem: Account-->
<!--Owner: @steven-q-->
<!--Designer: @JiDong-CS1-->
<!--Tester: @pan9f-->
<!--Adviser: @zengyawen-->

## 简介

ohos-acm是OpenHarmony系统账号管理的CLI（Command Line Interface，命令行界面）命令，提供OS Account相关信息的查询功能。ohos-acm的安装路径为`/system/bin/cli_tool/executable/ohos-acm`。

## help

查看帮助信息和所有子命令。

```bash
# 查看完整帮助信息
ohos-acm --help

# 查看指定子命令的帮助信息
ohos-acm get-os-account-local-id --help
```

## 查询系统账号本地ID命令（get-os-account-local-id）

### 场景介绍

get-os-account-local-id命令用于获取当前调用进程所属系统账号的本地ID。[系统账号ID](../basic-services/account/os-account-introduction.md)在系统账号创建时由系统分配，是系统账号的唯一整型标识，主账号的本地ID通常为100。在多账号场景下，Agent可通过该命令确认当前进程所属的系统账号，以便进行按账号隔离的数据处理。

### 命令格式

```bash
ohos-acm get-os-account-local-id
```

命令执行成功后，返回当前调用进程所属系统账号的本地ID。

### 约束限制

- **设备与权限要求**：本命令无权限要求。
- **查询范围约束**：仅支持查询当前调用进程所属系统账号的本地ID，不支持查询指定账号的信息。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示get-os-account-local-id子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_UNKNOWN_COMMAND | 子命令不存在或拼写错误。 | 使用--help查看可用命令，检查子命令名称是否正确。 |
| ERR_GET_CURRENT_USERID | 获取当前系统账号本地ID失败。 | 检查系统账号服务是否正常运行。 |
| ERR_JSON_CREATE | JSON对象创建失败。 | 请稍后重试，或重启设备。 |

### 示例代码

- 获取当前进程所属系统账号的本地ID：

  ```bash
  ohos-acm get-os-account-local-id
  ```

- 执行成功输出示例：

  ```json
  {
    "type": "result",
    "status": "success",
    "data": {
      "userId": 100
    }
  }
  ```

  其中，`userId`为当前调用进程所属系统账号的本地ID。

- 执行失败输出示例：

  ```json
  {
    "type": "result",
    "status": "failed",
    "errCode": "ERR_GET_CURRENT_USERID",
    "errMsg": "Failed to get OS account local ID from process",
    "suggestion": "Check if OS account service is running properly"
  }
  ```
