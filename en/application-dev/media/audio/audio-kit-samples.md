---
kits: ["Audio Kit"]
description: "Lists Audio Kit sample project names, development languages, and capabilities by scenario, covering ArkTS and C/C++, so you can find and open the appropriate sample project."
keywords: [Audio Kit, sample project, audio sample, device routing sample, volume management sample, sample code, AudioSample, MIDI, spatial audio]
doctype: guide
status: active
---
# Samples for Audio Kit Guides
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=2a78e4e290f146b098b5d8a778c00eb801443c3d translatedAt=2026-12-11T06:54:04.711Z nl=1 -->

| Scenario | Sample Name | Language | Description |
| -------- | -------- | -------- | -------- |
| Standard Audio Playback | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Uses AudioRenderer to play PCM audio, including configuring parameters, creating the renderer, writing data, listening for state changes, and releasing resources. |
| Standard Audio Playback | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Uses OHAudio's OH_AudioRenderer to play PCM audio, including creating the stream builder, writing data in a callback, managing playback state, and releasing resources. |
| Low-Latency Audio Playback | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Checks whether the current device supports low-latency playback, sets AUDIOSTREAM_LATENCY_MODE_FAST, and monitors and queries the active mode. |
| Ultra-Low-Latency Audio Playback | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Requests the ACL permission for ultra-low-latency playback, checks device support, sets AUDIOSTREAM_LATENCY_MODE_ULTRA_FAST, and queries the active mode. |
| Synchronized Audio and Vibration Playback | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Uses AudioHaptic to register audio and vibration resources, configure the latency mode and stream type, and create a player that starts and stops audio and vibration together. |
| Audio Workgroup | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Creates an audio workgroup, adds key threads to it, periodically reports its activity to the system, and removes the threads and releases the workgroup when finished. |
| Low-Power Audio Playback | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Uses AudioRenderer with STREAM_USAGE_MUSIC to play music. The system enables the low-power renderer by default, allowing you to try low-power audio playback with this sample. |
| Spatial Audio Capability Query and Status Subscription | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Demonstrates how to obtain an AudioSpatializationManager instance, query device support for spatial audio rendering and the switch status, and subscribe to and unsubscribe from switch status changes. |
| Audio Device Routing and Volume Management | [AudioRoutingAndVolumeSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample) | ArkTS | A comprehensive example of audio input/output device management, routing switching, and volume management. |
| Input/Output Device Switching on PCs and 2-in-1 Devices | [AudioEnhanceDeviceSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioEnhanceDeviceSampleJS) | ArkTS | Switches audio input or output devices on PCs and 2-in-1 devices. |
| Audio Session | [AudioSessionSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSessionSampleJS) | ArkTS | Demonstrates audio session management and audio focus holding using AudioSessionManager. |
| MIDI Device Communication | [Midi](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/Midi) | C/C++ | Demonstrates how to create a MIDI client, enumerate and open USB or Bluetooth MIDI devices, manage input/output ports, and send and receive MIDI messages in UMP format. A virtual piano keyboard lets you try sending and receiving notes. |
| Input/Output Device Switching on PCs and 2-in-1 Devices | [AudioEnhanceDeviceSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioEnhanceDeviceSampleC) | C/C++ | Switches audio input or output devices on PCs and 2-in-1 devices. |
| Audio Creation | [AudioSuiteSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSuiteSample) | C/C++ | Demonstrates audio editing, audio source separation, mixing, and real-time preview using AudioSuite. |
| Audio Session | [AudioSessionSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSessionSampleC) | C/C++ | Demonstrates audio session management and audio focus holding using OHAudio. |
| Microphone Recording | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | Uses AudioCapturer to capture PCM data and plays the recorded audio after recording finishes. |
| Microphone Recording | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | Uses OHAudio to configure capture parameters, obtain PCM data through callbacks, and release the capturer after recording finishes. |
| Recording Status and Microphone Mute Status | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | Queries and monitors recording stream status and microphone mute status. |
| Low-Latency Recording | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | Queries device support for low-latency recording, configures low-latency mode, and monitors recording path status changes. |
| System Audio Recording | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | Uses AudioCapturer to configure internal recording and obtain system playback PCM data through callbacks after confirming user authorization and the startup result. |
| System Audio Recording | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | Uses OHAudio to configure internal recording, confirm the startup result through an asynchronous callback, and receive system playback PCM data. |
| Continuous Tasks for Background Recording | [AudioVoIPCallSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioVoIPCallSampleC) | ArkTS | Requests and cancels audio recording continuous tasks so that recording started in the foreground can continue in the background. |
| Audio Recording and Playback | [OHAudio](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/OHAudio) | C/C++ | Uses OHAudio to implement audio recording and playback. |

## Related Resources

- [About This Kit](audio-kit-intro.md)
- [Audio Playback Development](audio-playback-overview.md)
- [Audio Recording Development](audio-recording-overview.md)
- [Glossary](audio-glossary.md)
