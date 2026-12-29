---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Lists the sample projects accompanying AVCodec Kit guides, covering video and audio encoding and decoding, media muxing and demuxing, smart high-speed decoding, temporal scalability encoding, and ROI video encoding."
keywords: [AVCodec Kit, sample code, video encoding and decoding, audio encoding and decoding, muxing, demuxing, intelligent smooth high-speed playback decoding, temporal scalability encoding, ROI encoding]
doctype: guide
status: active
---

# AVCodec Kit Samples

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @rchdlee-->
<!--Designer: @dpy2650-->
<!--Tester: @cyakee; @baotianhao-->
<!--Adviser: @ningningW-->
<!-- md-trans-meta sourceCommit=145c11709ddd045e479f0a314ecb8cebc8bece85 translatedAt=2026-12-29T01:56:40.595Z nl=1 -->

| Scenario | Sample | Language | Description |
| -------- | ------ | -------- | ----------- |
| Video encoding and decoding | [AVCodecSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/AVCodec) | C/C++ | Uses AVCodec Kit (C/C++) for video encoding and decoding, with hardware, software, and automatic decoder selection (including software fallback), **Surface** and **Buffer** modes, and OpenGL and Vulkan rendering. Supports camera input through the encoder **Surface** and H.264/H.265 output in both synchronous and asynchronous modes. |
| Audio encoding and decoding | [AVCodecSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/AVCodec) | C/C++ | Uses AVCodec Kit (C/C++) for audio encoding and decoding. During playback, decodes AAC, MP3, FLAC, and other bitstreams into PCM for playback through **AudioRenderer** callbacks. During recording, captures PCM through **AudioCapturer** and encodes it into AAC using the configured sampling rate, channel count, and bitrate. Covers synchronous and asynchronous modes. |
| Media data muxing and demuxing | [AVCodecSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/AVCodec) | C/C++ | Demonstrates how to demux media files such as mp4, mkv, and mpeg-ts during playback to obtain track information and audio/video samples and how to mux encoded audio and video into mp4 and flv files during recording. |
| Smooth decoding for high-speed playback | [AVCodecSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/AVCodec) | C/C++ | Uses the adaptive (**ADAPTIVE**) frame retention policy for X2/X3 playback, switches to full (**FULL**) retention at X1, and switches to uniform (**UNIFORM**) retention on thermal warnings. Demonstrates how these policies reduce the decoding workload and optimize power consumption during high-speed playback. |
| Temporal scalability in video encoding | [AVCodecSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/AVCodec) | C/C++ | Demonstrates how to handle output callbacks for temporal scalability encoding. Uses **OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_LAYER_ID** to obtain the temporal layer ID. Demonstrates how to drop bitstream layers one at a time to scale the frame rate and dynamically adjust the bitrate under poor network conditions. |
| ROI video encoding | [ROISample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/ROISample) | C/C++ | Demonstrates ROI encoding for live streaming, from camera capture and OpenGL rendering to ROI extraction, configuration, encoding, and muxing into an MP4 file. Covers **NativeBuffer** metadata configuration, encoder input parameter callbacks, and **Buffer** frame data, as well as common live streaming features such as background music and front/rear camera switching. |
