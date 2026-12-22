# Font Management Commands (ohos-fontManager) (for System Applications Only)

<!--Kit: Localization Kit-->
<!--Subsystem: Global-->
<!--Owner: @OningO-->
<!--Designer: @buda_wy-->
<!--Tester: @lpw_work-->
<!--Adviser: @ningningW-->
<!-- md-trans-meta sourceCommit=176d950c3437d8d7d19c719a3ed276a0e6038c56 translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

## Overview

ohos-fontManager is the OpenHarmony CLI tool for installing and uninstalling system fonts for the signed-in user. It supports only user-level system fonts. It does not support app- or session-scoped font management, data migration, or font observer registration. It returns JSON results and is installed at `/system/bin/cli_tool/executable/ohos-fontManager`.

## Environment Requirements

- **Supported devices**: PCs/2-in-1 devices and tablets only.
- **Permission requirements**: The caller must have ohos.permission.UPDATE_FONT, a system-granted (`system_grant`) permission of level `system_basic`.
- **System service**: The font_manager_server service (SA ID: 66262) must be running. It starts on demand. The first call may need to wait for the service to load.

## Installing a Font (install)

### Command Syntax

```bash
ohos-fontManager install --font-path <path>
```

If the command succeeds, the font is installed in the system font directory for the signed-in user.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements).
- **Font file restrictions**: The file must exist and be readable. Supported formats include `.ttf` and `.otf`. The path cannot exceed 4096 characters.
- **Font limit**: Each user can install up to 200 fonts by default.
- **Duplicate fonts**: The full font name cannot match that of an installed font.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --font-path | string | Yes | Absolute or relative path of the font file to install. |
| --help | flag | No | Displays help for install. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | The `--font-path` option is missing or its value is empty. | Specify the font file path as shown in the command syntax. |
| ERR_ARG_INVALID | Invalid argument value, such as a path longer than 4096 characters. | Check the argument format and length. |
| ERR_PERMISSION_DENIED | Insufficient permissions. | Request ohos.permission.UPDATE_FONT. |
| ERR_RESOURCE_NOT_FOUND | The font file does not exist or cannot be read. | Check the font file path and read permissions. |
| ERR_FM_FILE_VERIFY_FAIL | The font format is unsupported or validation failed. | Use a valid font file. |
| ERR_FM_COPY_FAIL | The font file could not be copied. | Check available storage and write permissions for the font directory. |
| ERR_RESOURCE_EXISTS | The font is already installed. | Run uninstall first or use another font file. |
| ERR_FM_MAX_COUNT | The number of installed fonts has reached the limit. | Uninstall unused fonts and try again. |
| ERR_FM_INSTALL_FAIL | Installation failed because of a font service error. | Check the font_manager_server service and try again. |
| ERR_INTERNAL_ERROR | Internal error. | Check that the font_manager_server service is running. |

### Code Example

- Install the font at a specified path:

    ```bash
    ohos-fontManager install --font-path /data/local/tmp/custom.ttf
    ```

- Example of a successful installation result:

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "message": "Font installed successfully",
        "fontPath": "/data/local/tmp/custom.ttf"
      }
    }
    ```

- Example of a failed installation result:

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_RESOURCE_NOT_FOUND",
      "errMsg": "The font does not exist.",
      "suggestion": "Verify the font file path is correct and the file is readable"
    }
    ```

## Uninstalling a Font (uninstall)

### Command Syntax

```bash
ohos-fontManager uninstall --font-name <name>
```

If the command succeeds, the named font is removed from the system font directory for the signed-in user.

### Constraints

- **Device and permission requirements**: See [Environment Requirements](#environment-requirements).
- **Font name restrictions**: Use the full name registered during installation, not a file path. The font name cannot exceed 256 characters.
- **Scope**: You can uninstall only user-level system fonts, not app- or session-scoped fonts.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --font-name | string | Yes | Full name of the font to uninstall. It must match the name registered during installation. |
| --help | flag | No | Displays help for uninstall. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | The `--font-name` option is missing or its value is empty. | Specify the font name as shown in the command syntax. |
| ERR_ARG_INVALID | Invalid argument value, such as a font name longer than 256 characters. | Check the argument format and length. |
| ERR_PERMISSION_DENIED | Insufficient permissions. | Request ohos.permission.UPDATE_FONT. |
| ERR_RESOURCE_NOT_FOUND | The named font is not installed. | Check the font name and verify that it is installed. |
| ERR_FM_REMOVE_FAIL | The font file could not be deleted. | Check permissions for the font directory and try again. |
| ERR_FM_UNINSTALL_FAIL | Uninstallation failed because of a font service error. | Check the font_manager_server service and try again. |
| ERR_INTERNAL_ERROR | Internal error. | Check that the font_manager_server service is running. |

### Code Example

- Uninstall the named font:

    ```bash
    ohos-fontManager uninstall --font-name CustomFont
    ```

- Example of a successful uninstallation result:

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "message": "Font uninstalled successfully",
        "fontName": "CustomFont"
      }
    }
    ```

- Example of a failed uninstallation result:

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_RESOURCE_NOT_FOUND",
      "errMsg": "The font file does not exist.",
      "suggestion": "Verify the font name is correct and the font is installed"
    }
    ```

For more information about font management errors, see [Font Management Error Codes](../reference/apis-localization-kit/errorcode-font-manager.md).