# OH_Camera_SceneFeatureDetectionResult
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @ningningW-->

```c
typedef struct OH_Camera_SceneFeatureDetectionResult OH_Camera_SceneFeatureDetectionResult
```

## 概述

场景特性检测结果。

可以从[OH_Camera_SceneDetection_OnFeatureDetection()](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection)回调中获取。该对象仅在回调期间有效，请勿在回调结束后继续使用。

**起始版本：** 26.1.0

**相关模块：** [Camera](capi-oh-camera.md)

**所在头文件：** [scene_detection.h](capi-scene-detection-h.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)](capi-scene-detection-h.md#oh_camera_scenefeaturedetectionresult_getfeaturetype) | 获取检测结果中的场景特性类型。 |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)](capi-scene-detection-h.md#oh_camera_scenefeaturedetectionresult_isscenedetected) | 查询检测结果中是否检测到场景。 |
