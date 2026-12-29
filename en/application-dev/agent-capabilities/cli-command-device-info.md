# Device Information Commands (ohos-deviceInfo)

<!--Kit: Basic Services Kit-->
<!--Subsystem: Startup-->
<!--Owner: @chenjinxiang3-->
<!--Designer: @chenjinxiang3-->
<!--Tester: @dong-dongzhen-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=f1e72d046937fa6b8bc550495794a0d7dca99d72 translatedAt=2026-12-29T01:52:17.784Z nl=1 -->

## Overview

`ohos-deviceInfo` is an OpenHarmony command-line tool that queries OS version and distribution information. It exposes 11 device information getters from `libbegetutil`: seven return strings and four return integers. Queries are read-only and cannot target another device. All calls are synchronous and read system parameter shared memory directly, without IPC or an event loop. The tool outputs JSON and provides detailed error codes, causes, and suggested actions. It is installed at `/system/bin/cli_tool/executable/ohos-deviceInfo`.

## Environment Requirements

- **Device restrictions**: See [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**.
- **Permissions**: The tool does not require any `ohos.permission` permissions. You can run all commands directly.
- **System services**: The tool does not depend on system services. It reads system parameter shared memory directly.

## help

Displays help information and lists all subcommands.

Both command formats are supported:

```bash
# Option 1
ohos-deviceInfo help [command]

# Option 2
ohos-deviceInfo --help
```

Specify `command` to see detailed help for that subcommand.

## Querying a Single Field (get)

### When to Use

Use `get` to query a single device information field when you need only one device property. Each call returns one field. To query multiple fields, use [all](#querying-all-fields-all).

### Command Syntax

```bash
ohos-deviceInfo get <field>
```

`<field>` is a positional argument. Place it directly after the subcommand without a `--` prefix. On success, the command returns the field name and value.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements).
- **Argument requirements**: `<field>` is required and must be a supported field name. Otherwise, the command returns an error code.
- **Field names**: Field names are case-sensitive and must exactly match a name in [Fields](#fields).

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| \<field\> | string | Yes | Device information field to query, such as `osFullName`, `displayVersion`, or `sdkApiVersion`. For supported fields, see [Fields](#fields). |
| --help | flag | No | Displays help for the `get` subcommand. |

### Fields

The `get` command supports the following 11 fields: seven string fields and four integer fields.

**String fields (7)**

| Field | Description | Corresponding API |
| -------- | -------- | -------- |
| osFullName | System version in the format OpenHarmony-x.x.x.x, where x is a numeric placeholder. | osFullName |
| osReleaseType | System release type. | osReleaseType |
| displayVersion | Product version. | displayVersion |
| distributionOSName | Distribution OS name, defined by the distributor. | distributionOSName |
| distributionOSVersion | Distribution OS version number, defined by the distributor. | distributionOSVersion |
| distributionOSApiName | Distribution OS API version name, defined by the distributor. | distributionOSApiName |
| distributionOSReleaseType | Distribution OS release type, defined by the distributor. | distributionOSReleaseType |

**Integer fields (4)**

| Field | Description | Corresponding API |
| -------- | -------- | -------- |
| sdkApiVersion | System software API version. | sdkApiVersion |
| sdkMinorApiVersion | Starting from API version 26.0.0, semantic versioning defines the middle field as the minor version number. The value is an integer. | sdkMinorApiVersion |
| sdkPatchApiVersion | Starting from API version 26.0.0, semantic versioning defines the third field as the patch version number. The value is an integer. | sdkPatchApiVersion |
| distributionOSApiVersion | Distribution OS API version, defined by the distributor. | distributionOSApiVersion |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | The required `<field>` argument is missing. | Specify a field name, for example, `ohos-deviceInfo get osFullName`. |
| ERR_ARG_INVALID | The field name or subcommand is unknown. | Run `ohos-deviceInfo all` to view valid fields or `ohos-deviceInfo --help` to view supported subcommands. |

### Code Examples

- Query the full OS name:

    ```bash
    ohos-deviceInfo get osFullName
    ```

    Sample output:

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "osFullName": "OpenHarmony-7.0.0.30(Canary1)"
      }
    }
    ```

- Query the display version:

    ```bash
    ohos-deviceInfo get displayVersion
    ```

- Query the SDK API version (an integer field):

    ```bash
    ohos-deviceInfo get sdkApiVersion
    ```

    Sample output:

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "sdkApiVersion": 26
      }
    }
    ```

- Query an unknown field (error scenario):

    ```bash
    ohos-deviceInfo get unknownField
    ```

    Sample output:

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "Unknown field name 'unknownField'. Context: get <field>",
      "suggestion": "Run 'ohos-deviceInfo all' to list all valid fields. Example: ohos-deviceInfo get osFullName"
    }
    ```

- Omit the argument (error scenario):

    ```bash
    ohos-deviceInfo get
    ```

    Sample output:

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_ARG_MISSING",
      "errMsg": "Missing required parameter: <field>. Context: get <field>",
      "suggestion": "Provide a device info field name. Example: ohos-deviceInfo get osFullName"
    }
    ```

## Querying All Fields (all)

### When to Use

Use `all` to query all 11 device information fields at once, for example, to build a complete device profile or troubleshoot version issues. This command does not accept arguments.

### Command Syntax

```bash
ohos-deviceInfo all
```

On success, the command returns the names and values of all 11 fields. For field descriptions, see [Fields](#fields).

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements).
- **Argument requirements**: The command does not accept arguments. Any extra arguments are ignored.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for the `all` subcommand. |

### Error Codes

`all` reads system parameter shared memory directly and normally returns no error codes. If an error occurs, check whether the system parameter service was initialized.

### Code Example

- Query all device information:

    ```bash
    ohos-deviceInfo all
    ```

    Sample output:

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "osFullName": "OpenHarmony-7.0.0.30(Canary1)",
        "osReleaseType": "Canary1",
        "displayVersion": "XXX X.X.X.X",
        "distributionOSName": "HarmonyOS",
        "distributionOSVersion": "7.0.0",
        "distributionOSApiName": "26.1.0",
        "distributionOSReleaseType": "Canary1",
        "sdkApiVersion": 26,
        "sdkMinorApiVersion": 1,
        "sdkPatchApiVersion": 0,
        "distributionOSApiVersion": 260100
      }
    }
    ```

For details about device information APIs, see [@ohos.deviceInfo (Device Information)](../reference/apis-basic-services-kit/js-apis-device-info.md).
