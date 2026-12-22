# 打印工具（ohos-print）

<!--Kit: Basic Services Kit-->
<!--Subsystem: Print-->
<!--Owner: @Zouhaifeng1-->
<!--Designer: @baozewei-->
<!--Tester: @baozewei-->
<!--Adviser: @fang-jinxu-->

打印命令行工具，支持查询系统中已添加打印机的基本信息，以及直接提交打印任务。适用于Agent代替用户完成"查打印机 → 选参数 → 发打印任务"的打印流程，不适用于需要系统打印面板交互的场景（如虚拟打印机）。本工具仅对系统应用开放（当前开放对象为小艺），三方应用无法调用。安装路径为`/system/bin/cli_tool/executable/ohos-print`。

工具整体声明ohos.permission.PRINT权限，业务子命令（list-added-printers、start-print-job）执行前，调用方须已获得该权限。

所有命令以JSON格式输出结果。执行成功时返回`{"type":"result","status":"success","data":{...}}`；执行失败时返回`{"type":"result","status":"failed","errCode":"...","errMsg":"...","suggestion":"..."}`，其中`suggestion`字段给出可操作的处理建议。

## 查看帮助命令（help）

### 场景介绍

help命令用于查看工具说明、所有子命令列表，或查看指定子命令的详细帮助信息（含完整参数说明与示例）。

### 命令格式

```bash
ohos-print help [command]
ohos-print --help
ohos-print <command> --help
```

### 约束限制

- **开放对象限制**：本工具仅对系统应用开放（当前开放对象为小艺），三方应用无法调用。
- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；本命令不访问打印服务，无权限校验。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| command | string | 否 | 子命令名称。缺省时显示总帮助；填写时显示该子命令的详细帮助。取值：list-added-printers、start-print-job。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| INVALID_COMMAND | 未知的子命令名称。该错误码为工具级错误码（help命令专用），无ERR_前缀。 | 执行`ohos-print help`查看可用子命令。 |

### 示例代码

- 查看总帮助与子命令列表：

    ```bash
    ohos-print help
    ```

- 查看start-print-job子命令的详细帮助：

    ```bash
    ohos-print help start-print-job
    ```

- 输出示例（成功，查看总帮助）：

    ```json
    {"type":"result","status":"success","data":{"helpText":"ohos-print - Print management utility ...","subcommands":[{"name":"list-added-printers","description":"Query detailed information of all added printers"},{"name":"start-print-job","description":"Start a print job"}]}}
    ```

- 输出示例（未知子命令）：

    ```json
    {"type":"result","status":"failed","errCode":"INVALID_COMMAND","errMsg":"Unknown command: foo","suggestion":"Run 'ohos-print help' for available commands"}
    ```

## 查询已添加打印机命令（list-added-printers）

### 场景介绍

list-added-printers命令用于查询系统中所有已添加打印机的基本信息，包括打印机标识、名称、URI、默认打印机标志、状态、厂商和别名。

### 命令格式

```bash
ohos-print list-added-printers
```

命令执行成功后，`data`字段返回`printers`（打印机列表）和`count`（打印机数量）。

### 约束限制

