# Window Management Commands (ohos-window)
<!--Kit: ArkUI-->
<!--Subsystem: Window-->
<!--Owner: @JUGaaab-->
<!--Designer: @ki_ja-->
<!--Tester: @jingbotao-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=b16a2fd5b4ebdf755cc4d21259f9ae48c4dafc5a translatedAt=2026-12-11T06:24:03.526Z nl=1 -->

## Introduction

ohos-window is an OpenHarmony command-line interface (CLI) tool for managing windows and querying window information. It returns results in JSON and provides detailed error codes, causes, and suggested actions. It is installed at `/system/bin/cli_tool/executable/ohos-window`.

## help

View help and list all subcommands.

The following two command formats are supported:

```bash
# Method 1
ohos-window help

# Method 2
ohos-window --help
```

## restore-window

Restore the specified main window to the foreground.

### Constraints

- Required permission: [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device).
- Device support: The restore-window command is available only on PCs and 2-in-1 devices.

### Command Syntax

```bash
ohos-window restore-window [options]
```

> **NOTE**
>
> If you omit options, this command returns ERR_INVALID_INPUT.

### Parameters

| Parameter | Description |
|------|------|
| `--windowId <id>` | Optional. The ID of the main window to restore to the foreground. It must be a nonnegative integer.<br>Cannot be used with `--help`. |
| `--help` | Optional. Displays help.<br>Cannot be used with `--windowId <id>`. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_INVALID_INPUT | Invalid input parameter. | Check that the parameters meet the requirements in the parameter descriptions. |
| ERR_NO_PERMISSION | Permission check failed. | Check whether the [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device) permission is configured. |
| ERR_DEVICE_NOT_SUPPORT | The device is not supported. | Check the current device type. |
| ERR_IPC_FAILED | IPC or service connection failed. | Try again. |
| ERR_INVALID_OPERATION | The current state does not allow this operation. | Unlock the device and run the command again. |

### Code Example

**Example command:**

```bash
# Restore the specified main window to the foreground
ohos-window restore-window --windowId 100

# Show help for the restore-window command
ohos-window restore-window --help
```

**Example output:**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "message": "restore main window to foreground successfully."
    }
}
```

## move-window

Move the specified window to the target position.

### Constraints

- Required permission: [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device).
- Device support: The move-window command is available only on PCs and 2-in-1 devices.
- Window behavior:
    - If the main window is in floating mode (as reported by [list-windows](#list-windows)), the command has no effect and returns no error outside the [Freeform Window](../windowmanager/window-terminology.md#freeform-window) state.
    - In the [Freeform Window](../windowmanager/window-terminology.md#freeform-window) state, if the title bar of the main window or a subwindow moves outside the visible area of the screen, the system repositions the window to keep the title bar visible.

### Command Syntax

```bash
ohos-window move-window [options]
```

> **NOTE**
>
> If you omit options, this command returns ERR_INVALID_INPUT.

### Parameters

| Parameter | Description |
|------|------|
| `--windowId <id>` | ID of the target window. It must be a nonnegative integer.<br>Use with `--posX <x>` and `--posY <y>`. Cannot be used with `--help`. |
| `--posX <x>` | Target x-coordinate in pixels, relative to the top-left corner of the screen. It must be an integer. Positive values are to the right of the origin, and negative values are to the left.<br>Use with `--windowId <id>` and `--posY <y>`. |
| `--posY <y>` | Target y-coordinate in pixels, relative to the top-left corner of the screen. It must be an integer. Positive values are below the origin, and negative values are above it.<br>Use with `--windowId <id>` and `--posX <x>`. |
| `--help` | Optional. Displays help.<br>Cannot be used with `--windowId <id>`, `--posX <x>`, or `--posY <y>`. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_INVALID_INPUT | Invalid input parameter. | Check that the parameters meet the requirements in the parameter descriptions. |
| ERR_NO_PERMISSION | Permission check failed. | Check whether the [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device) permission is configured. |
| ERR_DEVICE_NOT_SUPPORT | The device is not supported. | Check the current device type. |
| ERR_IPC_FAILED | IPC or service connection failed. | Try again. |

### Code Example

**Example command:**

```bash
# Move the specified window to (100, 150)
ohos-window move-window --windowId 123 --posX 100 --posY 150

