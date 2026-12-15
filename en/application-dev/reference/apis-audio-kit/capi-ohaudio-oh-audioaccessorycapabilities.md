# OH_AudioAccessoryCapabilities
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @songshenke-->
<!--Designer: @zhanganxiang1-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=3d16b4837b3205a24e38d010c49cee7bec8a8275 translatedAt=2026-12-11T10:02:12.877Z pushedAt=2026-12-11T10:49:08.219Z nl=1 -->

```c
typedef struct {...} OH_AudioAccessoryCapabilities
```

## Overview

Defines the capabilities of an audio accessory.

The caller must set structSize to sizeof(OH_AudioAccessoryCapabilities).

**Since:** 26.0.0

**Related module:** [OHAudio](capi-ohaudio.md)

**File to include:** [native_audio_accessory_common.h](capi-native-audio-accessory-common-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| uint32_t structSize | Size of the struct, in bytes.<br>The caller must initialize this field. |
| const [OH_AudioStreamInfo](capi-ohaudio-oh-audiostreaminfo.md) *streamProperties | Array of supported audio stream configurations.<br>Each entry represents a valid combination of sampling rate, sampling format, channel layout, and encoding format.<br>The system performs a deep copy of this array. |
| uint32_t streamPropertyCount | Number of supported audio stream configurations. |
