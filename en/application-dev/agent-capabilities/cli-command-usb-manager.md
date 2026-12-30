# USB Management Commands (ohos-usbManager)

<!--Kit: Basic Services Kit-->
<!--Subsystem: USB-->
<!--Owner: @hwymlgitcode-->
<!--Designer: @w00373942-->
<!--Tester: @dong-dongzhen-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=971f851e64721d00b8e6998545266f1bcb6e7674 translatedAt=2026-12-29T01:52:41.045Z nl=1 -->

## Overview

`ohos-usbManager` is an OpenHarmony command-line tool that queries USB devices, accessories, and serial ports. It provides read-only access to USB connection information, outputs JSON, and provides detailed error codes, causes, and suggested actions. It is installed at `/system/bin/cli_tool/executable/ohos-usbManager`.

## help

Displays help information and lists all subcommands.

```bash
ohos-usbManager --help
```

## version

Displays the tool version.

```bash
ohos-usbManager --version
```

## get-device-list

Lists connected USB peripherals and returns complete descriptors for each device, including basic information, configurations, interfaces, and endpoints.

### Constraints

- **Device and permission requirements**: For device requirements, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. This command does not require any permissions.
- **Filtering**: The command excludes USB hubs (device class 0x09) and returns information only about peripherals.

### Command Syntax

```bash
ohos-usbManager get-device-list
```

### Device Fields

| Field | Description |
|--------|------|
| busNum | USB bus number. |
| devAddress | USB device address. |
| name | Device name. |
| manufacturerName | Device manufacturer name. |
| productName | Device product name. |
| version | USB version number. |
| vendorId | Vendor ID. |
| productId | Product ID. |
| clazz | USB device class. |
| subClass | USB device subclass. |
| protocol | USB protocol. |
| serial | Device serial number. |
| configs | List of device configurations. See [Configuration Fields](#configuration-fields). |

### Configuration Fields

| Field | Description |
|--------|------|
| id | Configuration index. |
| name | Configuration name. |
| attributes | Configuration attributes. |
| maxPower | Maximum power required by the configuration, in units of 2 mA. |
| isRemoteWakeup | Whether remote wakeup is supported. |
| isSelfPowered | Whether the device is self-powered. |
| interfaces | List of interfaces. See [Interface Fields](#interface-fields). |

### Interface Fields

| Field | Description |
|--------|------|
| id | Interface ID. |
| name | Interface name. |
| clazz | Interface class. |
| subClass | Interface subclass. |
| protocol | Interface protocol. |
| alternateSetting | Alternate setting index. |
| endpoints | List of endpoints. See [Endpoint Fields](#endpoint-fields). |

### Endpoint Fields

| Field | Description |
|--------|------|
| address | Endpoint address. |
| attributes | Endpoint attributes. |
| interval | Endpoint polling interval. |
| maxPacketSize | Maximum packet size supported by the endpoint. |
| direction | Transfer direction. `0` means OUT and `1` means IN. |
| number | Endpoint number. |
| type | Transfer type. `0` means control, `1` means isochronous, `2` means bulk, and `3` means interrupt. |
| interfaceId | ID of the associated interface. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| MISSING_SUBCOMMAND | A subcommand is missing. | Run `ohos-usbManager --help` to view available commands. |
| UNKNOWN_SUBCOMMAND | The subcommand is unknown. | Run `ohos-usbManager --help` to view available commands. |
| USB_SERVICE_UNAVAILABLE | The USB service is unavailable. | Check that the USB service is running. |
| QUERY_FAILED | The query failed. | Check that the device is connected. |

### Code Example

**Example command:**

```bash
# List all connected USB devices.
ohos-usbManager get-device-list
```

**Sample output:**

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

Lists connected USB accessories and returns each accessory's manufacturer, product, description, and other information.

### Constraints

- **Device and permission requirements**: For device requirements, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. This command does not require any permissions.

### Command Syntax

```bash
ohos-usbManager get-accessory-list
```

### Accessory Fields

| Field | Description |
|--------|------|
| manufacturer | Accessory manufacturer name. |
| product | Accessory product name. |
| description | Accessory description. |
| version | Accessory version. |
| serialNumber | Accessory serial number. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| MISSING_SUBCOMMAND | A subcommand is missing. | Run `ohos-usbManager --help` to view available commands. |
| UNKNOWN_SUBCOMMAND | The subcommand is unknown. | Run `ohos-usbManager --help` to view available commands. |
| USB_SERVICE_UNAVAILABLE | The USB service is unavailable. | Check that the USB service is running. |
| QUERY_FAILED | The query failed. | Check that the device is connected. |

### Code Example

**Example command:**

```bash
# List all connected USB accessories.
ohos-usbManager get-accessory-list
```

**Sample output:**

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

Lists available USB serial ports and returns the port ID and device name for each port.

### Constraints

- **Device and permission requirements**: For device requirements, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. This command does not require any permissions.

### Command Syntax

```bash
ohos-usbManager get-serial-list
```

### Serial Port Fields

| Field | Description |
|--------|------|
| portId | Serial port ID. |
| deviceName | Device name in the format `busNum-devAddr` (bus number followed by device address). |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| MISSING_SUBCOMMAND | A subcommand is missing. | Run `ohos-usbManager --help` to view available commands. |
| UNKNOWN_SUBCOMMAND | The subcommand is unknown. | Run `ohos-usbManager --help` to view available commands. |
| USB_SERVICE_UNAVAILABLE | The USB service is unavailable. | Check that the USB service is running. |
| QUERY_FAILED | The query failed. | Check that the device is connected. |

### Code Example

**Example command:**

```bash
# List all available USB serial ports.
ohos-usbManager get-serial-list
```

**Sample output:**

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

## Error Output Example

When a command fails, it returns output in the following format:

```json
{
    "type": "result",
    "status": "failed",
    "errCode": "USB_SERVICE_UNAVAILABLE",
    "errMsg": "Query failed",
    "suggestion": "Please check if the device is connected and the connection is normal."
}
```
