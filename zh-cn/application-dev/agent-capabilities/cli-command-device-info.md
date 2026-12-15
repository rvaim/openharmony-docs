# 设备信息查询命令（ohos-deviceInfo）

<!--Kit: Basic Services Kit-->
<!--Subsystem: Startup-->
<!--Owner: @chenjinxiang3-->
<!--Designer: @chenjinxiang3-->
<!--Tester: @liuhaonan2-->
<!--Adviser: @fang-jinxu-->

## 简介

ohos-deviceInfo是OpenHarmony提供的设备信息查询CLI（Command Line Interface，命令行界面）工具，用于查询OS版本和发行版信息。该工具封装`libbegetutil`的11个设备信息getter接口（7个字符串型 + 4个整数型），提供只读查询能力，不支持写操作和跨设备查询。所有接口均为纯同步调用，直接读取系统参数共享内存，无IPC、无事件循环。该工具执行结果输出为JSON格式，并提供详细的错误码、错误原因和解决建议。ohos-deviceInfo的安装路径为`/system/bin/cli_tool/executable/ohos-deviceInfo`。

## 环境要求

- **设备限制**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **权限要求**：本工具不涉及任何`ohos.permission`权限，所有命令均可直接执行。
- **系统服务**：无需依赖系统服务，直接读取系统参数共享内存。

## help

查看帮助信息和所有子命令。

支持以下两种命令格式：

```bash
# 方式一
ohos-deviceInfo help [command]

# 方式二
ohos-deviceInfo --help
```

指定`command`时可查看该子命令的详细帮助信息。

## 查询单个字段命令（get）

### 场景介绍

get命令用于查询单个设备信息字段，适用于仅需获取某个特定设备属性的场景。一次调用仅支持查询一个字段，如需查询多个字段请使用[all](#查询全部字段命令all)命令。

### 命令格式

```bash
ohos-deviceInfo get <field>
```

`<field>`为位置参数，直接跟在子命令后，无需使用`--`前缀。命令执行成功后，返回指定字段的名称和值。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。
- **参数约束**：`<field>`为必填参数，且必须为已支持的字段名，否则返回对应错误码。
- **字段值约束**：字段名区分大小写，需与[字段列表](#字段列表)中的名称完全一致。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| \<field\> | string | 是 | 待查询的设备信息字段名，如`osFullName`、`displayVersion`、`sdkApiVersion`。支持的字段详见[字段列表](#字段列表)。 |
| --help | flag | 否 | 显示get子命令的帮助信息。 |

### 字段列表

get命令支持以下11个字段，分为字符串型和整数型两类。

**字符串型字段（7个）**

| 字段名 | 说明 | 对应接口 |
| -------- | -------- | -------- |
| osFullName | OS全名。 | GetOSFullName |
| osReleaseType | OS发布类型。 | GetOsReleaseType |
| displayVersion | 显示版本号。 | GetDisplayVersion |
| distributionOSName | 发行版OS名称。 | GetDistributionOSName |
| distributionOSVersion | 发行版OS版本。 | GetDistributionOSVersion |
| distributionOSApiName | 发行版OS API名称。 | GetDistributionOSApiName |
| distributionOSReleaseType | 发行版OS发布类型。 | GetDistributionOSReleaseType |

**整数型字段（4个）**

| 字段名 | 说明 | 对应接口 |
| -------- | -------- | -------- |
| sdkApiVersion | SDK API版本号。 | GetSdkApiVersion |
| sdkMinorApiVersion | SDK次版本号。 | GetSdkMinorApiVersion |
| sdkPatchApiVersion | SDK补丁版本号。 | GetSdkPatchApiVersion |
| distributionOSApiVersion | 发行版OS API版本号。 | GetDistributionOSApiVersion |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少必填参数`<field>`。 | 提供字段名，如`ohos-deviceInfo get osFullName`。 |
| ERR_ARG_INVALID | 未知字段名或未知子命令。 | 运行`ohos-deviceInfo all`查看全部有效字段；运行`ohos-deviceInfo --help`查看支持的子命令。 |

### 示例代码

- 查询OS全名：

    ```bash
    ohos-deviceInfo get osFullName
    ```

    输出示例：

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "osFullName": "OpenHarmony"
      }
    }
    ```

- 查询显示版本号：

    ```bash
    ohos-deviceInfo get displayVersion
    ```

- 查询SDK API版本号（整数型字段）：

    ```bash
    ohos-deviceInfo get sdkApiVersion
    ```

    输出示例：

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "sdkApiVersion": 18
      }
    }
    ```

- 查询未知字段（错误场景）：

    ```bash
    ohos-deviceInfo get unknownField
    ```

    输出示例：

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "Unknown field name 'unknownField'. Context: get <field>",
      "suggestion": "Run 'ohos-deviceInfo all' to list all valid fields. Example: ohos-deviceInfo get osFullName"
    }
    ```

- 缺少参数（错误场景）：

    ```bash
    ohos-deviceInfo get
    ```

    输出示例：

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_ARG_MISSING",
      "errMsg": "Missing required parameter: <field>. Context: get <field>",
      "suggestion": "Provide a device info field name. Example: ohos-deviceInfo get osFullName"
    }
    ```

## 查询全部字段命令（all）

### 场景介绍

all命令用于一次性查询全部11个设备信息字段，适用于设备完整画像和版本诊断场景。该命令不接受任何参数。

### 命令格式

```bash
ohos-deviceInfo all
```

命令执行成功后，返回全部11个字段的名称和值。字段说明详见[字段列表](#字段列表)。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。
- **参数约束**：该命令不接受任何参数，传入额外参数将被忽略。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --help | flag | 否 | 显示all子命令的帮助信息。 |

### 错误码

all命令直接读取系统参数共享内存，正常情况下不会返回错误码。若出现异常，请检查系统参数服务是否正常初始化。

### 示例代码

- 查询全部设备信息：

    ```bash
    ohos-deviceInfo all
    ```

    输出示例：

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "osFullName": "OpenHarmony",
        "osReleaseType": "Release",
        "displayVersion": "OpenHarmony 5.0.1",
        "distributionOSName": "OpenHarmony",
        "distributionOSVersion": "5.0.1",
        "distributionOSApiName": "5.0.1(API18)",
        "distributionOSReleaseType": "Release",
        "sdkApiVersion": 18,
        "sdkMinorApiVersion": 0,
        "sdkPatchApiVersion": 1,
        "distributionOSApiVersion": 18
      }
    }
    ```

设备信息相关API的详细说明请参见[设备信息](../reference/apis-basic-services-kit/js-apis-device-info.md)和[系统属性](../reference/apis-basic-services-kit/js-apis-system-parameter.md)。
