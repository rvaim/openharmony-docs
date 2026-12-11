---
kits: ["Media Kit"]
description: "Describes the basic workflow for capturing the screen with the AVScreenCapture C APIs, including creating an instance, configuring audio and video, setting callbacks, starting and stopping capture, and releasing resources. It covers scenarios such as screen recording, screen sharing in meetings, and livestreaming."
keywords: [AVScreenCapture, OH_AVScreenCaptureConfig, screen capture, stream output, file output]
doctype: guide
status: active
---

# Basic AVScreenCapture Recording Workflow (C/C++)

<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @zzs911-->
<!-- md-trans-meta sourceCommit=494284c4ab6070cf0cba1992deb609796b93eb27 translatedAt=2026-12-11T06:54:04.711Z nl=1 -->

Screen recording lets you capture screen data for recordings, meeting screen sharing, and live streaming. Use the [AVScreenCapture](media-kit-intro.md#avscreencapture) C APIs to capture video and audio from device and external sources. AVScreenCapture works with modules such as window management and graphics to capture video.

Starting from API version 22, the following capabilities are introduced to screen capture on PCs/2-in-1 devices:
- Capture while the screen is off but not locked: This requires the ohos.permission.TIMEOUT_SCREENOFF_DISABLE_LOCK permission. For details about the permission configuration, see [Declaring Permissions](../../security/AccessToken/declare-permissions.md).
- Capture without privacy protection pop-ups: This requires the ohos.permission.CUSTOM_SCREEN_RECORDING permission. For details about the permission configuration, see [Requesting Restricted Permissions](../../security/AccessToken/restricted-permissions.md).

## Workflow Overview

Basic screen capture involves creating an AVScreenCapture instance, configuring audio and video parameters, setting callbacks, starting and stopping capture, processing results, and releasing resources.

For more advanced configuration for scenarios such as video recording or live streaming, see [Using AVScreenCapture in Custom Scenarios (C/C++)](avscreencapture-c-custom-scenarios.md).

The following figure shows the basic workflow.

![basic-process-avscreencapture](figures/basic-process-avscreencapture.png)

The captured screen content can be output in the following forms:

AVScreenCapture offers two sets of APIs: one writes captured data to a file and the other outputs raw streams.

- **Recording to a file (OH_CAPTURE_FILE)**: A file is a persistent, structured container with defined boundaries, such as a header, data section, and trailer. The file system marks its start and end. The file is created, written, closed, and stored. The system encodes and packages the data and writes it to the file. Use this mode when you need to share screen content as a file.

- **Capturing raw streams (OH_ORIGINAL_STREAM)**: A raw stream is a continuous sequence of binary packets without file boundaries or separate sections. It exists temporarily in memory or in transit, like a TCP stream or a live camera feed. The data is generated, consumed, and discarded in real time. The APIs deliver the raw audio and video through a callback. Use this mode for desktop sharing or live streaming.

Use the [AVScreenCapture](media-kit-intro.md#avscreencapture) C APIs to capture screen video and audio from sources such as system playback and the microphone. AVScreenCapture works with the Window and Graphics modules to capture video. Create an AVScreenCapture instance, configure audio and video capture parameters, start and stop capture, and release resources. To capture microphone audio, request `ohos.permission.MICROPHONE` and a continuous task. See [Requesting User Authorization](../../security/AccessToken/request-user-authorization.md) and [Requesting a Continuous Task](../../task-management/continuous-task.md).

For the trade-offs and use cases of the two approaches, see [Output Methods](avscreencapture-overview.md#output-methods).

## Constraints

- When using AVScreenCapture, you must be aware of its state transitions. APIs should only be called in the appropriate states, as calling them in an incorrect state will cause errors. You should check the state before attempting transitions to avoid exceptions.

- When screen capture starts, a privacy protection pop-up is displayed, containing the **Hide private content** option. If this option is selected, private information (such as banner notifications, the control panel, or call screen) will be masked. The specific private information may vary by product. The actual captured result prevails.

- When the displayed content does not change, the system does not output new video frames.

- Recording stops automatically if a call is already in progress when recording starts or if an incoming call occurs during recording. The system reports `OH_SCREEN_CAPTURE_STATE_STOPPED_BY_CALL`.

- Recording stops automatically if the system user changes during recording. The system reports `OH_SCREEN_CAPTURE_STATE_STOPPED_BY_USER_SWITCHES`.

  Privacy protection pop-up:

  ![privacy-pop-up](figures/privacy-pop-up.png)

## Recording to a File

Set the data type to `OH_CAPTURE_FILE`. The system encodes the data, packages it, and writes it to a file. Use this mode to share screen content as a file.

### Working Principles

When recording starts, the main steps are as follows:

1. Call [OH_AVScreenCapture_Create()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create) to create an AVScreenCapture instance.
2. Set the audio and video capture parameters, file parameters (`recorderInfo`), and data type (`dataType = OH_CAPTURE_FILE`). Configure the state and error callbacks.
3. Call [OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init) to initialize the instance.
4. Call [OH_AVScreenCapture_StartScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreenrecording) to start recording. The system encodes and packages the data and writes it to a file.
5. After recording ends, retrieve the file from the path configured in `recorderInfo`.

To stop, call [OH_AVScreenCapture_StopScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreenrecording), then call [OH_AVScreenCapture_Release()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release) to release resources.

### Importing Dependencies

Link the dynamic libraries in the CMake script.

``` C
target_link_libraries(entry PUBLIC libnative_avscreen_capture.so libability_runtime.so libnative_display_manager.so)
```

Add the header files.

<!-- @[screenCapture_import](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/main.h) -->

``` C
#include "hilog/log.h"
#include "napi/native_api.h"
#include <window_manager/oh_display_info.h>
#include <window_manager/oh_display_manager.h>
#include <AbilityKit/ability_runtime/application_context.h>
#include <multimedia/player_framework/native_avscreen_capture.h>
#include <multimedia/player_framework/native_avscreen_capture_base.h>
#include <multimedia/player_framework/native_avscreen_capture_errors.h>
#include <unistd.h>
#include <fcntl.h>
#include <string>
```

### Creating an AVScreenCapture Instance

Call [OH_AVScreenCapture_Create()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create) to create an [OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md) instance.

<!-- @[screenCapture_create_for_file](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
g_avCapture = OH_AVScreenCapture_Create();
```

### Configuring Recording Parameters

After creating the AVScreenCapture instance, configure the recording parameters. To record to a file, set `dataType` to `OH_CAPTURE_FILE` and configure `recorderInfo`. Internal audio capture parameters are required, and microphone capture parameters are optional. If you configure both, their parameters must match. Call [OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init) to apply the configuration to the [OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md) instance.

> **NOTE**
>
> - Choose a capture mode for your use case. For details, see [Recording Modes](avscreencapture-c-recording-mode-and-popup.md#recording-modes).
>
> - On PCs and 2-in-1 devices, the dialog depends on the capture mode. For details, see [Dialog Modes](avscreencapture-c-recording-mode-and-popup.md#dialog-modes).

<!-- @[screenCapture_config](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
void SetConfig02(OH_AVScreenCaptureConfig &config, OH_RecorderInfo &recorderInfo)
{
    // Set the internal audio capture parameters when capturing either microphone or internal audio. If both are configured, their parameters must match.
    OH_AudioCaptureInfo micCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_MIC};

    OH_AudioCaptureInfo innerCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_ALL_PLAYBACK};
    // Configure audio output specifications for screen capture. audioBitrate ensures that the bit rate of the output file matches the expected bit rate and has no strong correlation with audioSampleRate.
    // Use an audio bit rate of 128,000 bit/s for audio quality. For mostly speech with no music or game sounds, you can lower it to 96,000 bit/s or 48,000 bit/s.
    OH_AudioEncInfo audioEncInfo = {
        .audioBitrate = 128000,
        .audioCodecformat = OH_AAC_LC
    };

    // Obtain screen information.
    uint64_t displayId = 0;
    NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

    NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
    ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
    if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
        return;
    }
    int32_t screenWidth = displayInfo->width;
    int32_t screenHeight = displayInfo->height;
    OH_NativeDisplayManager_DestroyDisplay(displayInfo);
    displayInfo = nullptr;
    OH_VideoCaptureInfo videoCapInfo = {
        .videoFrameWidth = screenWidth,
        .videoFrameHeight = screenHeight,
        .videoSource = OH_VIDEO_SOURCE_SURFACE_RGBA
    };

    OH_VideoEncInfo videoEncInfo = {
        .videoCodec = OH_H264,
        .videoBitrate = 2000000,
        .videoFrameRate = 30
    };

    OH_AudioInfo audioInfo = {
        .micCapInfo = micCapInfo,
        .innerCapInfo = innerCapInfo,
        .audioEncInfo = audioEncInfo
    };

    OH_VideoInfo videoInfo = {
        .videoCapInfo = videoCapInfo,
        .videoEncInfo = videoEncInfo
    };

    config = {
        .captureMode = OH_CAPTURE_HOME_SCREEN,
        .dataType = OH_CAPTURE_FILE, // Set the screen recording data type to file.
        .audioInfo = audioInfo,
        .videoInfo = videoInfo,
        .recorderInfo = recorderInfo // Recording file information.
    };
    // Set the state, error, capture display ID, and other callbacks.
    SetCallbackFile(g_avCapture);
}
```

### Starting Screen Capture

Call [OH_AVScreenCapture_StartScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreenrecording) to start recording. The system encodes and packages the data and writes it to the file.

<!-- @[screenCapture_startScreenRecording_for_file](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_StartScreenRecording(g_avCapture);
```

### Processing Captured Data

When `dataType` is `OH_CAPTURE_FILE`, the system encodes and packages the audio and video and writes them to the file. You do not need to handle buffer data manually. Use [OH_AVScreenCapture_SetStateCallback()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setstatecallback) to monitor recording state changes, such as when recording starts, stops, or is interrupted by a call. After recording, retrieve the file from the path in `recorderInfo` to play or share it.

### Stopping Screen Capture

Call [OH_AVScreenCapture_StopScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreenrecording) to stop recording.

<!-- @[screenCapture_stopScreenRecording](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_StopScreenRecording(g_avCapture);
```

### Releasing Resources

After stopping recording, call [OH_AVScreenCapture_Release()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release) to release the OH_AVScreenCapture instance.

<!-- @[screenCapture_releaseScreenRecording_for_file](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_Release(g_avCapture);
```

## Capturing Raw Streams

Set the data type to `OH_ORIGINAL_STREAM` to receive raw audio and video through callbacks. You can use Buffer or Surface mode. This approach is suitable for desktop sharing and live streaming.

### Working Principles

When recording starts, the main steps are as follows:

1. Call [OH_AVScreenCapture_Create()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create) to create an AVScreenCapture instance.
2. Set the audio and video capture parameters and the data type (`dataType = OH_ORIGINAL_STREAM`). Configure the [OH_AVScreenCapture_OnBufferAvailable()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onbufferavailable) data callback, [OH_AVScreenCapture_OnStateChange()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onstatechange) state callback, [OH_AVScreenCapture_OnError()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onerror) error callback, and [OH_AVScreenCapture_OnDisplaySelected()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_ondisplayselected) display ID callback.
3. Call [OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init) to initialize the instance.
4. Start recording. In Buffer mode, call [OH_AVScreenCapture_StartScreenCapture()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreencapture). In Surface mode, pass the OHNativeWindow obtained from the video encoder input surface to [OH_AVScreenCapture_StartScreenCaptureWithSurface()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreencapturewithsurface).
5. Obtain and process the raw audio and video in the `OnBufferAvailable` callback. In Surface mode, video goes directly to the video encoder through the surface. Audio is still delivered through the [OH_AVScreenCapture_OnBufferAvailable()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onbufferavailable) callback.

To stop, call [OH_AVScreenCapture_StopScreenCapture()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreencapture), then call [OH_AVScreenCapture_Release()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release) to release resources.

### Importing Dependencies

Link the dynamic libraries in the CMake script.

```CMake
target_link_libraries(entry PUBLIC libnative_avscreen_capture.so libnative_buffer.so libnative_media_core.so libnative_display_manager.so)
```

Add the header files.

<!-- @[screenCapture_import_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/main.h) -->

``` C
#include "hilog/log.h"
#include "napi/native_api.h"
#include <window_manager/oh_display_info.h>
#include <window_manager/oh_display_manager.h>
#include <multimedia/player_framework/native_avscreen_capture.h>
#include <multimedia/player_framework/native_avscreen_capture_base.h>
#include <multimedia/player_framework/native_avscreen_capture_errors.h>
#include <multimedia/player_framework/native_avbuffer.h>
#include <native_buffer/native_buffer.h>
#include <vector>
```

### Creating an AVScreenCapture Instance

Instantiate the object by creating an [OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md) instance by calling [OH_AVScreenCapture_Create](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create).

<!-- @[screenCapture_create_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
g_avCapture = OH_AVScreenCapture_Create();
```

### Configuring Recording Parameters

After creating the AVScreenCapture instance, configure the recording parameters. To capture raw streams, set `dataType` to `OH_ORIGINAL_STREAM`. Call [OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init) to apply the configuration to the [OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md) instance.

> **NOTE**
>
> - Choose a capture mode for your use case. For details, see [Recording Modes](avscreencapture-c-recording-mode-and-popup.md#recording-modes).
>
> - On PCs and 2-in-1 devices, the dialog depends on the capture mode. For details, see [Dialog Modes](avscreencapture-c-recording-mode-and-popup.md#dialog-modes).

<!-- @[screenCapture_config_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
void SetConfig01(OH_AVScreenCaptureConfig &config)
{
    // Capture microphone audio during screen recording.
    OH_AudioCaptureInfo micCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_MIC};
    // Capture internal audio during screen recording.
    OH_AudioCaptureInfo innerCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_ALL_PLAYBACK};
    // Configure audio output specifications for screen capture. audioBitrate ensures that the bit rate of the output file matches the expected bit rate and has no strong correlation with audioSampleRate.
    // Use an audio bit rate of 128,000 bit/s for audio quality. For mostly speech with no music or game sounds, you can lower it to 96,000 bit/s or 48,000 bit/s.
    OH_AudioEncInfo audioEncInfo = {
        .audioBitrate = 128000,
        .audioCodecformat = OH_AAC_LC
    };
    OH_AudioInfo audioInfo = {
        .micCapInfo = micCapInfo,
        .innerCapInfo = innerCapInfo,
        .audioEncInfo = audioEncInfo
    };
    // You can set the microphone switch separately.
    bool isMic = true;
    OH_AVScreenCapture_SetMicrophoneEnabled(g_avCapture, isMic);
    // Obtain screen information.
    uint64_t displayId = 0;
    NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

    NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
    ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
    if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
        return;
    }
    int32_t screenWidth = displayInfo->width;
    int32_t screenHeight = displayInfo->height;
    OH_NativeDisplayManager_DestroyDisplay(displayInfo);
    displayInfo = nullptr;
    // Input specifications for screen capture.
    OH_VideoCaptureInfo videoCapInfo = {
        .videoFrameWidth = screenWidth,
        .videoFrameHeight = screenHeight,
        .videoSource = OH_VIDEO_SOURCE_SURFACE_RGBA
    };
    // Output specifications for screen capture.
    OH_VideoEncInfo videoEncInfo = {
        .videoCodec = OH_H264,
        .videoBitrate = 2000000,
        .videoFrameRate = 30
    };

    OH_VideoInfo videoInfo = {
        .videoCapInfo = videoCapInfo,
        .videoEncInfo = videoEncInfo
    };
    // Initialize the screen capture parameters and pass an OH_AVScreenCaptureConfig struct.
    config = {
        .captureMode = OH_CAPTURE_HOME_SCREEN, // Set the screen capture mode.
        .dataType = OH_ORIGINAL_STREAM, // Set the screen recording data type to raw streams.
        .audioInfo = audioInfo,
        .videoInfo = videoInfo
    };
    // Call the OH_AVScreenCapture_Init method in the StartScreenCapture_01() function to apply the configuration to OH_AVScreenCapture.
}
```

Callback functions are primarily used to listen for events during screen capture, such as errors, audio/video stream generation, and capture state changes. For details, see the error callback [OH_AVScreenCaptureOnError](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencaptureonerror), state callback [OH_AVScreenCapture_SetStateCallback](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setstatecallback), and data callback [OH_AVScreenCapture_SetDataCallback](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setdatacallback).

<!-- @[screenCapture_config_buffer_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// Set callbacks.
// OnError(), a callback function invoked when an error occurs.
void OnError(OH_AVScreenCapture *capture, int32_t errorCode, void *userData)
{
    (void)capture;
    OH_LOG_ERROR(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnError errorCode is %{public}d", errorCode);
    (void)userData;
}

// OnStateChange(), a callback function invoked when the state changes.
void OnStateChange(struct OH_AVScreenCapture *capture, OH_AVScreenCaptureStateCode stateCode, void *userData)
{
    if (stateCode == OH_SCREEN_CAPTURE_STATE_STARTED) {
        OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnStateChange started");
        // Handle the state change.
        // Optional: Configure the screen capture rotation.
        int32_t ret = OH_AVScreenCapture_SetCanvasRotation(capture, true);
        // Optional: Modify the canvas resolution.
        ret = OH_AVScreenCapture_ResizeCanvas(g_avCapture, CANVAS_RESIZE_WIDTH, CANVAS_RESIZE_HEIGHT);
        // Optional: Set whether to show the cursor.
        ret = OH_AVScreenCapture_ShowCursor(g_avCapture, true);
        // Optional: Set the maximum video frame rate.
        ret = OH_AVScreenCapture_SetMaxVideoFrameRate(g_avCapture, CAPTURE_VIDEO_FRAME_RATE);
    }
    if (stateCode == OH_SCREEN_CAPTURE_STATE_INTERRUPTED_BY_OTHER) {
        // Handle the state change.
    }
    (void)userData;
}

// Obtain and process the OnBufferAvailable() callback function of the original audio and video stream data.
void HandleVideoBuffer(OH_AVBuffer *buffer)
{
    OH_NativeBuffer *nativebuffer = OH_AVBuffer_GetNativeBuffer(buffer);
    if (nativebuffer == nullptr) {
        return;
    }
    int bufferLen = OH_AVBuffer_GetCapacity(buffer);
    OH_AVCodecBufferAttr info;
    int32_t ret = OH_AVBuffer_GetBufferAttr(buffer, &info);
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture size %{public}d", info.size);
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture bufferLen %{public}d", bufferLen);

    OH_NativeBuffer_Config config;
    OH_NativeBuffer_GetConfig(nativebuffer, &config);
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture height %{public}d width %{public}d",
        config.height, config.width);
    uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
    if (buf == nullptr) {
        return;
    }
    size_t written = fwrite(buf, 1, bufferLen, g_vFile);
    if (written != bufferLen) {
        OH_LOG_ERROR(LOG_APP, "fwrite failed");
    }
    OH_NativeBuffer_Unreference(nativebuffer);
    buffer = nullptr;
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable Video");
}

void HandleAudioBuffer(OH_AVBuffer *buffer, FILE *file, const char *logMsg)
{
    int bufferLen = OH_AVBuffer_GetCapacity(buffer);
    uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
    if (buf == nullptr) {
        return;
    }
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable inner audio");
    size_t written = fwrite(buf, 1, bufferLen, g_innerFile);
    if (written != bufferLen) {
        OH_LOG_ERROR(LOG_APP, "fwrite failed");
    }
}

void OnBufferAvailable(OH_AVScreenCapture *capture, OH_AVBuffer *buffer, OH_AVScreenCaptureBufferType bufferType,
                       int64_t timestamp, void *userData)
{
    if (!g_isRunning) {
        return;
    }
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable bufferType is %{public}d",
        bufferType);
    if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_VIDEO) {
        // Process the video buffer.
        HandleVideoBuffer(buffer);
    } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_INNER) {
        // Process the internal audio buffer.
        HandleAudioBuffer(buffer, g_innerFile, "ScreenCapture OnBufferAvailable inner audio");
    } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_MIC) {
        // Process the microphone audio buffer.
        HandleAudioBuffer(buffer, g_micFile, "ScreenCapture OnBufferAvailable mic audio");
    }
    return;
}
// Set the callback function OnDisplaySelected() for obtaining the screen capture display ID.
void OnDisplaySelected(struct OH_AVScreenCapture *capture, uint64_t displayId, void *userData)
{
    (void)capture;
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== OnDisplaySelected displayId is %{public}uld", displayId);
    (void)userData;
}

void SetCallback(struct OH_AVScreenCapture *capture)
{
    OH_AVScreenCapture_SetErrorCallback(capture, OnError, nullptr);
    OH_AVScreenCapture_SetStateCallback(capture, OnStateChange, nullptr);
    OH_AVScreenCapture_SetDataCallback(capture, OnBufferAvailable, nullptr);
    OH_AVScreenCapture_SetDisplayCallback(capture, OnDisplaySelected, nullptr);
}
```

### Starting Screen Capture

Once recording starts, the system begins capturing streams. Use [OH_AVScreenCapture_OnBufferAvailable()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onbufferavailable) to listen for available stream data and [OH_AVScreenCapture_OnStateChange()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onstatechange) to monitor changes in the recording startup state.

Two modes are available for capturing raw streams:

- Buffer mode:

  <!-- @[screenCapture_startScreenCapture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

  ``` C++
  result = OH_AVScreenCapture_StartScreenCapture(g_avCapture);
  ```

- Surface mode:

  In Surface mode, call [OH_AVScreenCapture_StartScreenCaptureWithSurface()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreencapturewithsurface) to start recording. Pass the OHNativeWindow from the encoder's input surface, which you can obtain by calling [OH_VideoEncoder_GetSurface()](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_getsurface).

  <!-- @[screenCapture_surface_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

  ``` C++
  result = OH_AVScreenCapture_StartScreenCaptureWithSurface(g_avCapture, nativeWindow);
  ```

### Processing Captured Data

Depending on the audio and video capture parameters, different data streams are generated, including video streams, internal audio streams, and microphone audio streams. You can process these according to your scenario, such as routing the streams to other modules for desktop sharing or live video streaming.

- Buffer mode:

  <!-- @[screenCapture_config_buffer_OnBufferAvailable](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

  ``` C++
  // Obtain and process the original audio and video stream data in the OnBufferAvailable() callback function.
  void HandleVideoBuffer(OH_AVBuffer *buffer)
  {
      OH_NativeBuffer *nativebuffer = OH_AVBuffer_GetNativeBuffer(buffer);
      if (nativebuffer == nullptr) {
          return;
      }
      int bufferLen = OH_AVBuffer_GetCapacity(buffer);
      OH_AVCodecBufferAttr info;
      int32_t ret = OH_AVBuffer_GetBufferAttr(buffer, &info);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture size %{public}d", info.size);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture bufferLen %{public}d", bufferLen);

      OH_NativeBuffer_Config config;
      OH_NativeBuffer_GetConfig(nativebuffer, &config);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture height %{public}d width %{public}d",
          config.height, config.width);
      uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
      if (buf == nullptr) {
          return;
      }
      size_t written = fwrite(buf, 1, bufferLen, g_vFile);
      if (written != bufferLen) {
          OH_LOG_ERROR(LOG_APP, "fwrite failed");
      }
      OH_NativeBuffer_Unreference(nativebuffer);
      buffer = nullptr;
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable Video");
  }

  void HandleAudioBuffer(OH_AVBuffer *buffer, FILE *file, const char *logMsg)
  {
      int bufferLen = OH_AVBuffer_GetCapacity(buffer);
      uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
      if (buf == nullptr) {
          return;
      }
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable inner audio");
      size_t written = fwrite(buf, 1, bufferLen, g_innerFile);
      if (written != bufferLen) {
          OH_LOG_ERROR(LOG_APP, "fwrite failed");
      }
  }

  void OnBufferAvailable(OH_AVScreenCapture *capture, OH_AVBuffer *buffer, OH_AVScreenCaptureBufferType bufferType,
                         int64_t timestamp, void *userData)
  {
      if (!g_isRunning) {
          return;
      }
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable bufferType is %{public}d",
          bufferType);
      if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_VIDEO) {
          // Process the video buffer.
          HandleVideoBuffer(buffer);
      } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_INNER) {
          // Process the internal audio buffer.
          HandleAudioBuffer(buffer, g_innerFile, "ScreenCapture OnBufferAvailable inner audio");
      } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_MIC) {
          // Process the microphone audio buffer.
          HandleAudioBuffer(buffer, g_micFile, "ScreenCapture OnBufferAvailable mic audio");
      }
      return;
  }
  ```

- Surface mode:

  In Surface mode, the surface sends captured video directly to the video encoder. The app receives encoded stream buffers from the encoder's output callback and writes them to the muxer. The `OnBufferAvailable` callback still provides raw audio buffers.

  The main steps for processing video are as follows:

  Call `OH_VideoEncoder_Configure()` to configure the encoder parameters, such as width, height, frame rate, bit rate, and pixel format.

  <!-- @[screenCapture_surface_SetFormat](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

  ``` C++
  int SetFormat()
  {
      OH_AVFormat *format = OH_AVFormat_Create();
      // Configure the video frame rate.
      double frameRate = 30.0;
      // Configure the flag for the video YUV value range.
      bool rangeFlag = false;
      // Configure the video color primaries.
      int32_t primary = static_cast<int32_t>(OH_ColorPrimary::COLOR_PRIMARY_BT709);
      // Configure the transfer characteristics.
      int32_t transfer = static_cast<int32_t>(OH_TransferCharacteristic::TRANSFER_CHARACTERISTIC_BT709);
      // Configure the maximum matrix coefficient.
      int32_t matrix = static_cast<int32_t>(OH_MatrixCoefficient::MATRIX_COEFFICIENT_IDENTITY);
      // Configure the encoding profile.
      int32_t profile = static_cast<int32_t>(OH_AVCProfile::AVC_PROFILE_BASELINE);
      // Configure the encoding bit rate mode.
      int32_t rateMode = static_cast<int32_t>(OH_VideoEncodeBitrateMode::CBR);
      // Configure the keyframe interval, in milliseconds (ms).
      int32_t iFrameInterval = 23000;
      // Configure the required encoding quality. This setting is supported only by encoders configured in constant quality mode.
      int32_t quality = 0;
      // Configure the bit rate.
      int64_t bitRate = 2000000;
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_WIDTH, DEFAULT_WIDTH);
      g_sampleInfo.videoWidth = DEFAULT_WIDTH;
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_HEIGHT, DEFAULT_HEIGHT);
      g_sampleInfo.videoHeight = DEFAULT_HEIGHT;
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_PIXEL_FORMAT, DEFAULT_PIXELFORMAT);
      OH_AVFormat_SetDoubleValue(format, OH_MD_KEY_FRAME_RATE, frameRate);
      g_sampleInfo.frameRate = frameRate;
      g_sampleInfo.videoCodecMime = g_sampleInfo.codecMime.data();
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_RANGE_FLAG, rangeFlag);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_COLOR_PRIMARIES, primary);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_TRANSFER_CHARACTERISTICS, transfer);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_MATRIX_COEFFICIENTS, matrix);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_I_FRAME_INTERVAL, iFrameInterval);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_PROFILE, profile);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_VIDEO_ENCODE_BITRATE_MODE, rateMode);
      OH_AVFormat_SetLongValue(format, OH_MD_KEY_BITRATE, bitRate);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_QUALITY, quality);
      int result = OH_VideoEncoder_Configure(g_videoEnc, format);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== OH_VideoEncoder_Configure ret=%{public}d", result);
      OH_AVFormat_Destroy(format);
      return result;
  }
  ```

  Obtain the encoder input surface, register callbacks, and create and start the muxer and encoder. Then call `OH_AVScreenCapture_StartScreenCaptureWithSurface` to start recording.

  <!-- @[screenCapture_surface_GetInputSurface](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

  ``` C++
  int GetInputSurface()
  {
      // Obtain the input surface for encoding.
      OH_AVCapability *capability = OH_AVCodec_GetCapability(OH_AVCODEC_MIMETYPE_VIDEO_AVC, true);
      const char *name = OH_AVCapability_GetName(capability);
      g_videoEnc = OH_VideoEncoder_CreateByName(name);
      g_muxer = std::make_unique<Muxer>();
      const std::string filePath = "data/storage/el2/base/files/";
      g_surfaceOutputFd = open((filePath + "surface.mp4").c_str(), O_RDWR | O_CREAT,
          FILE_PERMISSION_FULL_ACCESS);
      g_muxer->Create(g_surfaceOutputFd);
      g_encContext = new CodecUserData;
      g_encContext->sampleInfo = &g_sampleInfo;
      // Call OH_VideoEncoder_SetCallback to configure asynchronous callbacks.
      OH_VideoEncoder_RegisterCallback(g_videoEnc,
                                       {SampleCallback::OnError, SampleCallback::OnStreamChanged,
                                       SampleCallback::OnNeedInputBuffer, SampleCallback::OnNewOutputBuffer},
                                       g_encContext);
      (void)SetFormat();
      // Obtain the input surface from the video encoder.
      OHNativeWindow *nativeWindow;
      int result = OH_VideoEncoder_GetSurface(g_videoEnc, &nativeWindow);
      if (result != AV_ERR_OK) {
          OH_LOG_ERROR(LOG_APP, "==ScreenCaptureSample== ScreenCapture Started OH_VideoEncoder_GetSurface ret=%{public}d",
              result);
          return result;
      }
      result = OH_VideoEncoder_Prepare(g_videoEnc);
      g_muxer->Config(g_sampleInfo);
      g_muxer->Start();
      // Start the encoder.
      result = OH_VideoEncoder_Start(g_videoEnc);
      g_isStarted.store(true);
      g_scSurfaceIsRunning = true;
      g_lastFrameTimestampPts = 0;
      g_lastFrameEncodePts = 0;
      g_inputVideoThread = std::make_unique<std::thread>(ThreadVideoRunMethod);
      // Start recording the screen with the specified surface.
      result = OH_AVScreenCapture_StartScreenCaptureWithSurface(g_avCapture, nativeWindow);
      if (result != AV_SCREEN_CAPTURE_ERR_OK) {
          OH_LOG_ERROR(LOG_APP, "==ScreenCaptureSample== ScreenCapture Started failed %{public}d", result);
          OH_AVScreenCapture_Release(g_avCapture);
          g_avCapture = nullptr;
          return result;
      }
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture Started %{public}d", result);
      return result;
  }
  ```

  Audio is delivered as raw buffers through the `OnBufferAvailable` callback. Process it in the same way as in the Buffer mode example above. See [Screen Capture Sample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample) for the encoded stream handling in the encoder output callback, such as `ThreadVideoRunMethod`, and the complete resource cleanup code.

### Stopping Screen Capture

Call [OH_AVScreenCapture_StopScreenCapture()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreencapture) to stop recording.

<!-- @[screenCapture_stopScreenCapture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_StopScreenCapture(g_avCapture);
```

### Releasing Resources

Call [OH_AVScreenCapture_Release](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release) to release the created OH_AVScreenCapture instance. This must be done after screen capture is stopped.

<!-- @[screenCapture_releaseScreenCapture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_Release(g_avCapture);
if (result != AV_SCREEN_CAPTURE_ERR_BASE) {
    OH_LOG_ERROR(LOG_APP, "StopScreenCapture OH_AVScreenCapture_Release: %{public}d", result);
}
OH_LOG_INFO(LOG_APP, "OH_AVScreenCapture_Release success");
g_avCapture = nullptr;
```

## Additional Resources

- API reference: For details, see [native_avscreen_capture.h](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md).

- Sample project: This sample demonstrates screen capture using the AVScreenCapture component APIs. For details, see [Screen Capture](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample).
