# 通知管理命令（ohos-notificationManager）

<!--Kit: Notification Kit-->
<!--Subsystem: Notification-->
<!--Owner: @HuYueRong-->
<!--Designer: @wangsen1994-->
<!--Tester: @wanghong1997-->
<!--Adviser: @fang-jinxu-->

## 简介

ohos-notificationManager是OpenHarmony提供的通知管理CLI（Command Line Interface，命令行界面）工具，支持发布通知<!--Del-->、取消或移除通知、设置应用的通知开关和渠道标志，以及查询活跃通知<!--DelEnd-->。该工具不支持通知订阅和交互式UI操作。命令执行结果以JSON格式输出，并提供错误码、错误原因和处理建议。ohos-notificationManager的安装路径为`/system/bin/cli_tool/executable/ohos-notificationManager`。

命令的基本格式如下：

```bash
ohos-notificationManager <subcommand> [options]
```

## 环境要求

- **系统服务**：需要通知服务正常运行。
- **调用方式**：Agent需在应用内通过Native（C/C++）代码以POSIX子进程执行方式调用，详情请参见[实现CLI调用](cli-invocation-guide.md)。

## 查看帮助命令（help）

### 命令格式

```bash
# 查看所有子命令的帮助信息
ohos-notificationManager --help

# 查看指定子命令的帮助信息
ohos-notificationManager <subcommand> --help
```

`ohos-notificationManager help`与`ohos-notificationManager --help`等价，`ohos-notificationManager help <subcommand>`与`ohos-notificationManager <subcommand> --help`等价。帮助信息为纯文本，不是JSON格式。

### 示例代码

- 查看publish子命令的帮助信息：

    ```bash
    ohos-notificationManager publish --help
    ```

## 发布通知命令（publish）

### 命令格式

```bash
ohos-notificationManager publish --notificationContent <json> [options]
```

命令执行成功后，通知将被发送到系统。

### 约束限制

- **权限要求**：本命令无需权限。
- **内容类型约束**：仅支持发布基础文本（basic）、长文本（long_text）和多行文本（multiline）三种类型的通知。
- **渠道类型约束**：不支持自定义（4）、实况通知（5）和紧急信息（7）类型的渠道。
- **长度约束**：各字段的长度上限详见参数说明，超出上限的部分会被截断。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --notificationContent | string(JSON) | 是 | 通知内容，JSON对象字符串，字段要求详见下表。 |
| --notificationId | integer | 否 | 通知ID，默认为0。 |
| --slotType | integer | 否 | 通知渠道类型，默认为3（其他）。取值范围：0（社交通信）、1（服务提醒）、2（内容信息）、3（其他）、6（客服消息）。 |
| --updateOnly | flag | 否 | 仅更新已存在的通知，不创建新通知。该选项不带参数值。 |
| --appMessageId | string | 否 | 应用消息ID，用于标识特定消息。 |
| --priorityNotificationType | string | 否 | 优先级通知类型，枚举值：OTHER（非优先级通知）、PRIMARY_CONTACT（重要联系人）、AT_ME（有人@我）、URGENT_MESSAGE（紧急消息）、SCHEDULE_REMINDER（日程提醒）。 |
| --alertOneTime | flag | 否 | 仅提醒一次，后续更新不再提醒。该选项不带参数值。 |
| --sound | string | 否 | 自定义通知声音的URI。 |
| --badgeNumber | integer | 否 | 通知角标增加数量，即在该应用当前角标数的基础上增加的数值，必须为非负整数。 |
| --autoDeletedTime | number | 否 | 自动删除时间，单位为毫秒。 |
| --label | string | 否 | 通知标签，最长204字节，超出部分会被截断。 |
| --groupName | string | 否 | 通知分组名称，最长204字节，超出部分会被截断。 |
| --notificationFlags | string(JSON) | 否 | 通知提醒标志，JSON对象字符串，用于关闭指定的提醒方式，字段要求详见下表。 |
| --help | flag | 否 | 显示publish子命令的帮助信息。 |

notificationContent的字段要求如下：

