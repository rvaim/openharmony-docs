# OH_Audio_AccessoryOutputStream
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zyy0412-->
<!--Designer: @weixin_41398971-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

```c
typedef struct OH_Audio_AccessoryOutputStream OH_Audio_AccessoryOutputStream
```

## 概述

声明音频配件输出流。该句柄由框架在打开输出流时创建，并通过[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)传入应用；应用不负责创建，也不得自行释放。句柄在流释放回调返回后失效，失效后不可再使用。

输出流表示一个虚拟音频渲染sink。当应用播放路由到已连接虚拟输出配件的音频时，框架会打开输出流，配件通过[OH_Audio_AccessoryOutputStreamManager_Read](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read)接口读取播放数据，并通过[native_audio_accessory_output_stream_manager.h](capi-native-audio-accessory-output-stream-manager-h.md)中声明的回调管理流的生命周期。

**起始版本：** 26.1.0

**相关模块：** [OHAudio](capi-ohaudio.md)

**所在头文件：** [native_audio_accessory_common.h](capi-native-audio-accessory-common-h.md)
