# scene_detection.h
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @ningningW-->

## 概述

本文档提供场景检测相关的接口定义，相机场景检测是指在识别到对应场景后，可以通过监听接口获取对应的场景信息，由应用按需启用针对该场景的功能增强，比如，在检测到暗光增强场景后，系统将该场景信息返回给应用，应用启用该增强特性后，相机会拉长曝光时长，以提升暗光的拍摄效果。

**引用文件：** <ohcamera/scene_detection.h>

**库：** libohcamera.so

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**相关模块：** [Camera](capi-oh-camera.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Camera_SceneFeatureType](#oh_camera_scenefeaturetype) | OH_Camera_SceneFeatureType | 相机场景特性类型枚举定义。 |

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Camera_SceneFeatureDetectionResult](capi-oh-camera-camera-scenefeaturedetectionresult.md) | OH_Camera_SceneFeatureDetectionResult | 场景特性检测结果。<br> 注册监听场景检测接口后，可通过[OH_Camera_SceneDetection_OnFeatureDetection()](#oh_camera_scenedetection_onfeaturedetection)回调得到检测结果的指针。 |
| [OH_Camera_SceneDetection](capi-oh-camera-camera-scenedetection.md) | OH_Camera_SceneDetection | 场景检测结构体定义。<br> 可以通过调用[OH_Camera_CaptureSession_GetSceneDetection()](capi-capture-session-h.md#oh_camera_capturesession_getscenedetection)获取场景检测对象的指针，该指针的生命周期由CaptureSession管控，调用者无需释放。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)](#oh_camera_scenedetection_onfeaturedetection) | OH_Camera_SceneDetection_OnFeatureDetection | 定义场景检测特性（比如暗光增强）的回调函数。 |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)](#oh_camera_scenefeaturedetectionresult_getfeaturetype) | - | 获取检测结果的特性类型。 |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)](#oh_camera_scenefeaturedetectionresult_isscenedetected) | - | 查询某个特性场景是否被相机检测到。 |
| [bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)](#oh_camera_scenedetection_isscenefeaturesupported) | - | 查询指定的场景是否支持被检测。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)](#oh_camera_scenedetection_setscenefeatureenabled) | - | 启用或关闭指定场景特性。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)](#oh_camera_scenedetection_registerscenefeaturedetectionresultcallback) | - | 注册场景特性检测结果的回调函数。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)](#oh_camera_scenedetection_unregisterscenefeaturedetectioncallback) | - | 取消注册场景特性检测结果的回调函数。 |

## 枚举类型说明

### OH_Camera_SceneFeatureType

```c
typedef enum OH_Camera_SceneFeatureType {
    OH_CAMERA_LOW_LIGHT_BOOST = 0
} OH_Camera_SceneFeatureType
```

**描述**

相机场景特性类型枚举定义。

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CAMERA_LOW_LIGHT_BOOST = 0 | 暗光增强，根据环境的亮度动态调整曝光的时长。 |

## 函数说明

### OH_Camera_SceneDetection_OnFeatureDetection()

```c
typedef void (*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)
```

**描述**

定义场景检测特性（比如暗光增强）的回调函数。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void* context | [in] 用户通过[OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback()](#oh_camera_scenedetection_registerscenefeaturedetectionresultcallback)传入的上下文。 |
| [OH_Camera_SceneFeatureDetectionResult](capi-oh-camera-camera-scenefeaturedetectionresult.md) *detectionResult | [in] 回调返回的指向OH_Camera_SceneFeatureDetectionResult的指针，仅回调期间有效。 |

### OH_Camera_SceneFeatureDetectionResult_GetFeatureType()

```c
Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)
```

**描述**

获取检测结果的特性类型。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_Camera_SceneFeatureDetectionResult](capi-oh-camera-camera-scenefeaturedetectionresult.md) *detectionResult | [in] 指向OH_Camera_SceneFeatureDetectionResult实例的指针。 |
| [OH_Camera_SceneFeatureType](#oh_camera_scenefeaturetype) *type | [out] 指向场景特性类型的指针，用于接收场景特性类型。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：操作成功。<br>         CAMERA_INVALID_ARGUMENT：缺少参数或参数类型不正确。 |

### OH_Camera_SceneFeatureDetectionResult_IsSceneDetected()

```c
Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)
```

**描述**

查询某个特性场景是否被相机检测到。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_Camera_SceneFeatureDetectionResult](capi-oh-camera-camera-scenefeaturedetectionresult.md) *detectionResult | [in] 指向OH_Camera_SceneFeatureDetectionResult实例的指针。 |
| bool* isDetected | [out] 指向结果的指针，返回true表示场景被检测到，返回false表示场景未被检测到。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：操作成功。<br>         CAMERA_INVALID_ARGUMENT：缺少参数或参数类型不正确。 |

### OH_Camera_SceneDetection_IsSceneFeatureSupported()

```c
bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)
```

**描述**

查询指定的场景是否支持被检测。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_Camera_SceneDetection](capi-oh-camera-camera-scenedetection.md) *sceneDetection | [in] 指向OH_Camera_SceneDetection实例的指针。 |
| [OH_Camera_SceneFeatureType](#oh_camera_scenefeaturetype) type | [in] 要查询的场景特性类型。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true表示支持此场景特性，返回false表示不支持。 |

### OH_Camera_SceneDetection_SetSceneFeatureEnabled()

```c
Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)
```

**描述**

启用或关闭指定场景特性。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_Camera_SceneDetection](capi-oh-camera-camera-scenedetection.md) *sceneDetection | [in] 指向场景检测OH_Camera_SceneDetection实例的指针。 |
| [OH_Camera_SceneFeatureType](#oh_camera_scenefeaturetype) type | [in] 目标场景特性类型。 |
| bool enable | [in] true表示启用场景特性，false表示关闭场景特性。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：操作成功。<br>         CAMERA_INVALID_ARGUMENT：缺少参数或参数类型不正确。<br>         CAMERA_ERROR_CAPABILITY_NOT_SUPPORTED：特性不支持。<br>         CAMERA_SESSION_NOT_CONFIG：会话未完成配置。<br>         CAMERA_ERROR_PARAM_OUT_OF_RANGE：枚举参数超出类型范围。 |

### OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback()

```c
Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)
```

**描述**

注册场景特性检测结果的回调函数。注册此回调后，当场景检测发生变化时，会调用该回调。

**起始版本：** 26.1.0

**参考：** [OH_Camera_SceneDetection_OnFeatureDetection()](#oh_camera_scenedetection_onfeaturedetection)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_SceneDetection](capi-oh-camera-camera-scenedetection.md) *sceneDetection | [in] 指向场景检测OH_Camera_SceneDetection实例的指针。 |
| void *context | [in] 指向自定义上下文的指针。 |
| [OH_Camera_SceneDetection_OnFeatureDetection()](#oh_camera_scenedetection_onfeaturedetection) callback | [in] 注册的回调函数OH_Camera_SceneDetection_OnFeatureDetection()。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：操作成功。<br>         CAMERA_INVALID_ARGUMENT：缺少参数或参数类型不正确。 |

### OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback()

```c
Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)
```

**描述**

取消注册场景特性检测结果的回调函数。

**起始版本：** 26.1.0

**参考：** [OH_Camera_SceneDetection_OnFeatureDetection()](#oh_camera_scenedetection_onfeaturedetection)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_SceneDetection](capi-oh-camera-camera-scenedetection.md) *sceneDetection | [in] 指向场景检测OH_Camera_SceneDetection实例的指针。 |
| void *context | [in] 指向自定义上下文的指针。 |
| [OH_Camera_SceneDetection_OnFeatureDetection()](#oh_camera_scenedetection_onfeaturedetection) callback | [in] 注销的回调函数OH_Camera_SceneDetection_OnFeatureDetection()。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：操作成功。<br>         CAMERA_INVALID_ARGUMENT：缺少参数或参数类型不正确。 |
