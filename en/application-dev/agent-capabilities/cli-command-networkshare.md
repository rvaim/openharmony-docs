# Network Sharing Tool (ohos-networkShare)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=f8204eee6f650b001cd68ecd8cf9746eac0c568d translatedAt=2026-12-29T01:52:17.784Z nl=1 -->

Use ohos-networkShare to check whether the device supports network sharing, check whether sharing is active, and start or stop sharing via a Wi-Fi hotspot, USB tethering, or Bluetooth tethering. Only system callers can use this tool. Regular applications cannot use it. Run `ohos-networkShare --help` to list all supported subcommands.

## Checking Support for Network Sharing (is-supported)

### When to Use

Use `is-supported` to check whether the device supports network sharing.

### Command Syntax

```bash
ohos-networkShare is-supported
```

On success, the command returns whether the device supports network sharing.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. Request the `ohos.permission.cli.GET_HOTSPOT` permission before running this command.
- **Caller**: Only system callers can run this command. Regular applications cannot use it.
- **Parameters**: This command takes no arguments.

### Parameters

This command takes no arguments.

### Return Values

The `data` field in the response contains the following information:

| Field | Description |
| -------- | -------- |
| supported | The value is `true` if the device supports network sharing and `false` otherwise. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_NET_INTERNAL_ERROR | 1. Insufficient permissions.<br>2. The caller is not a system caller.<br>3. Failed to check whether the device supports network sharing. | 1. Request the `ohos.permission.cli.GET_HOTSPOT` permission.<br>2. Make sure a system process runs the command.<br>3. Verify that the device supports network sharing and try again. |

### Examples

- Check whether the device supports network sharing:

    ```bash
    ohos-networkShare is-supported
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"supported":true}}
    ```

## Checking the Network Sharing Status (is-sharing)

### When to Use

Use `is-sharing` to check whether the device is currently sharing its network connection via a Wi-Fi hotspot, USB tethering, or Bluetooth tethering.

### Command Syntax

```bash
ohos-networkShare is-sharing
```

On success, the command returns whether network sharing is active.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. Request the `ohos.permission.cli.GET_HOTSPOT` permission before running this command.
- **Caller**: Only system callers can run this command. Regular applications cannot use it.
- **Parameters**: This command takes no arguments.

### Parameters

This command takes no arguments.

### Return Values

The `data` field in the response contains the following information:

| Field | Description |
| -------- | -------- |
| sharing | The value is `true` if network sharing is active and `false` otherwise. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_NET_INTERNAL_ERROR | 1. Insufficient permissions.<br>2. The caller is not a system caller.<br>3. Failed to query the network sharing status. | 1. Request the `ohos.permission.cli.GET_HOTSPOT` permission.<br>2. Make sure a system process runs the command.<br>3. Try again later. |

### Examples

- Check the network sharing status:

    ```bash
    ohos-networkShare is-sharing
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"sharing":true}}
    ```

## Starting Network Sharing (start)

### When to Use

Use `start` to start sharing the network connection using the specified method.

### Command Syntax

```bash
ohos-networkShare start --type <wifi|usb|bluetooth>
```

On success, the device starts sharing its network connection using the specified method.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. Request the `ohos.permission.cli.SET_HOTSPOT` permission before running this command.
- **Caller**: Only system callers can run this command. Regular applications cannot use it.
- **Parameters**: `--type` is required. The only valid values are `wifi`, `usb`, and `bluetooth`.

### Parameters

| Parameter | Description |
| ------ | ---- |
| `--type <type>` | Required. Type of network sharing: `wifi` (Wi-Fi hotspot), `usb` (USB tethering), or `bluetooth` (Bluetooth tethering). |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | The required parameter `--type` is missing. | Specify `--type`, for example, `ohos-networkShare start --type wifi`. |
| ERR_ARG_INVALID | Invalid parameter value. | Set `--type` to `wifi`, `usb`, or `bluetooth`. |
| ERR_NET_INTERNAL_ERROR | 1. Insufficient permissions.<br>2. The caller is not a system caller.<br>3. Failed to start network sharing. | 1. Request the `ohos.permission.cli.SET_HOTSPOT` permission.<br>2. Make sure a system process runs the command.<br>3. Check whether the device supports the specified sharing method and try again. |

### Examples

- Start a Wi-Fi hotspot:

    ```bash
    ohos-networkShare start --type wifi
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"message":"Network sharing started successfully","type":"wifi"}}
    ```

## Stopping Network Sharing (stop)

### When to Use

Use `stop` to stop sharing the network connection via the specified method.

### Command Syntax

```bash
ohos-networkShare stop --type <wifi|usb|bluetooth>
```

On success, the device stops sharing its network connection via the specified method.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. Request the `ohos.permission.cli.SET_HOTSPOT` permission before running this command.
- **Caller**: Only system callers can run this command. Regular applications cannot use it.
- **Parameters**: `--type` is required. The only valid values are `wifi`, `usb`, and `bluetooth`.

### Parameters

| Parameter | Description |
| ------ | ---- |
| `--type <type>` | Required. Type of network sharing: `wifi` (Wi-Fi hotspot), `usb` (USB tethering), or `bluetooth` (Bluetooth tethering). |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | The required parameter `--type` is missing. | Specify `--type`, for example, `ohos-networkShare stop --type wifi`. |
| ERR_ARG_INVALID | Invalid parameter value. | Set `--type` to `wifi`, `usb`, or `bluetooth`. |
| ERR_NET_INTERNAL_ERROR | 1. Insufficient permissions.<br>2. The caller is not a system caller.<br>3. Failed to stop network sharing. | 1. Request the `ohos.permission.cli.SET_HOTSPOT` permission.<br>2. Make sure a system process runs the command.<br>3. Verify that the specified type of network sharing is active and try again. |

### Examples

- Stop a Wi-Fi hotspot:

    ```bash
    ohos-networkShare stop --type wifi
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"message":"Network sharing stopped successfully","type":"wifi"}}
    ```
