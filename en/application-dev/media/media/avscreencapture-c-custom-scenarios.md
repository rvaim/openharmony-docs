---
kits: ["Media Kit"]
description: "Describes how to customize AVScreenCapture for specific scenarios, including keeping screen capture active during cellular calls, configuring B-frame encoding, and displaying the screen capture picker."
keywords: [AVScreenCapture, screen capture during cellular calls, B-frame encoding, screen capture picker, content filtering]
doctype: guide
status: active
---

# Using AVScreenCapture in Custom Scenarios (C/C++)

<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @zzs911-->
<!-- md-trans-meta sourceCommit=5c26a965fa168533ef9f9facca855d86df94ffe6 translatedAt=2026-12-11T06:54:04.711Z nl=1 -->

AVScreenCapture enables applications to implement scenario-based custom configurations. Refer to the guidelines below for specific setup instructions.

## Setting Screen Capture Strategies

### Cellular Call Handling

Starting from API version 20, cellular call handling is supported.

Call [OH_AVScreenCapture_StrategyForKeepCaptureDuringCall](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforkeepcaptureduringcall) to set whether screen capture continues during cellular calls.

<!-- @[screenCapture_buffer_strategy_keepCaptureDuringCall](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForKeepCaptureDuringCall(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

### B-Frame Encoding Control

Starting from API version 20, you can set whether to use B-frame encoding.

Call [OH_AVScreenCapture_StrategyForBFramesEncoding](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforbframesencoding) to enable B-frame encoding, which helps reduce the size of captured files.

<!-- @[screenCapture_buffer_strategy_BFramesEncoding](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForBFramesEncoding(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

### Screen Capture Picker Control

Starting from API version 20, screen capture pickers can be configured on PC and 2-in-1 devices.

Starting from API version 23, screen capture pickers can be configured on phones and tablets.

Call [OH_AVScreenCapture_StrategyForPickerPopUp](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup) to set whether to display the screen capture picker.

<!-- @[screenCapture_buffer_strategy_pickerPopUp](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// Create a CaptureStrategy object.
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();

// Set whether to display the screen capture Picker.
// Set to true, indicating that the Picker is displayed uniformly after screen recording starts.
OH_AVScreenCapture_StrategyForPickerPopUp(strategy, true);

// Set the CaptureStrategy to the AVScreenCapture instance.
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);

// Release the CaptureStrategy object.
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

> **NOTE**
>
> Starting from API version 26.0.1, when the capture mode is [OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode).OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN, the picker is not displayed regardless of the value of OH_AVScreenCapture_StrategyForPickerPopUp.

## Setting Rotation Adaptation

Starting from API version 20, you can set rotation adaptation.

Call [OH_AVScreenCapture_StrategyForCanvasFollowRotation](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforcanvasfollowrotation) to set whether screen capture automatically follows screen rotation.

After this API is called, you do not need to call [OH_AVScreenCapture_ResizeCanvas](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_resizecanvas) to manually change the resolution.

<!-- @[screenCapture_buffer_strategy_canvasFollowRotation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
// Set StrategyForCanvasFollowRotation to true to enable automatic rotation following. This will automatically adjust the virtual screen size after a rotation, ensuring the output follows the rotation promptly.
OH_AVScreenCapture_StrategyForCanvasFollowRotation(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

## Setting Microphone Control

Call [OH_AVScreenCapture_SetMicrophoneEnabled](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setmicrophoneenabled) to enable or disable the microphone during screen capture. The microphone is enabled by default.

> **NOTE**
> To use the microphone during screen capture, you must:
>
> - Configure the ohos.permission.MICROPHONE permission. For details, see [Requesting User Authorization](../../security/AccessToken/request-user-authorization.md).
> - Apply for a continuous task. For details, see [Continuous Task](../../task-management/continuous-task.md).

<!-- @[screenCapture_buffer_strategy_setMicrophoneEnabled](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
bool isMic = true;
OH_AVScreenCapture_SetMicrophoneEnabled(g_avCapture, isMic);
```

## Setting Privacy Mode

Starting from API version 20, you can use [OH_AVScreenCapture_StrategyForPrivacyMaskMode](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforprivacymaskmode) to set the privacy window mask mode for screen recording.

<!-- @[screenCapture_buffer_strategy_privacyMaskMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// Set value to 0 to indicate full-screen masking mode. Set value to 1 to indicate window masking mode. The default is full-screen masking mode. You can select an appropriate value based on actual requirements.
int value = PRIVACY_MASK_MODE_FULL_SCREEN;
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForPrivacyMaskMode(strategy, value);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

Starting from API version 12, you can call [OH_AVScreenCapture_SkipPrivacyMode](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_skipprivacymode) to set windows exempt from privacy masking during screen capture. Currently, you must pass all privacy child window and main window IDs. Pass an empty array to cancel privacy mode exemptions.

<!-- @[screenCapture_buffer_skipPrivacyMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
std::vector<int> windowIdsSkipPrivacy = {};
OH_AVScreenCapture_SkipPrivacyMode(capture, windowIdsSkipPrivacy.empty() ? nullptr : &windowIdsSkipPrivacy[0],
    static_cast<int32_t>(windowIdsSkipPrivacy.size()));
```

## Setting the Capture Area

Since API version 20, you can select a rectangular capture area by specifying its position and size and the ID of the display. This is useful for selective recording, such as when a teacher needs to show only course material or a player needs to record only the game window.

The following concepts apply:

- **Display ID (displayId)**: The ID of the display that contains the rectangular area to record.
- **Capture area (area)**: An `OH_Rect` with `x` and `y` coordinates for the rectangle's origin and `width` and `height` for its size. All values must be nonnegative integers.

Call [OH_AVScreenCapture_SetCaptureArea()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setcapturearea) with the rectangle coordinates and dimensions. The following example creates a 100 px by 100 px rectangle starting at (0, 0). You can set the area before or after recording starts and update it while recording.

The example uses the following variables:

- capture: Pointer to an [OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md) instance.
- regionDisplayId: ID of the display that contains the area to capture.
- region: Coordinates and dimensions of the area to capture, in pixels (px).

<!-- @[screenCapture_buffer_setCaptureArea](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) --> 

``` C++
OH_Rect* region = new OH_Rect;
region->x = 0;
region->y = 0;
region->width = CAPTURE_REGION_SIZE;
region->height = CAPTURE_REGION_SIZE;
uint64_t regionDisplayId = 0; // Pass in the screen ID where the rectangular region is located.
OH_AVScreenCapture_SetCaptureArea(capture, regionDisplayId, region);
delete region;
region = nullptr;
```

> **NOTE**
>
> - System layers containing sensitive content, such as password entry or payment confirmation, cannot be recorded.
> - A capture area cannot span two physical displays. Keep the rectangle entirely within one display.
> - If setting the area fails, the system continues using the previous area. Check for errors and handle failures to ensure that the correct area is recorded.
> - Coordinates, width, and height cannot be negative.

## Setting Cursor Visibility

Starting from API version 15, you can set cursor visibility during capture.

Call [OH_AVScreenCapture_ShowCursor](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_showcursor) to set cursor visibility during capture. This API can be called both before and after capture starts.

<!-- @[screenCapture_buffer_showCursor](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
OH_AVScreenCapture_ShowCursor(g_avCapture, false);
```

## Setting the Maximum Frame Rate

Starting from API version 14, you can set the maximum frame rate.

Call [OH_AVScreenCapture_SetMaxVideoFrameRate](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setmaxvideoframerate) to set the maximum frame rate for screen capture. This API must be called after capture starts.

<!-- @[screenCapture_buffer_setMaxVideoFrameRate](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
OH_AVScreenCapture_SetMaxVideoFrameRate(g_avCapture, CAPTURE_VIDEO_FRAME_RATE);
```

## Setting Screen Resolution

Use [OH_AVScreenCapture_ResizeCanvas](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_resizecanvas) to adjust the screen capture resolution. This API must be called after screen capture starts. The resolution is subject to range limits. The maximum video width and height must not exceed the ranges defined by [OH_AVCapability_GetVideoWidthRange](../../reference/apis-avcodec-kit/capi-native-avcapability-h.md#oh_avcapability_getvideowidthrange) and [OH_AVCapability_GetVideoHeightRange](../../reference/apis-avcodec-kit/capi-native-avcapability-h.md#oh_avcapability_getvideoheightrange).

<!-- @[screenCapture_buffer_resizeCanvas](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
OH_AVScreenCapture_ResizeCanvas(g_avCapture, CANVAS_RESIZE_WIDTH, CANVAS_RESIZE_HEIGHT);
```

## Filtering Audio and Windows from Screen Recordings

Filter specific audio and windows during screen capture.

Call [OH_AVScreenCapture_ContentFilter_AddAudioContent](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_contentfilter_addaudiocontent) to exclude specific audio types, including system sounds and the application's own audio.

Call [OH_AVScreenCapture_ContentFilter_AddWindowContent](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_contentfilter_addwindowcontent) to exclude specific windows by their window IDs.

- **Filtering a window in your app**: Call [getWindowProperties()](../../reference/apis-arkui/arkts-apis-window-Window.md#getwindowproperties9) to obtain the window ID. Inside a component, you can also call `this.getUIContext().getWindowId()` to obtain the current window ID.
- **Filtering windows in other apps**: Call [getVisibleWindowInfo()](../../reference/apis-arkui/arkts-apis-window-f.md#windowgetvisiblewindowinfo18) to obtain the IDs of other foreground windows.

<!-- @[screenCapture_buffer_excludeContent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->  

``` C++
OH_AVScreenCapture_ContentFilter *contentFilter = OH_AVScreenCapture_CreateContentFilter();
// Filter notification sounds.
OH_AVScreenCapture_ContentFilter_AddAudioContent(contentFilter, OH_SCREEN_CAPTURE_NOTIFICATION_AUDIO);
// If a specific window needs to be excluded, fill the window ID array first.
std::vector<int> windowIdsExclude = {};
OH_AVScreenCapture_ContentFilter_AddWindowContent(contentFilter, windowIdsExclude.empty() ?
    nullptr : &windowIdsExclude[0], static_cast<int32_t>(windowIdsExclude.size()));

OH_AVScreenCapture_ExcludeContent(capture, contentFilter);
OH_AVScreenCapture_ReleaseContentFilter(contentFilter);
contentFilter = nullptr;
```

## Additional Resources

- API reference: For details, see [native_avscreen_capture.h](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md).

- Sample project: This sample demonstrates screen capture using the AVScreenCapture component APIs. For details, see [Screen Capture](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample).
