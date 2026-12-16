# OH_Audio_NoiseReductionModeChangeInfo

<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zyy0412-->
<!--Designer: @weixin_41398971-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=349e692a7960f5fd0dc486c2565b26bc6ba234fa translatedAt=2026-12-11T10:00:48.039Z pushedAt=2026-12-14T06:36:52.227Z nl=1 -->

```c
typedef struct OH_Audio_NoiseReductionModeChangeInfo {...} OH_Audio_NoiseReductionModeChangeInfo
```

## Overview

Describes the noise reduction mode change information of a recording stream. It is used as a parameter of [OH_AudioCapturer_OnNoiseReductionModeChangeCallback](capi-native-audiocapturer-h.md#oh_audiocapturer_onnoisereductionmodechangecallback) and carries the new noise reduction mode and the reason for the change.

This struct is constructed by the system and passed to the application as a callback parameter. The system sets the **structSize** field to **sizeof(OH_Audio_NoiseReductionModeChangeInfo)**. The application can use this field to determine the version of the struct returned by the system.

**Since:** 26.1.0

**Related module**: [OHAudio](capi-ohaudio.md)

**Header file:** [native_audiocapturer.h](capi-native-audiocapturer-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| uint32_t structSize | Size of the struct, in bytes. The system sets this field to **sizeof(OH_Audio_NoiseReductionModeChangeInfo)**. The application can use this field to determine the version of the struct returned by the system. |
| [OH_AudioNoiseReductionMode](capi-native-audio-common-h.md#oh_audionoisereductionmode) noiseReductionMode | Current noise reduction mode. The default value is **AUDIO_NOISE_REDUCTION_MODE_FIDELITY**. |
| [OH_Audio_NoiseReductionModeChangeReason](capi-native-audio-common-h.md#oh_audio_noisereductionmodechangereason) reason | Reason for the noise reduction mode change. |
