# Time Query Commands (ohos-queryTime)

<!--Kit: Basic Services Kit-->
<!--Subsystem: Time-->
<!--Owner: @huaxin05-->
<!--Designer: @hu-kai45-->
<!--Tester: @murphy1984-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=4bf5c9d1ef8a4bc1d3e878713927526af999ac4e translatedAt=2026-12-29T01:52:41.045Z nl=1 -->

## Overview

ohos-queryTime is an OpenHarmony command-line interface (CLI) tool for querying UTC time (wall-clock time), time since boot, monotonic time, and the current time zone. The tool is read-only. You cannot use it to set or change the system time. It returns results in JSON format, including error codes, causes, and suggested actions if a command fails. It is installed at `/system/bin/cli_tool/executable/ohos-queryTime`.

## Environment Requirements

- **Supported devices**: See [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**.
- **Permissions**: You can run all commands directly. No `ohos.permission` permissions are required.
- **System service**: The `time_service` service must be running.

## help

Displays help information and lists all subcommands.

You can use either of the following commands:

```bash
# Method 1: Display the full help information.
ohos-queryTime --help

# Method 2: Display help for a specific subcommand.
ohos-queryTime <command> --help
```

> **NOTE**
>
> Running `ohos-queryTime` without a subcommand displays the full help information.

### Common Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_UNKNOWN_COMMAND | Unknown command. | Check the command name. Run `ohos-queryTime --help` to list the supported subcommands. |

## get-wall-time

Returns the UTC time (wall-clock time) in milliseconds since 00:00:00 UTC on January 1, 1970.

### Command Syntax

```bash
ohos-queryTime get-wall-time
```

### Parameters

| Parameter | Description |
|------|------|
| `--help` | Optional. Displays help for **get-wall-time**. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_CLIENT_INIT | Failed to initialize the client. | Check whether `time_service` is running. |
| ERR_GET_WALL_TIME | Failed to obtain the UTC time. | Check the status of the system time service and the caller's permissions. |

### Examples

**Sample command:**

```bash
# Get the UTC time.
ohos-queryTime get-wall-time

# Display help for get-wall-time.
ohos-queryTime get-wall-time --help
```

**Sample output:**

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

Returns the time elapsed since boot in milliseconds, including time spent in sleep mode.

### Command Syntax

```bash
ohos-queryTime get-boot-time
```

### Parameters

| Parameter | Description |
|------|------|
| `--help` | Optional. Displays help for **get-boot-time**. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_CLIENT_INIT | Failed to initialize the client. | Check whether `time_service` is running. |
| ERR_GET_BOOT_TIME | Failed to obtain the time since boot. | Check the status of the system time service. |

### Examples

**Sample command:**

```bash
# Get the time since boot.
ohos-queryTime get-boot-time

# Display help for get-boot-time.
ohos-queryTime get-boot-time --help
```

**Sample output:**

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

Returns the monotonic time in milliseconds since boot, excluding time spent in sleep mode. Use this command to measure elapsed time precisely.

### Command Syntax

```bash
ohos-queryTime get-monotonic-time
```

### Parameters

| Parameter | Description |
|------|------|
| `--help` | Optional. Displays help for **get-monotonic-time**. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_CLIENT_INIT | Failed to initialize the client. | Check whether `time_service` is running. |
| ERR_GET_MONOTONIC_TIME | Failed to obtain the monotonic time. | Check the status of the system time service. |

### Examples

**Sample command:**

```bash
# Get the monotonic time.
ohos-queryTime get-monotonic-time

# Display help for get-monotonic-time.
ohos-queryTime get-monotonic-time --help
```

**Sample output:**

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

Returns the current system time zone ID in IANA time zone database format, for example, `Asia/Shanghai` or `America/New_York`.

### Command Syntax

```bash
ohos-queryTime get-time-zone
```

### Parameters

| Parameter | Description |
|------|------|
| `--help` | Optional. Displays help for **get-time-zone**. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_CLIENT_INIT | Failed to initialize the client. | Check whether `time_service` is running. |
| ERR_GET_TIME_ZONE | Failed to obtain the time zone. | Check the status of the system time service. |

### Examples

**Sample command:**

```bash
# Get the current time zone.
ohos-queryTime get-time-zone

# Display help for get-time-zone.
ohos-queryTime get-time-zone --help
```

**Sample output:**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "timezone": "Asia/Shanghai"
    }
}
```

For details about the system time and time zone APIs, see [@ohos.systemDateTime (System Time and Time Zone)](../reference/apis-basic-services-kit/js-apis-date-time.md).
