# Interface (SceneDetection)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @ningningW-->

相机场景检测是指在识别到对应场景后，通过监听接口获取场景信息，由应用按需启用针对该场景的功能增强。例如，检测到暗光增强场景（LOW_LIGHT_BOOST）后，应用启用该特性，相机会拉长曝光时长，以提升暗光拍摄效果。

场景检测类，继承自[SceneDetectionQuery](arkts-apis-camera-SceneDetectionQuery.md)，用于启用或关闭指定的场景特性。[PhotoSession](arkts-apis-camera-PhotoSession.md)继承自本类，可通过PhotoSession对象调用本类接口。

> **说明：**
>
> 本模块首批接口从API版本10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

**起始版本：** 26.1.0

## 导入模块

```ts
import { camera } from '@kit.CameraKit';
```

## setSceneFeatureEnabled

setSceneFeatureEnabled(type: SceneFeatureType, enable: boolean): void

启用或关闭指定场景。该接口应在收到该场景的检测回调结果[SceneFeatureDetectionResult](arkts-apis-camera-i.md#scenefeaturedetectionresult)之后调用，并根据检测结果决定是否启用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型                                                         | 必填 | 说明                                          |
| ------ | ------------------------------------------------------------ | ---- | --------------------------------------------- |
| type   | [SceneFeatureType](arkts-apis-camera-e.md#scenefeaturetype) | 是   | 指定需要开启或关闭的场景。                    |
| enable | boolean | 是   | 表示是否开启指定场景。true表示开启指定场景，false表示关闭指定场景。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息                                       |
| -------- | ---------------------------------------------- |
| 801      | Capability not supported. Possible causes:<br>1. The hardware does not support the capability.<br>2. The chip does not support the capability.<br>3. A dependent service feature is not supported. |
| 7400103  | Session not config.                            |
| 7400115  | Parameter out of the range. The type value is invalid. Check the SceneFeatureType enum for valid values. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

function setSceneFeatureEnabled(photoSession: camera.PhotoSession): void {
  photoSession.onFeatureDetection(camera.SceneFeatureType.LOW_LIGHT_BOOST,
    (err: BusinessError, result: camera.SceneFeatureDetectionResult) => {
      if (err !== undefined && err.code !== 0) {
        console.error(`Callback Error, errorCode: ${err.code}`);
        return;
      }
      if (result.detected) {
        try {
          photoSession.setSceneFeatureEnabled(result.featureType, true);
        } catch (error) {
          let err = error as BusinessError;
          console.error(`The setSceneFeatureEnabled call failed. error code: ${err.code}`);
        }
      }
    });
}
```
