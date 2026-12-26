# native_audio_accessory_output_stream_manager.h
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zyy0412-->
<!--Designer: @weixin_41398971-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

## 概述

声明音频配件输出流管理器相关接口。

输出流表示一个虚拟音频渲染sink。当应用播放路由到已连接虚拟输出配件的音频时，框架会打开输出流。配件通过Read接口读取播放音频数据，并通过本文件声明的回调管理流的生命周期。能力集包括：生命周期控制（start/stop/flush）、数据读取（Read）、时延与帧位置查询。

**引用文件：** <ohaudio/native_audio_accessory_output_stream_manager.h>

**库：** libohaudio.so

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**相关模块：** [OHAudio](capi-ohaudio.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Audio_AccessoryOutputAuthorizationState](#oh_audio_accessoryoutputauthorizationstate) | OH_Audio_AccessoryOutputAuthorizationState | 枚举虚拟扬声器（输出配件）上线的用户授权状态。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef bool (\*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)](#oh_audioaccessory_openoutputstreamcallback) | OH_AudioAccessory_OpenOutputStreamCallback | 音频配件打开输出流的回调函数。 |
| [typedef void (\*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)](#oh_audioaccessory_onoutputauthorizationcallback) | OH_AudioAccessory_OnOutputAuthorizationCallback | 接收虚拟扬声器（输出配件）用户授权结果的回调函数。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)](#oh_audio_accessoryoutputstream_startcallback) | OH_Audio_AccessoryOutputStream_StartCallback | 输出流启动事件回调函数。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)](#oh_audio_accessoryoutputstream_stopcallback) | OH_Audio_AccessoryOutputStream_StopCallback | 输出流停止事件回调函数。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)](#oh_audio_accessoryoutputstream_releasecallback) | OH_Audio_AccessoryOutputStream_ReleaseCallback | 输出流释放事件回调函数。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)](#oh_audio_accessoryoutputstream_getlatencycallback) | OH_Audio_AccessoryOutputStream_GetLatencyCallback | 查询输出流当前时延的回调函数。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)](#oh_audio_accessoryoutputstream_getframepositioncallback) | OH_Audio_AccessoryOutputStream_GetFramePositionCallback | 查询输出流当前帧位置的回调函数。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)](#oh_audio_accessoryoutputstream_flushcallback) | OH_Audio_AccessoryOutputStream_FlushCallback | 刷新输出流的回调函数。丢弃已缓冲的播放数据。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)](#oh_audio_accessoryoutputstreammanager_registerstartcallback) | - | 注册输出流启动事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)](#oh_audio_accessoryoutputstreammanager_registerstopcallback) | - | 注册输出流停止事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)](#oh_audio_accessoryoutputstreammanager_registerreleasecallback) | - | 注册输出流释放事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)](#oh_audio_accessoryoutputstreammanager_registerlatencycallback) | - | 注册输出流时延查询回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)](#oh_audio_accessoryoutputstreammanager_registerframepositioncallback) | - | 注册输出流帧位置查询回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)](#oh_audio_accessoryoutputstreammanager_registerflushcallback) | - | 注册输出流刷新事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)](#oh_audio_accessoryoutputstreammanager_read) | - | 从音频配件输出流读取播放音频数据。 |

## 枚举类型说明

### OH_Audio_AccessoryOutputAuthorizationState

```c
enum OH_Audio_AccessoryOutputAuthorizationState
```

**描述**

枚举虚拟扬声器（输出配件）上线的用户授权状态。

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED = 0 | 用户已授权虚拟扬声器。调用方可调用[OH_AudioAccessoryManager_Connected](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_connected)使配件上线。 |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_DENIED = 1 | 用户拒绝授权。配件不得上线。调用方可再次请求授权。 |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_FAILED = 2 | 因系统内部错误（如音频服务错误）导致授权失败。调用方可重试。 |

## 函数说明

### OH_AudioAccessory_OpenOutputStreamCallback()

```c
typedef bool (*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)
```

**描述**

音频配件打开输出流的回调函数。

触发时机：当应用播放路由到该虚拟输出配件的音频时，音频框架调用此回调。框架传递正在打开的音频流信息，以便配件准备相应的渲染数据通路。

使用要求：在此回调中，需注册输出流的启动、停止、释放、时延查询、帧位置查询和刷新回调。只能在此回调执行期间注册这些输出流回调。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 打开流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 新创建的输出流引用。使用此句柄通过Register...Callback注册回调。 |
| [OH_AudioStreamInfo](capi-ohaudio-oh-audiostreaminfo.md) *streamInfo | 正在打开的流的音频流信息指针。此参数描述请求的流格式，<br>配件可使用此信息配置其渲染数据通路。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true，表示接受该流；返回false，表示不接受该流。 |

**参考：**

[OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_registerstartcallback)

### OH_AudioAccessory_OnOutputAuthorizationCallback()

```c
typedef void (*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)
```

**描述**

接收虚拟扬声器（输出配件）用户授权结果的回调函数。

触发时机：调用方调用[OH_AudioAccessoryManager_RequestOutputAuthorization](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization)后，系统异步处理用户授权。当用户授权或拒绝，或发生系统错误时，框架通过此回调返回最终状态。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 正在授权的音频配件。 |
| void *userData | 请求授权时通过[OH_AudioAccessoryManager_RequestOutputAuthorization](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization)传入的用户数据指针。 |
| [OH_Audio_AccessoryOutputAuthorizationState](#oh_audio_accessoryoutputauthorizationstate) state | 最终授权状态。仅当状态为OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED时，<br>调用方才被允许调用[OH_AudioAccessoryManager_Connected](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_connected)。 |

### OH_Audio_AccessoryOutputStream_StartCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述**

输出流启动事件回调函数。

触发时机：流成功启动并准备好读取播放音频数据后触发。此回调返回后，可以调用[OH_Audio_AccessoryOutputStreamManager_Read](#oh_audio_accessoryoutputstreammanager_read)读取播放音频数据。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 已启动的输出流引用。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true，表示启动事件处理成功；返回false，表示启动事件处理失败。 |

### OH_Audio_AccessoryOutputStream_StopCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述**

输出流停止事件回调函数。

触发时机：流停止后触发。此回调返回后，必须停止调用[OH_Audio_AccessoryOutputStreamManager_Read](#oh_audio_accessoryoutputstreammanager_read)。流句柄仍然有效，可以再次启动。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 已停止的输出流引用。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true，表示停止事件处理成功；返回false，表示停止事件处理失败。 |

### OH_Audio_AccessoryOutputStream_ReleaseCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述**

输出流释放事件回调函数。

触发时机：流正在被释放时触发。这是流的最后一个回调。此回调返回后，流句柄不再有效，不得继续使用。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 已释放的输出流引用。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true，表示释放事件处理成功；返回false，表示释放事件处理失败。 |

### OH_Audio_AccessoryOutputStream_GetLatencyCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)
```

**描述**

查询输出流当前时延的回调函数。

触发时机：当框架需要获取配件流上报的当前时延值时触发。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流引用。 |
| uint32_t *latency | 输出参数，返回时延值，单位为毫秒。仅在回调返回true时有效，返回false时该值无意义。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true，表示获取时延成功；返回false，表示获取时延失败。 |

### OH_Audio_AccessoryOutputStream_GetFramePositionCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)
```

**描述**

查询输出流当前帧位置的回调函数。

触发时机：当框架需要获取配件流上报的当前呈现位置时触发。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流引用。 |
| uint64_t *frames | 输出参数，返回自该输出流最近一次成功启动以来累计呈现（播完）的音频帧数。仅在回调返回true时有效，返回false时该值无意义。 |
| int64_t *timestamp | 输出参数，返回与**frames**对应的时间戳。<br>时间戳必须使用CLOCK_MONOTONIC时间基准，以纳秒为单位，<br>表示**frames**所标识帧被呈现时的单调时钟时间。仅在回调返回true时有效，返回false时该值无意义。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true，表示获取位置成功；返回false，表示获取位置失败。 |

### OH_Audio_AccessoryOutputStream_FlushCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述**

刷新输出流的回调函数。丢弃已缓冲的播放数据。

触发时机：当框架需要清空该输出流已缓冲的待读取播放数据时触发。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) *accessory | 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流引用。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true，表示处理成功；返回false，表示处理失败。 |

### OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)
```

**描述**

注册输出流启动事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。

> **说明：**
>
> - 此函数必须在OH_AudioAccessory_OpenOutputStreamCallback执行期间调用。
> - 在其他任何时间调用此函数将返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流句柄指针。 |
| OH_Audio_AccessoryOutputStream_StartCallback callback | 回调函数指针，不可为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：在OH_AudioAccessory_OpenOutputStreamCallback外部调用或流已释放。 |

### OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)
```

**描述**

注册输出流停止事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。

> **说明：**
>
> - 此函数必须在OH_AudioAccessory_OpenOutputStreamCallback执行期间调用。
> - 在其他任何时间调用此函数将返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流句柄指针。 |
| OH_Audio_AccessoryOutputStream_StopCallback callback | 回调函数指针，不可为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：在OH_AudioAccessory_OpenOutputStreamCallback外部调用或流已释放。 |

### OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)
```

**描述**

注册输出流释放事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。

> **说明：**
>
> - 此函数必须在OH_AudioAccessory_OpenOutputStreamCallback执行期间调用。
> - 在其他任何时间调用此函数将返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流句柄指针。 |
| OH_Audio_AccessoryOutputStream_ReleaseCallback callback | 回调函数指针，不可为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：在OH_AudioAccessory_OpenOutputStreamCallback外部调用或流已释放。 |

### OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)
```

**描述**

注册输出流时延查询回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。

> **说明：**
>
> - 此函数必须在OH_AudioAccessory_OpenOutputStreamCallback执行期间调用。
> - 在其他任何时间调用此函数将返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流句柄指针。 |
| OH_Audio_AccessoryOutputStream_GetLatencyCallback callback | 回调函数指针，不可为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：在OH_AudioAccessory_OpenOutputStreamCallback外部调用或流已释放。 |

### OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)
```

**描述**

注册输出流帧位置查询回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。

> **说明：**
>
> - 此函数必须在OH_AudioAccessory_OpenOutputStreamCallback执行期间调用。
> - 在其他任何时间调用此函数将返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流句柄指针。 |
| OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback | 回调函数指针，不可为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：在OH_AudioAccessory_OpenOutputStreamCallback外部调用或流已释放。 |

### OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)
```

**描述**

注册输出流刷新事件回调函数。此回调必须注册。如果未注册，音频系统将拒绝流创建并触发清理。

> **说明：**
>
> - 此函数必须在OH_AudioAccessory_OpenOutputStreamCallback执行期间调用。
> - 在其他任何时间调用此函数将返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流句柄指针。 |
| OH_Audio_AccessoryOutputStream_FlushCallback callback | 回调函数指针，不可为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：在OH_AudioAccessory_OpenOutputStreamCallback外部调用或流已释放。 |

### OH_Audio_AccessoryOutputStreamManager_Read()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)
```

**描述**

从音频配件输出流读取播放音频数据。

> **说明：**
> 
> - 此接口为阻塞接口：若流缓冲区当前没有足够容纳整帧的可读数据，函数将阻塞直到读满一整帧或发生错误。
> - 每次调用必须读取完整20ms的音频数据。调用方必须确保dataSize与当前流配置下20ms对应的字节数一致。如果dataSize不匹配20ms的音频数据，本函数返回AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH。
> - 调用方必须以20ms的节奏调用此函数，即每次调用读取20ms音频数据，连续两次调用之间的间隔也必须为20ms。
> - 此接口不支持部分帧读取。
> - 如果最后一帧不足20ms的音频数据，调用方可以在读取后用零填充至20ms。

调用上下文与并发：

本函数对同一流不可重入。建议调用方仅使用一个线程串行地从同一流读取音频数据。如果本函数与同一流的停止或释放回调并发调用，当停止或释放操作先于本函数获取锁完成时，本函数返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

**起始版本：** 26.1.0

**参数：**

| 名称 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audioaccessoryoutputstream.md) *stream | 输出流句柄指针。 |
| uint8_t *data | 输出参数。音频数据缓冲区指针，不可为空。调用成功时写入读取到的音频数据；调用失败（返回非SUCCESS）时缓冲区内容不作保证，不应使用。 |
| uint32_t dataSize | 音频数据缓冲区大小，单位为字节。取值必须大于0。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH：dataSize与当前流配置下20ms音频数据不对应。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：流未启动或必须注册的流回调未全部注册。<br>AUDIOCOMMON_RESULT_ERROR_SYSTEM：音频服务进程死亡。 |
