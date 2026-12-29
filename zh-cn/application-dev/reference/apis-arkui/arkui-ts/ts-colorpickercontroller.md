# 全局取色
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @piggyguy-->
<!--Designer: @piggyguy-->
<!--Tester: @fredyuan912-->
<!--Adviser: @Brilliantry_Rui-->

colorPickerController模块提供全局取色能力，支持SDR（Standard Dynamic Range，标准动态范围）和HDR（High Dynamic Range，高动态范围）色彩格式。

> **说明：**
> 
> 仅支持点击事件的设备可以使用。

**起始版本：** 26.1.0

## 导入模块

```ts
import { colorPickerController } from '@kit.ArkUI';
```

## PickedColorInfo

全局取色结果对象，包含取色的基本信息。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -- | -- | -- | -- | -- |
| color | [common2D.Color](../../apis-arkgraphics2d/js-apis-graphics-common2D.md#color) | 否 | 否 | 色值。 |
| colorSpace | [colorSpaceManager.ColorSpace](../../apis-arkgraphics2d/js-apis-colorSpaceManager.md#colorspace) | 否 | 否 | 色域空间。 |
| timestamp | number | 否 | 否 | 时间戳，自系统启动以来经过的时间。<br>单位：ms。 |
| brightness | number | 否 | 是 | 颜色的亮度。当取色像素为HDR内容时可用。<br>单位：nit。<br>默认值：0。 |

## pickForResult

pickForResult(x?: number, y?: number, showValue?: boolean): Promise\<PickedColorInfo>

全局取色，支持SDR和HDR格式。屏幕上在指定初始位置出现取色环，并跟随用户手指或手写笔移动。当用户抬起手指或手写笔时，返回最后一次指向位置的颜色值。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -- | -- | -- | -- |
| x | number | 否 | 取色器初始位置的x轴坐标。取值范围：[0, 屏幕的实际宽度]，取值超出上限时取屏幕的实际宽度。单位：px。<br>默认值：100。 |
| y | number | 否 | 取色器初始位置的y轴坐标。取值范围：[0, 屏幕的实际高度]，取值超出上限时取屏幕的实际高度。单位：px。<br>默认值：100。 |
| showValue | boolean | 否 | 是否实时显示RGB值。true：显示；false：不显示。<br>默认值：false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| Promise\<[PickedColorInfo](#pickedcolorinfo)> | Promise对象，返回取色结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -- | -- |
| 801 | Capability not supported on current device. |

**示例：**

- 示例1

  该示例调用[pickForResult](#pickforresult)进行全局取色，使用默认参数，取色环初始位置位于屏幕中央，不显示RGB值。

  ```ts
  import { colorPickerController } from '@kit.ArkUI';

  async function pickColor(): Promise<void> {
    try {
      let result = await colorPickerController.pickForResult();
      console.info(`Picked color: R=${result.color.red}, G=${result.color.green}, B=${result.color.blue}, A=${result.color.alpha}`);
      console.info(`Color space: ${result.colorSpace}`);
      console.info(`Brightness: ${result.brightness}`);
    } catch (error) {
      console.error(`Failed to pick color: ${error}`);
    }
  }
  ```

- 示例2

  该示例调用[pickForResult](#pickforresult)进行全局取色，指定取色环初始位置坐标为(200, 300)，并开启实时显示RGB值功能。

  ```ts
  import { colorPickerController } from '@kit.ArkUI';

  async function pickColorWithPosition(): Promise<void> {
    try {
      let result = await colorPickerController.pickForResult(200, 300, true);
      console.info(`Picked color: R=${result.color.red}, G=${result.color.green}, B=${result.color.blue}, A=${result.color.alpha}`);
      console.info(`Timestamp: ${result.timestamp}`);
    } catch (error) {
      console.error(`Failed to pick color: ${error}`);
    }
  }
  ```
