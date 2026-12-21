# 时间查询命令（ohos-queryTime）

<!--Kit: Basic Services Kit-->
<!--Subsystem: Time-->
<!--Owner: @huaxin05-->
<!--Designer: @hu-kai45-->
<!--Tester: @murphy1984-->
<!--Adviser: @fang-jinxu-->

## 简介

ohos-queryTime是OpenHarmony提供的时间查询CLI（Command Line Interface，命令行界面）工具，用于查询系统时间信息，包括UTC时间（墙钟时间）、开机时间、单调时间和当前时区。该工具为只读查询工具，仅支持查询，不支持设置或修改系统时间。该工具执行结果输出为JSON格式，并提供详细的错误码、错误原因和解决建议。ohos-queryTime的安装路径为`/system/bin/cli_tool/executable/ohos-queryTime`。

## 环境要求

- **设备限制**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **权限要求**：本工具不涉及任何`ohos.permission`权限，所有命令均可直接执行。
- **系统服务**：本工具依赖`time_service`系统能力，需确保该系统能力正常运行。

## help

查看帮助信息和所有子命令。

支持以下两种命令格式：

```bash
# 方式一：查看全部帮助信息
ohos-queryTime --help

# 方式二：查看指定子命令的帮助信息
ohos-queryTime <command> --help
```

> **说明：**
>
> 未指定任何命令直接执行`ohos-queryTime`时，默认输出全部帮助信息。

### 公共错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| ERR_UNKNOWN_COMMAND | 未知命令。 | 检查命令名称是否正确，使用`ohos-queryTime --help`查看支持的子命令。 |

## get-wall-time

获取UTC时间（墙钟时间），即从1970-01-01 00:00:00 UTC开始的毫秒数。

### 命令格式

```bash
ohos-queryTime get-wall-time
```

### 参数说明

| 参数名 | 说明 |
|------|------|
| `--help` | 可选，查看get-wall-time命令的帮助信息。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| ERR_CLIENT_INIT | 客户端初始化失败。 | 检查`time_service`系统能力是否已启动。 |
| ERR_GET_WALL_TIME | 获取UTC时间失败。 | 检查系统时间服务状态和权限。 |

### 示例代码

**命令示例：**

```bash
# 获取UTC时间
ohos-queryTime get-wall-time

# 查看get-wall-time命令帮助
ohos-queryTime get-wall-time --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "time": 1714305600000,
        "unit": "ms"
    }
}
```

## get-boot-time

获取开机时间，即系统开机以来的毫秒数，包含系统休眠的时间。

### 命令格式

```bash
ohos-queryTime get-boot-time
```

### 参数说明

| 参数名 | 说明 |
|------|------|
| `--help` | 可选，查看get-boot-time命令的帮助信息。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| ERR_CLIENT_INIT | 客户端初始化失败。 | 检查`time_service`系统能力是否已启动。 |
| ERR_GET_BOOT_TIME | 获取开机时间失败。 | 检查系统时间服务状态。 |

### 示例代码

**命令示例：**

```bash
# 获取开机时间
ohos-queryTime get-boot-time

# 查看get-boot-time命令帮助
ohos-queryTime get-boot-time --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "time": 3600000,
        "unit": "ms"
    }
}
```

## get-monotonic-time

获取单调时间，即系统开机以来的毫秒数，不包含系统休眠的时间，适用于需要精确计时的场景。

### 命令格式

```bash
ohos-queryTime get-monotonic-time
```

### 参数说明

| 参数名 | 说明 |
|------|------|
| `--help` | 可选，查看get-monotonic-time命令的帮助信息。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| ERR_CLIENT_INIT | 客户端初始化失败。 | 检查`time_service`系统能力是否已启动。 |
| ERR_GET_MONOTONIC_TIME | 获取单调时间失败。 | 检查系统时间服务状态。 |

### 示例代码

**命令示例：**

```bash
# 获取单调时间
ohos-queryTime get-monotonic-time

# 查看get-monotonic-time命令帮助
ohos-queryTime get-monotonic-time --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "time": 3500000,
        "unit": "ms"
    }
}
```

## get-time-zone

获取当前系统时区ID，格式遵循IANA时区数据库，如`Asia/Shanghai`、`America/New_York`。

### 命令格式

```bash
ohos-queryTime get-time-zone
```

### 参数说明

| 参数名 | 说明 |
|------|------|
| `--help` | 可选，查看get-time-zone命令的帮助信息。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| ERR_CLIENT_INIT | 客户端初始化失败。 | 检查`time_service`系统能力是否已启动。 |
| ERR_GET_TIME_ZONE | 获取时区失败。 | 检查系统时间服务状态。 |

### 示例代码

**命令示例：**

```bash
# 获取当前时区
ohos-queryTime get-time-zone

# 查看get-time-zone命令帮助
ohos-queryTime get-time-zone --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "timezone": "Asia/Shanghai"
    }
}
```

系统时间和时区相关API的详细说明请参见[@ohos.systemDateTime (系统时间、时区)](../reference/apis-basic-services-kit/js-apis-date-time.md)。
