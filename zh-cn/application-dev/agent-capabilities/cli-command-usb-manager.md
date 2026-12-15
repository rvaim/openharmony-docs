# USB管理命令（ohos-usbManager）

<!--Kit: Basic Services Kit-->
<!--Subsystem: USB-->
<!--Owner: @hwymlgitcode-->
<!--Designer: @w00373942-->
<!--Tester: @dong-dongzhen-->
<!--Adviser: @fang-jinxu-->

## 简介

ohos-usbManager是OpenHarmony提供的USB管理CLI（Command Line Interface，命令行界面）工具，用于查询USB设备、USB配件（Accessory）和串口信息。该工具以只读方式查询USB连接状态，执行结果输出为JSON格式，并提供详细的错误码、错误原因和解决建议。ohos-usbManager的安装路径为`/system/bin/cli_tool/executable/ohos-usbManager`。

## help

查看帮助信息和所有子命令。

支持以下两种命令格式：

```bash
# 方式一
ohos-usbManager help

# 方式二
ohos-usbManager --help
```

## get-device-list

查询当前已连接的USB外设列表，返回每个设备的基本信息、配置（Config）、接口（Interface）和端点（Endpoint）等完整描述符信息。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；本命令无权限要求。
- **过滤规则**：自动过滤USB Hub设备（设备类为0x09），仅返回外设信息。

### 命令格式

```bash
ohos-usbManager get-device-list [--help] [--version]
```

### 参数说明

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| --help | flag | 否 | 显示get-device-list子命令的帮助信息。 |
| --version | flag | 否 | 显示版本信息。 |

### 设备信息字段说明

