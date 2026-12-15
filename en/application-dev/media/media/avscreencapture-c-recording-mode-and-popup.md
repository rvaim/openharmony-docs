---
kits: ["Media Kit"]
description: "Describes AVScreenCapture recording modes, including specific displays, the main display, specific windows, and virtual extended displays, and how to configure system dialogs."
keywords: [screen recording, recording modes, dialog modes, screen capture picker, specific display, specific window, virtual extended display]
doctype: guide
status: active
---

# AVScreenCapture Recording and Dialog Modes (C/C++)

<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=54bd742f89f6a67be05174ea0e363b73dfb2b18f translatedAt=2026-12-11T06:24:18.361Z nl=1 -->

Since API version 10, you can use [OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode) to select a screen recording mode. The system offers three modes: [Recording a Specific Display](#recording-a-specific-display), [Recording the Main Display](#recording-the-main-display), and [Recording Specific Windows](#recording-specific-windows). It also provides two types of dialog: the screen capture picker and the privacy protection dialog. Use the screen capture picker when possible so that the user can select what to record. Call [OH_AVScreenCapture_StrategyForPickerPopUp()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup) to control whether the picker is displayed. For details, see [Dialog Modes](#dialog-modes).

## Dialog Modes

The system provides two types of dialog: the **screen capture picker** and the **privacy protection dialog**.

Call [OH_AVScreenCapture_StrategyForPickerPopUp()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup) to control whether to display the screen capture picker. The picker lets the user select which open app window to record.

Since API version 20, PCs and 2-in-1 devices support enabling the screen capture picker. Since API version 23, you can use this API to control whether the content sharing picker is displayed on PCs, 2-in-1 devices, phones, and tablets.

### Showing the Screen Capture Picker

The screen capture picker is a system UI for choosing what to record. When recording starts, the picker lists the available displays and windows. The system sets the recording mode and target based on the user's selection, so you do not need to specify them in code. The picker is useful when you need to capture a specific window, such as for a demonstration, an online course, or a meeting recording.

![capture_specified_window](figures/capture_specified_window.png)

To display the screen capture picker, pass `true` to `OH_AVScreenCapture_StrategyForPickerPopUp()`.

<!-- @[screenCapture_createCaptureStrategy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// Use the screen capture Picker dialog to select an opened app window for window-level screen recording.
OH_AVScreenCapture_CaptureStrategy *strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForPickerPopUp(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(g_avCapture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

If you do not explicitly call `OH_AVScreenCapture_StrategyForPickerPopUp()`, PCs and 2-in-1 devices use [OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode) to determine whether to display the screen capture picker.

- On PCs and 2-in-1 devices, the dialog depends on the recording mode.

  - **Recording a specific display (OH_CAPTURE_SPECIFIED_SCREEN)**: When recording starts, the content sharing picker opens and preselects the display specified by `displayId`.
  - **Recording the main display (OH_CAPTURE_HOME_SCREEN)**: When recording starts, the system shows only the privacy protection dialog. It ignores `displayId` and uses the main display ID.
  - **Recording specific windows (OH_CAPTURE_SPECIFIED_WINDOW)**: If you pass one window ID, the content sharing picker opens and preselects that window. If you pass multiple window IDs, the system shows only the privacy protection dialog.

- On phones and tablets, the system shows only the privacy protection dialog regardless of the recording mode.

> **NOTE**
>
> Call `OH_AVScreenCapture_StrategyForPickerPopUp()` explicitly to control whether the screen capture picker is displayed.
>
> Since API version 26.0.1, when [OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode) is `OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN`, the picker is not displayed regardless of the value passed to `OH_AVScreenCapture_StrategyForPickerPopUp()`.

### Showing the Privacy Protection Dialog

To suppress the screen capture picker, pass `false` to `OH_AVScreenCapture_StrategyForPickerPopUp()`. The system then shows only the privacy protection dialog.

![privacy-pop-up](figures/privacy-pop-up.png)

In this case, specify window IDs (`missionIDs`) with `OH_CAPTURE_SPECIFIED_WINDOW` to record specific windows, or specify a display ID (`displayId`) with `OH_CAPTURE_SPECIFIED_SCREEN` to record a specific display. For details, see [Recording Specific Windows](#recording-specific-windows) and [Recording a Specific Display](#recording-a-specific-display).

<!-- @[screenCapture_withWindow_forID](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// To record a single window, pass the ID of the window. To record multiple windows simultaneously, pass a list of window IDs.
g_missionIds = {g_windowId}; // Specify the window ID to capture.
config.videoInfo.videoCapInfo.missionIDs = g_missionIds.data();
config.videoInfo.videoCapInfo.missionIDsLen = static_cast<int32_t>(g_missionIds.size());
config.captureMode = OH_CAPTURE_SPECIFIED_WINDOW; // Set the capture mode to recording a specified window.

// Set to false to prevent the system Picker from being displayed after recording starts; instead, a privacy notice dialog will appear.
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForPickerPopUp(strategy, false);
OH_AVScreenCapture_SetCaptureStrategy(g_avCapture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```


## Recording Modes

### Recording a Specific Display

Use the [OH_CAPTURE_SPECIFIED_SCREEN](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode) mode.

In this mode, the app specifies which display to record. The display specified by `videoCapInfo.displayId` is selected by default. If that display does not exist, no display is selected.

<!-- @[screenCapture_PCSpecifiedScreenConfigBuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// Set the recording width and height in pixels in config based on the device resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// Pass false to OH_AVScreenCapture_StrategyForPickerPopUp to suppress the picker.
// Set the mode to OH_CAPTURE_SPECIFIED_SCREEN and pass the display ID to record.
config.captureMode = OH_CAPTURE_SPECIFIED_SCREEN;
config.videoInfo.videoCapInfo.displayId = 0;
```




### Recording the Main Display

Use the [OH_CAPTURE_HOME_SCREEN](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode) mode.

In this mode, the app records the main display. When recording starts, the system ignores the configured `videoCapInfo.displayId` and uses the main display ID.

<!-- @[screenCapture_PCHomeScreenConfigBuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// Set the recording width and height in pixels in config based on the device resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// Set the recording mode to OH_CAPTURE_HOME_SCREEN.
config.captureMode = OH_CAPTURE_HOME_SCREEN;
```

### Recording Specific Windows

Use the [OH_CAPTURE_SPECIFIED_WINDOW](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode) mode. It records specific windows without capturing the rest of the screen, which is useful for demonstrations, online courses, meeting recordings, and capturing specific content.

Set the recording width and height based on the device resolution, and pass the display ID.

To record a specific window, pass its window ID. The system selects that window by default when recording starts.

<!-- @[SetPCSpecifiedWindowScreenConfigBuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// Set the recording width and height in pixels in config based on the device resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// Pass false to OH_AVScreenCapture_StrategyForPickerPopUp to suppress the picker.
// Set the mode to OH_CAPTURE_SPECIFIED_WINDOW and pass the window ID to record.
config.captureMode = OH_CAPTURE_SPECIFIED_WINDOW;
config.videoInfo.videoCapInfo.displayId = 0;

// Optionally pass a single window ID to record a specific window.
g_missionIds = {61}; // The picker preselects window 61.
config.videoInfo.videoCapInfo.missionIDs = g_missionIds.data();
config.videoInfo.videoCapInfo.missionIDsLen = static_cast<int32_t>(g_missionIds.size());

// Call g_missionIds.clear() after configuring the parameters.
```

To record multiple windows at once, pass a list of their window IDs.

<!-- @[SetPCSpecifiedWindowScreenConfigBuffer2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// Set the recording width and height in pixels in config based on the device resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// Set the recording mode to OH_CAPTURE_SPECIFIED_WINDOW and pass the display ID.
config.captureMode = OH_CAPTURE_SPECIFIED_WINDOW;
config.videoInfo.videoCapInfo.displayId = 0;

// Pass multiple window IDs.
g_missionIds2 = {60, 61}; // Record windows 60 and 61 at the same time.
config.videoInfo.videoCapInfo.missionIDs = g_missionIds2.data();
config.videoInfo.videoCapInfo.missionIDsLen = static_cast<int32_t>(g_missionIds2.size());

// Call g_missionIds2.clear() after configuring the parameters.
```

### Recording a Virtual Extended Display

Since API version 26.0.1, you can use the `OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN` value of [OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode) to create and record a virtual extended display.

In this mode, the system creates a virtual extended display that the app can record. For a description of virtual and extended displays, see [Display Management Development Terminology](../../displaymanager/display-terminology.md).

<!-- @[screenCapture_virtualExtendedScreen](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// Set the width and height of the virtual extended display recording in pixels in config.
int32_t width = 1920;
int32_t height = 1080;
config.videoInfo.videoCapInfo.videoFrameWidth = width;
config.videoInfo.videoCapInfo.videoFrameHeight = height;

// Set the recording mode to record a virtual extended display.
config.captureMode = OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN;
// Attach the virtual extended display to the display with ID 0.
config.videoInfo.videoCapInfo.displayId = 0;
```

> **NOTE**
>
> - The picker is not displayed in this mode regardless of the value passed to [OH_AVScreenCapture_StrategyForPickerPopUp()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup).
>
> - The system limits the display mode of extended displays when recording a virtual extended display. Devices with a built-in display support one extended display at a time. Devices without a built-in display support up to two.