| 字段 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| type | string | 是 | 通知内容类型，仅支持basic、long_text、multiline。 |
| title | string | 是 | 通知标题，必须为非空字符串，最长1024字节。 |
| text | string | 是 | 通知内容，必须为非空字符串，最长3072字节。 |
| additionalText | string | 否 | 附加文本，最长3072字节。 |
| longText | string | long_text类型必填 | 长文本内容，必须为非空字符串，最长3072字节。 |
| expandedTitle | string | long_text和multiline类型必填 | 展开后的标题，必须为非空字符串，最长1024字节。 |
| briefText | string | long_text和multiline类型必填 | 摘要文本，必须为非空字符串，最长1024字节。 |
| lines | `Array<string>` | multiline类型必填 | 多行文本数组，不能为空数组，最多设置前3个元素，每个元素最长1024字节。 |

notificationFlags的字段要求如下。对象中所有字段的取值都必须为2（关闭），否则命令执行失败：

| 字段 | 类型 | 说明 |
| -------- | -------- | -------- |
| soundEnabled | integer | 声音提醒标志，取值为2时关闭声音提醒。 |
| vibrationEnabled | integer | 振动提醒标志，取值为2时关闭振动提醒。 |
| bannerEnabled | integer | 横幅提醒标志，取值为2时关闭横幅提醒。 |
| lockScreenEnabled | integer | 锁屏提醒标志，取值为2时关闭锁屏提醒。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少`--notificationContent`参数，或notificationContent中缺少`type`字段。 | 按参数说明传入通知内容。 |
| ERR_ARG_INVALID | 参数值无效，例如notificationContent不是JSON对象、`title`或`text`为空、`type`不是basic、long_text或multiline、long_text或multiline类型缺少必填字段、`--slotType`取值为4、5、7或超出0~7、`--badgeNumber`不是非负整数、`--notificationFlags`不是JSON对象或字段值不为2。 | 检查参数格式和取值。 |
| ERR_UNKNOWN_OPTION | 传入了publish命令不支持的选项。 | 使用`ohos-notificationManager publish --help`查看可用选项。 |
| ERR_NOTIFICATION_CLOSED | 应用的通知开关未开启。 | 先通过enableNotification命令开启该应用的通知开关。 |
| ERR_SLOT_CLOSED | 通知渠道已关闭。 | 通过setSlotFlags命令设置渠道标志，或检查应用的渠道设置。 |
| ERR_OVER_MAX_NUM_PER_SECOND | 通知发送频率达到上限。 | 降低发送频率后重试。 |
| ERR_REJECTED_WITH_DISABLE_NOTIFICATION | 应用被禁止发送通知。 | 检查应用的通知权限设置。 |
| ERR_INIT_FAILED | 通知服务初始化失败。 | 检查通知服务是否正常运行。 |
| ERR_SERVICE_CONNECT_ERROR | 连接通知服务失败。 | 检查通知服务是否正常运行。 |
| ERR_IPC_ERROR | IPC通信错误。 | 重试，或检查系统服务状态。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 重试，或检查通知服务状态。 |

### 示例代码

- 发布基础文本通知：

    ```bash
    ohos-notificationManager publish --notificationContent "{\"type\":\"basic\",\"title\":\"会议提醒\",\"text\":\"下午3点在会议室开会\"}"
    ```

- 发布长文本通知：

    ```bash
    ohos-notificationManager publish --notificationId 1 --slotType 1 --notificationContent "{\"type\":\"long_text\",\"title\":\"日程提醒\",\"text\":\"今日共有2项日程\",\"longText\":\"上午9点项目评审，下午3点客户沟通\",\"expandedTitle\":\"今日日程\",\"briefText\":\"2项日程\"}"
    ```

- 发布多行文本通知：

    ```bash
    ohos-notificationManager publish --notificationContent "{\"type\":\"multiline\",\"title\":\"任务列表\",\"text\":\"今日任务\",\"expandedTitle\":\"今日任务\",\"briefText\":\"3项任务\",\"lines\":[\"完成周报\",\"回复邮件\",\"评审代码\"]}"
    ```

- 关闭声音和振动提醒：

    ```bash
    ohos-notificationManager publish --notificationContent "{\"type\":\"basic\",\"title\":\"静默消息\",\"text\":\"这是一条关闭声音和振动提醒的通知\"}" --notificationFlags "{\"soundEnabled\":2,\"vibrationEnabled\":2}"
    ```

