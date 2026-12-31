# OH_Camera_SceneDetection
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @ningningW-->

```c
typedef struct OH_Camera_SceneDetection OH_Camera_SceneDetection
```

## 概述

场景检测对象。

可以通过[OH_Camera_CaptureSession_GetSceneDetection()](capi-capture-session-h.md#oh_camera_capturesession_getscenedetection)获取。该对象由捕获会话持有，调用方不得自行释放。

**起始版本：** 26.1.0

**相关模块：** [Camera](capi-oh-camera.md)

**所在头文件：** [scene_detection.h](capi-scene-detection-h.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)](capi-scene-detection-h.md#oh_camera_scenedetection_isscenefeaturesupported) | 查询是否支持指定特性。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)](capi-scene-detection-h.md#oh_camera_scenedetection_setscenefeatureenabled) | 启用或关闭指定场景特性。<br> 该接口应当在收到对应场景检测回调结果后调用。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)](capi-scene-detection-h.md#oh_camera_scenedetection_registerscenefeaturedetectionresultcallback) | 注册场景特性检测结果回调。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)](capi-scene-detection-h.md#oh_camera_scenedetection_unregisterscenefeaturedetectioncallback) | 注销场景特性检测结果回调。 |
