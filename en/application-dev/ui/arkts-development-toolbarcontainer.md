# Polymorphic Toolbar (ToolBarContainer)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=52b5946d688f95b5638331de4b4423fabf8a4537 translatedAt=2026-12-22T10:45:58.547Z pushedAt=2026-12-22T10:57:12.313Z nl=1 -->

## Overview

The polymorphic toolbar (ToolBarContainer) is supported since API version 26.1.0. A toolbar displays operation options for the current screen content. It supports displaying icons, text, and custom content, and can adaptively collapse low-priority sub-items into an overflow menu according to the available space. It is applicable to scenarios where a quick operation entry needs to be provided for users.

The polymorphic toolbar (ToolBarContainer) is a unified container that hosts operation items and custom content. It overlays one or more toolbars above the business content. A toolbar can dock to any of the four edges or four corners of the container, and supports three forms (fixed state, floating state, and minimized), as well as interaction capabilities such as drag-to-snap and operation-follows-finger. This component is implemented based on [State Management (V2)](state-management/arkts-state-management-overview.md). Toolbar sub-items and toolbar styles reuse the capabilities provided by [ToolBarV2](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md). For details about usage, see [ToolBarContainer API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md).

The polymorphic toolbar consists of three layers: the container (ToolBarContainer), the toolbar (ToolBarConfigs), and the toolbar item (AdvancedToolBarV2Item). The container hosts the business content and overlays toolbars above it. Each toolbar independently configures its sub-item list, dock position, and floating behavior. Toolbar items reuse the capabilities of ToolBarV2 and support placement area, display priority, grouping, and title configuration.

## Choosing an Appropriate Toolbar

When a page needs an operation bar at the top, bottom, or side, and needs to flexibly switch between different dock positions, the polymorphic toolbar (ToolBarContainer) is recommended. It supports advanced interaction capabilities such as multiple toolbars coexisting, drag-to-snap, and minimized floating ball, and is suitable for scenarios such as content reading and editing where the toolbar needs to flexibly yield space. If only a simple fixed operation bar is needed, [ToolBarV2](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md) can be used.

The following table compares the capabilities of the polymorphic toolbar and ToolBarV2.

| Comparison Dimension | Polymorphic Toolbar (ToolBarContainer) | ToolBarV2 (Independent Toolbar) |
| -------- | ---------------------- | ---------------- |
| Basic Capabilities | Basic capabilities such as toolbar style customization, sub-item rendering, grouping, title, and overflow menu are consistent with ToolBarV2, and are all configured uniformly through [AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier) and [AdvancedToolBarV2Item](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item). | Same as the left column. |
| Form | Fixed state, floating state, minimized floating ball. | Fixed state. |
| Dock position | Four edges and four corners, with drag-to-switch supported. | Fixed within the page. |
| Multiple toolbars | Supports up to 4 toolbars coexisting. | Single toolbar. |
| Content avoidance | Supports edge-by-edge avoidance strategy. | Not supported. |
| Finger-following operation | Supports operation-follows-finger in single-toolbar scenarios. | Not supported. |
| Slide-to-hide | Supports slide-to-hide. | Not supported. |
| Applicable Scenarios | Scenarios such as reading and editing that require flexible space accommodation. For example, in reading applications, users need the toolbar to switch between the bottom and the side, or to minimize to a floating ball when scrolling to maximize the content display area. | Simple fixed operation bar scenarios, where the toolbar needs to be fixed at the bottom without form switching or drag interaction. |

## Constraints

- Supports default devices, tablets, smart screens, and in-vehicle devices. Wearable and Lite Wearable device types are not supported; using it on these devices causes the application to run abnormally.
- The toolbar always docks to an edge or a corner of the container. It does not support staying at an arbitrary position after drag release.
- Supports up to 4 toolbars coexisting. When the number of toolbars is greater than 2, the drag gesture does not take effect.
- Operation-follows-finger takes effect only when there is a single toolbar and the host container width is greater than 600 vp.

## Creating a Polymorphic Toolbar

