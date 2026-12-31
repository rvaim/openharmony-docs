# Battery Management Commands (ohos-batteryManager)

<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=47c1f5da4cc156f0305da712c8827f55b0cb527f translatedAt=2026-12-29T01:52:17.784Z nl=1 -->

## Overview

ohos-batteryManager is an OpenHarmony command-line interface (CLI) tool for querying the battery percentage, full charge capacity, and remaining charge. It reads the battery status from BatteryService (SA 3302, process: powermgr). All commands are synchronous and read-only. The tool returns results in JSON format, including error codes, causes, and suggested actions if a command fails. It is installed at `/system/bin/cli_tool/executable/ohos-batteryManager`.

## Environment Requirements

- **Supported devices**: See [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**.
- **Permissions**: You can run `capacity` without any permissions. Only system callers (system applications) can run `total-energy` and `remain-energy`. Neither command requires an `ohos.permission` declaration.
- **System service**: BatteryService (SA 3302) must be running in the powermgr process.

## help

Displays help information and lists all subcommands.

You can use either of the following commands:

```bash
# Method 1
ohos-batteryManager help [command]

# Method 2
ohos-batteryManager --help
```

Specify `command` to display detailed help for that subcommand.

## Querying the Battery Percentage (capacity)

### When to Use

Use `capacity` to check the remaining charge as a percentage of the full charge capacity. The value ranges from 0 to 100.

### Command Syntax

```bash
ohos-batteryManager capacity
```

This command takes no arguments. On success, it returns the battery percentage.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). No permissions are required.
- **Parameters**: This command takes no arguments. Passing extra arguments causes an error.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for **capacity**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ARG_INVALID | Unexpected arguments. | Run `ohos-batteryManager capacity` without arguments. |
| ERR_BATT_SERVICE_UNAVAILABLE | Battery service unavailable. | Run `ps -ef \| grep powermgr` to check whether the powermgr process is running. |

### Examples

- Query the battery percentage:

    ```bash
    ohos-batteryManager capacity
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"capacity":85}}
    ```

- Pass an extra argument (error case):

    ```bash
    ohos-batteryManager capacity extra_arg
    ```

    Sample output:

    ```json
    {"type":"result","status":"failed","errCode":"ERR_ARG_INVALID","errMsg":"Unexpected argument for 'capacity' command. This command takes no arguments.","suggestion":"Usage: ohos-batteryManager capacity"}
    ```

## Querying the Full Charge Capacity (total-energy)

### When to Use

Use `total-energy` to query the amount of charge the battery can hold when fully charged, in milliampere-hours (mAh).

### Command Syntax

```bash
ohos-batteryManager total-energy
```

This command takes no arguments. On success, it returns the full charge capacity.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must be a system application.
- **Parameters**: This command takes no arguments. Passing extra arguments causes an error.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for **total-energy**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ARG_INVALID | Unexpected arguments. | Run `ohos-batteryManager total-energy` without arguments. |
| ERR_BATT_SERVICE_UNAVAILABLE | Battery service unavailable. | Run `ps -ef \| grep powermgr` to check whether the powermgr process is running. |

### Examples

- Query the full charge capacity:

    ```bash
    ohos-batteryManager total-energy
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"totalEnergy":4000}}
    ```

## Querying the Remaining Charge (remain-energy)

### When to Use

Use `remain-energy` to query the charge currently left in the battery, in milliampere-hours (mAh).

### Command Syntax

```bash
ohos-batteryManager remain-energy
```

This command takes no arguments. On success, it returns the remaining charge.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements). The caller must be a system application.
- **Parameters**: This command takes no arguments. Passing extra arguments causes an error.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for **remain-energy**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ARG_INVALID | Unexpected arguments. | Run `ohos-batteryManager remain-energy` without arguments. |
| ERR_BATT_SERVICE_UNAVAILABLE | Battery service unavailable. | Run `ps -ef \| grep powermgr` to check whether the powermgr process is running. |

### Examples

- Query the remaining charge:

    ```bash
    ohos-batteryManager remain-energy
    ```

    Sample output:

    ```json
    {"type":"result","status":"success","data":{"remainEnergy":3200}}
    ```

## Common Error Codes

In addition to the command-specific error codes listed above, the tool may return the following error codes at startup:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_NO_COMMAND | No command specified. | Run `ohos-batteryManager --help` to list the available commands. |
| ERR_UNKNOWN_COMMAND | Unknown command. | Run `ohos-batteryManager --help` to list the available commands. |

- Omit the command (error case):

    ```bash
    ohos-batteryManager
    ```

    Sample output:

    ```json
    {"type":"result","status":"failed","errCode":"ERR_NO_COMMAND","errMsg":"No command specified.","suggestion":"Run 'ohos-batteryManager --help' for available commands."}
    ```

- Specify an unknown command (error case):

    ```bash
    ohos-batteryManager unknown
    ```

    Sample output:

    ```json
    {"type":"result","status":"failed","errCode":"ERR_UNKNOWN_COMMAND","errMsg":"Unknown command: 'unknown'.","suggestion":"Run 'ohos-batteryManager --help' for available commands."}
    ```

For details about the battery information APIs, see [@ohos.batteryInfo](../reference/apis-basic-services-kit/js-apis-battery-info.md).
