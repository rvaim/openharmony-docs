# Display Management Commands (ohos-displayManager)

<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=a82d13d141c58063d05d831b5c7b74e70207edd8 translatedAt=2026-12-29T01:52:17.784Z nl=1 -->

## Overview

ohos-displayManager is an OpenHarmony command-line interface (CLI) tool for adjusting screen brightness. It uses the internal APIs of DisplayPowerMgrClient and supports continuous adjustment. It must run as a system application and does not require any `ohos.permission` declarations. The tool returns results in JSON format, including error codes, causes, and suggested actions if a command fails. It is installed at `/system/bin/cli_tool/executable/ohos-displayManager`.

## Environment Requirements

- **Supported devices**: See [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**.
- **Permissions**: The caller must be a system application (system caller). No `ohos.permission` declarations are required.
- **System capability**: SystemCapability.PowerManager.DisplayPowerManager.

## help

Displays help information and lists all subcommands.

You can use either of the following commands:

```bash
# Method 1
ohos-displayManager help [command]

# Method 2
ohos-displayManager --help
```

Specify `command` to display detailed help for that subcommand.

## Setting the Screen Brightness (set-brightness)

### When to Use

Use `set-brightness` to adjust the screen brightness. This command supports continuous adjustment.

### Command Syntax

```bash
ohos-displayManager set-brightness --value <value> [--continuous]
```

The required `--value` parameter specifies the target brightness. The optional `--continuous` flag enables continuous adjustment. On success, the command returns the result of the operation.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must be a system application.
- **Parameters**: `--value` is required and must be an integer. `--continuous` is optional.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --value | int | Yes | Target brightness, for example, 128, 100, or 255. |
| --continuous | flag | No | Enables continuous adjustment. |
| --help | flag | No | Displays help for **set-brightness**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_PARAM_INVALID | Invalid parameter. | Set `--value` to a valid integer brightness value. |
| ERR_PERMISSION_DENIED | Permission denied. | Run the command as a system application. |
| ERR_CONNECTION_FAIL | Failed to connect to the display power management service. | Check whether the system service is running properly. |

### Examples

- Set the brightness to 128:

    ```bash
    ohos-displayManager set-brightness --value 128
    ```

- Set the brightness to 100 and enable continuous adjustment:

    ```bash
    ohos-displayManager set-brightness --value 100 --continuous
    ```

- Set the brightness to 255 and enable continuous adjustment:

    ```bash
    ohos-displayManager set-brightness --value 255 --continuous
    ```