Create a polymorphic toolbar through the [ToolBarContainer](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md) constructor by passing in a toolbar configuration list and a business content builder (automatically converted from the component's [trailing closure](state-management/arkts-builderparam.md#component-initialization-through-trailing-closure)), and optionally configure container-level parameters. For the complete declaration and description of each parameter, see [ToolBarContainer API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md).

### Creating a Toolbar

The following example uses the [ToolBarContainer](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md) constructor to create a polymorphic toolbar with two groups, demonstrating the combined use of [groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) grouping and the [builder](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) custom sub-item. The toolbar cross-axis length is set to 56 vp through [AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier).

<!-- @[basicUsage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/BasicUsage.ets) -->

``` TypeScript
import {
  ToolBarContainer,
  ToolBarConfigs,
  DockArea,
  ToolBarState,
  AdvancedToolBarV2Item,
  AdvancedToolBarV2Modifier,
  ToolBarV2ItemGroupStyle,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  promptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics,
  ToolBarV2
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct BasicUsage {
  @Local private searchText: string = '';

  // Group 1: edit/delete/share
  @Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
    groupID: 'edit-group',
    groupStyle: new ToolBarV2ItemGroupStyle({
      placement: ToolBarV2ItemPlacement.MAIN,
      space: LengthMetrics.vp(8),
      stateEffect: true
    }),
    action: () => {
      promptAction.showToast({ message: 'Edit' });
    }
  })
  @Local private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    groupID: 'edit-group',
    action: () => {
      promptAction.showToast({ message: 'Delete' });
    }
  })
  @Local private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
    groupID: 'edit-group',
    action: () => {
      promptAction.showToast({ message: 'Share' });
    }
  })

  // Group 2: custom TextInput search
  @Local private searchItem: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Search' }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'search-group',
    groupStyle: new ToolBarV2ItemGroupStyle({
      placement: ToolBarV2ItemPlacement.MAIN,
      padding: { mainAxisStart: LengthMetrics.vp(4), mainAxisEnd: LengthMetrics.vp(4) },
      stateEffect: false
    }),
    itemSize: { width: 100, height: 56 },
    builder: this.searchInputBuilder
  })

  @Builder
  searchInputBuilder() {
    TextInput({ text: this.searchText, placeholder: 'Search' })
      .width('100%')
      .borderRadius(20)
      .backgroundColor($r('sys.color.comp_background_primary'))
      .onChange((value: string) => {
        this.searchText = value;
      })
  }

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [new ToolBarConfigs({
          toolBarList: [this.item1, this.item2, this.item3, this.searchItem],
          initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
          advancedToolBarModifier: new AdvancedToolBarV2Modifier()
            .crossAxisLength(LengthMetrics.vp(56))
        })]
      }) {
        Column() {
          Text('Dual-group toolbar: Action group + Search group')
            .fontSize(20)
            .fontWeight(FontWeight.Bold)
          if (this.searchText.length > 0) {
            Text(`Search content: ${this.searchText}`)
              .fontSize(16)
              .fontColor('#666666')
              .margin({ top: 8 })
          } else {
            Text('Edit/Delete/Share as one group, TextInput search as another')
              .fontSize(14)
              .fontColor('#999999')
              .margin({ top: 8 })
          }
        }
        .width('100%')
        .height('100%')
        .alignItems(HorizontalAlign.Center)
        .justifyContent(FlexAlign.Center)
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#D5D5D5')
  }
}
```

![](figures/toolbarcontainer-guide-basicUsage.jpg)

### Configuring Sub-items and Grouping

Toolbar items use [AdvancedToolBarV2Item](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item), in the same way as in ToolBarV2. Sub-items support configuring content, icon, placement area, display priority, grouping, title, custom content, and so on. For the complete description of each field, see [AdvancedToolBarV2Item API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item).

> **NOTE**
>
> When a sub-item configures titleConfigs, isShowOverflowMenu, and builder at the same time, the rendering priority is: title configuration > overflow menu button > custom content > normal sub-item. After a higher-priority configuration takes effect, lower-priority configurations do not take effect.

Through [titleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams), a sub-item can be configured as the toolbar title carrier (takes effect only in horizontal layout). Through [ToolBarV2TitleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2titleconfigs), the main title and subtitle are configured:

<!-- @[titleConfigs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/TitleAndSubtitle.ets) -->

``` TypeScript
@Local
private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
  content: new ToolBarV2ItemText({ text: 'Title' }),
  placement: ToolBarV2ItemPlacement.MAIN,
  titleConfigs: new ToolBarV2TitleConfigs({
    content: 'Main Title',
    subTitleContent: 'Subtitle content',
    placement: ToolBarV2ItemPlacement.LEADING,
    visible: true,
    style: new ToolBarV2TitleStyle({
      fontSize: LengthMetrics.vp(18),
      fontWeight: FontWeight.Bold,
      minLength: LengthMetrics.vp(48)
    }),
    subTitleStyle: new ToolBarV2TitleStyle({
      fontSize: LengthMetrics.vp(10),
      fontWeight: FontWeight.Regular
    })
  })
})
```

![](figures/toolbarcontainer-guide-titleAndSubTitle.jpg)

Through [groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams), functionally related sub-items are grouped into the same group. Sub-items within a group are rendered as a visual unit and have an independent group container style. The group style is defined by the [groupStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) of the first item in the group (of type [ToolBarV2ItemGroupStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2itemgroupstyle)); the groupStyle of subsequent sub-items in the same group is ignored. For details about grouping rules, see [AdvancedToolBarV2Item API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item).

<!-- @[groupStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ItemGroup.ets) -->

``` TypeScript
@Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
  content: new ToolBarV2ItemText({ text: 'Edit' }),
  icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
  groupID: 'edit-group',
  groupStyle: new ToolBarV2ItemGroupStyle({
    placement: ToolBarV2ItemPlacement.MAIN,
    space: LengthMetrics.vp(8),
    stateEffect: true
  }),
  action: () => {
    promptAction.showToast({ message: 'Edit' });
  }
})
```

![](figures/toolbarcontainer-guide-itemGroup.jpg)

### Style Customization

The main interfaces for style and size customization include [AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier) and [ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs).

- Style cascade merging

   Visual attributes can be configured at three levels: item level ([AdvancedToolBarV2Item](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item) attributes), group level ([ToolBarV2ItemGroupStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2itemgroupstyle)), and toolbar level ([ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)). The effective value takes effect in the priority order of item level > group level > toolbar level. Attributes already configured at the item level are not overridden by attributes of the same name at lower levels. For the configurable field subset and cascade rules at each level, see [ToolBarV2StyleConfigs API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs).

- Overall size

   Through [AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier), dynamically adjust the toolbar's main axis length [mainAxisLength](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#mainaxislength), cross-axis length [crossAxisLength](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#crossaxislength), and layout direction [direction](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#direction) to implement elastic scaling. This method supports chained calls and, when used together with the [style](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#style) method, can adjust size and style simultaneously. The main axis length is the toolbar's size along the layout direction: it is the width in horizontal layout and the height in vertical layout. The cross-axis length is perpendicular to the layout direction. When docking to an edge, the direction is determined by the docking edge: the top and bottom sides are horizontal, and the left and right sides are vertical. When switching the docking edge through [setDock](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#setdock), the direction is adjusted automatically.

   <!-- @[elasticModifier](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/FlexResize.ets) -->

   ``` TypeScript
   advancedToolBarModifier: new AdvancedToolBarV2Modifier()
     .mainAxisLength(LengthMetrics.vp(320))
     .crossAxisLength(LengthMetrics.vp(48))
     .direction(Axis.Horizontal)
   ```

<!--Del-->

- System material (system API)

   The toolbar supports two system material effects. systemBackgroundMaterial sets the system-style material effect. After it is set, it takes over (overrides) the toolbar's visual attributes such as backgroundColor, borderColor, and borderWidth, and the original configuration no longer takes effect. systemMaterialStyle is a simplified system material style, set through the [ToolBarV2MaterialStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2-sys.md#toolbarv2materialstyle) enum. After it is set, borderColor and borderWidth do not take effect. When both are set at the same time, systemBackgroundMaterial takes priority.

   The following example shows how to switch between different immersive system material effects through [systemBackgroundMaterial](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2-sys.md#toolbarv2styleoptions).

   <!-- @[systemMaterial](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/SystemMaterial.ets) -->

   ``` TypeScript
   import {
     ToolBarContainer, ToolBarConfigs, DockArea, ToolBarState,
     AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2StyleConfigs,
     ToolBarV2ItemPlacement, ToolBarV2ItemText,
     promptAction, SymbolGlyphModifier, ToolBarV2SymbolGlyph, LengthMetrics,
     uiMaterial
   } from '@kit.ArkUI';

   @Entry
   @ComponentV2
   struct SystemMaterial {
     @Local private styleIndex: number = 0;
     private styleNames: string[] = ['ULTRA_THIN', 'THIN', 'REGULAR', 'THICK', 'ULTRA_THICK'];
     private immersiveStyles: uiMaterial.ImmersiveStyle[] = [
       uiMaterial.ImmersiveStyle.ULTRA_THIN,
       uiMaterial.ImmersiveStyle.THIN,
       uiMaterial.ImmersiveStyle.REGULAR,
       uiMaterial.ImmersiveStyle.THICK,
       uiMaterial.ImmersiveStyle.ULTRA_THICK,
     ];

     private modifier: AdvancedToolBarV2Modifier = new AdvancedToolBarV2Modifier()
       .crossAxisLength(LengthMetrics.vp(56))
       .style(new ToolBarV2StyleConfigs({
         systemBackgroundMaterial: new uiMaterial.ImmersiveMaterial({
           style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
           interactive:true,
           lightEffect:{color:undefined}
         }),
         itemSize: { width: 48, height: 48 }
       }));

     @Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'Edit' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
       placement: ToolBarV2ItemPlacement.MAIN,
       isShowText: false,
       action: () => { promptAction.showToast({ message: 'Edit' }); }
     })
     @Local private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'Delete' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
       placement: ToolBarV2ItemPlacement.MAIN,
       isShowText: false,
       action: () => { promptAction.showToast({ message: 'Delete' }); }
     })
     @Local private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'Share' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
       placement: ToolBarV2ItemPlacement.MAIN,
       isShowText: false,
       action: () => { promptAction.showToast({ message: 'Share' }); }
     })
     @Local private item4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'More' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
       placement: ToolBarV2ItemPlacement.TRAILING,
       isShowText: false,
       isShowOverflowMenu: true
     })

     @Builder
     toolbardemo(){
       ToolBarContainer({
         toolbars: [new ToolBarConfigs({
           toolBarList: [this.item1, this.item2, this.item3, this.item4],
           initialParams: { dockArea: DockArea.BOTTOM, state: ToolBarState.FIXED },
           advancedToolBarModifier: this.modifier
         })]
       }) {
         Column({ space: 16 }) {
           Text('System Material Toolbar (systemBackgroundMaterial)')
             .fontSize(20)
             .fontWeight(FontWeight.Bold)

           Text(`Current material: ${this.styleNames[this.styleIndex]}`)
             .fontSize(16)
             .fontColor('#333333')

           Column({ space: 8 }) {
             ForEach(this.styleNames, (name: string, index: number) => {
               Button(`${name}`)
                 .fontSize(13)
                 .width('80%')
                 .onClick(() => {
                   this.styleIndex = index;
                   this.modifier.style(new ToolBarV2StyleConfigs({
                     systemBackgroundMaterial: new uiMaterial.ImmersiveMaterial({
                       style: this.immersiveStyles[index]
                     }),
                     itemSize: { width: 48, height: 48 }
                   }));
                 })
             }, (name: string, index: number) => `${index}`)
           }
         }
         .width('100%')
         .height('100%')
         .alignItems(HorizontalAlign.Center)
         .justifyContent(FlexAlign.Center)
       }
     }
     build() {
       Stack() {
         Navigation().title({builder:this.toolbardemo,height:'100%'})
       }
       .width('100%')
       .height('100%')
       .backgroundColor('#FAF8F0')
     }
   }
   ```

   ![](figures/toolbarcontainer-guide-systemMaterial.jpg)

<!--DelEnd-->

- Sub-item size

   Through [itemSize](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions), control the size of toolbar sub-items. Its axial semantics change with the layout direction: the "width" of itemSize always refers to the size in the horizontal direction, and the "height" always refers to the size in the vertical direction. When the layout direction switches, the toolbar automatically swaps width and height. For the width, height, and default values in each layout direction, see [ToolBarV2StyleConfigs API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs).

- Padding

   The padding of independent toolbar items is configured through [ToolBarV2PaddingOptions](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions). Along the main axis direction, the padding at both ends is set through [mainAxisStart](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions) and [mainAxisEnd](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions), with each end configured independently. For its axial semantics and default values, see [ToolBarV2PaddingOptions API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions).

- Border and background

   Through [ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs), configure the border width [borderWidth](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions), border color [borderColor](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions), corner radius [borderRadius](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions) (defaults to half of the cross-axis length, that is, a capsule shape), background blur, background color, pressed state, and group spacing. For the default value and value range of each attribute, see [ToolBarV2StyleConfigs API Reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs). The following example demonstrates style configurations such as background blur, pressed state, group spacing, rounded border, and padding.

   <!-- @[stylePadding](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/StyleCustomization.ets) -->

   ``` TypeScript
   .style(new ToolBarV2StyleConfigs({
     backgroundBlurStyle: BlurStyle.COMPONENT_THICK,
     stateEffect: true,
     groupSpace: LengthMetrics.vp(16),
     borderRadius: LengthMetrics.vp(24),
     borderWidth: LengthMetrics.vp(1),
     padding: { mainAxisStart: LengthMetrics.vp(12), mainAxisEnd: LengthMetrics.vp(12) },
     fontSize: LengthMetrics.vp(14),
     itemSize: { width: 48, height: 40 }
   }))
   ```

- Separator

   Through the sub-item-level attribute [isShowSeparator](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams), control the display of the separator. When set to true, a separator is displayed after this sub-item. No separator is displayed after the last sub-item of the toolbar, regardless of whether this attribute is true.

   <!-- @[separator](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/StyleCustomization.ets) -->

   ``` TypeScript
   @Local
   private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
     content: new ToolBarV2ItemText({ text: 'Share' }),
     icon: new ToolBarV2SymbolGlyph(
       { normal: new SymbolGlyphModifier($r('sys.symbol.arrow_up_left_and_arrow_down_right')) }),
     placement: ToolBarV2ItemPlacement.MAIN,
     isShowSeparator: true,
     action: () => {
       promptAction.showToast({ message: 'Share' });
     }
   })
   @Local
   private item4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
     content: new ToolBarV2ItemText({ text: 'More' }),
     icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
     placement: ToolBarV2ItemPlacement.TRAILING,
     action: () => {
       promptAction.showToast({ message: 'More' });
     }
   })

   ```

## Adaptation and Avoidance

The polymorphic toolbar can adaptively adjust sub-item display according to the available space and perform avoidance on the business content to prevent the toolbar from obscuring key content: when space is insufficient, sub-items are collapsed into the overflow menu by priority; the layout relationship between the business content and the toolbar is controlled through the avoidance strategy.

### Priority and Overflow

When toolbar space is insufficient, the collapse order of sub-items is controlled by [displayPriority](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams). Sub-items with lower priority are collapsed into the overflow menu first:

1. The smaller the displayPriority value, the earlier the sub-item is collapsed into the overflow menu.
2. Sub-items with displayPriority of 0 are always collapsed into the overflow menu.
3. Collapsed sub-items are placed into the overflow menu, which can be opened for viewing through a sub-item placed at the TRAILING position with [isShowOverflowMenu](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) set.
4. The toolbar title [titleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) does not participate in collapsing. When space is insufficient, the title width is compressed first to the minimum value specified by minLength.

The following example uses [displayPriority](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) to set different priorities for sub-items in the same group, and dynamically adjusts the toolbar [mainAxisLength](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#mainaxislength) to demonstrate the linkage effect between collapsing and the overflow menu.

<!-- @[priorityAndOverflow](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/PriorityAndOverflow.ets) -->

``` TypeScript
import {
  ToolBarContainer, ToolBarConfigs, DockArea, ToolBarState,
  AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2StyleConfigs,
  ToolBarV2ItemPlacement, ToolBarV2ItemText, ToolBarV2ItemGroupStyle,
  promptAction, SymbolGlyphModifier, ToolBarV2SymbolGlyph, LengthMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct PriorityAndOverflow {
  private modifier: AdvancedToolBarV2Modifier = new AdvancedToolBarV2Modifier()
    .mainAxisLength(LengthMetrics.vp(300))
    .crossAxisLength(LengthMetrics.vp(48))
    .style(new ToolBarV2StyleConfigs({
      itemSize: { width: 40, height: 40 }
    }));

  @Local private currentWidth: number = 360;

  @Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    groupStyle: new ToolBarV2ItemGroupStyle({
      placement: ToolBarV2ItemPlacement.MAIN,
      space: LengthMetrics.vp(8),
      stateEffect: true
    }),
    isShowText: false,
    displayPriority: 10,
    action: () => { promptAction.showToast({ message: 'Favorite (Priority 10 · folds last)' }); }
  })
  @Local private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    displayPriority: 5,
    action: () => { promptAction.showToast({ message: 'Edit (Priority 5)' }); }
  })
  @Local private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    displayPriority: 1,
    action: () => { promptAction.showToast({ message: 'Share (Priority 1 · folds first)' }); }
  })
  @Local private item4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    displayPriority: 3,
    action: () => { promptAction.showToast({ message: 'Delete (Priority 3)' }); }
  })
  @Local private item5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Settings' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.gearshape')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    displayPriority: 0,
    action: () => { promptAction.showToast({ message: 'Settings (Priority 0 · always collapsed)' }); }
  })
  @Local private item6: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    groupID: 'actions',
    isShowText: false,
    isShowOverflowMenu: true
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [new ToolBarConfigs({
          toolBarList: [this.item1, this.item2, this.item3, this.item4, this.item5, this.item6],
          initialParams: { dockArea: DockArea.BOTTOM, state: ToolBarState.FIXED },
          advancedToolBarModifier: this.modifier
        })]
      }) {
        Column({ space: 16 }) {
          Text('Priority and Overflow Menu')
            .fontSize(20)
            .fontWeight(FontWeight.Bold)

          Row({ space: 12 }) {
            Button('Narrow -60vp')
              .fontSize(14)
              .onClick(() => {
                this.currentWidth = Math.max(120, this.currentWidth - 60);
                this.modifier.mainAxisLength(LengthMetrics.vp(this.currentWidth));
              })
            Text(`${this.currentWidth}vp`)
              .fontSize(18)
              .fontWeight(FontWeight.Bold)
              .width(90)
              .textAlign(TextAlign.Center)
            Button('Widen +60vp')
              .fontSize(14)
              .onClick(() => {
                this.currentWidth = Math.min(600, this.currentWidth + 60);
                this.modifier.mainAxisLength(LengthMetrics.vp(this.currentWidth));
              })
          }

        }
        .width('100%')
        .height('100%')
        .alignItems(HorizontalAlign.Center)
        .justifyContent(FlexAlign.Center)
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#D5D5D5')
  }
}
```
![Priority and overflow menu example](figures/toolbarcontainer-guide-priorityAndOverflow.gif)

Set the style of the overflow menu through the [overflowMenuStyle()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#overflowmenustyle) method. [ToolBarV2OverflowMenuStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2overflowmenustyle) supports configuring font, font color, corner radius, menu item separator, and menu item group separator.

<!-- @[overflowMenuStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/OverflowMenuStyle.ets) -->

``` TypeScript
advancedToolBarModifier: new AdvancedToolBarV2Modifier()
  .overflowMenuStyle({ radius: 16 })
```

![](figures/toolbarcontainer-guide-overflowMenuStyle.jpg)

### Content Avoidance

The polymorphic toolbar provides an edge-by-edge avoidance strategy through [ToolBarSafeAreaOptions](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarsafeareaoptions) to control the layout relationship between business content and the toolbar. The differences among the three avoidance modes are as follows.

| Avoidance Mode | Description | Applicable Scenarios |
| -------- | ---- | -------- |
| NONE | No avoidance is performed, and the toolbar overlays the business content. | When the toolbar is in the floating state or minimized. |
| PADDING | Uses padding so that both the business content and the background avoid the toolbar area. | When the toolbar is fixed at the edge and the content must be fully visible. |
| SAFEAREA_PADDING | Uses safe area padding so that the interactive content avoids the toolbar, while the background can extend below the toolbar. | Scenarios that require an immersive background effect. |

> **NOTE**
>
> - Avoidance takes effect only for toolbars in the FLOATING and FIXED states. A toolbar in the MINIMIZED state is avoided through a layout placeholder, and the safeArea configuration is ignored.
> - The four edges can be configured with different strategies independently, and only one strategy is applied to the same edge.
> - Avoidance amount calculation formula: dockOffset + spacing between the toolbar and the container + toolbar cross-axis length.
> - During the drag process, the avoidance amount is frozen and keeps the value at the moment the drag starts. It is recalculated once after release and snapping.
> - In the multiple-toolbar scenario, all toolbars in the FLOATING/FIXED states participate in avoidance calculation, and the maximum value is taken edge by edge.

When the [SAFEAREA_PADDING](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarsafeareamode) mode is used, the interactive area of the business content automatically avoids the toolbar. Meanwhile, the background node can extend below the toolbar by setting [LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15) and [ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20), achieving an immersive visual effect.

For the specific configuration and effect of the avoidance strategy, see [Example 2 (ToolBarSafeAreaMode avoidance strategy and background extension)](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#example-2-implementing-the-toolbarsafeareamode-avoidance-strategy-and-background-extension).

## Switching Toolbar Forms

The toolbar supports switching among three forms: fixed state, floating state, and minimized state. The switching methods include the imperative methods of [ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller) (calls) and gesture interaction (drag corner snap auto-collapse). Multiple toolbars are applicable to scenarios where operation entries need to be displayed at different positions simultaneously.

Configure the spacing between multiple toolbars through the [gutter](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) attribute of [ToolBarContainerConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontainerconfigs). By default, it is adaptively adjusted according to the container width.

<!-- @[gutter](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MultiToolBar.ets) -->

```ts
containerConfigs: new ToolBarContainerConfigs({
  gutter: LengthMetrics.vp(16),
  dockOffset: {
    top: LengthMetrics.vp(16),
    bottom: LengthMetrics.vp(16),
    left: LengthMetrics.vp(12),
    right: LengthMetrics.vp(12)
  },
  safeArea: { top: ToolBarSafeAreaMode.PADDING, bottom: ToolBarSafeAreaMode.PADDING }
})
```

The following example creates dual toolbars on the right side and bottom, demonstrating multiple toolbars coexisting and the container-level configuration of [gutter](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) spacing, [dockOffset](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) offset, and [safeArea](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) avoidance.

<!-- @[multiToolBar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MultiToolBar.ets) -->

```ts
import {
  ToolBarContainer,
  ToolBarConfigs,
  ToolBarContainerConfigs,
  DockArea,
  ToolBarState,
  ToolBarSafeAreaMode,
  AdvancedToolBarV2Item,
  AdvancedToolBarV2Modifier,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  ToolBarV2TitleConfigs,
  promptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics,
  ToolBarV2ItemImage
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct MultiToolBar {
  @Local
  private topItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Copy' }),
    icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_copy') }),
    isShowText: false,
    groupID: 'edit',
    action: () => {
      promptAction.showToast({ message: 'Copy' });
    }
  })
  @Local
  private topItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Cut' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
    isShowText: false,
    groupID: 'edit',
    action: () => {
      promptAction.showToast({ message: 'Cut' });
    }
  })

  @Local
  private topItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'More' });
    }
  })
  @Local
  private bottomItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    groupID: 'edit-group',
    action: () => {
      promptAction.showToast({ message: 'Fav' });
    }
  })
  @Local
  private bottomItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph(
      { normal: new SymbolGlyphModifier($r('sys.symbol.arrow_up_left_and_arrow_down_right')) }),
    groupID: 'edit-group',
    action: () => {
      promptAction.showToast({ message: 'Share' });
    }
  })
  @Local
  private bottomItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    action: () => {
      promptAction.showToast({ message: 'Delete' });
    }
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [
          new ToolBarConfigs({
            toolBarList: [this.topItem1, this.topItem2, this.topItem3],
            initialParams: { dockArea: DockArea.RIGHT },
          }),
          new ToolBarConfigs({
            toolBarList: [this.bottomItem1, this.bottomItem2, this.bottomItem3],
            initialParams: { dockArea: DockArea.BOTTOM },
          })
        ],
        containerConfigs: new ToolBarContainerConfigs({
          gutter: LengthMetrics.vp(16),
          dockOffset: {
            top: LengthMetrics.vp(16),
            bottom: LengthMetrics.vp(16),
            left: LengthMetrics.vp(12),
            right: LengthMetrics.vp(12)
          },
          safeArea: { top: ToolBarSafeAreaMode.PADDING, bottom: ToolBarSafeAreaMode.PADDING }
        })
      }) {
        Column() {
        }
        .width('100%')
        .height('100%')
        .alignItems(HorizontalAlign.Center)
        .justifyContent(FlexAlign.Center)
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#D5D5D5')
  }
}
```

![Multiple toolbar collaboration example](figures/toolbarcontainer-guide-multiToolBar.gif)

### Controller and Callbacks

The polymorphic toolbar provides imperative control and callback listening capabilities through ToolBarController and ToolBarCallbacks. You can actively switch the toolbar state and dock position, and listen for state changes and the drag process.

[ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller) provides imperative APIs for actively switching the toolbar state and dock position in code. The controller instance is held by you and passed to the controller field of [ToolBarConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarconfigs). The controller silently ignores invalid commands, neither triggering callbacks nor throwing exceptions.

``` TypeScript
private controller = new ToolBarController();

new ToolBarConfigs({
  toolBarList: [...],
  initialParams: { dockArea: DockArea.BOTTOM },
  controller: this.controller
})
```

| API | Description | Effective Condition |
| ---- | ---- | -------- |
| pin() | Switches to the FIXED state. | FLOATING or MINIMIZED state. |
| unpin() | Switches to the FLOATING state. | FIXED state. |
| minimize() | Switches to the MINIMIZED state. | FLOATING state. |
| restore() | Restores from MINIMIZED to FLOATING. | MINIMIZED state. |
| setDock(area, direction?) | Sets the dock position and direction. | Any state, not restricted by dockAreas. |
| getState() | Queries the current state. | - |
| getDockArea() | Queries the current dock position. | - |
| getDirection() | Queries the current layout direction. | - |

> **NOTE**
>
> setDock is not restricted by the dockAreas configuration of [ToolBarFloatingConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarfloatingconfigs) and can dock to any position. When docking to an edge, the direction parameter is ignored, and the layout direction is determined by the docking edge. When neither the target position nor the direction changes, the onDock callback is not triggered.

Listen for the toolbar state changes and the drag process through [ToolBarCallbacks](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcallbacks). All callbacks are optional.

> **NOTE**
>
> - onDock is triggered only when the dock position or direction actually changes. Recalibration caused by rebound or container size changes does not trigger it.
> - onStateChange is triggered only when the logical state is successfully switched. Invalid or duplicate commands do not trigger it.
> - onDragEnd does not provide the release coordinates. The final docking result is queried through getDockArea() and getDirection().

<!-- @[callbacks](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/FloatingAndPin.ets) -->

``` TypeScript
callbacks: {
  onDock: (area: DockArea, direction: Axis) => {
    this.callbackLog = `onDock: area=${area}, direction=${direction}`;
  },
  onDragStart: () => {
    this.callbackLog = 'onDragStart: Drag started';
  },
  onDrag: (x: number, y: number) => {
    this.callbackLog = `onDrag: x=${Math.round(x)}, y=${Math.round(y)}`;
  },
  onDragEnd: () => {
    this.callbackLog = 'onDragEnd: Drag ended';
  },
  onStateChange: (state: ToolBarState) => {
    this.callbackLog = `onStateChange: ${state}`;
  }
}
```

### Form Switching

Switching among the three states is triggered through the imperative methods of [ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller), and can also be triggered automatically by dragging to a corner to dock to minimize. The state transition guard matrix (the effect of each command in each state) is as follows.

| Operation | FIXED | FLOATING | MINIMIZED |
| ---- | ----- | -------- | --------- |
| pin() | Silently ignored. | Switches to FIXED. | Switches to FIXED. |
| unpin() | Switches to FLOATING. | Silently ignored. | Silently ignored. |
| minimize() | Silently ignored. | Switches to MINIMIZED. | Silently ignored. |
| restore() | Silently ignored. | Silently ignored. | Switches to FLOATING. |
| setDock() | Takes effect. | Takes effect. | Takes effect (floating ball repositioning). |

The following example demonstrates switching the toolbar between the fixed and floating states through [pin()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#pin) and [unpin()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#unpin) of [ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller).

<!-- @[pinUnpin](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/FloatingAndPin.ets) -->

``` TypeScript
private controller = new ToolBarController();

private togglePin(): void {
  if (this.controller.getState() === ToolBarState.FLOATING) {
    this.controller.pin();
    this.item1.state = ToolBarV2ItemState.ACTIVATE;
  } else {
    this.controller.unpin();
    this.item1.state = ToolBarV2ItemState.ENABLE;
  }
}
```

![Floating and fixed form switching example](figures/toolbarcontainer-guide-floatingAndPin.gif)

The toolbar supports minimizing to a floating ball and restoring to expand. Use the [minimize()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#minimize) method of [ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller) to minimize the floating toolbar to a floating ball and release page space. The content of the minimized floating ball is configured through [ToolBarMinimizeConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarminimizeconfigs), which supports custom icons, text, size, and fully custom content. When no icon is configured, one is automatically selected from the sub-item icons. The floating ball supports dragging and can be restored to expand through the [restore()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#restore) method. For the complete description of each configuration item, see [ToolBarMinimizeConfigs API reference](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarminimizeconfigs).

<!-- @[minimizeConfigs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MinimizeFloat.ets) -->

``` TypeScript
floatingConfigs: new ToolBarFloatingConfigs({
  minimizeConfigs: new ToolBarMinimizeConfigs({
    icon: $r('sys.symbol.gearshape'),
    text: 'Tool',
    buoySize: LengthMetrics.vp(56),
    iconSize: LengthMetrics.vp(24)
  })
})
```

<!-- @[minimizeRestore](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MinimizeFloat.ets) -->

``` TypeScript
Button('minimize()')
  .onClick(() => { this.controller.minimize(); })
  .margin(8)
Button('restore()')
  .onClick(() => { this.controller.restore(); })
  .margin(8)
```

![Minimize and restore example](figures/toolbarcontainer-guide-minimizeConfigs.gif)

## Configuring Floating State Interaction

### Operation Follows Finger

Enable operation follows finger through the [adaptToHandedness](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) attribute of [ToolBarContainerConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontainerconfigs). Operation follows finger means that the toolbar adjusts its dock position according to the operating hand (left or right) when the user taps.

- When docked to the left or right side, the toolbar adjusts to the side corresponding to the operating hand.
- When docked horizontally, the toolbar adjusts to the adjacent corner of the edge corresponding to the operating hand.

The operation-follows-finger feature takes effect only when the container width is greater than 600vp and there is only one toolbar in the container. [adaptToHandedness](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) is set through the [HandednessAdaptationMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#handednessadaptationmode) enum, and the default value is NONE.

<!-- @[adaptToHandedness](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/HandednessAdaptation.ets) -->

``` TypeScript
containerConfigs: new ToolBarContainerConfigs({
  adaptToHandedness: HandednessAdaptationMode.DEFAULT
})
```

![Operation follows finger example](figures/toolbarcontainer-guide-adaptToHandedness.gif)

### Four-Side Snapping

After a floating-state toolbar is dragged and released, it automatically snaps to the nearest allowed docking hot zone. When dockAreas is not configured, the toolbar can dock to all edges and corners by default, and it switches to the minimized state by default when released to a corner. For the related default behavior, see the drag performance of the bottom toolbar in the [immersive reading](#toolbar-auto-collapse-for-immersive-reading) and [memo editing](#toolbar-four-side-snapping-for-memo-editing) scenarios.

To customize the edges and corners allowed for docking, configure the set of allowed docking hot zones through the dockAreas attribute of [ToolBarFloatingConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarfloatingconfigs).

<!-- @[dockAreas](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/DockSnap.ets) -->

``` TypeScript
floatingConfigs: new ToolBarFloatingConfigs({
  dockAreas: [
    DockArea.TOP, DockArea.BOTTOM, DockArea.LEFT, DockArea.RIGHT,
    DockArea.TOP_LEFT, DockArea.TOP_RIGHT,
    DockArea.BOTTOM_LEFT, DockArea.BOTTOM_RIGHT
  ],
  cornerMode: DockCornerMode.EXPAND
})
```

![Four-side snapping example](figures/toolbarcontainer-guide-dockAreas.gif)

When the toolbar is dragged and released to a corner area, the behavior is determined by the [cornerMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarfloatingoptions) configuration.
- DockCornerMode.MINIMIZE: default behavior. After release to a corner, the toolbar switches to the minimized state.
- DockCornerMode.EXPAND: after release to a corner, the toolbar remains expanded and docks to the corner.

The snapping rules are as follows.

- Docking does not change the state machine: after drag release and snap, the toolbar remains in the FLOATING state, and only the dock position changes.
- Hot zone occupancy arbitration: a hot zone can dock only one toolbar at a time. When a toolbar is dragged and released to an occupied hot zone, it silently rebounds to the starting position without triggering callbacks.
- Same-direction expansion mutual exclusion: when an edge already has an expanded toolbar, that edge and its two adjacent corners do not allow a second expanded toolbar of the same direction to dock.
- Rebound rule: the toolbar always docks to a DockArea and does not stay at the release position. When no qualified hot zone exists at the release position, it rebounds to the drag starting position.
- Imperative docking is not restricted: when the dock position is set through controller.setDock(), it is not restricted by the dockAreas configuration or hot zone occupancy.

> **NOTE**
>
> The visual form during the drag process is a temporary minimized floating ball and does not enter the state machine. ToolBarState keeps the state before the drag. The drag path updates the position frame by frame without animation; the snap animation is used after release.

### Slide-to-Hide

The polymorphic toolbar has a built-in scroll-to-hide capability. Through [ToolBarScrollController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md), it automatically follows the scroll events of the external scrollable component to control the toolbar visibility, without the need to implement the show/hide logic yourself. You only need to delegate the callbacks of the external scrollable component to the controller.

The toolbar supports the following five [ToolBarHideMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md) scroll-to-hide modes.

| Mode | Description | Applicable Scenarios |
| ---- | ---- | -------- |
| DEFAULT | Does not follow scrolling to hide/show. | Fixed toolbar. |
| SCROLL_UP | Hides the toolbar when the content scrolls up. | Releases space when browsing content downward. |
| SCROLL_DOWN | Hides the toolbar when the content scrolls down. | Releases space when browsing content upward. |
| SCROLL_UP_WITHMINI | Same as SCROLL_UP, and also supports hiding the minimized toolbar. | The minimized floating ball also needs to follow hiding. |
| SCROLL_DOWN_WITHMINI | Same as SCROLL_DOWN, and also supports hiding the minimized toolbar. | The minimized floating ball also needs to follow hiding. |

ToolBarScrollController inherits from [ToolBarHideController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md), which provides the basic [hide()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md)/[show()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md)/[getVisibility()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md) methods for imperatively controlling the toolbar visibility.

Pass ToolBarScrollController to the [hideController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarparams) field of ToolBarConfigs, and associate it with the Scroller of the external scrollable component to implement slide-to-hide.

<!-- @[scrollController](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ScrollHide.ets) -->

``` TypeScript
private scroller: Scroller = new Scroller();
private scrollController: ToolBarScrollController =
  new ToolBarScrollController(ToolBarHideMode.SCROLL_UP, this.scroller);

private listItems: string[] = this.buildListItems();

private buildListItems(): string[] {
  let items: string[] = [];
  for (let i = 1; i <= 40; i++) {
    items.push(`List item ${i}`);
  }
  return items;
}

build() {
  Stack() {
    ToolBarContainer({
      toolbars: [new ToolBarConfigs({
        toolBarList: [
          new AdvancedToolBarV2Item({
            content: new ToolBarV2ItemText({ text: 'Edit' }),
            icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
            groupID: 'main',
            placement: ToolBarV2ItemPlacement.MAIN,
            action: () => { promptAction.showToast({ message: 'Edit' }); }
          }),
          new AdvancedToolBarV2Item({
            content: new ToolBarV2ItemText({ text: 'Delete' }),
            icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
            groupID: 'main',
            placement: ToolBarV2ItemPlacement.MAIN,
            action: () => { promptAction.showToast({ message: 'Delete' }); }
          }),
          new AdvancedToolBarV2Item({
            content: new ToolBarV2ItemText({ text: 'Save' }),
            icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.save')) }),
            groupID: 'main',
            placement: ToolBarV2ItemPlacement.MAIN,
            action: () => { promptAction.showToast({ message: 'Save' }); }
          })
        ],
        initialParams: { dockArea: DockArea.BOTTOM, state: ToolBarState.FIXED },
        advancedToolBarModifier: new AdvancedToolBarV2Modifier(),
        hideController: this.scrollController
```

The scrollable component in the business content needs to pass the same Scroller to ToolBarScrollController and delegate the scroll callbacks to the controller.

<!-- @[listScrollCallbacks](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ScrollHide.ets) -->

``` TypeScript
Scroll(this.scroller) {
  Column() {
    ForEach(this.listItems, (item: string) => {
      Text(item)
        .fontSize(14)
        .padding({ top: 16, bottom: 16, left: 16 })
        .width('100%')
        .backgroundColor('#FFFFFF')
        .borderRadius(8)
        .margin({ bottom: 8 })
    }, (item: string) => item)
  }
  .padding({ left: 12, right: 12 })
}
.width('100%')
.layoutWeight(1)
.scrollBar(BarState.Auto)
.onWillScroll((xOffset: number, yOffset: number, scrollState: ScrollState, scrollSource: ScrollSource) => {
  this.scrollController.onWillScroll(yOffset, scrollState, scrollSource);
})
.onScrollStop(() => {
  this.scrollController.onScrollStop();
})
.onScrollEdge((edge: Edge) => {
  this.scrollController.onScrollEdge(edge);
})
```

![Slide-to-hide example](figures/toolbarcontainer-guide-scrollHide.gif)

> **NOTE**
>
> - hideOffsetThreshold defaults to 56vp. Hiding/showing is triggered only when the scroll exceeds this threshold.
> - In the SCROLL_UP_WITHMINI and SCROLL_DOWN_WITHMINI modes, the minimized floating ball also follows hiding.
> - If only imperative show/hide is needed without following scrolling, use the hide() and show() methods of ToolBarHideController directly.

### Elastic Scaling

Use the [resizeConfigs()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md) method to set the elastic scaling mode of the LEADING, MAIN, and TRAILING areas of the toolbar. The [ToolBarV2ResizeMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md) enum defines four modes.

| Mode | Description |
| ---- | ---- |
| NONE | Default value. Elastic scaling is not enabled. |
| ENABLED | When enabled, all scalable sides of the area participate in scaling. |
| START_PREFERRED | When both sides allow elastic scaling, the start side is used preferentially. |
| END_PREFERRED | When both sides allow elastic scaling, the end side is used preferentially. |

<!-- @[resizeConfigs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ResizeConfigs.ets) -->

``` TypeScript
new AdvancedToolBarV2Modifier()
  .mainAxisLength(LengthMetrics.vp(560))
  .crossAxisLength(LengthMetrics.vp(48))
  .direction(Axis.Horizontal)
  .resizeConfigs(new ToolBarV2ResizeConfigs({
    main: ToolBarV2ResizeMode.ENABLED
  }));
```

![Elastic scaling example](figures/toolbarcontainer-guide-resizeConfigs.gif)

In elastic scaling mode, when the toolbar main-axis length is insufficient to accommodate all areas, the areas with elastic scaling enabled are automatically compressed, while the areas not enabled keep a fixed size. The START_PREFERRED and END_PREFERRED modes are used to specify the preferred compression direction when both sides can be scaled.

## Scenario Example

### Toolbar Auto-Collapse for Immersive Reading

In reading applications, users need to maximize the content display area. This scenario combines the dual toolbar with the [Slide-to-Hide](#slide-to-hide) capability. When scrolling up, the toolbar automatically collapses to release reading space. The bottom toolbar supports dragging to a corner to automatically [minimize to a floating ball](#form-switching), further releasing the bottom area. When needed, tap the floating ball to restore and expand it.

<!-- @[autoHideReading](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/AutoHideReading.ets) -->

``` TypeScript
import {
  ToolBarContainer,
  ToolBarConfigs,
  ToolBarContainerConfigs,
  DockArea,
  ToolBarState,
  ToolBarFloatingConfigs,
  ToolBarSafeAreaMode,
  ToolBarHideMode,
  ToolBarScrollController,
  AdvancedToolBarV2Item,
  AdvancedToolBarV2Modifier,
  ToolBarV2StyleConfigs,
  ToolBarV2ItemGroupStyle,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  ToolBarV2TitleConfigs,
  promptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics,
  ColorMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct AutoHideReading {
  private scroller: Scroller = new Scroller();
  private topScrollController: ToolBarScrollController =
    new ToolBarScrollController(ToolBarHideMode.SCROLL_UP, this.scroller);
  private bottomScrollController: ToolBarScrollController =
    new ToolBarScrollController(ToolBarHideMode.SCROLL_UP, this.scroller);
  private times: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
  private paragraphs: string[] = [
    'This article introduces the definition and goals of "develop once, deploy everywhere" (hereafter referred to as "one-deploy"). It provides end-to-end guidance from the perspectives of experience design, page development, and feature development, helping developers quickly build applications that adapt to multiple types of devices. Before application development, developers should consider the multi-device support scenario as comprehensively as possible to avoid major adjustments to the application architecture when adding new device types later.',
  ];

  @Local
  private topItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Back' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.chevron_left')) }),
    placement: ToolBarV2ItemPlacement.LEADING,
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Back' });
    }
  })
  @Local
  private topItemTitle: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Memo 1' }),
    placement: ToolBarV2ItemPlacement.LEADING,
    isShowText: false,
    titleConfigs: new ToolBarV2TitleConfigs({
      content: 'Memo 1',
      placement: ToolBarV2ItemPlacement.LEADING,
      visible: true
    })
  })
  @Local
  private topItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Refresh' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.arrow_clockwise')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Refresh' });
    }
  })
  @Local
  private topItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Purchase' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cart')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Purchase' });
    }
  })
  @Local
  private topItem4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Favorite' });
    }
  })
  @Local
  private topItem5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Bookmark' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.bookmark')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Bookmark' });
    }
  })
  @Local
  private topItem6: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    isShowOverflowMenu: true
  })

  // Bottom toolbar: settings/switch/read aloud/table of contents (a group, intra-group spacing 8vp)
  @Local
  private bottomItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Settings' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.barrage_setting')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    groupStyle: new ToolBarV2ItemGroupStyle({
      space: LengthMetrics.vp(8),
      stateEffect: false
    }),
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Settings' });
    }
  })
  @Local
  private bottomItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Switch' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.arrow_left_arrow_right')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Switch' });
    }
  })
  @Local
  private bottomItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Read Aloud' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.speaker_wave_2_fill')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Read Aloud' });
    }
  })
  @Local
  private bottomItem4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Catalog' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.list_bullet')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => {
      promptAction.showToast({ message: 'Catalog' });
    }
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [
          new ToolBarConfigs({
            toolBarList: [this.topItem1, this.topItemTitle, this.topItem2, this.topItem3, this.topItem4, this.topItem5,
              this.topItem6],
            initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
            floatingConfigs: new ToolBarFloatingConfigs({ draggable: false }),
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              .crossAxisLength(LengthMetrics.vp(40))
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false,
                backgroundColor: ColorMetrics.numeric(0xFAF8F0),
                backgroundBlurStyle: BlurStyle.COMPONENT_ULTRA_THIN
              })),
            hideController: this.topScrollController
          }),
          new ToolBarConfigs({
            toolBarList: [this.bottomItem1, this.bottomItem2, this.bottomItem3, this.bottomItem4],
            initialParams: { dockArea: DockArea.BOTTOM },
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              .crossAxisLength(LengthMetrics.vp(40))
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false,
                backgroundColor: ColorMetrics.numeric(0xFAF8F0),
                backgroundBlurStyle: BlurStyle.COMPONENT_ULTRA_THIN
              })),
            hideController: this.bottomScrollController
          })
        ],
      }) {
        Scroll(this.scroller) {
          Column() {
            Column()
              .width('100%')
              .height(60)
            ForEach(this.times, (round: number) => {
              ForEach(this.paragraphs, (item: string, index: number) => {
                Text(item)
                  .fontSize(16)
                  .lineHeight(28)
                  .padding({ left: 16, right: 16, bottom: 12 })
                  .width('100%')
              }, (item: string, index: number) => `${index}`)
            }, (round: number) => `round-${round}`)
          }
          .width('100%')
          .padding({ top: 16, bottom: 16 })
        }
        .width('100%')
        .height('100%')
        .scrollBar(BarState.Auto)
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
        .onWillScroll((xOffset: number, yOffset: number, scrollState: ScrollState, scrollSource: ScrollSource) => {
          this.topScrollController.onWillScroll(yOffset, scrollState, scrollSource);
          this.bottomScrollController.onWillScroll(yOffset, scrollState, scrollSource);
        })
        .onScrollStop(() => {
          this.topScrollController.onScrollStop();
          this.bottomScrollController.onScrollStop();
        })
        .onScrollEdge((edge: Edge) => {
          this.topScrollController.onScrollEdge(edge);
          this.bottomScrollController.onScrollEdge(edge);
        })
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#FAF8F0')
    .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
  }
}

```

![Immersive reading scenario example](figures/toolbarcontainer-guide-autoHideReading.gif)

In this scenario, the top toolbar docks at TOP to provide navigation and file operations, and the bottom toolbar docks at BOTTOM to provide reading operations. Both are associated with the same [Scroller](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scroller) through [hideController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarparams) to implement linked scroll-to-hide. The toolbar style is configured with a light background and frosted-glass blur through [ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs) to achieve a lightweight visual effect.

### Toolbar Four-Side Snapping for Memo Editing

In the memo editing scenario, users need to flexibly switch between the editing area and the toolbar. This scenario provides a complete set of operation entries through a dual toolbar combination. The bottom edit toolbar groups editing functions into visual groups through [groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams). The top uses the PADDING avoidance of [safeArea](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) to ensure that the editing area is not overlaid by the toolbar.

<!-- @[memoEditor](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MemoEditor.ets) -->

``` TypeScript
import {
  ToolBarContainer, ToolBarConfigs, ToolBarContainerConfigs, DockArea, ToolBarState,
  ToolBarSafeAreaMode,
  AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2StyleConfigs, ToolBarV2ItemGroupStyle,
  ToolBarV2ItemPlacement, ToolBarV2ItemText,
  promptAction, SymbolGlyphModifier, ToolBarV2SymbolGlyph, LengthMetrics,ToolBarFloatingConfigs,
  ColorMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct MemoEditor {
  // Top toolbar: back (leading) + favorite/share/delete/overflow menu (trailing)
  @Local private topItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Back' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.chevron_left')) }),
    placement: ToolBarV2ItemPlacement.LEADING,
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Back' }); }
  })
  @Local private topItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Favorite' }); }
  })
  @Local private topItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Share' }); }
  })
  @Local private topItem4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Delete' }); }
  })
  @Local private topItem5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    isShowOverflowMenu: true
  })

  // Bottom toolbar: edit/insert image/insert attachment/insert table/brush (a group, intra-group spacing 8vp)
  @Local private bottomItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.ai_edit')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    groupStyle: new ToolBarV2ItemGroupStyle({
      space: LengthMetrics.vp(8),
      stateEffect: false
    }),
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Font' }); }
  })
  @Local private bottomItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Insert Image' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.picture')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Insert Image' }); }
  })
  @Local private bottomItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Insert Attachment' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.folder')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Insert Attachment' }); }
  })
  @Local private bottomItem4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Insert Table' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.grid')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Insert Table' }); }
  })
  @Local private bottomItem5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Pencil' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.pencil_tip')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { promptAction.showToast({ message: 'Pencil' }); }
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [
          new ToolBarConfigs({
            toolBarList: [this.topItem1, this.topItem2, this.topItem3, this.topItem4, this.topItem5],
            initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
            floatingConfigs: new ToolBarFloatingConfigs({draggable:false}),
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              .crossAxisLength(LengthMetrics.vp(40))
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false
              }))
          }),
          new ToolBarConfigs({
            toolBarList: [this.bottomItem1, this.bottomItem2, this.bottomItem3, this.bottomItem4, this.bottomItem5],
            initialParams: { dockArea: DockArea.BOTTOM },
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              .crossAxisLength(LengthMetrics.vp(40))
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false
              }))
          })
        ],
        containerConfigs: new ToolBarContainerConfigs({
          safeArea: {
            top: ToolBarSafeAreaMode.PADDING,
          }
        })
      }) {
        Stack() {
          // Content layer: within the PADDING avoidance area
          Column() {
            TextArea({ text: 'Enter memo content here...' })
              .width('100%')
              .layoutWeight(1)
              .fontSize(18)
              .padding(16)
              .backgroundColor('#FAF8F0')
          }
          .width('100%')
          .height('100%')
        }
        .width('100%')
        .height('100%')
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#FAF8F0')
    .expandSafeArea()

  }
}
```

![Memo editing scenario example](figures/toolbarcontainer-guide-memoEditor.gif)

In this scenario, the top toolbar docks at TOP to provide navigation and file operations, and the bottom toolbar docks at BOTTOM. Editing functions are grouped into visual groups through [groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams), with an intra-group spacing of 8vp.

### Host Adaptive Collapse of Toolbar Items

In scenarios with many toolbar sub-items, allocate sub-item areas reasonably through [placement](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams), and combine [groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) grouping with the [isShowOverflowMenu](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) overflow menu so that a single toolbar can accommodate rich operation entries without appearing crowded. The following example creates a top toolbar: the left side places the back key and the [titleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) title, and the PADDING avoidance of [safeArea](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions) ensures that the title area is not overlaid by content. The trailing area places the edit independent item, the editing functions of the `edit-group` group (font, Options, insert table, insert attachment, brush), as well as search, share, and the more overflow menu. When there are many toolbar sub-items, the [isShowOverflowMenu](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams) button in the TRAILING area automatically collapses sub-items with insufficient space.

<!-- @[adaptiveCollapse](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/AdaptiveCollapse.ets) -->

``` TypeScript
import {
  ToolBarContainer,
  ToolBarConfigs,
  ToolBarContainerConfigs,
  DockArea,
  ToolBarState,
  ToolBarFloatingConfigs,
  ToolBarSafeAreaMode,
  ToolBarMinimizeConfigs,
  ToolBarHideMode,
  ToolBarScrollController,
  AdvancedToolBarV2Item,
  AdvancedToolBarV2Modifier,
  ToolBarV2StyleConfigs,
  ToolBarV2ItemGroupStyle,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  ToolBarV2TitleConfigs,
  promptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics,
  ColorMetrics,
  ToolBarV2TitleStyle
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct AdaptiveCollapse {
  private topBar = new ToolBarConfigs({
    toolBarList: [
      // Left: back key
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Back' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.chevron_left')) }),
        placement: ToolBarV2ItemPlacement.LEADING,
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Back' });
        }
      }),
      // Left: title (title + subtitle)
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'File' }),
        placement: ToolBarV2ItemPlacement.LEADING,
        isShowText: false,
        titleConfigs: new ToolBarV2TitleConfigs({
          content: 'File',
          subTitleContent: 'December 5, 2026',
          style: new ToolBarV2TitleStyle({ minLength: LengthMetrics.vp(100) })
        })
      }),
      // Trailing area: edit (independent item)
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Edit' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.ai_edit')) }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Edit' });
        }
      }),
      // Grouped item (group head item, defines groupStyle)
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Font' }),
        icon: new ToolBarV2SymbolGlyph(
          { normal: new SymbolGlyphModifier($r('sys.symbol.doc_text_badge_checkmark_fill')) }),
        groupID: 'edit-group',
        groupStyle: new ToolBarV2ItemGroupStyle({
          space: LengthMetrics.vp(8),
          placement: ToolBarV2ItemPlacement.TRAILING,
          padding: { mainAxisStart: LengthMetrics.vp(4), mainAxisEnd: LengthMetrics.vp(4) },
          stateEffect: false
        }),
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Font' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Options' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.checkmark_circle')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Options' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Insert Table' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.grid')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Insert Table' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Insert Attachment' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.paperclip')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Insert Attachment' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Pencil' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.pencil_tip')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Pencil' });
        }
      }),
      // Right: search
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Search' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.search_things')) }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Search' });
        }
      }),
      // Right: share
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Share' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        action: () => {
          promptAction.showToast({ message: 'Share' });
        }
      }),
      // Right: more menu
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'More' }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        isShowOverflowMenu: true
      })
    ],
    initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
    advancedToolBarModifier: new AdvancedToolBarV2Modifier()
      .crossAxisLength(LengthMetrics.vp(40))
      .style(new ToolBarV2StyleConfigs({
        itemSize: { width: 32, height: 32 },
        stateEffect: false
      }))
  });


  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [this.topBar],
        containerConfigs: new ToolBarContainerConfigs({
          safeArea: {
            top: ToolBarSafeAreaMode.PADDING,
          }
        }),
      }) {
        Grid() {
          ForEach([1, 2, 3, 4, 5, 6, 7, 8, 9], (item: number) => {
            GridItem() {
              Column() {
                Text(`Image${item}`)
                  .fontSize(14)
                  .borderRadius(8)
              }
              .width('100%')
              .height('100%')
              .justifyContent(FlexAlign.Center)
            }
          })
        }
        .columnsTemplate('1fr 1fr 1fr')
        .rowsTemplate('1fr 1fr 1fr')
        .width('100%')
        .height('100%')
        .padding(8)
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#FAF8F0')
    .expandSafeArea()

  }
}
```

![](figures/toolbarcontainer-guide-adaptiveCollapse-step1.jpg)

![](figures/toolbarcontainer-guide-adaptiveCollapse-step2.jpg)