- **开放对象限制**：本工具仅对系统应用开放（当前开放对象为小艺），三方应用无法调用。
- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请[ohos.permission.PRINT](../security/AccessToken/permissions-for-all.md#ohospermissionprint)权限（权限级别为normal，授权方式为系统授权）。
- **数据约束**：仅返回已添加的打印机；某台打印机的信息查询失败时会被跳过，不影响其他打印机的返回。
- **字段约束**：可选字段（isDefaultPrinter、printerStatus、printerMake、alias）仅在打印机上报了对应信息时才出现在JSON中；解析时须以字段是否存在为准，不能假定字段一定存在。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示list-added-printers子命令的帮助信息。 |

### 返回字段说明

`data.printers`数组中每个元素的字段如下：

| 返回字段 | 说明 |
| -------- | -------- |
| printerId | 打印机标识，用于start-print-job的--printer-id参数。 |
| printerName | 打印机名称。 |
| uri | 打印机URI。 |
| isDefaultPrinter | 是否为默认打印机。仅在上报时存在。 |
| printerStatus | 打印机状态：0=IDLE，1=BUSY，2=UNAVAILABLE。仅在上报时存在。 |
| printerMake | 打印机厂商。仅在上报时存在。 |
| alias | 打印机别名。仅在上报时存在。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | 权限不足，未申请ohos.permission.PRINT权限。 | 在应用配置中声明ohos.permission.PRINT权限。 |
| ERR_PRINT_RPC_FAILURE | 与打印服务通信失败。 | 检查打印服务是否运行、网络连接是否正常。 |
| ERR_PRINT_QUERY_FAILED | 查询已添加打印机失败。 | 检查系统日志中打印服务的详细错误信息。 |
| ERR_INVALID_INPUT | 存在非法选项。 | 执行`ohos-print list-added-printers --help`检查命令语法。 |

### 示例代码

- 查询所有已添加打印机：

    ```bash
    ohos-print list-added-printers
    ```

- 输出示例（成功）：

    ```json
    {"type":"result","status":"success","data":{"printers":[{"printerId":"printer001","printerName":"HP LaserJet","uri":"lpd://192.168.43.187:515/auto","isDefaultPrinter":true,"printerStatus":0}],"count":1}}
    ```

## 提交打印任务命令（start-print-job）

### 场景介绍

start-print-job命令用于向指定打印机（缺省为默认打印机）提交一个打印任务。打印机信息可通过[list-added-printers](#查询已添加打印机命令list-added-printers)命令查询。命令会校验必选参数、文件路径和打印机状态，通过后按固定默认值与取值映射构建任务并提交。

### 命令格式

```bash
ohos-print start-print-job --file-path <string> --document-format <string> [--printer-id <string>] [--printer-uri <string>] [--printer-status <uint32>] [--copies <string>] [--page-size <string>] [--color-mode <string>] [--duplex <string>] [--collate <bool>]
```

命令执行成功后，`data`字段返回`printerId`（实际使用的打印机标识）、`jobName`（任务名，取自文件名）和`state`（任务状态，固定为QUEUED，表示任务已入队）。

### 约束限制

- **开放对象限制**：本工具仅对系统应用开放（当前开放对象为小艺），三方应用无法调用。
- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请[ohos.permission.PRINT](../security/AccessToken/permissions-for-all.md#ohospermissionprint)权限（权限级别为normal，授权方式为系统授权）。
- **环境约束**：必须在应用沙箱环境下执行；文件会被复制到沙箱临时目录后打印，任务结束自动清理。
- **打印机约束**：
  - 不支持虚拟打印机（保存为文件场景由系统打印面板处理）。
  - 打印机状态为UNAVAILABLE（2）时任务提交失败，须先恢复打印机连接；未显式传入--printer-status时自动查询打印机实际上报状态。
- **文件约束**：--file-path必须是有效的绝对路径（解析后与原始输入完全一致），且文件存在、可读、大小大于0。
- **校验顺序**：必选参数 → 文件路径 → 沙箱环境 → 文件复制 → 打印机解析与状态校验 → 任务提交；打印机解析与任务提交均由打印服务侧校验ohos.permission.PRINT权限，命令返回首个未通过环节对应的错误码。
- **参数取值约束**：
  - 命令不校验打印机能力，参数取值不在打印机支持范围内时任务仍会提交，由打印链路后续处理；Agent须自行结合打印机实际情况选择参数。
  - --page-size、--color-mode、--duplex仅接受固定取值集合内的值；集合外的值不会报错，而是静默回落到默认值（分别为A4、黑白、单面），因此调用方须确保取值正确拼写。
  - --collate仅true或1生效为逐份，其余任意取值（含非法值）均按逐页处理；--copies解析失败时返回ERR_INVALID_INPUT。
  - --document-format以image/开头时按图片格式处理，其余按文档格式处理。
  - 无边距打印固定关闭（与打印预览默认效果对齐），不支持通过参数开启。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --file-path | string | 是 | 待打印文件的绝对路径，如/data/test.pdf。 |
| --document-format | string | 是 | 文档格式，如application/pdf、image/jpeg。 |
| --printer-id | string | 否 | 目标打印机标识。缺省时使用默认打印机；无默认打印机时命令失败。不可为虚拟打印机标识。 |
| --printer-uri | string | 否 | 打印机URI，如lpd://192.168.43.187:515/auto。缺省时根据printer-id自动查询；查询不到时命令失败。 |
| --printer-status | uint32 | 否 | 打印机状态：0=IDLE，1=BUSY，2=UNAVAILABLE，传入其他值返回ERR_INVALID_INPUT。缺省时自动查询打印机实际上报状态。 |
| --copies | string | 否 | 打印份数，正整数，默认为1。非数字或超出范围时返回ERR_INVALID_INPUT。 |
| --page-size | string | 否 | 页面尺寸：A4、A3、A5、B5、Letter、Legal。默认为A4。集合外的值静默回落为A4。 |
| --color-mode | string | 否 | 彩色模式：彩色/彩印/color（彩色），其余任意值（含黑白/单色/mono）均按黑白处理。缺省为黑白。 |
| --duplex | string | 否 | 双面模式：双面/双面长边/long（双面长边），双面短边/short（双面短边），其余任意值（含单面/none）均按单面处理。缺省为单面。 |
| --collate | bool | 否 | 逐份打印：true或1为逐份，其余取值为逐页。默认为true（逐份）。 |
| --help | flag | 否 | 显示start-print-job子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少必选参数（--file-path或--document-format）。 | 按提示补全必选参数，如`--file-path /data/test.pdf --document-format application/pdf`。 |
| ERR_INVALID_FILE_PATH | 文件路径无效（非绝对路径、路径解析不一致或超长）。 | 提供有效的绝对文件路径。 |
| ERR_INVALID_INPUT | 选项或参数取值非法（未知选项、份数/状态值解析失败等）。 | 按错误信息中的提示修正取值。 |
| ERR_FILE_OPEN_FAILED | 文件打开或复制失败（文件不存在、无权限、大小为0、沙箱临时文件创建失败等）。 | 检查文件路径存在且可读。 |
| ERR_INVALID_FD | 文件描述符无效。 | 检查文件是否可正常访问。 |
| ERR_SANDBOX_REQUIRED | 未在应用沙箱环境下执行。 | 在应用沙箱环境下执行本命令。 |
| ERR_NO_PRINTER | 系统中无已添加的打印机。 | 先添加打印机后重试。 |
| ERR_NO_DEFAULT_PRINTER | 未找到默认打印机。 | 设置默认打印机，或显式指定--printer-id。 |
| ERR_NO_PRINTER_URI | 无法获取打印机URI。 | 显式指定--printer-uri。 |
| ERR_VIRTUAL_PRINTER_NOT_SUPPORTED | 不支持虚拟打印机。 | 虚拟打印机任务由系统打印面板处理，请使用物理打印机。 |
| ERR_PRINTER_UNAVAILABLE | 打印机状态为UNAVAILABLE。 | 先连接打印机，或执行list-added-printers检查打印机状态。 |
| ERR_INVALID_PRINTER | 指定的打印机不存在。 | 检查--printer-id是否正确、打印机是否已添加。 |
| ERR_PERMISSION_DENIED | 权限不足，未申请ohos.permission.PRINT权限。 | 在应用配置中声明ohos.permission.PRINT权限。 |
| ERR_PRINT_RPC_FAILURE | 与打印服务通信失败。 | 检查打印服务是否运行、网络连接是否正常。 |
| ERR_PRINT_QUERY_FAILED | 查询打印机信息失败。 | 显式指定--printer-uri/--printer-status，或检查打印机连接状态。 |
| ERR_PRINT_JOB_FAILED | 打印任务提交失败。 | 检查系统日志中打印服务的详细错误信息。 |
| ERR_COMMAND_TIMEOUT | 命令执行超时。 | 稍后重试。 |

### 示例代码

- 使用默认打印机打印PDF文件（其余参数取默认值：1份、A4、黑白、单面）：

    ```bash
    ohos-print start-print-job --file-path /data/test.pdf --document-format application/pdf
    ```

- 指定打印机并设置份数、纸张、彩色、双面：

    ```bash
    ohos-print start-print-job --file-path /data/test.pdf --document-format application/pdf --printer-id printer001 --copies 3 --page-size A4 --color-mode 彩色 --duplex 双面
    ```

- 使用英文取值：

    ```bash
    ohos-print start-print-job --file-path /data/test.pdf --document-format application/pdf --page-size Letter --color-mode color --duplex short --collate false
    ```

- 输出示例（成功）：

    ```json
    {"type":"result","status":"success","data":{"printerId":"printer001","jobName":"test.pdf","state":"QUEUED"}}
    ```

- 输出示例（失败，打印机不可用）：

    ```json
    {"type":"result","status":"failed","errCode":"ERR_PRINTER_UNAVAILABLE","errMsg":"Printer is unavailable (status=UNAVAILABLE), cannot submit print job","suggestion":"Please connect the printer before submitting a print job,\nor use list-added-printers to check printer status"}
    ```