- 发布成功输出示例：

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- 发布失败输出示例：

    ```json
    {
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "渠道类型无效: 渠道类型必须在 0-7 范围内且不支持 4(CUSTOM)、5(LIVE_VIEW)、7(EMERGENCY_INFORMATION)",
      "status": "failed",
      "suggestion": "请使用有效的渠道类型值。示例: --slotType 3（OTHER类型）或 --slotType 6（CUSTOMER_SERVICE类型)",
      "type": "result"
    }
    ```

<!--Del-->
## 取消指定通知命令（cancelById）

### 命令格式

```bash
ohos-notificationManager cancelById --bundleOption <json> --notificationId <id>
```

命令执行成功后，指定应用下指定ID的通知将被取消。

### 约束限制

- **权限要求**：本命令需要[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)和[ohos.permission.NOTIFICATION_AGENT_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_agent_controller)权限。
- **目标应用约束**：必须通过`--bundleOption`指定目标应用，不支持取消未指定应用的通知。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | 是 | 目标应用信息，JSON对象字符串，包含`bundleName`（应用包名，不能为空）和`uid`（应用UID，非负整数）两个字段。 |
| --notificationId | integer | 是 | 待取消的通知ID。 |
| --help | flag | 否 | 显示cancelById子命令的帮助信息。 |

通知所属应用的包名、UID和通知ID可通过listAllNotification命令查询。

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少`--notificationId`参数，或`--bundleOption`中缺少`bundleName`或`uid`。 | 按参数说明传入目标应用信息和通知ID。 |
| ERR_ARG_INVALID | 参数值无效，例如`--bundleOption`不是JSON对象，或`--notificationId`不是整数。 | 检查参数格式。 |
| ERR_UNKNOWN_OPTION | 传入了cancelById命令不支持的选项。 | 使用`ohos-notificationManager cancelById --help`查看可用选项。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)和[ohos.permission.NOTIFICATION_AGENT_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_agent_controller)权限。 |
| ERR_NOTIFICATION_NOT_EXIST | 指定的通知不存在。 | 确认通知ID和目标应用信息与已发布的通知一致。 |
| ERR_NOTIFICATION_UNREMOVABLE | 通知不可删除。 | 该通知已被标记为不可删除，无法通过本命令取消。 |
| ERR_INIT_FAILED | 通知服务初始化失败。 | 检查通知服务是否正常运行。 |
| ERR_SERVICE_CONNECT_ERROR | 连接通知服务失败。 | 检查通知服务是否正常运行。 |
| ERR_IPC_ERROR | IPC通信错误。 | 重试，或检查系统服务状态。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 重试，或检查通知服务状态。 |

### 示例代码

- 取消指定应用下ID为1的通知：

    ```bash
    ohos-notificationManager cancelById --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --notificationId 1
    ```

- 取消成功输出示例：

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- 取消失败输出示例：

    ```json
    {
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "notificationId参数值无效: 必须为有效整数",
      "status": "failed",
      "suggestion": "请使用有效的整数。示例: --notificationId 1",
      "type": "result"
    }
    ```

## 取消应用全部通知命令（cancelByBundle）

### 命令格式

```bash
ohos-notificationManager cancelByBundle --bundleOption <json>
```

命令执行成功后，指定应用的所有通知将被取消。

### 约束限制

