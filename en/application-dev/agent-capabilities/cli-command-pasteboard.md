# Clipboard Tool (ohos-pasteboard)

<!--Kit: Basic Services Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @yangxiaodong41-->
<!--Designer: @zhusiyuan2-->
<!--Tester: @maxiaorong-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=5a62ba4a318ded3f7bfd8b41899841ba44176e13 translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

The clipboard command-line tool reads, writes, and queries clipboard data. It can set or retrieve HTML, URI, and plain text data. It does not set or retrieve non-text data.

## Setting Clipboard Data (set-data)

### When to Use

Use set-data to write HTML, URI, or plain text to the clipboard. You can write more than one data type at once to create an item with multiple representations. Non-text data types are not supported.

### Command Syntax

```bash
ohos-pasteboard set-data [--text <text>] [--html <html>] [--uri <uri>]
```

If the command succeeds, the data is written to the system clipboard.

### Constraints

- **Device and permission requirements**: See [Constraints](cli-for-agent-overview.md#constraints) for device requirements. No permission is required for this command.
- **Data type restrictions**: Only HTML, URI, and plain text data can be written. Non-text data such as PixelMap is not supported.
- **Required options**: Specify at least one of `--text`, `--html`, and `--uri`.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --text | string | At least one of the three | Plain text to write to the clipboard. |
| --html | string | At least one of the three | HTML to write to the clipboard. |
| --uri | string | At least one of the three | URI to write to the clipboard. |
| --help | flag | No | Displays help for set-data. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_INVALID | Invalid argument value. | Check the arguments and provide at least one supported data type and its content, such as `--text content`. |
| ERR_NO_DATA | No data was provided. | Provide at least one type: text, HTML, or URI. |
| ERR_DATA_SIZE | The data exceeds the size limit. | Reduce the data size and try again. |
| ERR_DATA_INVALID | Invalid data format. | Check whether the data format is supported. |
| ERR_SERIALIZATION | Data serialization failed. | Reduce the data size and try again. |
| ERR_DESERIALIZATION | Data deserialization failed. | Reduce the data size and try again. |
| ERR_SERVICE_UNAVAILABLE | The clipboard service is unavailable. | Check that the clipboard service is running. |
| ERR_SET_DATA_FAILED | Could not set clipboard data. | Check that the clipboard service is available. |
| ERR_INTERNAL_ERROR | Internal error. | Check that the clipboard process has started. |

### Code Example

- Set plain text:

    ```bash
    ohos-pasteboard set-data --text "Hello World"
    ```

- Set HTML data:

    ```bash
    ohos-pasteboard set-data --html "<html><p>Hello</p></html>"
    ```

- Set URI data:

    ```bash
    ohos-pasteboard set-data --uri "file:///path/to/file"
    ```

- Set multiple data types at the same time to create an item with multiple representations:

    ```bash
    ohos-pasteboard set-data --text "Hello" --html "<p>Hello</p>"
    ```

## Reading Clipboard Data (get-data)

### When to Use

Use get-data to read HTML, URI, or plain text from the clipboard. Non-text data types are not supported.

### Command Syntax

```bash
ohos-pasteboard get-data
```

If the command succeeds, it returns the contents of the system clipboard.

### Constraints

- **Device and permission requirements**: See [Constraints](cli-for-agent-overview.md#constraints) for device requirements. This command requires [ohos.permission.READ_PASTEBOARD](../security/AccessToken/restricted-permissions.md#ohospermissionread_pasteboard). See [Requesting Permissions to Access the Pasteboard](../basic-services/pasteboard/get-pastedata-permission-guidelines.md).
- **Data type restrictions**: You can read only HTML, URI, or plain text. Non-text data types are not supported.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for get-data. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_PERMISSION_DENIED | Insufficient permissions. | Request [ohos.permission.READ_PASTEBOARD](../security/AccessToken/restricted-permissions.md#ohospermissionread_pasteboard). |
| ERR_NO_DATA | The clipboard is empty. | Run set-data to set clipboard data first. |
| ERR_NO_USER_DATA | The current user has no clipboard data. | Run set-data to set clipboard data first. |
| ERR_DATA_EXPIRED | Clipboard data has expired. | Expired data is cleared automatically. Run set-data again. |
| ERR_CROSS_BORDER | The screen lock state does not match. | The screen lock state is different from when the data was set. Change the screen lock state and try again. |
| ERR_TIMEOUT | The operation timed out. | Try again later. |
| ERR_TASK_PROCESSING | A task is in progress. | Wait for the other paste operation to finish and try again. |
| ERR_REMOTE_EXCEPTION | A remote device error occurred. | Could not get data from the remote device. Try again later. |
| ERR_REMOTE_TASK | A remote task failed. | The remote data task could not be created. Try again later. |
| ERR_GET_REMOTE | Could not get remote data. | Check the remote device status and network connection. |
| ERR_INVALID_USER | Invalid user ID. | Check the current user's account status. |
| ERR_SERIALIZATION | Data serialization failed. | Try again later. |
| ERR_DESERIALIZATION | Data deserialization failed. | Try again later. |
| ERR_SERVICE_UNAVAILABLE | The clipboard service is unavailable. | Check that the clipboard service is running. |
| ERR_GET_DATA_FAILED | Could not get clipboard data. | Check whether the clipboard contains data. |
| ERR_INTERNAL_ERROR | Internal error. | Check that the clipboard process has started. |

### Code Example

- Read clipboard data:

    ```bash
    ohos-pasteboard get-data
    ```

## Clearing Clipboard Data (clear-data)

### When to Use

Use clear-data to clear the clipboard and reset it to an empty state.

### Command Syntax

```bash
ohos-pasteboard clear-data
```

If the command succeeds, it clears all data from the system clipboard. You cannot select individual items to remove.

### Constraints

- **Device and permission requirements**: See [Constraints](cli-for-agent-overview.md#constraints) for device requirements. No permission is required for this command.
- **Scope**: This command removes all data from the system clipboard.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for clear-data. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_INTERNAL_ERROR | Internal error. | Check that the clipboard process has started. |

### Code Example

- Clear clipboard data:

    ```bash
    ohos-pasteboard clear-data
    ```

## Checking Whether the Clipboard Has Data (has-data)

### When to Use

Use has-data to check whether the system clipboard has data before attempting to read it. It does not validate the content.

### Command Syntax

```bash
ohos-pasteboard has-data
```

If the command succeeds, it reports whether the system clipboard contains data.

### Constraints

- **Device and permission requirements**: See [Constraints](cli-for-agent-overview.md#constraints) for device requirements. No permission is required for this command.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for has-data. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_INTERNAL_ERROR | Internal error. | Check that the clipboard process has started. |

### Code Example

- Check whether the clipboard contains data:

    ```bash
    ohos-pasteboard has-data
    ```

## Checking Clipboard Data Types (has-data-type)

### When to Use

Use has-data-type to check whether the system clipboard contains a particular type of data before attempting to read it. It does not validate the content.

### Command Syntax

```bash
ohos-pasteboard has-data-type --type <type>
```

If the command succeeds, it reports whether the system clipboard contains the specified data type.

### Constraints

- **Device and permission requirements**: See [Constraints](cli-for-agent-overview.md#constraints) for device requirements. No permission is required for this command.
- **Required option**: Specify `--type`.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --type | string | Yes | Data type to check, such as text/plain, text/html, or text/uri. |
| --help | flag | No | Displays help for has-data-type. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | A required argument is missing. | Specify a valid data type, such as `--type text/plain`. |
| ERR_INTERNAL_ERROR | Internal error. | Check that the clipboard process has started. |

### Code Example

- Check for plain text:

    ```bash
    ohos-pasteboard has-data-type --type text/plain
    ```

- Check for HTML data:

    ```bash
    ohos-pasteboard has-data-type --type text/html
    ```

- Check for URI data:

    ```bash
    ohos-pasteboard has-data-type --type text/uri
    ```

## Checking for Remote Clipboard Data (has-remote-data)

### When to Use

Use has-remote-data to check whether the system clipboard contains data from a remote device. This lets you tell whether the data to be pasted came from another device. The command does not return details about that device.

### Command Syntax

```bash
ohos-pasteboard has-remote-data
```

If the command succeeds, it reports whether the system clipboard contains data from a remote device.

### Constraints

- **Device and permission requirements**: See [Constraints](cli-for-agent-overview.md#constraints) for device requirements. No permission is required for this command.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for has-remote-data. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_INTERNAL_ERROR | Internal error. | Check that the clipboard process has started. |

### Code Example

- Check whether the clipboard contains remote data:

    ```bash
    ohos-pasteboard has-remote-data
    ```
