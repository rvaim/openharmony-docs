# native_audio_suite_engine.h（系统接口）
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xxngwang-->
<!--Designer: @jay-liusong-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

## 概述

声明与音频编创相关接口。（包括引擎、管线、节点）。

**库：** libohaudiosuite.so

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 22

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-ohaudiosuite.md)

## 汇总

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)（系统接口）](#oh_audiosuite_issystemnodetypesupported) | - | 查询系统是否支持创建指定的系统效果节点类型。可在创建节点前调用本接口，提前处理不支持的节点类型。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)（系统接口）](#oh_audiosuite_getsystemnodelatency) | - | 获取系统效果节点的处理时延。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)（系统接口）](#oh_audiosuite_getsupportedmetronomestyles) | - | 获取节拍器节点支持的所有风格名。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)（系统接口）](#oh_audiosuite_setmetronomeprofile) | - | 设置节拍器节点的输入音频分析结果。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)（系统接口）](#oh_audiosuite_setmetronomestyle) | - | 设置节拍器节点的风格名。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)（系统接口）](#oh_audiosuite_getmetronomestyle) | - | 获取节拍器节点的风格名。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)（系统接口）](#oh_audiosuite_setmetronomebpm) | - | 设置节拍器节点的速度。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)（系统接口）](#oh_audiosuite_getmetronomebpm) | - | 获取节拍器节点的速度。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)（系统接口）](#oh_audiosuite_setmetronomeinputloudness) | - | 设置节拍器节点的输入音频平均响度。<br>**系统接口：** 此接口为系统接口。 |
| [typedef void (\*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)（系统接口）](#oh_audiosuite_resourceinstallcallback) | OH_AudioSuite_ResourceInstallCallback | 定义资源安装请求完成时的回调函数类型。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)（系统接口）](#oh_audiosuite_installresource) | - | 将节点资源安装到音频编创系统服务。<br>**系统接口：** 此接口为系统接口。 |

## 函数说明

### OH_AudioSuite_IsSystemNodeTypeSupported()

```c
OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)
```

**描述：**

查询系统是否支持创建指定的系统效果节点类型。可在创建节点前调用本接口，提前处理不支持的节点类型。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h.md#oh_audiosuite_systemnodetype) nodeType | [in] 需要查询的系统效果节点类型。 |
| bool *isSupported | [out] 查询结果，表示是否支持该系统效果节点类型。true表示支持，false表示不支持。无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. nodeType不在[OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h.md#oh_audiosuite_systemnodetype)枚举内。<br>         2. isSupported为空指针。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_GetSystemNodeLatency()

```c
OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)
```

**描述：**

获取系统效果节点的处理时延。节点需要先积累一定时长的输入数据，才开始产出输出数据。输出数据相对输入数据滞后的时长，即为该时延。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 系统效果节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取，节点类型为[OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h.md#oh_audiosuite_systemnodetype)枚举中的值。 |
| int32_t *latencyMs | [out] 返回系统效果节点的处理时延，单位为毫秒（ms）。无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. latencyMs为空指针。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点类型不在[OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h.md#oh_audiosuite_systemnodetype)枚举内。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_GetSupportedMetronomeStyles()

```c
OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)
```

**描述：**

获取节拍器节点支持的所有风格名。在支持节拍器节点的设备上，列表始终包含“none”风格。设置为“none”风格时，节点仅对输入音频做变速，输出音频数据不包含节拍效果。未通过[OH_AudioSuite_InstallResource()](#oh_audiosuite_installresource)安装资源时，列表仅含“none”。安装资源后，列表为“none”与已安装风格的并集。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| [OH_AudioSuite_MetronomeStyleNames](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md) *styleNames | [out] 接收支持的节拍器风格名列表，参见[OH_AudioSuite_MetronomeStyleNames](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md)。无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. styleNames为空指针。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不是节拍器节点。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_SetMetronomeProfile()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)
```

**描述：**

设置节拍器节点的输入音频分析结果。profile是输入音频的分析结果，包含节拍（beats）、强拍（downbeats）、歌曲结构（song structure）、人声活动检测结果（voice activity detection, VAD）。只能在管线状态为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时设置。未设置profile时调用[OH_AudioSuiteEngine_StartPipeline()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_startpipeline)返回[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result)。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| const void *profile | [in] 指向输入音频分析结果的指针。系统会拷贝该数据，调用方须在本次调用返回前保持其有效。 |
| int32_t profileSize | [in] profile内容的大小，单位为字节（Byte），取值范围为(0, 131072]，即最大128 KiB。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. profile为空指针。<br>         3. profileSize超出取值范围。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不是节拍器节点。<br>         [AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：管线状态不为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时调用本接口。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_SetMetronomeStyle()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)
```

**描述：**

设置节拍器节点的风格名。管线运行或停止期间均可设置，新值在下一帧边界生效。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| const char *styleName | [in] 待设置的节拍器风格名，为[OH_AudioSuite_GetSupportedMetronomeStyles()](#oh_audiosuite_getsupportedmetronomestyles)返回值之一。以NUL结尾的UTF-8编码字符串，不允许空字符串。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. styleName为空指针。<br>         3. styleName不在支持的风格名列表中。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不是节拍器节点。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_GetMetronomeStyle()

```c
OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)
```

**描述：**

获取节拍器节点的风格名。未通过[OH_AudioSuite_SetMetronomeStyle()](#oh_audiosuite_setmetronomestyle)设置风格名时，返回“none”。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| char *styleName | [out] 返回当前的风格名，以NUL结尾的UTF-8编码字符串，不会返回空字符串。建议按[OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN](capi-native-audio-suite-base-h-sys.md#宏定义)字节分配大小。无需初始化，调用失败时不会写入内容。 |
| uint32_t styleNameSize | [in] styleName缓冲区的大小，单位为字节（Byte），必须大于0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. styleName为空指针。<br>         3. styleNameSize为0或小于当前风格名含结束符的长度。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不是节拍器节点。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_SetMetronomeBpm()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)
```

**描述：**

设置节拍器节点的速度。取值0表示不对输入音频做速度调整。如果未通过本接口设置bpm（beats per minute），则默认值为0。管线运行或停止期间均可设置，新值在下一帧边界生效。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| uint32_t bpm | [in] 节拍器速度，单位为拍/分钟。有效范围为0或者[100, 200]。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. bpm不在有效范围内。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不是节拍器节点。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_GetMetronomeBpm()

```c
OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)
```

**描述：**

获取节拍器节点的速度。未通过[OH_AudioSuite_SetMetronomeBpm()](#oh_audiosuite_setmetronomebpm)设置bpm时，返回0。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| uint32_t *bpm | [out] 返回节拍器速度，单位为拍/分钟。无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. bpm为空指针。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不是节拍器节点。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_SetMetronomeInputLoudness()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)
```

**描述：**

设置节拍器节点的输入音频平均响度。节拍器的输出音频响度以输入音频的平均响度为参考生成。只能在管线状态为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时设置。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) *audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| float inputLoudness | [in] 输入音频的平均响度，单位为LUFS（Loudness Units relative to Full Scale），取值范围为[-80.0, 0.0]。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. audioNode为空指针。<br>         2. inputLoudness不在[-80.0, 0.0]范围内。<br>         [AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不存在或已被销毁。<br>         [AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：节点不是节拍器节点。<br>         [AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：管线状态不为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时调用本接口。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |

### OH_AudioSuite_ResourceInstallCallback()

```c
typedef void (*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)
```

**描述：**

定义资源安装请求完成时的回调函数类型。[OH_AudioSuite_InstallResource()](#oh_audiosuite_installresource)调用成功后，框架在独立线程中异步触发本回调上报安装结果。安装成功或失败时，本回调均仅触发一次，失败原因通过errorCode返回，且失败时不保存任何已安装的资源。回调中不可再次调用安装接口。[OH_AudioSuite_InstallResource()](#oh_audiosuite_installresource)调用失败时不触发回调。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void *userData | [in] 传递给[OH_AudioSuite_InstallResource()](#oh_audiosuite_installresource)的用户数据。 |
| [OH_AudioSuite_ResourceType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_resourcetype) type | [in] 安装的资源类型。 |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) errorCode | [in] 安装的整体结果。 |

### OH_AudioSuite_InstallResource()

```c
OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)
```

**描述：**

将节点资源安装到音频编创系统服务。安装的资源供管线运行时对应节点的算法使用。接口仅下发任务，本接口调用失败时不触发回调，最终安装结果通过callback回调上报。任一文件失败时，本次已安装的文件会被清理。每个资源类型仅可安装一次，不支持重复安装。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioSuite_ResourceType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_resourcetype) type | [in] 待安装的资源类型。 |
| const [OH_AudioSuite_ResourceFileInfo](capi-ohaudiosuite-oh-audiosuite-resourcefileinfo-sys.md) *files | [in] 待安装的资源文件数组。系统将异步拷贝文件内容，调用方须保持files在回调完成前有效，数组中元素的fd由调用方负责关闭。 |
| uint32_t size | [in] files数组的元素个数，支持范围(0, 128]。 |
| [OH_AudioSuite_ResourceInstallCallback](#oh_audiosuite_resourceinstallcallback) callback | [in] 接收整体安装结果的回调。 |
| void *userData | [in] 传递给callback的用户数据，可以为空。需要确保在callback调用时有效。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | [AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：函数执行成功。<br>         [AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：权限校验失败，非系统应用使用了系统API。<br>         [AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：参数无效，可能原因如下：<br>         1. type无效。<br>         2. files为空指针。<br>         3. callback为空指针。<br>         4. size不在有效范围。<br>         5. fileName为空、含路径分隔符或长度超过[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN](capi-native-audio-suite-base-h-sys.md#宏定义)。<br>         6. fileSize不大于0。<br>         7. 所有文件总大小超过52428800字节（50 MiB）。<br>         [AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)：系统发生其他异常。 |