- **权限要求**：本命令需要[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。
- **目标应用约束**：必须通过`--bundleOption`指定目标应用，不支持取消未指定应用的通知。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | 是 | 目标应用信息，JSON对象字符串，包含`bundleName`（应用包名，不能为空）和`uid`（应用UID，非负整数）两个字段。 |
| --help | flag | 否 | 显示cancelByBundle子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 未传入`--bundleOption`参数，或其中缺少`bundleName`或`uid`。 | 按参数说明传入目标应用信息。 |
| ERR_ARG_INVALID | 参数值无效，例如`--bundleOption`不是JSON对象。 | 检查参数格式。 |
| ERR_UNKNOWN_OPTION | 传入了cancelByBundle命令不支持的选项。 | 使用`ohos-notificationManager cancelByBundle --help`查看可用选项。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。 |
| ERR_INIT_FAILED | 通知服务初始化失败。 | 检查通知服务是否正常运行。 |
| ERR_SERVICE_CONNECT_ERROR | 连接通知服务失败。 | 检查通知服务是否正常运行。 |
| ERR_IPC_ERROR | IPC通信错误。 | 重试，或检查系统服务状态。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 重试，或检查通知服务状态。 |

### 示例代码

- 取消指定应用的所有通知：

    ```bash
    ohos-notificationManager cancelByBundle --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}"
    ```

- 取消成功输出示例：

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- 取消失败输出示例：

    ```json
    {
      "errCode": "ERR_ARG_MISSING",
      "errMsg": "bundleOption中bundleName缺失: 必须提供目标应用包名",
      "status": "failed",
      "suggestion": "请提供包含bundleName的JSON参数。示例: --bundleOption \"{\\\"bundleName\\\":\\\"com.example\\\",\\\"uid\\\":10100}\"",
      "type": "result"
    }
    ```

## 批量取消通知命令（batchCancel）

### 命令格式

```bash
ohos-notificationManager batchCancel --hashcodes <json>
```

命令执行成功后，哈希码对应的通知将被取消。

### 约束限制

- **权限要求**：本命令需要[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --hashcodes | string(JSON) | 是 | 通知哈希码，JSON字符串数组，不能为空数组，例如`"[\"hash1\",\"hash2\"]"`。哈希码可通过listAllNotification命令查询。 |
| --help | flag | 否 | 显示batchCancel子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 未传入`--hashcodes`参数，或其值不是JSON数组、数组为空、数组中不含字符串元素。 | 按参数说明传入通知哈希码数组。 |
| ERR_ARG_INVALID | 参数值无效，例如`--hashcodes`不是合法的JSON字符串。 | 检查参数是否为合法的JSON。 |
| ERR_UNKNOWN_OPTION | 传入了batchCancel命令不支持的选项。 | 使用`ohos-notificationManager batchCancel --help`查看可用选项。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。 |
| ERR_INIT_FAILED | 通知服务初始化失败。 | 检查通知服务是否正常运行。 |
| ERR_SERVICE_CONNECT_ERROR | 连接通知服务失败。 | 检查通知服务是否正常运行。 |
| ERR_IPC_ERROR | IPC通信错误。 | 重试，或检查系统服务状态。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 重试，或检查通知服务状态。 |

### 示例代码

- 按哈希码批量取消通知：

    ```bash
    ohos-notificationManager batchCancel --hashcodes "[\"hash1\",\"hash2\"]"
    ```

- 取消成功输出示例：

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- 取消失败输出示例：

    ```json
    {
      "errCode": "ERR_PERMISSION_DENIED",
      "errMsg": "批量取消通知失败: [201] Permission denied",
      "status": "failed",
      "suggestion": "请确认调用者拥有所需权限: ohos.permission.NOTIFICATION_CONTROLLER。示例: ohos-notificationManager batchCancel --hashcodes \"[\\\"hash1\\\"]\"",
      "type": "result"
    }
    ```

## 设置通知开关命令（enableNotification）

### 命令格式

```bash
ohos-notificationManager enableNotification --bundleOption <json> [--enabled]
```

命令执行成功后，指定应用的通知开关将被设置：携带`--enabled`时开启通知开关，不携带时关闭通知开关。

### 约束限制

- **权限要求**：本命令需要[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。
- **目标应用约束**：必须通过`--bundleOption`指定目标应用，不支持设置未指定应用的通知开关。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | 是 | 目标应用信息，JSON对象字符串，包含`bundleName`（应用包名，不能为空）和`uid`（应用UID，非负整数）两个字段。 |
| --enabled | flag | 否 | 开启指定应用的通知开关。该选项不带参数值，不携带时关闭通知开关。 |
| --help | flag | 否 | 显示enableNotification子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 未传入`--bundleOption`参数，或其中缺少`bundleName`或`uid`。 | 按参数说明传入目标应用信息。 |
| ERR_ARG_INVALID | 参数值无效，例如`--bundleOption`不是JSON对象。 | 检查参数格式。 |
| ERR_UNKNOWN_OPTION | 传入了enableNotification命令不支持的选项。 | 使用`ohos-notificationManager enableNotification --help`查看可用选项。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。 |
| ERR_INIT_FAILED | 通知服务初始化失败。 | 检查通知服务是否正常运行。 |
| ERR_SERVICE_CONNECT_ERROR | 连接通知服务失败。 | 检查通知服务是否正常运行。 |
| ERR_IPC_ERROR | IPC通信错误。 | 重试，或检查系统服务状态。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 重试，或检查通知服务状态。 |

### 示例代码

- 开启指定应用的通知开关：

    ```bash
    ohos-notificationManager enableNotification --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --enabled
    ```

- 关闭指定应用的通知开关：

    ```bash
    ohos-notificationManager enableNotification --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}"
    ```

- 设置成功输出示例：

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- 设置失败输出示例：

    ```json
    {
      "errCode": "ERR_ARG_MISSING",
      "errMsg": "bundleOption中uid缺失或无效: 必须提供有效的应用UID",
      "status": "failed",
      "suggestion": "请提供包含uid的JSON参数。示例: --bundleOption \"{\\\"bundleName\\\":\\\"com.example\\\",\\\"uid\\\":10100}\"",
      "type": "result"
    }
    ```

## 设置渠道标志命令（setSlotFlags）

### 命令格式

```bash
ohos-notificationManager setSlotFlags --bundleOption <json> --flags <flags>
```

命令执行成功后，指定应用的通知渠道标志将被设置。渠道标志用于配置应用的通知提醒方式，各标志位如下：

| 标志位 | 值（十进制） | 说明 |
| -------- | -------- | -------- |
| bit0 | 1 | 声音提醒 |
| bit1 | 2 | 锁屏显示 |
| bit2 | 4 | 横幅通知 |
| bit3 | 8 | 亮屏提醒 |
| bit4 | 16 | 振动提醒 |
| bit5 | 32 | 状态栏图标 |

### 约束限制

- **权限要求**：本命令需要[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。
- **目标应用约束**：必须通过`--bundleOption`指定目标应用，不支持设置未指定应用的渠道标志。
- **标志位约束**：仅bit0~bit5有效，`--flags`的取值范围为0~63。亮屏（bit3）和状态栏图标（bit5）不支持关闭，系统会强制保持开启。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | 是 | 目标应用信息，JSON对象字符串，包含`bundleName`（应用包名，不能为空）和`uid`（应用UID，非负整数）两个字段。 |
| --flags | integer | 是 | 渠道标志的位掩码，支持十进制或以`0x`开头的十六进制，取值范围为0~63。 |
| --help | flag | 否 | 显示setSlotFlags子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 未传入`--flags`参数，或未传入`--bundleOption`参数、其中缺少`bundleName`或`uid`。 | 按参数说明传入目标应用信息和渠道标志。 |
| ERR_ARG_INVALID | 参数值无效，例如`--bundleOption`不是JSON对象，或`--flags`的取值大于63。 | 检查参数格式和取值。 |
| ERR_UNKNOWN_OPTION | 传入了setSlotFlags命令不支持的选项。 | 使用`ohos-notificationManager setSlotFlags --help`查看可用选项。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。 |
| ERR_INIT_FAILED | 通知服务初始化失败。 | 检查通知服务是否正常运行。 |
| ERR_SERVICE_CONNECT_ERROR | 连接通知服务失败。 | 检查通知服务是否正常运行。 |
| ERR_IPC_ERROR | IPC通信错误。 | 重试，或检查系统服务状态。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 重试，或检查通知服务状态。 |

### 示例代码

- 开启全部提醒方式（十六进制形式`0x3F`与此等价）：

    ```bash
    ohos-notificationManager setSlotFlags --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --flags 63
    ```

- 仅开启声音提醒和横幅通知：

    ```bash
    ohos-notificationManager setSlotFlags --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --flags 5
    ```

- 设置成功输出示例：

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- 设置失败输出示例：

    ```json
    {
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "渠道标志值无效: 不能小于0或者大于63(0b111111)",
      "status": "failed",
      "suggestion": "请使用有效的渠道标志值（0-63）。示例: --flags 63",
      "type": "result"
    }
    ```

## 查询活跃通知命令（listAllNotification）

### 命令格式

```bash
ohos-notificationManager listAllNotification
```

命令执行成功后，返回当前活跃通知的列表。

### 约束限制

- **权限要求**：本命令需要[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。
- **查询范围约束**：不支持查询其他用户的通知。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示listAllNotification子命令的帮助信息。 |

### 返回字段说明

命令执行成功时，`data`字段包含`notifications`（活跃通知数组）和`total`（通知总数）。`notifications`数组中每个元素的字段如下：

| 字段 | 类型 | 说明 |
| -------- | -------- | -------- |
| notificationId | integer | 通知ID。 |
| createTime | integer | 通知创建时间，毫秒时间戳。 |
| ownerUid | integer | 通知所属应用的UID。 |
| ownerUserId | integer | 通知所属用户的用户ID。 |
| ownerBundleName | string | 通知所属应用的包名。 |
| label | string | 通知标签。 |
| appInstanceKey | string | 应用实例Key。 |
| slotType | integer | 通知渠道类型。 |
| notificationContent | object | 通知内容，字段随`type`变化，详见下表。 |
| actionButtons | `Array<object>` | 操作按钮列表，每个元素包含`title`字段。通知未设置操作按钮时不返回该字段。 |
| notificationFlags | object | 通知提醒标志，包含`soundEnabled`、`vibrationEnabled`、`bannerEnabled`、`lockScreenEnabled`字段，取值为0（未设置）、1（开启）或2（关闭）。通知未设置提醒标志时不返回该字段。 |
| hashCode | string | 通知哈希码，可作为batchCancel命令的`--hashcodes`参数值。 |

notificationContent的所有类型都包含`type`、`title`和`text`字段，设置了附加文本时还包含`additionalText`字段。各类型的专属字段如下：

| type | 说明 | 专属字段 |
| -------- | -------- | -------- |
| basic | 基础文本通知。 | 无。 |
| long_text | 长文本通知。 | longText（长文本内容）、expandedTitle（展开后的标题）、briefText（摘要文本）。 |
| multiline | 多行文本通知。 | expandedTitle（展开后的标题）、briefText（摘要文本）、lines（多行文本数组）。 |
| picture | 图片通知。 | expandedTitle（展开后的标题）、briefText（摘要文本）。 |
| conversation | 会话通知。 | conversationTitle（会话标题）、isGroup（是否群聊）、messages（消息数组，每个元素包含text、arrivedTime、senderName、senderKey字段）。 |
| media | 媒体通知。 | shownActions（展示的操作按钮序号数组）。 |
| live_view | 实况通知。 | liveViewStatus（实况状态）、version（版本号）。 |
| local_live_view | 本地实况通知。 | liveViewType（实况类型）。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_UNKNOWN_OPTION | 传入了listAllNotification命令不支持的选项。 | 使用`ohos-notificationManager listAllNotification --help`查看可用选项。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请[ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)权限。 |
| ERR_INIT_FAILED | 通知服务初始化失败。 | 检查通知服务是否正常运行。 |
| ERR_SERVICE_CONNECT_ERROR | 连接通知服务失败。 | 检查通知服务是否正常运行。 |
| ERR_IPC_ERROR | IPC通信错误。 | 重试，或检查系统服务状态。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 重试，或检查通知服务状态。 |

### 示例代码

- 查询活跃通知：

    ```bash
    ohos-notificationManager listAllNotification
    ```

- 查询成功输出示例（设备上存在两条通知时）：

    ```json
    {
      "data": {
        "notifications": [
          {
            "appInstanceKey": "",
            "createTime": 1765852800000,
            "hashCode": "0_10100_com.example.app_mail_1",
            "label": "mail",
            "notificationContent": {
              "text": "您有一封新邮件",
              "title": "邮件提醒",
              "type": "basic"
            },
            "notificationId": 1,
            "ownerBundleName": "com.example.app",
            "ownerUid": 10100,
            "ownerUserId": 100,
            "slotType": 3
          },
          {
            "appInstanceKey": "",
            "createTime": 1765852805000,
            "hashCode": "0_10100_com.example.app__2",
            "notificationContent": {
              "briefText": "3项任务",
              "expandedTitle": "今日任务",
              "lines": [
                "完成周报",
                "回复邮件",
                "评审代码"
              ],
              "text": "今日任务",
              "title": "任务列表",
              "type": "multiline"
            },
            "notificationId": 2,
            "ownerBundleName": "com.example.app",
            "ownerUid": 10100,
            "ownerUserId": 100,
            "slotType": 3
          }
        ],
        "total": 2
      },
      "status": "success",
      "type": "result"
    }
    ```

- 查询失败输出示例：

    ```json
    {
      "errCode": "ERR_PERMISSION_DENIED",
      "errMsg": "查询活跃通知失败: [201] Permission denied",
      "status": "failed",
      "suggestion": "请确认调用者拥有所需权限: ohos.permission.NOTIFICATION_CONTROLLER。示例: ohos-notificationManager listAllNotification",
      "type": "result"
    }
    ```
<!--DelEnd-->
