# Text (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @xiangyuan6-->
<!--Designer: @xiangyuan6-->
<!--Tester: @jiaoaozihao-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=e38b2a480b3dbdcbc402faa9d088e519b22fb3b1 translatedAt=2026-12-09T11:14:31.630Z pushedAt=2026-12-10T07:41:52.440Z nl=1 -->

The **Text** component is used to display text content. It supports the configuration of font styles, text alignment, line height, and decorative lines. It also supports mixed arrangement of images and text, text selection, and text recognition. This component is applicable to various application scenarios where text information needs to be displayed.

> **NOTE**
>
> - This component is supported since API version 7. Newly added APIs will be marked with a superscript or the **"Since"** field to indicate their earliest API version.
>
> - This topic describes only system APIs provided by the module. For details about its public APIs, see [Text](ts-basic-components-text.md).

## Attributes

In addition to the [universal attributes](ts-component-general-attributes.md), the following system API attributes are supported.

### vibrancyMode

vibrancyMode(mode: VibrancyMode \| undefined)

Sets the brighten/darken mode of text to improve readability on a semi-transparent material background. If this API is not used, the default value is **VibrancyMode.DISABLED**, and no brighten or darken effect is applied. On the same component node, **vibrancyMode** conflicts with [advancedBlendMode](ts-universal-attributes-image-effect-sys.md#advancedblendmode13) and [blendMode](ts-universal-attributes-image-effect.md#blendmode11), and they should not be set at the same time. This conflict does not exist when **vibrancyMode** and the preceding blend mode attributes are set on different component nodes.

**Since**: 26.1.0

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ------ | ---- | ------------------------------------------------------------ |
| mode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) \| undefined | Yes | Brighten/darken mode of the **Text** component to improve readability on a semi-transparent material background. Dynamic modification is supported. To automatically select the brighten or darken effect, use **AUTO**, which preferentially follows the coloring result of the system material that can automatically invert colors on the component itself or its ancestor components; otherwise, it follows the light/dark mode of the control. To improve readability on a dark background, use **BRIGHTEN** to fix the brighten effect. To improve readability on a light background, use **DARKEN** to fix the darken effect. To disable the effect, use **DISABLED**.<br/>The value options are as follows: **VibrancyMode.DISABLED**, **VibrancyMode.AUTO**, **VibrancyMode.BRIGHTEN**, **VibrancyMode.DARKEN**, and **undefined**.<br/>**NOTE**<br/>When **undefined** is passed in, no brighten or darken effect is applied; an enabled effect will be disabled.<br/>This effect takes effect on high-computing-power and medium-computing-power devices, and does not take effect on low-computing-power devices. You can call [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) to obtain the device computing power level. High-computing-power and medium-computing-power devices correspond to **EXQUISITE** and **GENTLE** of [MaterialLevel](../arkts-apis-uimaterial.md#materiallevel), respectively. |

**Example**

This example displays the brighten, darken, and auto mode effects of text on a yellow-green gradient background. Tap the text that displays the current mode to cycle through the modes in the order of **AUTO**, **BRIGHTEN**, **DARKEN**, and **DISABLED**, and the UI synchronously displays the current mode name. Run this example on a high-computing-power or medium-computing-power device.

This example does not configure a system material that can automatically invert colors, so the **AUTO** value means to follow the light/dark mode of the control: it brightens in dark mode and darkens in light mode. If the system material of the component itself or its ancestor components can automatically invert colors, the **AUTO** value means to preferentially follow the material coloring result. For details, see [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode).

```ts
// xxx.ets
@Entry
@Component
struct TextVibrancyExample {
  @State currentMode: VibrancyMode | undefined = VibrancyMode.AUTO;
  @State modeLabel: string = 'AUTO';

  private getModeName(mode: VibrancyMode | undefined): string {
    if (mode === VibrancyMode.BRIGHTEN) {
      return 'BRIGHTEN';
    }
    if (mode === VibrancyMode.DARKEN) {
      return 'DARKEN';
    }
    if (mode === VibrancyMode.AUTO) {
      return 'AUTO';
    }
    if (mode === VibrancyMode.DISABLED) {
      return 'DISABLED';
    }
    return 'undefined';
  }

  private nextMode(): void {
    if (this.currentMode === VibrancyMode.AUTO) {
      this.currentMode = VibrancyMode.BRIGHTEN;
    } else if (this.currentMode === VibrancyMode.BRIGHTEN) {
      this.currentMode = VibrancyMode.DARKEN;
    } else if (this.currentMode === VibrancyMode.DARKEN) {
      this.currentMode = VibrancyMode.DISABLED;
    } else {
      this.currentMode = VibrancyMode.AUTO;
    }
    this.modeLabel = this.getModeName(this.currentMode);
  }

  build() {
    Column({ space: 20 }) {
      Text('BRIGHTEN')
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.BRIGHTEN)

      Text('DARKEN')
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.DARKEN)

      Text('AUTO')
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.AUTO)

      Text(`Current mode: ${this.modeLabel} (tap to switch)`)
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(this.currentMode)
        .onClick(() => {
          this.nextMode();
        })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .linearGradient({
      direction: GradientDirection.Right,
      colors: [['#C6FFDD', 0.0], ['#FBD786', 0.5], ['#F7797D', 1.0]]
    })
  }
}
```

![Text vibrancy mode switching effect](figures/text-vibrancy-mode.gif)
