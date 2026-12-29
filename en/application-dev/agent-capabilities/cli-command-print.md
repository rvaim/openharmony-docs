# Printing Tool (ohos-print)

<!--Kit: Basic Services Kit-->
<!--Subsystem: Print-->
<!--Owner: @Zouhaifeng1-->
<!--Designer: @baozewei-->
<!--Tester: @baozewei-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=476916d001e70baac11c09036ba9437cb8afa8db translatedAt=2026-12-29T01:52:40.391Z nl=1 -->

This command-line tool queries basic information about printers already added to the system and submits print jobs directly. An agent can use it to find a printer, select settings, and submit a print job on the user's behalf. It does not support scenarios that require interaction with the system print panel, such as virtual printers. Only system apps can use this tool. It is currently available only to Celia, not to third-party apps. It is installed at `/system/bin/cli_tool/executable/ohos-print`.

The tool declares the `ohos.permission.PRINT` permission. The caller must be granted this permission before running `list-added-printers` or `start-print-job`.

All commands return JSON. On success, the tool returns `{"type":"result","status":"success","data":{...}}`. On failure, it returns `{"type":"result","status":"failed","errCode":"...","errMsg":"...","suggestion":"..."}`, where `suggestion` provides an actionable recommendation.

## Viewing Help (help)

### When to Use

Use `help` to view the tool description, list all subcommands, or view detailed help for a specific subcommand, including all parameters and examples.

### Command Syntax

```bash
ohos-print help [command]
ohos-print --help
ohos-print <command> --help
```

### Constraints

- **Availability**: Only system apps can use this tool. It is currently available only to Celia, not to third-party apps.
- **Device and permission requirements**: For device requirements, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. This command does not access the print service or check permissions.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| command | string | No | Subcommand name. Omit it for general help, or specify it for detailed help on `list-added-printers` or `start-print-job`. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| INVALID_COMMAND | The subcommand name is unknown. This tool-level error code applies only to `help` and does not have the `ERR_` prefix. | Run `ohos-print help` to view available subcommands. |

### Code Examples

- View general help and the list of subcommands:

    ```bash
    ohos-print help
    ```

- View detailed help for `start-print-job`:

    ```bash
    ohos-print help start-print-job
    ```

- Sample output (general help):

    ```json
    {"type":"result","status":"success","data":{"helpText":"ohos-print - Print management utility ...","subcommands":[{"name":"list-added-printers","description":"Query detailed information of all added printers"},{"name":"start-print-job","description":"Start a print job"}]}}
    ```

- Sample output (unknown subcommand):

    ```json
    {"type":"result","status":"failed","errCode":"INVALID_COMMAND","errMsg":"Unknown command: foo","suggestion":"Run 'ohos-print help' for available commands"}
    ```

## Listing Added Printers (list-added-printers)

### When to Use

Use `list-added-printers` to query basic information about all printers added to the system, including their IDs, names, URIs, default printer flags, status, manufacturers, and aliases.

### Command Syntax

```bash
ohos-print list-added-printers
```

On success, `data` contains `printers` (the printer list) and `count` (the number of printers).

### Constraints

