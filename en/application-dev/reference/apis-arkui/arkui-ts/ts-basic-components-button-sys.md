# Button (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @liyi0309-->
<!--Designer: @liyi0309-->
<!--Tester: @lxl007-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=a1e7bd359928dd1bdaf6a164124ad8c1b285a899 translatedAt=2026-12-07T11:42:30.271Z pushedAt=2026-12-08T02:02:56.271Z nl=1 -->

The **Button** component can be used to create different types of buttons.

> **NOTE**
>
> - This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only system APIs provided by the module. For details about its public APIs, see [Button](ts-basic-components-button.md).

## Attributes

In addition to the [universal attributes](ts-component-general-attributes.md), the following attributes are supported.

### vibrancyMode

vibrancyMode(mode: VibrancyMode)

Sets the brighten/darken mode of the button text. If this attribute is not set, the default value is **VibrancyMode.DISABLED**. This feature takes effect only on high- and mid-computing devices, and does not take effect on low-computing devices. You can query the device computing power through **uiMaterial.getGlobalMaterialLevel**.

**Since:** 26.1.0

**System API:** This is a system API.

**Model restriction:** This API can be used only in the stage model.

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| mode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | Yes | Brighten/darken mode of the button text. |

**Example**

```ts
// xxx.ets
@Entry
@Component
struct ButtonVibrancyExample {
  @State vibrancyMode: VibrancyMode = VibrancyMode.AUTO;

  private getModeName(mode: VibrancyMode): string {
    if (mode === VibrancyMode.BRIGHTEN) {
      return 'BRIGHTEN';
    }
    if (mode === VibrancyMode.DARKEN) {
      return 'DARKEN';
    }
    if (mode === VibrancyMode.AUTO) {
      return 'AUTO';
    }
    return 'DISABLED';
  }

  private nextMode(): void {
    if (this.vibrancyMode === VibrancyMode.AUTO) {
      this.vibrancyMode = VibrancyMode.BRIGHTEN;
    } else if (this.vibrancyMode === VibrancyMode.BRIGHTEN) {
      this.vibrancyMode = VibrancyMode.DARKEN;
    } else if (this.vibrancyMode === VibrancyMode.DARKEN) {
      this.vibrancyMode = VibrancyMode.DISABLED;
    } else {
      this.vibrancyMode = VibrancyMode.AUTO;
    }
  }

  build() {
    Column({ space: 20 }) {
      Button('Brighten', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.BRIGHTEN)

      Button('Darken', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.DARKEN)

      Button('Auto', { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(VibrancyMode.AUTO)

      Button(`Current: ${this.getModeName(this.vibrancyMode)} (Click to switch)`,
        { buttonStyle: ButtonStyleMode.NORMAL })
        .vibrancyMode(this.vibrancyMode)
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

![button-vibrancy-mode.gif](figures/button-vibrancy-mode.gif)
