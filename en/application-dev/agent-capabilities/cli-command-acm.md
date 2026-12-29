# System Account Management Commands (ohos-acm)

<!--Kit: Basic Services Kit-->
<!--Subsystem: Account-->
<!--Owner: @steven-q-->
<!--Designer: @JiDong-CS1-->
<!--Tester: @pan9f-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=e6a345961d371c5c01462a4086751de6815cfae1 translatedAt=2026-12-29T01:52:17.784Z nl=1 -->

## Overview

ohos-acm is an OpenHarmony command-line interface (CLI) tool for querying system account information. It is installed at `/system/bin/cli_tool/executable/ohos-acm`.

## help

Displays help information and lists all subcommands.

```bash
# Display the full help information.
ohos-acm --help

# Display help for a specific subcommand.
ohos-acm get-os-account-local-id --help
```

## Obtaining the Local ID of a System Account (get-os-account-local-id)

### When to Use

The `get-os-account-local-id` command returns the local ID of the system account that owns the calling process. When the system creates an account, it assigns the account a unique integer [system account ID](../basic-services/account/os-account-introduction.md). The primary account typically has a local ID of 100. On a system with multiple accounts, an agent can use this command to identify the account that owns the current process and keep each account's data separate.

### Command Syntax

```bash
ohos-acm get-os-account-local-id
```

On success, the command returns the local ID of the system account that owns the calling process.

### Constraints

- **Device and permission requirements**: This command requires no permissions.
- **Query scope**: You can query only the local ID of the system account that owns the calling process. You cannot specify another account.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for **get-os-account-local-id**. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_UNKNOWN_COMMAND | The subcommand does not exist or is misspelled. | Run `--help` to list the available commands and check the subcommand name. |
| ERR_GET_CURRENT_USERID | Failed to obtain the local ID of the current system account. | Check whether the system account service is running properly. |
| ERR_JSON_CREATE | Failed to create a JSON object. | Try again later or restart the device. |

### Examples

- Obtain the local ID of the system account that owns the current process:

  ```bash
  ohos-acm get-os-account-local-id
  ```

- Sample output on success:

  ```json
  {
    "type": "result",
    "status": "success",
    "data": {
      "userId": 100
    }
  }
  ```

  `userId` is the local ID of the system account that owns the calling process.

- Sample output on failure:

  ```json
  {
    "type": "result",
    "status": "failed",
    "errCode": "ERR_GET_CURRENT_USERID",
    "errMsg": "Failed to get OS account local ID from process",
    "suggestion": "Check if OS account service is running properly"
  }
  ```
