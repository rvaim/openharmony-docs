# Global Color Picking
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @piggyguy-->
<!--Designer: @piggyguy-->
<!--Tester: @fredyuan912-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=aa07c5a3a296d66c30d0773dd89759c8ecc29ff1 translatedAt=2026-12-16T09:07:18.538Z pushedAt=2026-12-16T09:13:51.362Z nl=1 -->

The **colorPickerController** module provides global color picking capabilities and supports the Standard Dynamic Range (SDR) and High Dynamic Range (HDR) color formats.

> **NOTE**
> 
> This module can be used only on devices that support click events.

**Since:** 26.1.0

## Modules to Import

```ts
import { colorPickerController } from '@kit.ArkUI';
```

## PickedColorInfo

Defines the global color picking result object, which contains the basic information of color picking.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| -- | -- | -- | -- | -- |
| color | [common2D.Color](../../apis-arkgraphics2d/js-apis-graphics-common2D.md#color) | No | No | Color value. |
| colorSpace | [colorSpaceManager.ColorSpace](../../apis-arkgraphics2d/js-apis-colorSpaceManager.md#colorspace) | No | No | Color space. |
| timestamp | number | No | No | Timestamp, which is the time elapsed since system startup.<br>Unit: ms. |
| brightness | number | No | Yes | Brightness of the color. Available when the picked pixel is HDR content.<br>Unit: nit.<br>Default value: **0**. |

## pickForResult

pickForResult(x?: number, y?: number, showValue?: boolean): Promise\<PickedColorInfo>

Performs global color picking, which supports the SDR and HDR formats. A color picker ring appears at the specified initial position on the screen and moves with the user's finger or stylus. When the user lifts the finger or stylus, the color value of the last pointed position is returned. This API uses a promise to return the result asynchronously.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| -- | -- | -- | -- |
| x | number | No | X-coordinate of the initial position of the color picker. Value range: [0, actual screen width]. If the value exceeds the upper limit, the actual screen width is used. Unit: px.<br>Default value: 100. |
| y | number | No | Y-coordinate of the initial position of the color picker. Value range: [0, actual screen height]. If the value exceeds the upper limit, the actual screen height is used. Unit: px.<br>Default value: 100. |
| showValue | boolean | No | Whether to display the RGB value in real time. The value true means to display it, and false means not to display it.<br>Default value: false. |

**Return value**

| Type | Description |
| -- | -- |
| Promise\<[PickedColorInfo](#pickedcolorinfo)> | Promise used to return the color picking result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../errorcode-universal.md).

| ID | Error Message |
| -- | -- |
| 801 | Capability not supported on current device. |

**Example**

- Example 1

  This example calls [pickForResult](#pickforresult) to perform global color picking with the default parameters. The initial position of the color picker ring is at the center of the screen, and the RGB value is not displayed.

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

- Example 2

  This example calls [pickForResult](#pickforresult) to perform global color picking, specifies the initial position of the color picker ring at the coordinate (200, 300), and enables the real-time display of the RGB value.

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
