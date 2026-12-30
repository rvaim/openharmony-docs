# native_audio_suite_base.h（系统接口）
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xxngwang-->
<!--Designer: @jay-liusong-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

## 概述

声明音频编创相关底层数据结构。

**库：** libohaudiosuite.so

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 22

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-ohaudiosuite.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AudioSuite_MetronomeStyleNames（系统接口）](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md) | OH_AudioSuite_MetronomeStyleNames | 定义节拍器风格名列表。风格名列表通过[OH_AudioSuite_GetSupportedMetronomeStyles()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_getsupportedmetronomestyles)获取。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_ResourceFileInfo（系统接口）](capi-ohaudiosuite-oh-audiosuite-resourcefileinfo-sys.md) | OH_AudioSuite_ResourceFileInfo | 定义待安装的资源文件信息。<br>**系统接口：** 此接口为系统接口。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AudioSuite_ResourceType（系统接口）](#oh_audiosuite_resourcetype) | OH_AudioSuite_ResourceType | 定义音频编创节点可安装的资源类型。<br>**系统接口：** 此接口为系统接口。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN 128（系统接口） | 节拍器风格名的最大长度，包含结束符，单位为字节（Byte）。<br>**起始版本：** 26.1.0<br>**系统接口：** 此接口为系统接口。 |
| OH_AUDIO_SUITE_METRONOME_STYLE_MAX_COUNT 128（系统接口） | 节拍器风格的最大数量。<br>**起始版本：** 26.1.0<br>**系统接口：** 此接口为系统接口。 |
| OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN 256（系统接口） | 资源文件名的最大长度，包含结束符，单位为字节（Byte）。<br>**起始版本：** 26.1.0<br>**系统接口：** 此接口为系统接口。 |

## 枚举类型说明

### OH_AudioSuite_ResourceType

```c
enum OH_AudioSuite_ResourceType
```

**描述：**

定义音频编创节点可安装的资源类型。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

| 枚举项 | 描述 |
| -- | -- |
| OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_DEFAULT = 0 | 节拍器默认风格资源。<br>**起始版本：** 26.1.0 |
| OH_AUDIO_SUITE_RESOURCE_TYPE_METRONOME_CUSTOM = 1 | 节拍器自定义风格资源。<br>**起始版本：** 26.1.0 |