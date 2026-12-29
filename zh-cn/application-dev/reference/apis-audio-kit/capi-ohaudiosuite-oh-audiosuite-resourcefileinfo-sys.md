# OH_AudioSuite_ResourceFileInfo（系统接口）
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xxngwang-->
<!--Designer: @jay-liusong-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

```c
typedef struct OH_AudioSuite_ResourceFileInfo {...} OH_AudioSuite_ResourceFileInfo
```

## 概述

定义待安装的资源文件信息。

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-ohaudiosuite.md)

**所在头文件：** [native_audio_suite_base.h（系统接口）](capi-native-audio-suite-base-h-sys.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char fileName[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN] | 资源文件名，以NUL结尾的UTF-8编码字符串，不允许空字符串，不得包含路径分隔符。<br>**起始版本：** 26.1.0 |
| int32_t fd | 资源文件的文件描述符。<br>**起始版本：** 26.1.0 |
| int64_t fileSize | 资源文件的大小，单位为字节（Byte）。<br>**起始版本：** 26.1.0 |