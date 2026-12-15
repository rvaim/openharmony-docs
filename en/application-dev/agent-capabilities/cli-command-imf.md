# Input Method Framework Commands (ohos-imf)
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=63f9007f707e1c77685efd03ae70c99f90534053 translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

## Overview

ohos-imf is the OpenHarmony CLI tool for text input through the input method framework. It inserts text into the focused text field bound to an input method. It returns JSON results with error codes, reasons, and suggested actions. The tool is installed at `/system/bin/cli_tool/executable/ohos-imf`.

## help

Displays help and lists all subcommands.

```bash
ohos-imf --help
```

## insert

Inserts text into the focused text field bound to an input method.

### Constraints

- Required permission: [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device).
- Device restrictions: The insert command is supported only on PCs.
- Prerequisites: The text field must be bound to the input method app and have focus.
- Text size limit: Up to 512 bytes of text can be inserted.

### Command Syntax

```bash
ohos-imf insert [options]
```

> **NOTE**
>
> If you omit the options, the command returns ERR_ARG_MISSING.

### Parameters

| Parameter | Description |
| -------- | -------- |
| `--text <text>` | Required. Text to insert into the focused field, up to 512 bytes.<br>Cannot be used with `--help`. |
| `--help` | Optional. Displays help.<br>Cannot be used with `--text <text>`. |

### Error Codes

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_CMD_INVALID | Unknown command. | Check the command name. Use `ohos-imf --help` for the list of supported subcommands. |
| ERR_ARG_COUNT_MISMATCH | Incorrect number of arguments. | Check the number of arguments required. |
| ERR_ARG_MISSING | A required argument is missing. | Specify `--text`, for example, `--text "hello world"`. |
| ERR_ARG_OUT_OF_RANGE | An argument is out of range. | If the text exceeds 512 bytes, shorten it and try again. |
| ERR_PERMISSION_DENIED | Insufficient permissions. | Check that [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device) is configured. |
| ERR_NO_EDIT_BOX_BOUND_TO_IME_APP | No text field is bound to an input method app. | Make sure the text field is focused and bound to an input method app, and try again. |
| ERR_INTERNAL_ERROR | Internal error. | Try again. |

### Code Example

**Example command:**

```bash
# Insert "hello world" into the focused text field
ohos-imf insert --text "hello world"

# Show help for the insert command
ohos-imf insert --help
```

**Example output:**

```json
{
    "type": "result",
    "status": "success",
    "data": {}
}
```
