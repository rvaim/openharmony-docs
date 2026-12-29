# Power Management Commands (ohos-powerManager)

<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=47c1f5da4cc156f0305da712c8827f55b0cb527f translatedAt=2026-12-29T01:52:40.391Z nl=1 -->

## Overview

ohos-powerManager is an OpenHarmony command-line interface (CLI) tool for controlling the system power state. It uses the internal PowerMgrClient APIs (inner_api) to put the device to sleep, wake it up, switch power modes, and manage the screen timeout. All commands require a system caller with the appropriate permissions. The tool returns results in JSON format, including error codes, causes, and suggested actions if a command fails. It is installed at `/system/bin/cli_tool/executable/ohos-powerManager`.

## Environment Requirements

- **Supported devices**: See [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**.
- **Permissions**: All commands require a system caller. The `suspend`, `wakeup`, `override-screen-off-time`, and `restore-screen-off-time` commands require `ohos.permission.POWER_MANAGER`. The `set-power-mode` command requires `ohos.permission.POWER_OPTIMIZATION`.
- **System service**: The power management service (powermgr process) must be running.

## help

Displays help information and lists all subcommands.

You can use either of the following commands:

```bash
# Method 1
ohos-powerManager help [command]

# Method 2
ohos-powerManager --help
```

Specify `command` to display detailed help for that subcommand.

## Putting the Device to Sleep (suspend)

### When to Use

Use `suspend` to turn off the screen and put the device into a low-power sleep state. You can also put the device to sleep immediately.

### Command Syntax

```bash
ohos-powerManager suspend [--immediately]
```

Specify the optional `--immediately` flag to put the device to sleep immediately. Otherwise, the device follows the default sleep behavior. On success, the command returns the command name, the reason for entering sleep mode, and whether the device went to sleep immediately.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must have the `ohos.permission.POWER_MANAGER` permission.
- **Parameters**: `--immediately` is optional.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --immediately | flag | No | Puts the device to sleep immediately, without the default delay. |
| --help | flag | No | Displays help for **suspend**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | Permission denied. | Check that the caller has the `ohos.permission.POWER_MANAGER` permission. |
| ERR_CONNECTION_FAIL | Failed to connect to the power management service. | Check whether the powermgr process is running properly. |
| ERR_FREQUENT_FUNCTION_CALL | The command was called too frequently. | Wait a while and try again. |

### Examples

- Put the device to sleep with the default delay:

    ```bash
    ohos-powerManager suspend
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"command":"suspend","reason":"application","immediately":false}}
    ```

- Put the device to sleep immediately:

    ```bash
    ohos-powerManager suspend --immediately
    ```

## Waking Up the Device (wakeup)

### When to Use

Use `wakeup` to wake the device from sleep and turn on the screen. You can provide a custom description of the wakeup event.

### Command Syntax

```bash
ohos-powerManager wakeup [--detail <string>]
```

The optional `--detail` parameter specifies the wakeup details. On success, the command returns the command name, the reason for waking up the device, and the wakeup details.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must have the `ohos.permission.POWER_MANAGER` permission.
- **Parameters**: `--detail` is an optional string.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --detail | string | No | Description of the wakeup event, for example, `user pressed power key`. |
| --help | flag | No | Displays help for **wakeup**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | Permission denied. | Check that the caller has the `ohos.permission.POWER_MANAGER` permission. |
| ERR_CONNECTION_FAIL | Failed to connect to the power management service. | Check whether the powermgr process is running properly. |
| ERR_FREQUENT_FUNCTION_CALL | The command was called too frequently. | Wait a while and try again. |

### Examples

- Wake up the device with the default description:

    ```bash
    ohos-powerManager wakeup
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"command":"wakeup","reason":"application","detail":"cli-call"}}
    ```

- Wake up the device with a custom description:

    ```bash
    ohos-powerManager wakeup --detail "user pressed power key"
    ```

## Setting the Power Mode (set-power-mode)

### When to Use

Use `set-power-mode` to change how the device manages power consumption by switching between normal mode (`normal`) and power saving mode (`powerSave`).

### Command Syntax

```bash
ohos-powerManager set-power-mode --mode <mode>
```

The required `--mode` parameter specifies the target power mode. On success, the command returns the command name and the target mode.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must have the `ohos.permission.POWER_OPTIMIZATION` permission.
- **Parameters**: `--mode` is required and must be set to `normal` or `powerSave`.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --mode | string | Yes | Power mode. The value can be `normal` (normal mode) or `powerSave` (power saving mode). |
| --help | flag | No | Displays help for **set-power-mode**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | Permission denied. | Check that the caller has the `ohos.permission.POWER_OPTIMIZATION` permission. |
| ERR_CONNECTION_FAIL | Failed to connect to the power management service. | Check whether the powermgr process is running properly. |
| ERR_POWER_MODE_TRANSIT_FAILED | Failed to switch power modes. | Check whether the device can switch to the target power mode in its current state. |
| ERR_PARAM_INVALID | Invalid parameter. | Set `--mode` to `normal` or `powerSave`. |

### Examples

- Switch to normal mode:

    ```bash
    ohos-powerManager set-power-mode --mode normal
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"command":"set-power-mode","mode":"normal"}}
    ```

- Switch to power saving mode:

    ```bash
    ohos-powerManager set-power-mode --mode powerSave
    ```

## Overriding the Screen Timeout (override-screen-off-time)

### When to Use

Use `override-screen-off-time` to temporarily change how long the system waits before turning off the screen.

### Command Syntax

```bash
ohos-powerManager override-screen-off-time --time <timeout_ms>
```

The required `--time` parameter specifies the screen timeout. On success, the command returns the command name and the timeout.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must have the `ohos.permission.POWER_MANAGER` permission.
- **Parameters**: `--time` is required and must be a positive integer in milliseconds.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --time | int | Yes | Screen timeout in milliseconds. The value must be a positive integer. For example, 30000 represents 30 seconds. |
| --help | flag | No | Displays help for **override-screen-off-time**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | Permission denied. | Check that the caller has the `ohos.permission.POWER_MANAGER` permission. |
| ERR_CONNECTION_FAIL | Failed to connect to the power management service. | Check whether the powermgr process is running properly. |
| ERR_PARAM_INVALID | Invalid parameter. | Set `--time` to a positive integer. |
| ERR_WRITE_OPERATION_FAILED | Failed to write the setting. | Check the status of the power management service and try again. |

### Examples

- Set the screen timeout to 30 seconds:

    ```bash
    ohos-powerManager override-screen-off-time --time 30000
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"command":"override-screen-off-time","timeout":30000}}
    ```

- Set the screen timeout to 5 minutes:

    ```bash
    ohos-powerManager override-screen-off-time --time 300000
    ```

## Restoring the Default Screen Timeout (restore-screen-off-time)

### When to Use

Use `restore-screen-off-time` to remove the override set by `override-screen-off-time` and restore the default screen timeout.

### Command Syntax

```bash
ohos-powerManager restore-screen-off-time
```

This command takes no arguments. On success, it returns the command name.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must have the `ohos.permission.POWER_MANAGER` permission.
- **Parameters**: This command takes no arguments. It ignores any extra arguments.
- **Prerequisite**: You are advised to run `override-screen-off-time` before using this command.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for **restore-screen-off-time**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | Permission denied. | Check that the caller has the `ohos.permission.POWER_MANAGER` permission. |
| ERR_CONNECTION_FAIL | Failed to connect to the power management service. | Check whether the powermgr process is running properly. |

### Examples

- Restore the default screen timeout:

    ```bash
    ohos-powerManager restore-screen-off-time
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"command":"restore-screen-off-time"}}
    ```

For details about the power management APIs, see [@ohos.power](../reference/apis-basic-services-kit/js-apis-power.md).
