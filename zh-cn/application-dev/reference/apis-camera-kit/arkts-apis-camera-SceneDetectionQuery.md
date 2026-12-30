# Interface (SceneDetectionQuery)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @ningningW-->

场景检测查询类，用于查询设备是否支持指定的场景特性（例如夜景拍摄场景LOW_LIGHT_BOOST）。[PhotoSession](arkts-apis-camera-PhotoSession.md)继承自[SceneDetection](arkts-apis-camera-SceneDetection.md)，可通过PhotoSession对象调用本类接口。

> **说明：**
>
> 本模块首批接口从API版本10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

**起始版本：** 26.1.0

## 导入模块

```ts
import { camera } from '@kit.CameraKit';
```

## isSceneFeatureSupported

isSceneFeatureSupported(type: SceneFeatureType): boolean

查询设备是否支持指定的场景。

**起始版本：** 26.1.0

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型                                                         | 必填 | 说明               |
| ------ | ------------------------------------------------------------ | ---- | ------------------ |
| type   | [SceneFeatureType](arkts-apis-camera-e.md#scenefeaturetype) | 是   | 待查询的场景类型。 |

**返回值：**

| 类型    | 说明                                                       |
| ------- | ---------------------------------------------------------- |
| boolean | 表示设备是否支持指定的场景。true表示设备支持指定的场景，false表示设备不支持指定的场景。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息                                       |
| -------- | ---------------------------------------------- |
| 7400101  | Parameter missing or parameter type incorrect. |

**示例：**

```ts
function isSceneFeatureSupported(photoSession: camera.PhotoSession, featureType: camera.SceneFeatureType): boolean {
  let isSupported: boolean = photoSession.isSceneFeatureSupported(featureType);
  return isSupported;
}
```
