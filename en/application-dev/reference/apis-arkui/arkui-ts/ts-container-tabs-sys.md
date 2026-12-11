# Tabs (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=a1e7bd359928dd1bdaf6a164124ad8c1b285a899 translatedAt=2026-12-10T07:23:04.700Z pushedAt=2026-12-11T06:35:29.771Z nl=1 -->

A container component that switches between content views through tabs, with each tab corresponding to a content view. It is suitable for scenarios that require quick switching between different content views, such as the bottom navigation bar of an application, top tab switching, and sidebar navigation. Using the Tabs component simplifies the implementation of multi-view navigation and improves user switching efficiency.

> **NOTE**
>
> This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.
>
> This topic describes only system APIs provided by the module. For details about its public APIs, see [Tabs](ts-container-tabs.md).

## Attributes

### enableSidebarImmersiveMaterial

enableSidebarImmersiveMaterial(value: Optional\<boolean\>)

Sets whether the sidebar enables immersive material. When this API is not used to set the value, it defaults to false, and the side tab bar uses the original background rendering.

> **NOTE**
>
> - This attribute takes effect only when [barStyle](ts-container-tabs.md#barstyle) is [TabBarStyle](ts-container-tabs.md#tabbarstyle).SIDEBAR or **TabBarStyle.SIDEBAR_ADAPTABLE** and the tab bar is displayed as a sidebar. In other forms, this attribute does not take effect.
> 
> - When set to true, the side tab bar applies the ultra-thick ([ULTRA_THICK](../arkts-apis-uimaterial.md#immersivestyle)) immersive material, which is visually consistent with system components that use immersive system material (such as **Dialog** and **DatePicker**). When set to false or not set, the side tab bar uses the original background rendering.
> 
> - When **barStyle** is **TabBarStyle.SIDEBAR_ADAPTABLE**, the tab bar form switches between the sidebar and the bottom tab bar as the container width changes, and the material is automatically applied and reset with the form.

**Since:** 26.1.0

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | -------- | ---- | ---------- |
| value | Optional\<boolean\> | Yes | Whether the sidebar enables immersive material. The value **true** indicates that the side tab bar applies the immersive material, and **false** indicates that the side tab bar uses the original background rendering. |

## FloatingTabBarStyle

Defines the configuration options for the bottom floating style of the tab bar.

**Since:** 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

<!--Table: 20%; 20%; 8%; 8%; 44%-->
| Name | Type | Read-Only | Optional | Description |
| ------ | ------ | ---- | ---- | ---- |
| vibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode for the text and icons in the selected tab of the tab bar. It takes effect only in bottom floating mode. When this attribute is not set, it defaults to **VibrancyMode.DISABLED**. This feature takes effect only when the device computing power is high or medium, and does not take effect on low-computing-power devices. The device computing power can be queried through uiMaterial.getGlobalMaterialLevel.<br/>**Since:** 26.1.0<br/>**System API:** This API is a system API. |

**Example**

```ts
// xxx.ets
import { SymbolGlyphModifier, uiMaterial } from '@kit.ArkUI';

@Entry
@Component
struct TabsVibrancyExample {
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

  private buildTabBar(normal: Resource, selected: Resource, text: string): BottomTabBarStyle {
    return new BottomTabBarStyle({
      normal: new SymbolGlyphModifier(normal).fontColor([Color.Gray]),
      selected: new SymbolGlyphModifier(selected).fontColor([Color.Blue])
    }, text)
      .labelStyle({
        selectedColor: Color.Blue,
        unselectedColor: Color.Gray
      });
  }

  build() {
    Stack() {
      Tabs({ barPosition: BarPosition.End }) {
        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.folder'), $r('sys.symbol.folder_fill'), 'Blue'))

        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.bell'), $r('sys.symbol.bell_fill'), 'Green'))

        TabContent()
          .tabBar(this.buildTabBar($r('sys.symbol.person'), $r('sys.symbol.person_fill'), 'Orange'))
      }
      .barFloatingStyle({
        adaptToHandedness: true,
        systemMaterial: new uiMaterial.ImmersiveMaterial(
          {
            style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
            applyShadow: true,
            interactive: true,
            lightEffect: { color: Color.White }
          }
        ),
        // Vibrancy mode is dynamically switched by button
        vibrancyMode: this.vibrancyMode
      })
      .barOverlap(true)
      .height('100%')
      Button(`Switch VibrancyMode (Current: ${this.getModeName(this.vibrancyMode)})`)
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

![tabs-vibrancy-mode.gif](figures/tabs-vibrancy-mode.gif)
