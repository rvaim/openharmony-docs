---
kits: ["Media Kit"]
description: "Introduces AVScreenCapture capabilities, permissions, input sources, output methods, typical use cases, and constraints for C/C++ screen recording."
keywords: [screen recording, screen recording permissions, file output, raw stream output, specific display, specific window, custom screen recording]
doctype: guide
status: active
---

# Screen Capture Development Overview (C/C++)
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=494284c4ab6070cf0cba1992deb609796b93eb27 translatedAt=2026-12-11T06:54:05.035Z nl=1 -->

Screen capture is a Media Kit feature for capturing video from displays and windows and audio from system playback and the microphone. It outputs the captured audio and video as a **file** or **raw streams** for purposes such as sharing recordings, sharing screens in meetings, and teaching online.

The screen capture module works with the window management, graphics, and display management modules to capture audio and video.

## Capabilities

Media Kit provides the C/C++ AVScreenCapture APIs (`OH_AVScreenCapture`). You can write captured audio and video to a file or output raw streams in Buffer or Surface mode. Raw streams can be passed to other modules for encoding, streaming, or desktop sharing. For API details, see [AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture.md).

## Requesting Permissions

Before implementing screen recording, request the permissions required for your use case:

- **Microphone permission**: To capture microphone audio, request `ohos.permission.MICROPHONE`. For details, see [Requesting User Authorization](../../security/AccessToken/request-user-authorization.md).
- **Continuous task**: When recording with the microphone, request a [continuous task](../../task-management/continuous-task.md) to prevent device sleep from interrupting the recording.
- **Recording when the screen is off but not locked**: Since API version 22, PCs and 2-in-1 devices can use `ohos.permission.TIMEOUT_SCREENOFF_DISABLE_LOCK` to continue recording after the display turns off without locking. For details, see [Declaring Permissions](../../security/AccessToken/declare-permissions.md).
- **Custom recording without a privacy alert**: Since API version 22, PCs and 2-in-1 devices with `ohos.permission.CUSTOM_SCREEN_RECORDING` can record without showing the privacy alert. For details, see [Restricted Permissions](../../security/AccessToken/restricted-permissions.md).
- **Reading and writing media files**:
  - To read an image or video, prefer [Selecting Media Assets Using Picker](../medialibrary/photoAccessHelper-photoviewpicker.md).
  - To save an image or video, prefer [Creating a Media Asset Using SaveButton](../medialibrary/photoAccessHelper-savebutton.md#creating-a-media-asset-using-savebutton).
  - If your app only needs to clone, back up, or synchronize images and videos in public directories, request `ohos.permission.READ_IMAGEVIDEO` and `ohos.permission.WRITE_IMAGEVIDEO`. For details, see [Requesting ACL Permissions](../../security/AccessToken/declare-permissions-in-acl.md).

> **NOTE**
>
> When recording starts, the system shows a privacy protection dialog with a screen privacy protection option. When the option is selected, private information such as banner notifications, Control Center, and call screens is hidden. What is hidden may vary by product. Check the actual recording.

## Input Sources

Screen recording supports both [video input](#video-input) and [audio input](#audio-input).

### Video Input

Use `OH_CaptureMode` to select the video capture target:

| Recording Mode | Description | Supported Devices |
| --- | --- | --- |
| OH_CAPTURE_HOME_SCREEN | Records the main display. The system ignores displayId and uses the main display ID. | All devices |
| OH_CAPTURE_SPECIFIED_SCREEN | Records the display specified by displayId. | All devices |
| OH_CAPTURE_SPECIFIED_WINDOW | Records one or more windows specified by their window IDs (missionIDs). | All devices |
| OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN | Records a virtual extended display. Supported since API version 26.0.1. | Devices that support extended displays |

The main video input parameters (`OH_VideoCaptureInfo`) are as follows:
- videoFrameWidth / videoFrameHeight: Recording width and height. Set them based on the display resolution. Use a width that is a multiple of 64 and [set the correct video width and height](../avcodec/obtain-supported-codecs.md#setting-the-correct-video-width-and-height).
- videoSource: Video source type, such as `OH_VIDEO_SOURCE_SURFACE_RGBA`.
- displayId: Display ID. Use `OH_NativeDisplayManager_GetDefaultDisplayId` to obtain it.
- missionIDs: List of window IDs. Use `getWindowProperties` to obtain the IDs.

### Audio Input

Screen recording can capture two audio sources at the same time:

- **Internal audio (ALL_PLAYBACK)**: Audio played on the device, such as system and app sounds. **Internal audio capture parameters are required**.
- **Microphone (MIC)**: External audio. You can turn the microphone on or off during recording. When enabled, it can work alongside internal audio capture.

> **NOTE**
>
> - When recording to a file, only internal audio capture is enabled by default.
>
> - If both sources are configured, their audioSampleRate and audioChannels values must match.
>
> - Both sources share the same audio output parameters: sample rate, channel count, and bit rate.

The main audio input parameters (`OH_AudioCaptureInfo`) are as follows:
- audioSampleRate: Audio sample rate, for example, 48,000 Hz.
- audioChannels: Number of audio channels, for example, 2.
- audioSource: Audio source, either `OH_MIC` (microphone) or `OH_ALL_PLAYBACK` (internal audio).

Audio output parameters (`OH_AudioEncInfo`):
- audioBitrate: Audio bit rate. Use 128,000 bit/s. For recordings that mainly contain speech without music or game sounds, you can use 96,000 bit/s or 48,000 bit/s.
- audioCodecformat: Audio encoding format, such as `OH_AAC_LC`.

## Output Methods

Screen recording supports [file output](#file-output) and [raw stream output](#raw-stream-output).

### File Output

The system encodes and packages audio and video data and writes it to a file that can be played or shared directly.

Set `OH_AVScreenCaptureConfig.dataType` to `OH_CAPTURE_FILE` and configure `recorderInfo`. Call `OH_AVScreenCapture_StartScreenRecording()` to start recording and `OH_AVScreenCapture_StopScreenRecording()` to stop.

You can configure the following video encoding output parameters (`OH_VideoEncInfo`):
- videoCodec: Video encoding format, such as `OH_H264`.
- videoBitrate: Video bit rate, in the range [1, 30000000] bit/s. Recording fails to start if the value is outside this range.
- videoFrameRate: Video frame rate, for example, 30 fps.

### Raw Stream Output

The APIs output raw audio and video through callbacks so that other modules can handle tasks such as custom encoding, live streaming, or desktop sharing. Two modes are available:

- **Buffer mode**: Register the `OnBufferAvailable` callback through `OH_AVScreenCapture_SetDataCallback`. In the callback, use `AcquireVideoBuffer` or `AcquireAudioBuffer` to obtain raw stream buffers. Set the data type to `OH_ORIGINAL_STREAM` and call `OH_AVScreenCapture_StartScreenCapture()` to start recording.
- **Surface mode**: Call `OH_AVScreenCapture_StartScreenCaptureWithSurface` to send video directly to the encoder input surface obtained from `OH_VideoEncoder_GetSurface`. The app receives the encoded stream in the encoder output callback. Audio is still delivered through `OnBufferAvailable`.

> **NOTE**
>
> The system does not output a new video frame when the displayed content has not changed.

The following table compares the two approaches:

| Approach | Advantages | Disadvantages | Use Cases |
|:--|:--|:--|:--|
| **Recording to a file (OH_CAPTURE_FILE)** | 1. Simple to implement.<br>2. Supports switching audio sources during recording.<br>3. Relatively low CPU usage. | 1. Uses the system muxer and supports only MP4 output.<br>2. Does not expose the raw stream for further processing. | Use cases that require real-time performance, high video quality, and dynamic audio switching, such as high-frame-rate game recording and meeting recording. |
| **Capturing raw streams (OH_ORIGINAL_STREAM)** | 1. High performance and very low latency.<br>2. Direct control over the data, including custom encoding, source composition, and frame-by-frame processing.<br>3. Very low memory usage. | 1. More complex to implement and requires audio and video encoding expertise.<br>2. You must manage threads and memory safely. | Specialized use cases that require very low latency, multiple sources, or frame-by-frame processing, such as live game streaming, remote desktop control, and custom output formats. |

## When to Use

Typical screen recording use cases include:

- **Sharing a screen recording**: Capture the device screen to a file for users to save, replay, or share. Examples include screen recording apps and recorded demonstrations.
- **Meeting screen sharing or casting**: Stream screen or window content in real time for online meeting sharing or casting. You can also record the meeting at the same time.
- **Short-range casting or screen mirroring**: Capture the raw screen stream, preferably in Surface mode. Encode it with low latency and send it to a nearby display for wired casting, wireless casting, or screen mirroring. Typically, the devices are within 10 meters of each other. For encoding parameters, see the short-range casting recommendations in [Basic Configuration for Video Encoding in Various Scenarios](../avcodec/video-encoding-configuration-typical-scenarios.md). For mirrored and virtual displays, see [Display Management Development Terminology](../../displaymanager/display-terminology.md).

You can also configure the following features for your use case:
- **Recording a specific display or window**: Use the screen capture picker to specify what to record. For details, see [AVScreenCapture Recording and Dialog Modes (C/C++)](avscreencapture-c-recording-mode-and-popup.md).
- **Recording a rectangular area** (since API version 20): Call `OH_AVScreenCapture_SetCaptureArea` to select a rectangle.
- **Recording a virtual extended display** (since API version 26.0.1): Create a virtual extended display and record its content.

## Constraints

- **State checks**: Calling AVScreenCapture methods in the wrong state fails. Check the state before attempting a transition.
- **Instance limits**:
  - Up to four client apps can use screen capture at a time. For example, system screen recording, high-frame-rate game capture, meeting screen sharing, and remote desktop control can coexist.
  - Each app can create up to two instances for each mode: file output or raw stream output.
- **Privacy protection**: A privacy protection dialog appears when file recording or raw stream capture starts. Secure layers cannot be recorded, and the capture area cannot span displays.
- **Unchanged display content**: The system does not output a new video frame when the displayed content has not changed.
- **Virtual extended display limits**: Devices with a built-in display can have one extended display at a time. Devices without a built-in display can have up to two.

## Related Resources

- [About Media Kit](media-kit-intro.md): Overview of Media Kit capabilities.
- [Basic AVScreenCapture Recording Workflow (C/C++)](avscreencapture-c-basic-process.md): Development workflows for file recording and raw stream capture.
- [Using AVScreenCapture in Custom Scenarios (C/C++)](avscreencapture-c-custom-scenarios.md): Scenario-specific configuration, including recording during cellular calls, B-frame encoding, and privacy settings.
- [AVScreenCapture Recording and Dialog Modes (C/C++)](avscreencapture-c-recording-mode-and-popup.md): Recording modes and screen capture picker configuration.
- [AVScreenCapture FAQs (C/C++)](avscreencapture-faqs.md): Answers to frequently asked questions about startup errors, low frame rates, and privacy windows.
