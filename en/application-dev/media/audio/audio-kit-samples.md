---
kits: ["Audio Kit"]
description: "Lists Audio Kit sample project names, development languages, and capabilities by scenario, covering ArkTS and C/C++, so you can find and open the appropriate sample project."
keywords: [Audio Kit, sample project, audio sample, device routing sample, volume management sample, sample code, AudioSample, MIDI, spatial audio]
doctype: guide
status: active
---
# Audio Kit Samples
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @ningningW-->
<!-- md-trans-meta sourceCommit=145c11709ddd045e479f0a314ecb8cebc8bece85 translatedAt=2026-12-29T01:56:40.595Z nl=1 -->

| Scenario | Sample | Language | Description |
| -------- | ------ | -------- | ----------- |
| Standard audio playback | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Uses **AudioRenderer** to play PCM audio, including configuring parameters, creating the renderer, writing data, listening for state changes, and releasing resources. |
| Standard audio playback | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Uses **OHAudio**'s **OH_AudioRenderer** to play PCM audio, including creating the stream builder, writing data in a callback, managing playback state, and releasing resources. |
| Low-latency audio playback | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Demonstrates how to check whether the current device supports low-latency playback, set **AUDIOSTREAM_LATENCY_MODE_FAST**, and monitor and query the active mode. |
| Ultra-low-latency audio playback | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Demonstrates how to request the ACL permission for ultra-low-latency playback, check device support, set **AUDIOSTREAM_LATENCY_MODE_ULTRA_FAST**, and query the active mode. |
| Synchronized audio and vibration playback | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Uses **AudioHaptic** to register audio and vibration resources, configure the latency mode and stream type, and create a player that starts and stops audio and vibration together. |
| Audio workgroup | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | Demonstrates how to create an audio workgroup, add key threads to it, periodically report its activity to the system, and finally remove the threads and release the workgroup. |
| Low-power audio playback | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Uses **AudioRenderer** with **STREAM_USAGE_MUSIC** to play music. The system enables the low-power renderer by default. |
| Querying spatial audio capabilities and monitoring status changes | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | Demonstrates how to obtain an **AudioSpatializationManager** instance, check whether the device supports spatial audio rendering and whether it is enabled, and subscribe to and unsubscribe from changes in the spatial audio setting. |
| Audio device routing and volume management | [AudioRoutingAndVolumeSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample) | ArkTS | Demonstrates how to manage audio input and output devices, switch audio routes, and adjust the volume. |
| Switching audio devices on PCs and 2-in-1 devices | [AudioEnhanceDeviceSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioEnhanceDeviceSampleJS) | ArkTS | Demonstrates how to switch audio input and output devices on PCs and 2-in-1 devices. |
| Audio session | [AudioSessionSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSessionSampleJS) | ArkTS | Uses **AudioSessionManager** to manage audio sessions and retain audio focus. |
| MIDI device communication | [Midi](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/Midi) | C/C++ | Demonstrates how to create a MIDI client, enumerate and open USB or Bluetooth MIDI devices, manage input/output ports, and send and receive MIDI messages in UMP format. Demonstrates how to send and receive notes using a virtual piano keyboard. |
| Switching audio devices on PCs and 2-in-1 devices | [AudioEnhanceDeviceSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioEnhanceDeviceSampleC) | C/C++ | Demonstrates how to switch audio input and output devices on PCs and 2-in-1 devices. |
| Audio creation | [AudioSuiteSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSuiteSample) | C/C++ | Demonstrates audio editing, audio source separation, mixing, and real-time preview using **AudioSuite**. |
| Audio session | [AudioSessionSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSessionSampleC) | C/C++ | Uses **OHAudio** to manage audio sessions and retain audio focus. |
| Microphone recording | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | Uses **AudioCapturer** to capture PCM data and then plays back the recording. |
| Microphone recording | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | Uses **OHAudio** to configure capture parameters, obtain PCM data through callbacks, and release the capturer after recording finishes. |
| Recording status and microphone mute status | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | Demonstrates how to query and monitor the recording stream status and microphone mute status. |
| Low-latency recording | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | Demonstrates how to check whether the device supports low-latency recording, enable low-latency mode, and monitor changes in the recording path status. |
| System audio recording | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | Uses **AudioCapturer** to configure internal recording and obtain system playback PCM data through callbacks after confirming user authorization and the startup result. |
| System audio recording | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | Uses **OHAudio** to configure internal recording, confirm the startup result through an asynchronous callback, and receive system playback PCM data. |
| Continuous tasks for background recording | [AudioVoIPCallSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioVoIPCallSampleC) | ArkTS | Demonstrates how to request and cancel continuous tasks of the audio recording type so that recording started in the foreground can continue in the background. |
| Audio recording and playback | [OHAudio](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/OHAudio) | C/C++ | Uses **OHAudio** to implement audio recording and playback. |

## Related Resources

- [About This Kit](audio-kit-intro.md)
- [Audio Playback Development](audio-playback-overview.md)
- [Audio Recording Development](audio-recording-overview.md)
- [Glossary](audio-glossary.md)
