# native_avcodec_audiobase.h
<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @mr-chencxy-->
<!--Designer: @dpy2650-->
<!--Tester: @baotianhao-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=144a6e538b4f8a7ec112a1cdfc20b9561ba1bced translatedAt=2026-12-14T11:44:02.969Z pushedAt=2026-12-16T07:53:35.312Z nl=1 -->

## Overview

Declares the Native APIs for basic audio codec functions, audio-specific configurations, and parameters.

**File to include:** <multimedia/player_framework/native_avcodec_audiobase.h>

**Library:** libnative_media_codecbase.so

**System capability:** SystemCapability.Multimedia.Media.CodecBase

**Since:** 26.1.0

**Related module:** [CodecBase](capi-codecbase.md)

## Summary

### Enums

| Name | typedef Keyword | Description |
| -- | -- | -- |
| [OH_AVCodec_DSDCodecType](#oh_avcodec_dsdcodectype) | OH_AVCodec_DSDCodecType | Enumerates the Direct Stream Digital (DSD) codec types. |

### Variables

| Name | Description |
| -- | -- |
| const char *OH_MD_KEY_AUDIO_DSD_CODEC_TYPE | Key for the DSD decoding type. The value type is int32_t. For details about the values, see [OH_AVCodec_DSDCodecType](capi-native-avcodec-audiobase-h.md#oh_avcodec_dsdcodectype). This key is an optional parameter used only to mark the DSD decoding type. The default value is **OH_AVCODEC_DSD_CODEC_LSBF_PLANAR**(0).<br>**Since:** 26.1.0 |

## Enum Description

### OH_AVCodec_DSDCodecType

```c
enum OH_AVCodec_DSDCodecType
```

**Description**

Enumerates the Direct Stream Digital (DSD) codec types.

**Since:** 26.1.0

| Enum Item | Description |
| -- | -- |
| OH_AVCODEC_DSD_CODEC_LSBF_PLANAR = 0 | Applies to the dsf container format with LSB first and planar layout.<br>**Since:** 26.1.0 |
| OH_AVCODEC_DSD_CODEC_MSBF_PLANAR = 1 | Applies to the dsf container format with MSB first and planar layout.<br>**Since:** 26.1.0 |
| OH_AVCODEC_DSD_CODEC_MSBF = 2 | Applies to the dff container format with MSB first and interleaved layout.<br>**Since:** 26.1.0 |