# Show help for the move-window command
ohos-window move-window --help
```

**Example output:**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "message": "move window successfully."
    }
}
```

## resize-window

Resize the specified window relative to its top-left corner.

### Constraints

- Required permission: [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device).
- Device support: The resize-window command is available only on PCs and 2-in-1 devices.
- Window behavior:
    - If the requested width or height is less than the corresponding minimum, the minimum applies. This lower limit does not apply to system windows or global floating windows.
    - If the requested width or height exceeds the corresponding maximum, the maximum applies.
    - The command has no effect on the main window outside the [Freeform Window](../windowmanager/window-terminology.md#freeform-window) state.

### Command Syntax

```bash
ohos-window resize-window [options]
```

> **NOTE**
>
> If you omit options, this command returns ERR_INVALID_INPUT.

### Parameters

| Parameter | Description |
|------|------|
| `--windowId <id>` | ID of the target window. It must be a nonnegative integer.<br>Use with `--width <width>` and `--height <height>`. Cannot be used with `--help`. |
| `--width <width>` | Target window width in pixels. It must be a positive integer.<br>Use with `--windowId <id>` and `--height <height>`. |
| `--height <height>` | Target window height in pixels. It must be a positive integer.<br>Use with `--windowId <id>` and `--width <width>`. |
| `--help` | Optional. Displays help.<br>Cannot be used with `--windowId <id>`, `--width <width>`, or `--height <height>`. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_INVALID_INPUT | Invalid input parameter. | Check that the parameters meet the requirements in the parameter descriptions. |
| ERR_NO_PERMISSION | Permission check failed. | Check whether the [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device) permission is configured. |
| ERR_DEVICE_NOT_SUPPORT | The device is not supported. | Check the current device type. |
| ERR_IPC_FAILED | IPC or service connection failed. | Try again. |

### Code Example

**Example command:**

```bash
# Resize the specified window to 50 px by 50 px
ohos-window resize-window --windowId 321 --width 50 --height 50

# Show help for the resize-window command
ohos-window resize-window --help
```

**Example output:**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "message": "resize window successfully."
    }
}
```

## list-windows

Query window information.

### Constraints

- Required permission: [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device).

### Command Syntax

```bash
ohos-window list-windows [options]
```

> **NOTE**
>
> If you omit options, the command returns information about all windows without filtering.

### Parameters

| Parameter | Description |
|------|------|
| `--help` | Optional. Displays help and ignores all other parameters.|
| `--windowId <id>` | Optional. ID of the window to query. By default, the command queries all windows.|
| `--displayId <id>` | Optional. ID of the display to query. By default, the command queries all displays.|
| `--filter <visible\|excludeSystem\|foreground>` | Optional. Filters the windows to return. The filters can be combined. By default, no windows are filtered out. visible returns visible windows, excludeSystem omits system windows such as the desktop and wallpaper, and foreground returns foreground windows.|
| `--type <ui\|display\|layout\|meta>` | Optional. Specifies the [Window Information Categories](#window-information-categories) to return. The categories can be combined. By default, the command returns all categories. ui returns uiInfo, display returns displayInfo, layout returns layoutInfo, and meta returns metaInfo.|

### Window Information Categories

Each category provides a different type of window information. Use `--type` to specify the categories to return.

- **uiInfo**

    | Field | Description |
    |--------|------|
    |visibilityState| Window visibility. 0 means fully visible, 1 means partially visible, and 2 means not visible.|

- **displayInfo**

    | Field | Description |
    |--------|------|
    | displayId | Display ID.|

- **layoutInfo**

    | Field | Description |
    |--------|------|
    | rect | Window dimensions.|
    | zOrder | Stacking order of the window. Higher values indicate a higher position in the stack.|

- **metaInfo**

    | Field | Description |
    |--------|------|
    | windowId | Window ID.|
    | windowName | Window name.|
    | bundleName | Bundle name of the application.|
    | abilityName | Ability name of the application.|
    | appIndex | Index that distinguishes different instances of a multi-instance application.|
    | pid | Process ID of the application.|
    | windowType | Window type. For the meaning of each value, see [WindowType](#windowtype).|
    | windowMode | Window mode. For the meaning of each value, see [WindowMode](#windowmode).|
    | isFocused | Whether the window has focus. true indicates that it has focus, and false indicates that it does not.|
    | isTouchable | Whether the window is touchable. true indicates that it is touchable, and false indicates that it is not.|

### WindowType

| Value | Description |
|--------|------|
| 1 | Application main window.|
| 1001 | Application subwindow.|
| 2000 | Wallpaper.|
| 2001 | Desktop.|
| 2101 | Dock.|
| 2102 | Incoming call notification.|
| 2103 | Search bar.|
| 2104 | System alert dialog.|
| 2105 | Input method.|
| 2106 | Application floating window.|
| 2108 | Status bar.|
| 2109 | Panel.|
| 2110 | Keyboard lock.|
| 2111 | Volume bar.|
| 2112 | Navigation bar.|
| 2122 | Dialog.|
| 2123 | Screenshot.|
| 2124 | Input method status bar.|
| 2125 | Global search box.|
| 2128 | System floating window.|
| 2129 | Picture-in-picture.|

### WindowMode

| Value | Description |
|--------|------|
| 1 | Full screen.|
| 102 | Floating window.|
| 103 | Picture-in-picture.|
| 105 | Split screen.|

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_INVALID_INPUT | Invalid input parameter. | Check that the parameters meet the requirements in the parameter descriptions. |
| ERR_NO_PERMISSION | Permission check failed. | Check whether the [ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device) permission is configured. |
| ERR_IPC_FAILED | IPC or service connection failed. | Try again. |

### Code Example

**Example command:**

```bash
# Query all visible windows except system windows such as the desktop
ohos-window list-windows --filter visible --filter excludeSystem