- **Availability**: Only system apps can use this tool. It is currently available only to Celia, not to third-party apps.
- **Device and permission requirements**: For device requirements, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. This command requires [ohos.permission.PRINT](../security/AccessToken/permissions-for-all.md#ohospermissionprint), a normal permission granted by the system.
- **Returned printers**: Only added printers are returned. The command skips any printer whose information it cannot retrieve and still returns the other printers.
- **Optional fields**: `isDefaultPrinter`, `printerStatus`, `printerMake`, and `alias` appear in the JSON only if reported by the printer. Check whether each field is present when parsing the output.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for the `list-added-printers` subcommand. |

### Return Fields

Each element in the `data.printers` array contains the following fields:

| Field | Description |
| -------- | -------- |
| printerId | Printer ID used by the `--printer-id` parameter of `start-print-job`. |
| printerName | Printer name. |
| uri | Printer URI. |
| isDefaultPrinter | Whether the printer is the default printer. Present only if reported. |
| printerStatus | Printer status: `0` for IDLE, `1` for BUSY, and `2` for UNAVAILABLE. Present only if reported. |
| printerMake | Printer manufacturer. Present only if reported. |
| alias | Printer alias. Present only if reported. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_PERMISSION_DENIED | The `ohos.permission.PRINT` permission has not been granted. | Declare `ohos.permission.PRINT` in the app configuration. |
| ERR_PRINT_RPC_FAILURE | Failed to communicate with the print service. | Check that the print service is running and the network connection is working. |
| ERR_PRINT_QUERY_FAILED | Failed to query added printers. | Check the system logs for detailed print service errors. |
| ERR_INVALID_INPUT | An option is invalid. | Run `ohos-print list-added-printers --help` to check the command syntax. |

### Code Examples

- List all added printers:

    ```bash
    ohos-print list-added-printers
    ```

- Sample output (success):

    ```json
    {"type":"result","status":"success","data":{"printers":[{"printerId":"printer001","printerName":"HP LaserJet","uri":"lpd://192.168.43.187:515/auto","isDefaultPrinter":true,"printerStatus":0}],"count":1}}
    ```

## Submitting a Print Job (start-print-job)

### When to Use

Use `start-print-job` to submit a print job to the specified printer or, if none is specified, to the default printer. Use [list-added-printers](#listing-added-printers-list-added-printers) to query printer information. The command validates required arguments, the file path, and printer status. It then builds the job using fixed defaults and value mappings and submits it.

### Command Syntax

```bash
ohos-print start-print-job --file-path <string> --document-format <string> [--printer-id <string>] [--printer-uri <string>] [--printer-status <uint32>] [--copies <string>] [--page-size <string>] [--color-mode <string>] [--duplex <string>] [--collate <bool>]
```

On success, `data` contains `printerId` (the ID of the printer used), `jobName` (derived from the file name), and `state` (always `QUEUED`, indicating the job has been queued).

### Constraints

- **Availability**: Only system apps can use this tool. It is currently available only to Celia, not to third-party apps.
- **Device and permission requirements**: For device requirements, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. This command requires [ohos.permission.PRINT](../security/AccessToken/permissions-for-all.md#ohospermissionprint), a normal permission granted by the system.
- **Sandbox requirements**: Run the command in the app sandbox. The command copies the file to a temporary directory in the sandbox before printing and removes the copy when the job ends.
- **Printer restrictions**:
  - Virtual printers are not supported. Use the system print panel to save output to a file.
  - Submission fails if printer status is UNAVAILABLE (2). Reconnect the printer first. If you omit `--printer-status`, the command queries the status reported by the printer.
- **File requirements**: `--file-path` must be a valid absolute path that is unchanged after resolution. The file must exist, be readable, and be larger than zero bytes.
- **Validation order**: Required arguments, file path, sandbox environment, file copy, printer resolution and status validation, then job submission. The print service checks `ohos.permission.PRINT` during printer resolution and job submission. The command returns the error code for the first failed step.
- **Parameter value restrictions**:
  - The command does not check printer capabilities. Jobs with unsupported settings are still submitted for downstream processing. The agent must select settings based on the actual printer.
  - `--page-size`, `--color-mode`, and `--duplex` accept predefined values. Other values silently fall back to the defaults (A4, monochrome, and single-sided printing, respectively). Use the exact spelling of each value.
  - For `--collate`, only `true` and `1` enable collation. All other values, including invalid values, print by page rather than by copy. If `--copies` cannot be parsed, the command returns `ERR_INVALID_INPUT`.
  - A `--document-format` value that starts with `image/` is treated as an image format. All other values are treated as document formats.
  - Borderless printing is always disabled to match the default print preview. You cannot enable it with a parameter.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --file-path | string | Yes | Absolute path to the file to print, such as `/data/test.pdf`. |
| --document-format | string | Yes | Document format, such as `application/pdf` or `image/jpeg`. |
| --printer-id | string | No | Target printer ID. If omitted, uses the default printer. If no default exists, the command fails. Do not specify a virtual printer ID. |
| --printer-uri | string | No | Printer URI, such as `lpd://192.168.43.187:515/auto`. If omitted, the command uses the printer ID to look up the URI and fails if it cannot find one. |
| --printer-status | uint32 | No | Printer status: `0` for IDLE, `1` for BUSY, and `2` for UNAVAILABLE. Other values return `ERR_INVALID_INPUT`. If omitted, the command queries the status reported by the printer. |
| --copies | string | No | Number of copies, as a positive integer. The default is `1`. Nonnumeric or out-of-range values return `ERR_INVALID_INPUT`. |
| --page-size | string | No | Page size: `A4`, `A3`, `A5`, `B5`, `Letter`, or `Legal`. The default is `A4`. Other values silently fall back to `A4`. |
| --color-mode | string | No | Color mode. Use `color` for color printing or `mono` for monochrome printing. All other values are treated as monochrome. The default is `mono`. |
| --duplex | string | No | Duplex mode. Use `long` for long-edge binding, `short` for short-edge binding, or `none` for single-sided printing. All other values are treated as single-sided printing. The default is `none`. |
| --collate | bool | No | Collation. `true` or `1` prints one complete copy at a time; all other values print by page. The default is `true`. |
| --help | flag | No | Displays help for the `start-print-job` subcommand. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ARG_MISSING | A required argument (`--file-path` or `--document-format`) is missing. | Supply the required arguments, for example, `--file-path /data/test.pdf --document-format application/pdf`. |
| ERR_INVALID_FILE_PATH | The file path is not absolute, changes after resolution, or is too long. | Provide a valid absolute file path. |
| ERR_INVALID_INPUT | An option or value is invalid, such as an unknown option or an invalid copy count or printer status. | Correct the value as indicated by the error message. |
| ERR_FILE_OPEN_FAILED | Failed to open or copy the file. The file may be missing, unreadable, or empty, or the sandbox temporary file could not be created. | Check that the file exists and is readable. |
| ERR_INVALID_FD | The file descriptor is invalid. | Check that the file is accessible. |
| ERR_SANDBOX_REQUIRED | The command was not run in the app sandbox. | Run the command in the app sandbox. |
| ERR_NO_PRINTER | No printer has been added to the system. | Add a printer and try again. |
| ERR_NO_DEFAULT_PRINTER | No default printer was found. | Set a default printer or specify `--printer-id`. |
| ERR_NO_PRINTER_URI | The printer URI could not be obtained. | Specify `--printer-uri`. |
| ERR_VIRTUAL_PRINTER_NOT_SUPPORTED | Virtual printers are not supported. | Use a physical printer. Use the system print panel for virtual print jobs. |
| ERR_PRINTER_UNAVAILABLE | Printer status is UNAVAILABLE. | Connect the printer or run `list-added-printers` to check printer status. |
| ERR_INVALID_PRINTER | The specified printer does not exist. | Check that `--printer-id` is correct and that the printer has been added. |
| ERR_PERMISSION_DENIED | The `ohos.permission.PRINT` permission has not been granted. | Declare `ohos.permission.PRINT` in the app configuration. |
| ERR_PRINT_RPC_FAILURE | Failed to communicate with the print service. | Check that the print service is running and the network connection is working. |
| ERR_PRINT_QUERY_FAILED | Failed to query printer information. | Specify `--printer-uri` and `--printer-status` explicitly, or check the printer connection. |
| ERR_PRINT_JOB_FAILED | Failed to submit the print job. | Check the system logs for detailed print service errors. |
| ERR_COMMAND_TIMEOUT | The command timed out. | Try again later. |

### Code Examples

- Print a PDF on the default printer using the default settings: one copy, A4, monochrome, and single-sided printing.

    ```bash
    ohos-print start-print-job --file-path /data/test.pdf --document-format application/pdf
    ```

- Specify a printer and set the number of copies, page size, color mode, and duplex mode:

    ```bash
    ohos-print start-print-job --file-path /data/test.pdf --document-format application/pdf --printer-id printer001 --copies 3 --page-size A4 --color-mode color --duplex long
    ```

- Print on Letter paper with short-edge binding and collation disabled:

    ```bash
    ohos-print start-print-job --file-path /data/test.pdf --document-format application/pdf --page-size Letter --color-mode color --duplex short --collate false
    ```

- Sample output (success):

    ```json
    {"type":"result","status":"success","data":{"printerId":"printer001","jobName":"test.pdf","state":"QUEUED"}}
    ```

- Sample output (failure: printer unavailable):

    ```json
    {"type":"result","status":"failed","errCode":"ERR_PRINTER_UNAVAILABLE","errMsg":"Printer is unavailable (status=UNAVAILABLE), cannot submit print job","suggestion":"Please connect the printer before submitting a print job,\nor use list-added-printers to check printer status"}
    ```