| 字段名 | 说明 |
|--------|------|
| busNum | USB总线编号。 |
| devAddress | USB设备地址。 |
| name | 设备名称。 |
| manufacturerName | 设备制造商名称。 |
| productName | 设备产品名称。 |
| version | USB版本号。 |
| vendorId | 厂商ID。 |
| productId | 产品ID。 |
| clazz | USB设备类。 |
| subClass | USB设备子类。 |
| protocol | USB协议。 |
| serial | 设备序列号。 |
| configs | 设备配置列表，详见[配置信息字段说明](#配置信息字段说明)。 |

#### 配置信息字段说明

| 字段名 | 说明 |
|--------|------|
| id | 配置索引。 |
| name | 配置名称。 |
| attributes | 配置属性。 |
| maxPower | 配置所需最大供电，单位为2mA。 |
| isRemoteWakeup | 是否支持远程唤醒。 |
| isSelfPowered | 是否自供电。 |
| interfaces | 接口列表，详见[接口信息字段说明](#接口信息字段说明)。 |

#### 接口信息字段说明

| 字段名 | 说明 |
|--------|------|
| id | 接口ID。 |
| name | 接口名称。 |
| clazz | 接口类。 |
| subClass | 接口子类。 |
| protocol | 接口协议。 |
| alternateSetting | 备用设置索引。 |
| endpoints | 端点列表，详见[端点信息字段说明](#端点信息字段说明)。 |

#### 端点信息字段说明

| 字段名 | 说明 |
|--------|------|
| address | 端点地址。 |
| attributes | 端点属性。 |
| interval | 端点轮询间隔。 |
| maxPacketSize | 端点支持的最大包大小。 |
| direction | 传输方向，0表示输出（OUT），1表示输入（IN）。 |
| number | 端点号。 |
| type | 传输类型，0表示控制传输（Control），1表示同步传输（Isochronous），2表示批量传输（Bulk），3表示中断传输（Interrupt）。 |
| interfaceId | 所属接口ID。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| MISSING_SUBCOMMAND | 缺少子命令。 | 使用`ohos-usbManager --help`查看可用命令。 |
| UNKNOWN_SUBCOMMAND | 未知的子命令。 | 使用`ohos-usbManager --help`查看可用命令。 |
| USB_SERVICE_UNAVAILABLE | USB服务不可用。 | 检查USB服务是否正常运行。 |
| PERMISSION_DENIED | 权限校验失败。 | 检查是否具有相应的USB访问权限。 |
| QUERY_FAILED | 查询失败。 | 检查设备是否连接正常，连接是否正常。 |

### 示例代码

**命令示例：**

```bash
# 查询所有已连接的USB设备
ohos-usbManager get-device-list

# 查看get-device-list子命令帮助
ohos-usbManager get-device-list --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "number": 1,
        "list": [
            {
                "busNum": 1,
                "devAddress": 2,
                "serial": "",
                "name": "USB Mouse",
                "manufacturerName": "ExampleManufacturer",
                "productName": "Example Mouse",
                "version": "2.0",
                "vendorId": 1234,
                "productId": 5678,
                "clazz": 0,
                "subClass": 0,
                "protocol": 0,
                "configs": [
                    {
                        "id": 1,
                        "attributes": 160,
                        "maxPower": 50,
                        "name": "Config 1",
                        "isRemoteWakeup": false,
                        "isSelfPowered": false,
                        "interfaces": [
                            {
                                "id": 0,
                                "protocol": 2,
                                "clazz": 3,
                                "subClass": 1,
                                "alternateSetting": 0,
                                "name": "HID Interface",
                                "endpoints": [
                                    {
                                        "address": 129,
                                        "attributes": 3,
                                        "interval": 10,
                                        "maxPacketSize": 8,
                                        "direction": 1,
                                        "number": 1,
                                        "type": 3,
                                        "interfaceId": 0
                                    }
                                ]
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```

## get-accessory-list

查询当前已连接的USB配件（Accessory）列表，返回每个配件的厂商、产品、描述等信息。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；本命令无权限要求。

### 命令格式

```bash
ohos-usbManager get-accessory-list [--help] [--version]
```

### 参数说明

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| --help | flag | 否 | 显示get-accessory-list子命令的帮助信息。 |
| --version | flag | 否 | 显示版本信息。 |

### 配件信息字段说明

| 字段名 | 说明 |
|--------|------|
| manufacturer | 配件制造商名称。 |
| product | 配件产品名称。 |
| description | 配件描述信息。 |
| version | 配件版本。 |
| serialNumber | 配件序列号。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| MISSING_SUBCOMMAND | 缺少子命令。 | 使用`ohos-usbManager --help`查看可用命令。 |
| UNKNOWN_SUBCOMMAND | 未知的子命令。 | 使用`ohos-usbManager --help`查看可用命令。 |
| USB_SERVICE_UNAVAILABLE | USB服务不可用。 | 检查USB服务是否正常运行。 |
| PERMISSION_DENIED | 权限校验失败。 | 检查是否具有相应的USB访问权限。 |
| QUERY_FAILED | 查询失败。 | 检查设备是否连接正常，连接是否正常。 |

### 示例代码

**命令示例：**

```bash
# 查询所有已连接的USB配件
ohos-usbManager get-accessory-list

# 查看get-accessory-list子命令帮助
ohos-usbManager get-accessory-list --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "number": 1,
        "list": [
            {
                "manufacturer": "ExampleManufacturer",
                "product": "Example Accessory",
                "description": "USB Accessory Demo",
                "version": "1.0",
                "serialNumber": ""
            }
        ]
    }
}
```

## get-serial-list

查询当前可用的USB串口列表，返回每个串口的端口ID和设备名称。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；本命令无权限要求。

### 命令格式

```bash
ohos-usbManager get-serial-list [--help] [--version]
```

### 参数说明

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| --help | flag | 否 | 显示get-serial-list子命令的帮助信息。 |
| --version | flag | 否 | 显示版本信息。 |

### 串口信息字段说明

| 字段名 | 说明 |
|--------|------|
| portId | 串口ID。 |
| deviceName | 设备名称，格式为"总线号-设备地址"（busNum-devAddr）。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| MISSING_SUBCOMMAND | 缺少子命令。 | 使用`ohos-usbManager --help`查看可用命令。 |
| UNKNOWN_SUBCOMMAND | 未知的子命令。 | 使用`ohos-usbManager --help`查看可用命令。 |
| USB_SERVICE_UNAVAILABLE | USB服务不可用。 | 检查USB服务是否正常运行。 |
| PERMISSION_DENIED | 权限校验失败。 | 检查是否具有相应的USB访问权限。 |
| SERIAL_PORT_NOT_FOUND | 串口不存在。 | 检查串口设备是否已连接。 |
| QUERY_FAILED | 查询失败。 | 检查设备是否连接正常，连接是否正常。 |

### 示例代码

**命令示例：**

```bash
# 查询所有可用的USB串口
ohos-usbManager get-serial-list

# 查看get-serial-list子命令帮助
ohos-usbManager get-serial-list --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "number": 1,
        "list": [
            {
                "portId": 1,
                "deviceName": "1-2"
            }
        ]
    }
}
```

## 错误返回示例

当命令执行失败时，输出格式如下：

```json
{
    "type": "result",
    "status": "failed",
    "errCode": "USB_SERVICE_UNAVAILABLE",
    "errMsg": "Query failed",
    "suggestion": "Please check if the device is connected and the connection is normal."
}
```