# Query the metadata of the specified window
ohos-window list-windows --type meta --windowId 100

# Query the layout and metadata of windows on the specified display
ohos-window list-windows --displayId 0 --type layout --type meta
```

**Example output:**

```json
{
    "status": "success", 
    "type": "result",
    "data": {
        "windows": [
            {
                "displayInfo": {
                    "displayId": 0
                }, 
                "layoutInfo": {
                    "rect": {
                        "height": 1527, 
                        "posX": 766, 
                        "posY": 178, 
                        "width": 2091
                    }, 
                    "zOrder": 112
                }, 
                "metaInfo": {
                    "abilityName": "EntryAbility", 
                    "appIndex": 0, 
                    "bundleName": "com.ohostoolbox.app", 
                    "isFocused": true, 
                    "isTouchable": true, 
                    "pid": 13989, 
                    "windowId": 70, 
                    "windowMode": 102, 
                    "windowName": "app0", 
                    "windowType": 1
                }, 
                "uiInfo": {
                    "visibilityState": 0
                }
            }
        ]
    } 
}
```

## screenshot

Take a screenshot of a specified window or display. For displays, you can capture the entire screen, capture a rectangular area, or capture the entire screen while excluding specified windows.

### Constraints

- Required permission: [ohos.permission.CUSTOM_SCREEN_CAPTURE](../security/AccessToken/permissions-for-all-user.md#ohospermissioncustom_screen_capture).

### Command Syntax

```bash
ohos-window screenshot [options]
```

> **NOTE**
>
> If you omit options, the command captures the default display.

### Parameters

| Parameter | Description |
|------|------|
| `--help` | Optional. Displays help and ignores all other parameters.|
| `--windowId <id>` | Optional. ID of the window to capture. It must be a positive integer. If specified, the command captures the window. Otherwise, it captures the display.<br/>Cannot be used with `--displayId`, `--rect`, or `--excludeWindowIds`.<br/>Returns ERR_INVALID_INPUT in any of the following cases:<br/>- The ID is less than or equal to 0.<br/>- The ID is not an integer.<br/>- No window has that ID.<br/>- The ID refers to a background or privacy window.|
| `--displayId <id>` | Optional. ID of the display to capture. It must be a positive integer. Defaults to the ID of the default display.<br/>Cannot be used with `--windowId`.<br/>Returns ERR_INVALID_INPUT in any of the following cases:<br/>- The ID is less than or equal to 0.<br/>- The ID is not an integer.<br/>- No display has that ID.|
| `--outputPath <path>` | Optional. Directory in which to save the screenshot. Defaults to `/data/storage/el2/base/temp`.<br/>Returns ERR_INVALID_INPUT in any of the following cases:<br/>- The specified path does not exist.<br/>- The directory is not writable.<br/>- The specified path is not a directory.<br/>For directories that the application can access, see [Application Sandbox Directory and Application Sandbox Path](../file-management/app-sandbox-directory.md#application-sandbox-directory-and-application-sandbox-path).|
| `--rect <x,y,width,height>` | Optional. Rectangular area of the display to capture. x and y specify the top-left corner of the rectangle relative to the top-left corner of the display. width and height specify the width and height of the rectangle. All values must be integers in pixels.<br/>Cannot be used with `--excludeWindowIds` or `--windowId`.<br/>Returns ERR_INVALID_INPUT in any of the following cases:<br/>- Not all of x, y, width, and height are specified.<br/>- At least one of x, y, width, and height is not an integer.<br/>- The rectangle extends beyond the display.|
| `--excludeWindowIds <id1,id2,...>` | Optional. IDs of the windows to exclude from the screenshot. Each ID must be a positive integer. Separate multiple IDs with commas. Up to 64 IDs are supported.<br/>Cannot be used with `--rect` or `--windowId`.<br/>Returns ERR_INVALID_INPUT in any of the following cases:<br/>- An ID is less than or equal to 0.<br/>- An ID is not an integer.<br/>- No window has one of the specified IDs.<br/>- More than 64 window IDs are specified.|
| `--format <jpeg\|png>` | Optional. Screenshot image format. Supported formats are jpeg and png. The default is jpeg.<br/>An unsupported format causes ERR_INVALID_INPUT. |

### Error Codes

| Error Code | Description | Suggested Action |
|--------|------|------|
| ERR_INVALID_INPUT | Invalid input parameter. | Check that the parameters meet the requirements in the parameter descriptions. |
| ERR_NO_PERMISSION | Permission check failed. | Check whether the [ohos.permission.CUSTOM_SCREEN_CAPTURE](../security/AccessToken/permissions-for-all-user.md#ohospermissioncustom_screen_capture) permission is configured. |
| ERR_DEVICE_NOT_SUPPORT | The device is not supported. | Check the current device type. |
| ERR_IPC_FAILED | IPC or service connection failed. | Try again. |
| ERR_INTERNAL_ERROR | Internal error. | Try again. |
| ERR_INVALID_OPERATION | The current state does not allow this operation. | Unlock the device and run the command again. |
| ERR_CODE_EMPTY | Unrecognized underlying error. | Try again. |

### Code Example

**Example command:**

```bash
# Capture the default display
ohos-window screenshot

# Capture the specified window as a JPEG image and save it to a custom path
ohos-window screenshot --windowId 100 --format jpeg --outputPath /app/data/

# Capture the specified rectangle (x=100, y=200, width=300, height=400)
ohos-window screenshot --rect 100,200,300,400

# Capture the main display, excluding windows 100 and 200
ohos-window screenshot --displayId 0 --excludeWindowIds 100,200
```

**Example output:**

```json
{
    "type": "result",
    "status": "success",
    "data": {
        "message": "capture screenshot successfully.",
        "outputPath": "/data/storage/el2/base/temp/screenshot_2026-11-13_10-20-30.jpeg",
        "width": 2091,
        "height": 1527
    }
}
```