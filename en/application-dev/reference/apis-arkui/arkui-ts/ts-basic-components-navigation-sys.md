# Navigation (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @tsj_20201-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=a18c24f3c72ea0d451301dcb5037eebbec59a92c translatedAt=2026-12-07T11:57:53.910Z pushedAt=2026-12-08T08:00:10.174Z nl=1 -->

The **Navigation** component is the root view container for navigation. It typically functions as the root container of a page and includes a title bar, content area, and toolbar. The content area switches between the home page content (child components of **Navigation**) and non-home page content (child components of [NavDestination](ts-basic-components-navdestination.md)) through routing.

> **NOTE**
>
> - This component is supported since API version 8. Updates will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only system APIs provided by the module. For details about its public APIs, see [Navigation](ts-basic-components-navigation.md).

## Attributes

In addition to the [universal attributes](ts-component-general-attributes.md), the following attributes are supported.

### backButtonIcon

backButtonIcon(icon: string | PixelMap | Resource | SymbolGlyphModifier, accessibilityText?: ResourceStr, options?: Optional\<NavigationBackButtonOptions\>)

Sets the back button icon, accessibility text, and back button options of the title bar.

> **NOTE**
>
> The [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) object's [fontSize](ts-basic-components-symbolGlyph.md#fontsize) attribute cannot be used to change the icon size, [effectStrategy](ts-basic-components-symbolGlyph.md#effectstrategy) attribute cannot be used to change the animation effect, and [symbolEffect](ts-basic-components-symbolGlyph.md#symboleffect12) attribute cannot be used to change the animation effect type.

**Since**: 26.1.0

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type                                                         | Mandatory | Description                 |
| ------ | ------------------------------------------------------------ | ---- | -------------------- |
| icon  | string&nbsp;\|&nbsp;[PixelMap](../../apis-image-kit/arkts-apis-image-PixelMap.md)&nbsp;\|&nbsp;[Resource](ts-types.md#resource)&nbsp;\|&nbsp;[SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier)  | Yes   | Icon of the back button in the title bar. |
| accessibilityText | [ResourceStr](ts-types.md#resourcestr) | No | Accessibility text for the back button.<br>Default value: **back** when the system language is English. |
| options | Optional<[NavigationBackButtonOptions](ts-basic-components-navigation-sys.md#navigationbackbuttonoptions)> | No | Back button options. The [materialColor](ts-basic-components-navigation-sys.md#navigationbackbuttonoptions) in **options** takes effect only when the overall system material of the title bar (the **systemMaterial** attribute of [NavigationTitleOptions](ts-basic-components-navigation.md#navigationtitleoptions11)) has been set. |

## NavigationBackButtonOptions

Defines the options for the back button.

**Since**: 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**System API**: This is a system API.

<!--Table: 20%; 20%; 8%; 8%; 44%-->
| Name | Type | Read-Only | Optional | Description |
| ------ | ------ | ---- | ---- | ---- |
| materialColor | [ResourceColor](ts-types.md#resourcecolor) | No | Yes | Independent system material color of the back button. It takes effect only when the overall system material of the title bar has been set. Once set, it overrides **materialColor** of the overall system material.<br/>Default value: **undefined**, which means the back button uses **materialColor** of the overall system material of the title bar when this attribute is not set. |

## NavigationMenuItem

Defines the navigation menu item, including the menu icon and menu information.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

<!--Table: 20%; 20%; 8%; 8%; 44%-->
| Name | Type | Read-Only | Optional | Description |
| ------ | ------ | ---- | ---- | ---- |
| materialColor | [ResourceColor](ts-types.md#resourcecolor) | No | Yes | Independent system material color of the menu item. It takes effect only when the overall system material of the title bar has been set. Once set, it overrides **materialColor** of the overall system material.<br/>Default value: **undefined**, which means that the menu item uses **materialColor** of the overall system material of the title bar when this attribute is not set.<br/>**Since**: 26.1.0<br/>**System API**: This is a system API.<br/>**Atomic service API**: This API can be used in atomic services since API version 26.1.0.<br/>**Model restriction**: This API can be used only in the stage model. |

## NavigationTitleOptions

Defines the title bar options.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

<!--Table: 20%; 20%; 8%; 8%; 44%-->
| Name | Type | Read-Only | Optional | Description |
| ------ | ------ | ---- | ---- | ---- |
| vibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Brighten/darken mode of the text and icons in the title bar. If this attribute is not set, the default value is **VibrancyMode.DISABLED**. This feature takes effect only on high- and mid-computing devices and not on low-computing devices. You can query the device computing power through **uiMaterial.getGlobalMaterialLevel**.<br/>**Since**: 26.1.0<br/>**System API**: This is a system API. |

**Example**

```ts
// xxx.ets
import { SymbolGlyphModifier, uiMaterial } from '@kit.ArkUI';

function BuildMenu(): Array<NavigationMenuItem> {
  return [
    {
      value: 'menu1',
      symbolIcon: new SymbolGlyphModifier($r('sys.symbol.ohos_circle'))
    },
    {
      value: 'menu2',
      symbolIcon: new SymbolGlyphModifier($r('sys.symbol.ohos_star'))
    },
  ]
}

@Entry
@Component
struct NavigationVibrancyDemo {
  private stack: NavPathStack = new NavPathStack();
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
    Stack() {
      Navigation(this.stack)
      .width('100%')
      .layoutWeight(1)
      .title({ main: 'Main Title', sub: 'Sub Title' }, {
        systemMaterial: new uiMaterial.ImmersiveMaterial({
          style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
          colorInvert: true,
          interactive: true,
          lightEffect: {}
        }),
        barStyle: BarStyle.STACK,
        // Vibrancy mode is dynamically switched by button
        vibrancyMode: this.vibrancyMode
      })
      .titleMode(NavigationTitleMode.Mini)
      .hideBackButton(false)
      .menus(BuildMenu())
      Button(`Switch VibrancyMode (Current: ${this.getModeName(this.vibrancyMode)})`)
        .margin(10)
        .onClick(() => {
          this.nextMode();
        })
    }
    .width('100%')
    .height('100%')
    .linearGradient({
      direction: GradientDirection.Right,
      colors: [['#C6FFDD', 0.0], ['#FBD786', 0.5], ['#F7797D', 1.0]]
    })
  }
}
```

![navigation-vibrancy-mode.gif](figures/navigation-vibrancy-mode.gif)
