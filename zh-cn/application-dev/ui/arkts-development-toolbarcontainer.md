# 多态工具栏 (ToolBarContainer)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

多态工具栏（ToolBarContainer）从API版本26.1.0开始支持。工具栏用于展示当前界面内容的操作选项，支持展示图标、文本、自定义内容，并可根据可用空间自适应折叠低优先级子项至溢出菜单，适用于需要为用户提供快速操作入口的场景。

多态工具栏（ToolBarContainer）是承载操作项和自定义内容的统一容器，在业务内容上方覆盖一个或多个工具栏，工具栏可停靠在容器的四条边或四个角，支持固定态、悬浮态、最小化三种形态以及拖拽吸附、操作跟手等交互能力。该组件基于[状态管理（V2）](state-management/arkts-state-management-overview.md)实现，工具栏子项及工具栏样式复用[ToolBarV2](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md)提供的能力，具体用法请参考[ToolBarContainer API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md)。

多态工具栏由容器（ToolBarContainer）、工具栏（ToolBarConfigs）、工具栏项（AdvancedToolBarV2Item）三层层级构成：容器承载业务内容并在其上方覆盖工具栏；每个工具栏独立配置子项列表、停靠位置和悬浮行为；工具栏项复用ToolBarV2的能力，支持放置区域、显示优先级、分组和标题配置。

## 选择合适的工具栏

当页面需要顶部、底部或侧边的操作栏，并且需要在不同停靠位置之间灵活切换时，推荐使用多态工具栏（ToolBarContainer）。其支持多工具栏共存、拖拽吸附、最小化悬浮球等高级交互能力，适合内容浏览、编辑等需要工具栏灵活让位的场景；若只需简单固定的操作栏，可使用[ToolBarV2](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md)。

多态工具栏与ToolBarV2的能力对比如下。

| 对比维度 | 多态工具栏（ToolBarContainer） | ToolBarV2（独立工具栏） |
| -------- | ---------------------- | ---------------- |
| 基础能力 | 工具栏样式定制、子项渲染、分组、标题、溢出菜单等基础能力与ToolBarV2一致，均通过[AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier)和[AdvancedToolBarV2Item](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item)统一配置。 | 同左。 |
| 形态 | 固定态、悬浮态、最小化悬浮球。 | 固定态。 |
| 停靠位置 | 四条边、四个角，支持拖拽切换。 | 固定在页面内。 |
| 多工具栏 | 支持最多4个工具栏共存。 | 单个工具栏。 |
| 内容避让 | 支持逐边避让策略。 | 不支持。 |
| 操作跟手 | 支持单工具栏场景操作跟手。 | 不支持。 |
| 滑动隐藏 | 支持滑动隐藏。 | 不支持。 |
| 适用场景 | 阅读、编辑等需灵活让位的场景。例如阅读类应用中，用户需要工具栏在底部和侧边之间切换，或在滚动时最小化为悬浮球以最大化内容展示区域。 | 简单固定操作栏场景，需要工具栏固定在底部，不需要形态切换和拖拽交互。 |

## 约束与限制

- 支持默认设备、平板、智慧屏、车机；不支持Wearable和Lite Wearable设备类型，在上述设备上使用时应用程序运行异常。
- 工具栏始终停靠在容器的某条边或某个角，不支持拖拽释放后停留在任意位置。
- 最多支持4个工具栏共存；当工具栏数量大于2时，拖拽手势不生效。
- 操作跟手仅在单工具栏且宿主容器宽度大于600vp时生效。

## 创建多态工具栏

通过[ToolBarContainer](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md)构造创建多态工具栏，传入工具栏配置列表和业务内容构建器（由组件的[尾随闭包](state-management/arkts-builderparam.md#尾随闭包初始化组件)自动转换而成），并可选配置容器级参数。各参数的完整声明与说明请参考[ToolBarContainer API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md)。

### 创建工具栏

以下示例通过[ToolBarContainer](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md)构造创建一个双分组多态工具栏，演示[groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)分组与[builder](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)自定义子项的组合使用，工具栏交叉轴长度通过[AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier)设置为56vp。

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
  PromptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct BasicUsage {
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  @Local private searchText: string = '';

  // 第一组：编辑/删除/分享
  @Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
    // 相同groupID的子项为一组
    groupID: 'edit-group',
    // groupStyle.placement为分组放置位置的默认值，分组内子项的placement不生效
    groupStyle: new ToolBarV2ItemGroupStyle({
      placement: ToolBarV2ItemPlacement.MAIN,
      // 分组内子项间距
      space: LengthMetrics.vp(8),
      // 是否显示分组内子项按压态效果
      stateEffect: true
    }),
    action: () => {
      this.promptAction.showToast({ message: 'Edit' });
    }
  })
  @Local private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    groupID: 'edit-group',
    action: () => {
      this.promptAction.showToast({ message: 'Delete' });
    }
  })
  @Local private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
    groupID: 'edit-group',
    action: () => {
      this.promptAction.showToast({ message: 'Share' });
    }
  })

  // 第二组：自定义TextInput搜索
  @Local private searchItem: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Search' }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'search-group',
    groupStyle: new ToolBarV2ItemGroupStyle({
      placement: ToolBarV2ItemPlacement.MAIN,
      // 分组容器主轴内边距
      padding: { mainAxisStart: LengthMetrics.vp(4), mainAxisEnd: LengthMetrics.vp(4) },
      stateEffect: false
    }),
    itemSize: { width: 100, height: 56 },
    // 自定义子项构建函数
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
          // 工具栏子项列表
          toolBarList: [this.item1, this.item2, this.item3, this.searchItem],
          // 初始停靠位置为顶部，固定态
          initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
          // 设置工具栏交叉轴长度为56vp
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

### 配置子项与分组

工具栏项使用[AdvancedToolBarV2Item](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item)，与在ToolBarV2中的使用方式一致。子项支持配置内容、图标、放置区域、显示优先级、分组、标题、自定义内容等，各字段的完整说明请参考[AdvancedToolBarV2Item的属性](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#属性-4)。子项的状态（启用、禁用、激活）通过[ToolBarV2ItemState](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2itemstate)控制，激活态可用于标识当前选中的操作项。

> **说明：**
>
> 当子项同时配置了titleConfigs、isShowOverflowMenu和builder时，渲染优先级为：标题配置 > 溢出菜单按钮 > 自定义内容 > 普通子项。高优先级配置生效后，低优先级配置不生效。

通过[titleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)可将子项配置为工具栏标题载体（仅在水平布局时生效），通过[ToolBarV2TitleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2titleconfigs)配置主标题和副标题：

<!-- @[titleConfigs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/TitleAndSubtitle.ets) -->

``` TypeScript
@Local
private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
  content: new ToolBarV2ItemText({ text: 'Title' }),
  placement: ToolBarV2ItemPlacement.MAIN,
  // 将该子项配置为标题载体，仅在水平布局时生效
  titleConfigs: new ToolBarV2TitleConfigs({
    // 主标题文本
    content: 'Main Title',
    // 副标题文本
    subTitleContent: 'Subtitle content',
    // 标题所在区域
    placement: ToolBarV2ItemPlacement.LEADING,
    visible: true,
    // 主标题样式，minLength为空间不足时标题压缩的最小宽度
    style: new ToolBarV2TitleStyle({
      fontSize: LengthMetrics.vp(18),
      fontWeight: FontWeight.Bold,
      minLength: LengthMetrics.vp(48)
    }),
    // 副标题样式
    subTitleStyle: new ToolBarV2TitleStyle({
      fontSize: LengthMetrics.vp(10),
      fontWeight: FontWeight.Regular
    })
  })
})
```

![](figures/toolbarcontainer-guide-titleAndSubTitle.jpg)

通过[groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)将功能相关的子项归为同一分组，分组内子项作为一个可视单元渲染并拥有独立的分组容器样式。分组样式由组首项的[groupStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)（类型为[ToolBarV2ItemGroupStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2itemgroupstyle)）定义，后续同组子项的groupStyle被忽略。分组规则的详细说明参见[AdvancedToolBarV2Item API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item)。

<!-- @[groupStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ItemGroup.ets) -->

``` TypeScript
@Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
  content: new ToolBarV2ItemText({ text: 'Edit' }),
  icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
  // 相同groupID的子项为一组
  groupID: 'edit-group',
  // groupStyle.placement为分组放置位置的默认值，分组内子项的placement不生效
  groupStyle: new ToolBarV2ItemGroupStyle({
    placement: ToolBarV2ItemPlacement.MAIN,
    space: LengthMetrics.vp(8),
    stateEffect: true
  }),
  action: () => {
    this.promptAction.showToast({ message: 'Edit' });
  }
})
```

![](figures/toolbarcontainer-guide-itemGroup.jpg)

### 样式定制

样式与尺寸定制的主要接口包括[AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier)和[ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)。

- 样式级联合并

   视觉属性可在三个层级配置：项级（[AdvancedToolBarV2Item](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item)属性）、组级（[ToolBarV2ItemGroupStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2itemgroupstyle)）、工具栏级（[ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)）。生效值按项级 > 组级 > 工具栏级的优先级生效，项级已配置的属性不会被下层同名属性覆盖。各层级可配置的字段子集与级联规则详见[ToolBarV2StyleConfigs API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)。

- 整体尺寸

   通过[AdvancedToolBarV2Modifier](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier)动态调整工具栏的主轴长度[mainAxisLength](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#mainaxislength)、交叉轴长度[crossAxisLength](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#crossaxislength)和布局方向[direction](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#direction)，实现弹性伸缩。该方法支持链式调用，与[style](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#style)方法配合可同时调整尺寸和样式。主轴长度为工具栏沿布局方向的尺寸，水平布局时即宽度，垂直布局时即高度；交叉轴长度垂直于布局方向。停靠到边时方向由停靠边确定，上下两侧为水平、左右两侧为垂直，通过[setDock](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#setdock)切换停靠边时方向自动调整。

   <!-- @[elasticModifier](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/FlexResize.ets) -->

   ``` TypeScript
   advancedToolBarModifier: new AdvancedToolBarV2Modifier()
     // 主轴长度（水平布局时即宽度）
     .mainAxisLength(LengthMetrics.vp(320))
     // 交叉轴长度（水平布局时即高度）
     .crossAxisLength(LengthMetrics.vp(48))
     // 布局方向
     .direction(Axis.Horizontal)
   ```

<!--Del-->

- 系统材质（系统接口）

   工具栏支持两种系统材质效果。systemBackgroundMaterial设置系统样式材质效果，设置后将接管（覆盖）工具栏的backgroundColor、borderColor、borderWidth等视觉属性，原配置不再生效。systemMaterialStyle为简化系统材质样式，通过[ToolBarV2MaterialStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2-sys.md#toolbarv2materialstyle)枚举设置，设置后borderColor和borderWidth不生效。同时设置两者时，systemBackgroundMaterial优先生效。

   以下示例展示如何通过[systemBackgroundMaterial](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2-sys.md#toolbarv2styleoptions)切换不同的沉浸式系统材质效果。

   <!-- @[systemMaterial](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/SystemMaterial.ets) -->
   
   ``` TypeScript
   import {
     ToolBarContainer, ToolBarConfigs, DockArea, ToolBarState,
     AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2StyleConfigs,
     ToolBarV2ItemPlacement, ToolBarV2ItemText,
     PromptAction, SymbolGlyphModifier, ToolBarV2SymbolGlyph, LengthMetrics,
     uiMaterial
   } from '@kit.ArkUI';
   
   @Entry
   @ComponentV2
   struct SystemMaterial {
     promptAction: PromptAction = this.getUIContext().getPromptAction();
     @Local private styleIndex: number = 0;
     private styleNames: string[] = ['ULTRA_THIN', 'THIN', 'REGULAR', 'THICK', 'ULTRA_THICK'];
     // 可切换的系统材质样式
     private immersiveStyles: uiMaterial.ImmersiveStyle[] = [
       uiMaterial.ImmersiveStyle.ULTRA_THIN,
       uiMaterial.ImmersiveStyle.THIN,
       uiMaterial.ImmersiveStyle.REGULAR,
       uiMaterial.ImmersiveStyle.THICK,
       uiMaterial.ImmersiveStyle.ULTRA_THICK,
     ];
   
     private modifier: AdvancedToolBarV2Modifier = new AdvancedToolBarV2Modifier()
       // 交叉轴长度
       .crossAxisLength(LengthMetrics.vp(56))
       .style(new ToolBarV2StyleConfigs({
         // 系统材质效果，设置后接管背景、边框等视觉属性
         systemBackgroundMaterial: new uiMaterial.ImmersiveMaterial({
           style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
           interactive:true,
           lightEffect:{color:undefined}
         }),
         // 子项尺寸
         itemSize: { width: 48, height: 48 }
       }));
   
     @Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'Edit' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
       placement: ToolBarV2ItemPlacement.MAIN,
       // 仅显示图标
       isShowText: false,
       action: () => { this.promptAction.showToast({ message: 'Edit' }); }
     })
     @Local private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'Delete' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
       placement: ToolBarV2ItemPlacement.MAIN,
       isShowText: false,
       action: () => { this.promptAction.showToast({ message: 'Delete' }); }
     })
     @Local private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'Share' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
       placement: ToolBarV2ItemPlacement.MAIN,
       isShowText: false,
       action: () => { this.promptAction.showToast({ message: 'Share' }); }
     })
     @Local private item4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
       content: new ToolBarV2ItemText({ text: 'More' }),
       icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
       // 尾随区域
       placement: ToolBarV2ItemPlacement.TRAILING,
       isShowText: false,
       // 该子项作为溢出菜单按钮
       isShowOverflowMenu: true
     })
   
     @Builder
     toolbardemo(){
       ToolBarContainer({
         toolbars: [new ToolBarConfigs({
           // 工具栏子项列表
           toolBarList: [this.item1, this.item2, this.item3, this.item4],
           // 停靠底部，固定态
           initialParams: { dockArea: DockArea.BOTTOM, state: ToolBarState.FIXED },
           // 应用系统材质样式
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
                   // 动态切换系统材质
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

- 子项尺寸

   通过[itemSize](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions)控制工具栏子项的尺寸，其轴向语义随布局方向变化：itemSize的“宽”始终指水平方向的尺寸，“高”始终指垂直方向的尺寸，布局方向切换时工具栏自动交换宽高。各布局方向下的宽高与默认值详见[ToolBarV2StyleConfigs API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)。

- 内边距

   工具栏独立项的内边距通过[ToolBarV2PaddingOptions](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions)配置，沿主轴方向通过[mainAxisStart](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions)和[mainAxisEnd](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions)设置两端内边距，各端独立配置。其轴向语义与默认值详见[ToolBarV2PaddingOptions API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2paddingoptions)。

- 边框与背景

   通过[ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)配置边框宽度[borderWidth](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions)、边框颜色[borderColor](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions)、圆角半径[borderRadius](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleoptions)（默认为交叉轴长度的一半，即胶囊形）、背景模糊、背景颜色、按压态和分组间距等，各属性默认值与取值范围详见[ToolBarV2StyleConfigs API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)。以下示例演示背景模糊、按压态、分组间距、圆角边框和内边距等样式配置。

   <!-- @[stylePadding](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/StyleCustomization.ets) -->

   ``` TypeScript
   .style(new ToolBarV2StyleConfigs({
     // 背景模糊
     backgroundBlurStyle: BlurStyle.COMPONENT_THICK,
     // 按压态效果
     stateEffect: true,
     // 分组间距
     groupSpace: LengthMetrics.vp(16),
     // 圆角半径
     borderRadius: LengthMetrics.vp(24),
     // 边框宽度
     borderWidth: LengthMetrics.vp(1),
     // 主轴两端内边距
     padding: { mainAxisStart: LengthMetrics.vp(12), mainAxisEnd: LengthMetrics.vp(12) },
     // 子项文本字号
     fontSize: LengthMetrics.vp(14),
     // 子项尺寸
     itemSize: { width: 48, height: 40 }
   }))
   ```

- 分割线

   通过子项级属性[isShowSeparator](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)控制分割线的显示，设置为true时在该子项后显示分割线；工具栏最后一个子项后不显示分割线，无论该属性是否为true。

   <!-- @[separator](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/StyleCustomization.ets) -->
   
   ``` TypeScript
   @Local
   private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
     content: new ToolBarV2ItemText({ text: 'Share' }),
     icon: new ToolBarV2SymbolGlyph(
       { normal: new SymbolGlyphModifier($r('sys.symbol.arrow_up_left_and_arrow_down_right')) }),
     // 主内容区域
     placement: ToolBarV2ItemPlacement.MAIN,
     // 在该子项后显示分割线
     isShowSeparator: true,
     action: () => {
       this.promptAction.showToast({ message: 'Share' });
     }
   })
   @Local
   private item4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
     content: new ToolBarV2ItemText({ text: 'More' }),
     icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
     // 尾随区域
     placement: ToolBarV2ItemPlacement.TRAILING,
     action: () => {
       this.promptAction.showToast({ message: 'More' });
     }
   })
   ```

## 自适应与避让

多态工具栏可根据可用空间自适应调整子项显示，并对业务内容进行避让，避免工具栏遮挡关键内容：空间不足时按优先级折叠子项至溢出菜单；通过避让策略控制业务内容与工具栏的布局关系。

### 优先级与溢出

工具栏空间不足时，按[displayPriority](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)控制子项折叠顺序，优先级低的子项先收纳至溢出菜单：

1. displayPriority值越小，越先被收纳至溢出菜单。
2. displayPriority为0的子项始终收纳至溢出菜单。
3. 被折叠的子项会收纳至溢出菜单，可通过置于TRAILING位置且设置了[isShowOverflowMenu](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)的子项打开溢出菜单查看。
4. 工具栏标题[titleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)不参与折叠，空间不足时优先压缩标题宽度至minLength指定的最小值。

以下示例通过[displayPriority](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)为同组子项设置不同优先级，并动态调整工具栏[mainAxisLength](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#mainaxislength)以演示折叠与溢出菜单联动效果。

<!-- @[priorityAndOverflow](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/PriorityAndOverflow.ets) -->

``` TypeScript
import {
  ToolBarContainer, ToolBarConfigs, DockArea, ToolBarState,
  AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2StyleConfigs,
  ToolBarV2ItemPlacement, ToolBarV2ItemText, ToolBarV2ItemGroupStyle,
  PromptAction, SymbolGlyphModifier, ToolBarV2SymbolGlyph, LengthMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct PriorityAndOverflow {
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  private modifier: AdvancedToolBarV2Modifier = new AdvancedToolBarV2Modifier()
    // 初始主轴长度
    .mainAxisLength(LengthMetrics.vp(300))
    // 交叉轴长度
    .crossAxisLength(LengthMetrics.vp(48))
    .style(new ToolBarV2StyleConfigs({
      // 统一子项尺寸
      itemSize: { width: 40, height: 40 }
    }));

  @Local private currentWidth: number = 360;

  @Local private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    // 相同groupID的子项为一组
    groupID: 'actions',
    groupStyle: new ToolBarV2ItemGroupStyle({
      placement: ToolBarV2ItemPlacement.MAIN,
      // 分组内子项间距
      space: LengthMetrics.vp(8),
      // 是否显示分组内子项按压态效果
      stateEffect: true
    }),
    // 仅显示图标
    isShowText: false,
    // 显示优先级，值越小越先折叠
    displayPriority: 10,
    action: () => { this.promptAction.showToast({ message: 'Favorite (Priority 10 · folds last)' }); }
  })
  @Local private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    displayPriority: 5,
    action: () => { this.promptAction.showToast({ message: 'Edit (Priority 5)' }); }
  })
  @Local private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    // 优先级最低，最先折叠
    displayPriority: 1,
    action: () => { this.promptAction.showToast({ message: 'Share (Priority 1 · folds first)' }); }
  })
  @Local private item4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    displayPriority: 3,
    action: () => { this.promptAction.showToast({ message: 'Delete (Priority 3)' }); }
  })
  @Local private item5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Settings' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.gearshape')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'actions',
    isShowText: false,
    // 0表示始终收纳至溢出菜单
    displayPriority: 0,
    action: () => { this.promptAction.showToast({ message: 'Settings (Priority 0 · always collapsed)' }); }
  })
  @Local private item6: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    // 尾随区域
    placement: ToolBarV2ItemPlacement.TRAILING,
    groupID: 'actions',
    isShowText: false,
    // 该子项作为溢出菜单按钮，收纳被折叠的子项
    isShowOverflowMenu: true
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [new ToolBarConfigs({
          // 工具栏子项列表
          toolBarList: [this.item1, this.item2, this.item3, this.item4, this.item5, this.item6],
          // 停靠底部，固定态
          initialParams: { dockArea: DockArea.BOTTOM, state: ToolBarState.FIXED },
          // 工具栏尺寸与样式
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
                // 动态调整主轴长度，触发子项折叠重排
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
                // 动态调整主轴长度，触发子项折叠重排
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
![优先级与溢出菜单示例](figures/toolbarcontainer-guide-priorityAndOverflow.gif)

通过[overflowMenuStyle()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#overflowmenustyle)方法设置溢出菜单的样式，[ToolBarV2OverflowMenuStyle](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2overflowmenustyle)支持配置字体、字体颜色、圆角半径、菜单项分割线和菜单项分组分割线。

<!-- @[overflowMenuStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/OverflowMenuStyle.ets) -->

``` TypeScript
// 溢出菜单样式，radius为菜单圆角半径
advancedToolBarModifier: new AdvancedToolBarV2Modifier()
  .overflowMenuStyle({ radius: 16 })
```

![](figures/toolbarcontainer-guide-overflowMenuStyle.jpg)

### 内容避让

多态工具栏通过[ToolBarSafeAreaOptions](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarsafeareaoptions)提供逐边避让策略，控制业务内容与工具栏之间的布局关系。三种避让模式的区别如下。

| 避让模式 | 说明 | 适用场景 |
| -------- | ---- | -------- |
| NONE | 不进行避让，工具栏覆盖在业务内容上方。 | 工具栏为悬浮态或最小化时。 |
| PADDING | 通过内边距使业务内容和背景均避开工具栏区域。 | 工具栏固定在边缘，内容需完整可见时。 |
| SAFEAREA_PADDING | 通过安全区内边距使可交互内容避开工具栏，背景可延伸至工具栏下方。 | 需要沉浸式背景效果的场景。 |

> **说明：**
>
> - 避让仅对FLOATING和FIXED状态的工具栏生效。MINIMIZED状态的工具栏由布局占位避让，safeArea配置被忽略。
> - 四边可独立配置不同策略，同一条边只取一个策略。
> - 避让量计算公式：dockOffset + 工具栏与容器间距 + 工具栏交叉轴长度。
> - 拖拽过程中避让量冻结，保持拖拽开始时刻的值，释放吸附后一次性重算。
> - 多工具栏场景下，所有FLOATING/FIXED状态的工具栏均参与避让计算，逐边取最大值。

当使用[SAFEAREA_PADDING](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarsafeareamode)模式时，业务内容的可交互区域自动避开工具栏，同时背景节点可通过设置[LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15)及[ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)延伸至工具栏下方，实现沉浸式视觉效果。

避让策略的具体配置与效果可参考[示例2（ToolBarSafeAreaMode避让策略与背景延伸）](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#示例2toolbarsafeareamode避让策略与背景延伸)。

## 切换工具栏形态

工具栏支持在固定态、悬浮态、最小化三种形态之间切换，切换方式包括通过[ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller)的命令式方法（调用）和手势交互（拖拽角吸附自动收起）。多工具栏适用于需要在不同位置同时展示操作入口的场景。

通过[ToolBarContainerConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontainerconfigs)的[gutter](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)属性配置多个工具栏之间的间距，默认根据容器宽度自适应调整。

<!-- @[gutter](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MultiToolBar.ets) -->

```ts
containerConfigs: new ToolBarContainerConfigs({
  // 多工具栏之间的间距
  gutter: LengthMetrics.vp(16),
  // 各边停靠偏移
  dockOffset: {
    top: LengthMetrics.vp(16),
    bottom: LengthMetrics.vp(16),
    left: LengthMetrics.vp(12),
    right: LengthMetrics.vp(12)
  },
  // 逐边避让策略
  safeArea: { top: ToolBarSafeAreaMode.PADDING, bottom: ToolBarSafeAreaMode.PADDING }
})
```

以下示例创建右侧和底部双工具栏，演示多工具栏共存与[gutter](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)间距、[dockOffset](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)偏移和[safeArea](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)避让的容器级配置。

<!-- @[multiToolBar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MultiToolBar.ets) -->

``` TypeScript
import {
  ToolBarContainer,
  ToolBarConfigs,
  ToolBarContainerConfigs,
  DockArea,
  ToolBarSafeAreaMode,
  AdvancedToolBarV2Item,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  PromptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics,
  ToolBarV2ItemImage
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct MultiToolBar {
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  @Local
  private topItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Copy' }),
    icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_copy') }),
    // 仅显示图标
    isShowText: false,
    // 相同groupID的子项为一组
    groupID: 'edit',
    action: () => {
      this.promptAction.showToast({ message: 'Copy' });
    }
  })
  @Local
  private topItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Cut' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
    isShowText: false,
    groupID: 'edit',
    action: () => {
      this.promptAction.showToast({ message: 'Cut' });
    }
  })

  @Local
  private topItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    // 尾随区域独立项，不参与分组
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      this.promptAction.showToast({ message: 'More' });
    }
  })
  @Local
  private bottomItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    // 相同groupID的子项为一组
    groupID: 'edit-group',
    action: () => {
      this.promptAction.showToast({ message: 'Fav' });
    }
  })
  @Local
  private bottomItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph(
      { normal: new SymbolGlyphModifier($r('sys.symbol.arrow_up_left_and_arrow_down_right')) }),
    groupID: 'edit-group',
    action: () => {
      this.promptAction.showToast({ message: 'Share' });
    }
  })
  @Local
  private bottomItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    // 尾随区域独立项，不参与分组
    placement: ToolBarV2ItemPlacement.TRAILING,
    action: () => {
      this.promptAction.showToast({ message: 'Delete' });
    }
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [
          // 右侧工具栏
          new ToolBarConfigs({
            // 工具栏子项列表
            toolBarList: [this.topItem1, this.topItem2, this.topItem3],
            // 停靠右侧
            initialParams: { dockArea: DockArea.RIGHT },
          }),
          // 底部工具栏
          new ToolBarConfigs({
            toolBarList: [this.bottomItem1, this.bottomItem2, this.bottomItem3],
            // 停靠底部
            initialParams: { dockArea: DockArea.BOTTOM },
          })
        ],
        // 容器级配置
        containerConfigs: new ToolBarContainerConfigs({
          // 多工具栏之间的间距
          gutter: LengthMetrics.vp(16),
          // 各边停靠偏移
          dockOffset: {
            top: LengthMetrics.vp(16),
            bottom: LengthMetrics.vp(16),
            left: LengthMetrics.vp(12),
            right: LengthMetrics.vp(12)
          },
          // 逐边避让策略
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

![多工具栏协作示例](figures/toolbarcontainer-guide-multiToolBar.gif)

### 控制器与回调

多态工具栏通过ToolBarController和ToolBarCallbacks提供命令式控制与回调监听能力，开发者可主动切换工具栏状态、停靠位置，并监听状态变化和拖拽过程。

[ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller)提供命令式API，用于在代码中主动切换工具栏状态和停靠位置。控制器实例由开发者持有并传入[ToolBarConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarconfigs)的controller字段。控制器会静默忽略不合法的命令，既不触发回调，也不抛出异常。

``` TypeScript
// 命令式控制器，用于主动切换工具栏状态和停靠位置
private controller = new ToolBarController();

new ToolBarConfigs({
  toolBarList: [...],
  initialParams: { dockArea: DockArea.BOTTOM },
  // 控制器传入工具栏配置
  controller: this.controller
})
```

| 方法 | 说明 | 生效条件 |
| ---- | ---- | -------- |
| pin() | 切换为FIXED状态。 | FLOATING或MINIMIZED状态。 |
| unpin() | 切换为FLOATING状态。 | FIXED状态。 |
| minimize() | 切换为MINIMIZED状态。 | FLOATING状态。 |
| restore() | 从MINIMIZED恢复为FLOATING。 | MINIMIZED状态。 |
| setDock(area, direction?) | 设置停靠位置和方向。 | 任意状态，不受dockAreas限制。 |
| getState() | 查询当前状态。 | - |
| getDockArea() | 查询当前停靠位置。 | - |
| getDirection() | 查询当前布局方向。 | - |

> **说明：**
>
> setDock不受[ToolBarFloatingConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarfloatingconfigs)的dockAreas配置限制，可停靠到任意位置。停靠到边时忽略direction参数，由停靠边确定布局方向。目标位置和方向均未变化时不触发onDock回调。

通过[ToolBarCallbacks](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcallbacks)监听工具栏的状态变化和拖拽过程，所有回调均可选。

> **说明：**
>
> - onDock仅在停靠位置或方向实际变化时触发，回弹和容器尺寸变化引起的重校准不触发。
> - onStateChange仅在逻辑状态成功切换时触发，非法或重复命令不触发。
> - onDragEnd不提供释放坐标，最终停靠结果通过getDockArea()和getDirection()查询。

<!-- @[callbacks](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/FloatingAndPin.ets) -->

``` TypeScript
callbacks: {
  // 停靠位置或方向变化时触发
  onDock: (area: DockArea, direction: Axis) => {
    this.callbackLog = `onDock: area=${area}, direction=${direction}`;
  },
  // 拖拽开始时触发
  onDragStart: () => {
    this.callbackLog = 'onDragStart: Drag started';
  },
  // 拖拽过程中触发，x/y为拖拽位置
  onDrag: (x: number, y: number) => {
    this.callbackLog = `onDrag: x=${Math.round(x)}, y=${Math.round(y)}`;
  },
  // 拖拽结束时触发
  onDragEnd: () => {
    this.callbackLog = 'onDragEnd: Drag ended';
  },
  // 状态切换成功时触发
  onStateChange: (state: ToolBarState) => {
    this.callbackLog = `onStateChange: ${state}`;
  }
}
```

### 形态切换

三态之间的切换通过[ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller)的命令式方法触发，也可通过拖拽角吸附自动触发最小化。状态转换守卫矩阵（各命令在各状态下的生效情况）如下。

| 操作 | FIXED | FLOATING | MINIMIZED |
| ---- | ----- | -------- | --------- |
| pin() | 静默忽略。 | 切换为FIXED。 | 切换为FIXED。 |
| unpin() | 切换为FLOATING。 | 静默忽略。 | 静默忽略。 |
| minimize() | 静默忽略。 | 切换为MINIMIZED。 | 静默忽略。 |
| restore() | 静默忽略。 | 静默忽略。 | 切换为FLOATING。 |
| setDock() | 生效。 | 生效。 | 生效（悬浮球重定位）。 |

以下示例演示通过[ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller)的[pin()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#pin)和[unpin()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#unpin)切换工具栏的固定与悬浮状态。

<!-- @[pinUnpin](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/FloatingAndPin.ets) -->

``` TypeScript
private controller = new ToolBarController();

private togglePin(): void {
  // 悬浮态时切换为固定态，否则切换回悬浮态
  if (this.controller.getState() === ToolBarState.FLOATING) {
    this.controller.pin();
    // 固定时将item1置为激活态
    this.item1.state = ToolBarV2ItemState.ACTIVATE;
  } else {
    this.controller.unpin();
    this.item1.state = ToolBarV2ItemState.ENABLE;
  }
}
```

![悬浮与固定形态切换示例](figures/toolbarcontainer-guide-floatingAndPin.gif)

工具栏支持最小化为悬浮球和恢复展开。通过[ToolBarController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontroller)的[minimize()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#minimize)方法将悬浮工具栏最小化为悬浮球，释放页面空间。最小化悬浮球的内容通过[ToolBarMinimizeConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarminimizeconfigs)配置，支持自定义图标、文本、尺寸及完全自定义内容，未配置图标时自动从子项图标中选取。悬浮球支持拖拽，可通过[restore()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#restore)方法恢复展开。各配置项的完整说明请参考[ToolBarMinimizeConfigs API参考](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarminimizeconfigs)。

<!-- @[minimizeConfigs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MinimizeFloat.ets) -->

``` TypeScript
floatingConfigs: new ToolBarFloatingConfigs({
  // 最小化悬浮球配置
  minimizeConfigs: new ToolBarMinimizeConfigs({
    // 悬浮球图标
    icon: $r('sys.symbol.gearshape'),
    // 悬浮球文本
    text: 'Tool',
    // 悬浮球尺寸
    buoySize: LengthMetrics.vp(56),
    // 图标尺寸
    iconSize: LengthMetrics.vp(24)
  })
})
```

<!-- @[minimizeRestore](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MinimizeFloat.ets) -->

``` TypeScript
// 最小化为悬浮球
Button('minimize()')
  .onClick(() => { this.controller.minimize(); })
  .margin(8)
// 从悬浮球恢复展开
Button('restore()')
  .onClick(() => { this.controller.restore(); })
  .margin(8)
```

![最小化与恢复示例](figures/toolbarcontainer-guide-minimizeConfigs.gif)

## 配置悬浮态交互

### 操作跟手

通过[ToolBarContainerConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontainerconfigs)的[adaptToHandedness](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)属性启用操作跟手。操作跟手是指工具栏根据用户点击时的操作手（左手或右手）调整自身停靠位置。

- 停靠在左右两侧时，工具栏调整到操作手对应侧。
- 水平停靠时，工具栏调整到操作手对应边的相邻角。

操作跟手仅在容器宽度大于600vp且容器内只有一个工具栏时生效。[adaptToHandedness](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)通过[HandednessAdaptationMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#handednessadaptationmode)枚举设置，默认值为NONE（不启用跟手）。设置为DEFAULT时启用操作跟手，工具栏将根据用户点击位置自动调整到操作手对应侧。

<!-- @[adaptToHandedness](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/HandednessAdaptation.ets) -->

``` TypeScript
containerConfigs: new ToolBarContainerConfigs({
  // 启用操作跟手，根据操作手自动调整停靠位置
  adaptToHandedness: HandednessAdaptationMode.DEFAULT
})
```

![操作跟手示例](figures/toolbarcontainer-guide-adaptToHandedness.gif)

### 四周吸附

悬浮态工具栏拖拽释放后，会自动吸附到最近的允许停靠热区。未配置dockAreas时，工具栏默认可停靠在全部边和角，释放到角落时默认切换为最小化状态，相关默认行为可参考[沉浸阅读](#工具栏自动收起实现沉浸阅读)和[备忘录编辑](#工具栏四周吸附实现备忘录编辑)场景中底部工具栏的拖拽表现。

如需自定义允许停靠的边和角，通过[ToolBarFloatingConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarfloatingconfigs)的dockAreas属性配置允许停靠的热区集合。

<!-- @[dockAreas](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/DockSnap.ets) -->

``` TypeScript
floatingConfigs: new ToolBarFloatingConfigs({
  // 允许停靠的边和角热区集合
  dockAreas: [
    DockArea.TOP, DockArea.BOTTOM, DockArea.LEFT, DockArea.RIGHT,
    DockArea.TOP_LEFT, DockArea.TOP_RIGHT,
    DockArea.BOTTOM_LEFT, DockArea.BOTTOM_RIGHT
  ],
  // 释放到角后保持展开贴角停靠，默认MINIMIZE为切换最小化
  cornerMode: DockCornerMode.EXPAND
})
```

![四周吸附示例](figures/toolbarcontainer-guide-dockAreas.gif)

拖拽释放到角区域时，根据[cornerMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarfloatingoptions)配置决定行为。
- DockCornerMode.MINIMIZE：默认行为。释放到角后切换为最小化状态。
- DockCornerMode.EXPAND：释放到角后保持展开并贴角停靠。

吸附规则如下。

- 停靠不改状态机：拖拽释放吸附后工具栏仍为FLOATING状态，仅停靠位置变化。
- 热区占用仲裁：一个热区同时只能停靠一个工具栏。拖拽释放到已占用热区时静默回弹到起始位置，不触发回调。
- 同向展开互斥：某边已有展开态工具栏时，该边及相邻两角不允许再停靠相同方向的第二个展开态工具栏。
- 回弹规则：工具栏恒停靠于某个DockArea，不会停留在释放位置。释放位置无达标热区时回弹到拖拽起始位置。
- 命令式停靠不受限制：通过controller.setDock()设置停靠位置时，不受dockAreas配置和热区占用限制。

> **说明：**
>
> 拖拽过程中的视觉形态为临时的最小化悬浮球，不进入状态机。ToolBarState保持拖拽前的状态。拖拽路径逐帧更新位置，不使用动画；释放后使用吸附动画。

### 滑动隐藏

多态工具栏内置滚动隐藏能力，通过[ToolBarScrollController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarscrollcontroller)自动跟随外部可滚动组件的滚动事件控制工具栏显隐，无需自行实现显隐逻辑，仅需将外部滚动组件的回调委托给控制器。

工具栏支持以下5种[ToolBarHideMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarhidemode)滚动隐藏模式。

| 模式 | 说明 | 适用场景 |
| ---- | ---- | -------- |
| DEFAULT | 不跟随滚动隐藏/显示。 | 固定工具栏。 |
| SCROLL_UP | 内容向上滚动时隐藏工具栏。 | 向下浏览内容时释放空间。 |
| SCROLL_DOWN | 内容向下滚动时隐藏工具栏。 | 向上浏览内容时释放空间。 |
| SCROLL_UP_WITHMINI | 同SCROLL_UP，且支持最小化工具栏隐藏。 | 最小化悬浮球也需跟随隐藏。 |
| SCROLL_DOWN_WITHMINI | 同SCROLL_DOWN，且支持最小化工具栏隐藏。 | 最小化悬浮球也需跟随隐藏。 |

ToolBarScrollController继承自[ToolBarHideController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarhidecontroller)，后者提供基础的[hide()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarhidecontroller)/[show()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#show)/[getVisibility()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#getvisibility)方法，可命令式控制工具栏显隐。

将ToolBarScrollController传入ToolBarConfigs的[hideController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarparams)字段，并关联外部滚动组件的Scroller，实现滑动隐藏。

<!-- @[scrollController](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ScrollHide.ets) -->

``` TypeScript
// 外部滚动组件的Scroller
promptAction: PromptAction = this.getUIContext().getPromptAction();
private scroller: Scroller = new Scroller();
// 滚动隐藏控制器，SCROLL_UP模式：内容向上滚动时隐藏工具栏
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
        // 工具栏子项列表
        toolBarList: [
          new AdvancedToolBarV2Item({
            content: new ToolBarV2ItemText({ text: 'Edit' }),
            icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cut')) }),
            // 相同groupID的子项为一组
            groupID: 'main',
            placement: ToolBarV2ItemPlacement.MAIN,
            action: () => { this.promptAction.showToast({ message: 'Edit' }); }
          }),
          new AdvancedToolBarV2Item({
            content: new ToolBarV2ItemText({ text: 'Delete' }),
            icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
            groupID: 'main',
            placement: ToolBarV2ItemPlacement.MAIN,
            action: () => { this.promptAction.showToast({ message: 'Delete' }); }
          }),
          new AdvancedToolBarV2Item({
            content: new ToolBarV2ItemText({ text: 'Save' }),
            icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.save')) }),
            groupID: 'main',
            placement: ToolBarV2ItemPlacement.MAIN,
            action: () => { this.promptAction.showToast({ message: 'Save' }); }
          })
        ],
        // 停靠底部，固定态
        initialParams: { dockArea: DockArea.BOTTOM, state: ToolBarState.FIXED },
        advancedToolBarModifier: new AdvancedToolBarV2Modifier(),
        // 关联滚动隐藏控制器
        hideController: this.scrollController
```

业务内容中的可滚动组件需将同一个Scroller传入ToolBarScrollController，并将滚动回调委托给控制器。

<!-- @[listScrollCallbacks](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ScrollHide.ets) -->

``` TypeScript
// 滚动组件使用与控制器相同的Scroller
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
// 滚动回调委托给控制器
.onWillScroll((xOffset: number, yOffset: number, scrollState: ScrollState, scrollSource: ScrollSource) => {
  this.scrollController.onWillScroll(yOffset, scrollState, scrollSource);
})
// 滚动停止回调
.onScrollStop(() => {
  this.scrollController.onScrollStop();
})
// 滚动到边缘回调
.onScrollEdge((edge: Edge) => {
  this.scrollController.onScrollEdge(edge);
})
```

![滑动隐藏示例](figures/toolbarcontainer-guide-scrollHide.gif)

> **说明：**
>
> - [ToolBarScrollController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarscrollcontroller)的hideOffsetThreshold默认56vp，滚动超过该阈值才触发隐藏/显示。
> - SCROLL_UP_WITHMINI和SCROLL_DOWN_WITHMINI模式下，最小化悬浮球也会跟随隐藏。
> - 如只需命令式显隐，不需要跟随滚动，可直接使用ToolBarHideController的hide()和show()方法。

### 弹性伸缩

通过[resizeConfigs()](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#resizeconfigs)方法设置工具栏LEADING、MAIN、TRAILING三个区域的弹性伸缩模式。[ToolBarV2ResizeMode](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2resizemode)枚举定义了四种模式。

| 模式 | 说明 |
| ---- | ---- |
| NONE | 默认值，不启用弹性伸缩。 |
| ENABLED | 启用后区域各可伸缩侧边均参与伸缩。 |
| START_PREFERRED | 两侧都允许弹性伸缩时，优先使用起始侧。 |
| END_PREFERRED | 两侧都允许弹性伸缩时，优先使用结束侧。 |

<!-- @[resizeConfigs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/ResizeConfigs.ets) -->

``` TypeScript
new AdvancedToolBarV2Modifier()
  // 主轴长度（水平布局时即宽度）
  .mainAxisLength(LengthMetrics.vp(560))
  // 交叉轴长度（水平布局时即高度）
  .crossAxisLength(LengthMetrics.vp(48))
  // 布局方向
  .direction(Axis.Horizontal)
  // 弹性伸缩：MAIN区域启用伸缩，空间不足时自动压缩
  .resizeConfigs(new ToolBarV2ResizeConfigs({
    main: ToolBarV2ResizeMode.ENABLED
  }));
```

![弹性伸缩示例](figures/toolbarcontainer-guide-resizeConfigs.gif)

弹性伸缩模式下，当工具栏主轴长度不足以容纳所有区域时，启用了弹性伸缩的区域会自动压缩，未启用的区域保持固定尺寸。START_PREFERRED和END_PREFERRED模式用于两侧均可伸缩时指定优先压缩方向。

## 场景示例

### 工具栏自动收起实现沉浸阅读

阅读类应用中，用户需要最大化内容展示区域。该场景结合双工具栏与[滑动隐藏](#滑动隐藏)能力，向上滚动时工具栏自动收起释放阅读空间；底部工具栏支持拖拽至角落自动[最小化为悬浮球](#形态切换)，进一步释放底部区域，需要时点击悬浮球即可恢复展开。

<!-- @[autoHideReading](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/AutoHideReading.ets) -->

``` TypeScript
import {
  ToolBarContainer,
  ToolBarConfigs,
  DockArea,
  ToolBarState,
  ToolBarFloatingConfigs,
  ToolBarHideMode,
  ToolBarScrollController,
  AdvancedToolBarV2Item,
  AdvancedToolBarV2Modifier,
  ToolBarV2StyleConfigs,
  ToolBarV2ItemGroupStyle,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  ToolBarV2TitleConfigs,
  PromptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics,
  ColorMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct AutoHideReading {
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  private scroller: Scroller = new Scroller();
  // 滚动隐藏控制器：向上滚动时隐藏工具栏
  private topScrollController: ToolBarScrollController =
    new ToolBarScrollController(ToolBarHideMode.SCROLL_UP, this.scroller);
  // 底部工具栏的滚动隐藏控制器，与顶部共用同一Scroller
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
    // 前导区域
    placement: ToolBarV2ItemPlacement.LEADING,
    isShowText: false,
    action: () => {
      this.promptAction.showToast({ message: 'Back' });
    }
  })
  @Local
  private topItemTitle: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Memo 1' }),
    placement: ToolBarV2ItemPlacement.LEADING,
    isShowText: false,
    // 标题配置，该子项作为标题载体
    titleConfigs: new ToolBarV2TitleConfigs({
      content: 'Memo 1',
      // 标题所在区域
      placement: ToolBarV2ItemPlacement.LEADING,
      visible: true
    })
  })
  @Local
  private topItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Refresh' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.arrow_clockwise')) }),
    // 尾随区域
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      this.promptAction.showToast({ message: 'Refresh' });
    }
  })
  @Local
  private topItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Purchase' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.cart')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      this.promptAction.showToast({ message: 'Purchase' });
    }
  })
  @Local
  private topItem4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      this.promptAction.showToast({ message: 'Favorite' });
    }
  })
  @Local
  private topItem5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Bookmark' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.bookmark')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => {
      this.promptAction.showToast({ message: 'Bookmark' });
    }
  })
  @Local
  private topItem6: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    // 溢出菜单按钮
    isShowOverflowMenu: true
  })

  // 下方工具栏：设置/切换/朗读/目录（一组，组内间距8vp）
  @Local
  private bottomItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Settings' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.barrage_setting')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    // 相同groupID的子项为一组
    groupID: 'edit',
    // 分组样式，仅组首项配置生效
    groupStyle: new ToolBarV2ItemGroupStyle({
      // 分组内子项间距
      space: LengthMetrics.vp(8),
      // 是否显示分组内子项按压态效果
      stateEffect: false
    }),
    isShowText: false,
    action: () => {
      this.promptAction.showToast({ message: 'Settings' });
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
      this.promptAction.showToast({ message: 'Switch' });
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
      this.promptAction.showToast({ message: 'Read Aloud' });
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
      this.promptAction.showToast({ message: 'Catalog' });
    }
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [
          // 顶部工具栏：停靠顶部，固定态
          new ToolBarConfigs({
            toolBarList: [this.topItem1, this.topItemTitle, this.topItem2, this.topItem3, this.topItem4, this.topItem5,
              this.topItem6],
            initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
            // 禁止拖拽
            floatingConfigs: new ToolBarFloatingConfigs({ draggable: false }),
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              // 交叉轴长度
              .crossAxisLength(LengthMetrics.vp(40))
              // 轻量化样式：小尺寸子项、浅色背景加背景模糊
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false,
                backgroundColor: ColorMetrics.numeric(0xFAF8F0),
                backgroundBlurStyle: BlurStyle.COMPONENT_ULTRA_THIN
              })),
            // 滚动隐藏联动
            hideController: this.topScrollController
          }),
          // 底部工具栏：停靠底部
          new ToolBarConfigs({
            toolBarList: [this.bottomItem1, this.bottomItem2, this.bottomItem3, this.bottomItem4],
            initialParams: { dockArea: DockArea.BOTTOM },
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              // 交叉轴长度
              .crossAxisLength(LengthMetrics.vp(40))
              // 轻量化样式：小尺寸子项、浅色背景加背景模糊
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false,
                backgroundColor: ColorMetrics.numeric(0xFAF8F0),
                backgroundBlurStyle: BlurStyle.COMPONENT_ULTRA_THIN
              })),
            // 滚动隐藏联动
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
        // 滚动回调同时委托给顶部和底部控制器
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

![沉浸阅读场景示例](figures/toolbarcontainer-guide-autoHideReading.gif)

该场景中，顶部工具栏停靠TOP提供导航和文件操作，底部工具栏停靠BOTTOM提供阅读操作，两者均通过[hideController](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarparams)关联同一个[Scroller](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scroller)实现滚动隐藏联动。工具栏样式通过[ToolBarV2StyleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#toolbarv2styleconfigs)配置浅色背景和毛玻璃模糊实现视觉轻量化。

### 工具栏四周吸附实现备忘录编辑

备忘录编辑场景中，用户需要在编辑区域和工具栏之间灵活切换。该场景通过双工具栏组合提供完整操作入口，底部编辑工具栏通过[groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)将编辑功能归为可视分组，顶部通过[safeArea](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)的PADDING避让确保编辑区域不被工具栏覆盖。

<!-- @[memoEditor](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/MemoEditor.ets) -->

``` TypeScript
import {
  ToolBarContainer, ToolBarConfigs, ToolBarContainerConfigs, DockArea, ToolBarState,
  ToolBarSafeAreaMode,
  AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2StyleConfigs, ToolBarV2ItemGroupStyle,
  ToolBarV2ItemPlacement, ToolBarV2ItemText,
  PromptAction, SymbolGlyphModifier, ToolBarV2SymbolGlyph, LengthMetrics, ToolBarFloatingConfigs
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct MemoEditor {
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  // 上方工具栏：返回(leading) + 收藏/分享/删除/溢出菜单(trailing)
  @Local private topItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Back' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.chevron_left')) }),
    placement: ToolBarV2ItemPlacement.LEADING,
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Back' }); }
  })
  @Local private topItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Favorite' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.heart')) }),
    // 尾随区域
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Favorite' }); }
  })
  @Local private topItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Share' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Share' }); }
  })
  @Local private topItem4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.trash')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Delete' }); }
  })
  @Local private topItem5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'More' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.more')) }),
    placement: ToolBarV2ItemPlacement.TRAILING,
    isShowText: false,
    // 溢出菜单按钮
    isShowOverflowMenu: true
  })

  // 下方工具栏：编辑/插入图片/插入附件/插入表格/画笔（一组，组内间距8vp）
  @Local private bottomItem1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.ai_edit')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    // 相同groupID的子项为一组
    groupID: 'edit',
    groupStyle: new ToolBarV2ItemGroupStyle({
      space: LengthMetrics.vp(8),
      stateEffect: false
    }),
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Edit' }); }
  })
  @Local private bottomItem2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Insert Image' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.picture')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Insert Image' }); }
  })
  @Local private bottomItem3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Insert Attachment' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.folder')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Insert Attachment' }); }
  })
  @Local private bottomItem4: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Insert Table' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.grid')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Insert Table' }); }
  })
  @Local private bottomItem5: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Pencil' }),
    icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.pencil_tip')) }),
    placement: ToolBarV2ItemPlacement.MAIN,
    groupID: 'edit',
    isShowText: false,
    action: () => { this.promptAction.showToast({ message: 'Pencil' }); }
  })

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [
          // 顶部工具栏：停靠顶部，固定态，禁止拖拽
          new ToolBarConfigs({
            toolBarList: [this.topItem1, this.topItem2, this.topItem3, this.topItem4, this.topItem5],
            initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
            // 禁止拖拽
            floatingConfigs: new ToolBarFloatingConfigs({ draggable: false }),
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              .crossAxisLength(LengthMetrics.vp(40))
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false
              }))
          }),
          // 底部工具栏：停靠底部
          new ToolBarConfigs({
            toolBarList: [this.bottomItem1, this.bottomItem2, this.bottomItem3, this.bottomItem4, this.bottomItem5],
            initialParams: { dockArea: DockArea.BOTTOM },
            advancedToolBarModifier: new AdvancedToolBarV2Modifier()
              // 交叉轴长度
              .crossAxisLength(LengthMetrics.vp(40))
              // 子项尺寸样式
              .style(new ToolBarV2StyleConfigs({
                itemSize: { width: 32, height: 32 },
                stateEffect: false
              }))
          })
        ],
        // 容器级配置
        containerConfigs: new ToolBarContainerConfigs({
          // 顶部PADDING避让，编辑区避开工具栏
          safeArea: {
            top: ToolBarSafeAreaMode.PADDING,
          }
        })
      }) {
        Stack() {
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

![备忘录编辑场景示例](figures/toolbarcontainer-guide-memoEditor.gif)

该场景中，顶部工具栏停靠TOP提供导航和文件操作，底部工具栏停靠BOTTOM，通过[groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)将编辑功能归为可视分组，组内间距8vp。

### 宿主自适应实现工具栏项自动折叠

在工具栏子项较多的场景中，通过[placement](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)合理分配子项区域，结合[groupID](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)分组和[isShowOverflowMenu](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)溢出菜单，使单个工具栏承载丰富的操作入口而不显拥挤。以下示例创建一个顶部工具栏：左侧放置返回键和[titleConfigs](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)标题，通过[safeArea](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarContainer.md#toolbarcontaineroptions)的PADDING避让确保标题区域不被内容覆盖；尾部区域放置编辑独立项、`edit-group`分组的编辑功能（字体、可选项、插入表格、插入附件、画笔），以及搜索、分享和更多溢出菜单。工具栏子项较多时，TRAILING区域的[isShowOverflowMenu](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2itemparams)按钮自动收纳空间不足的子项。

<!-- @[adaptiveCollapse](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ToolBarContainer/entry/src/main/ets/pages/AdaptiveCollapse.ets) -->

``` TypeScript
import {
  ToolBarContainer,
  ToolBarConfigs,
  ToolBarContainerConfigs,
  DockArea,
  ToolBarState,
  ToolBarSafeAreaMode,
  AdvancedToolBarV2Item,
  AdvancedToolBarV2Modifier,
  ToolBarV2StyleConfigs,
  ToolBarV2ItemGroupStyle,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  ToolBarV2TitleConfigs,
  PromptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph,
  LengthMetrics,
  ToolBarV2TitleStyle
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct AdaptiveCollapse {
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  private topBar = new ToolBarConfigs({
    toolBarList: [
      // 左侧：返回键
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Back' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.chevron_left')) }),
        placement: ToolBarV2ItemPlacement.LEADING,
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Back' });
        }
      }),
      // 左侧：标题（含副标题）
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'File' }),
        placement: ToolBarV2ItemPlacement.LEADING,
        isShowText: false,
        titleConfigs: new ToolBarV2TitleConfigs({
          content: 'File',
          // 副标题
          subTitleContent: 'December 5, 2026',
          // 空间不足时标题压缩至的最小宽度
          style: new ToolBarV2TitleStyle({ minLength: LengthMetrics.vp(100) })
        })
      }),
      // 尾部区域：编辑（独立项）
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Edit' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.ai_edit')) }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Edit' });
        }
      }),
      // 成组项（组首项，定义groupStyle）
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Font' }),
        icon: new ToolBarV2SymbolGlyph(
          { normal: new SymbolGlyphModifier($r('sys.symbol.doc_text_badge_checkmark_fill')) }),
        // 相同groupID的子项为一组
        groupID: 'edit-group',
        // 分组样式，仅组首项配置生效
        groupStyle: new ToolBarV2ItemGroupStyle({
          space: LengthMetrics.vp(8),
          placement: ToolBarV2ItemPlacement.TRAILING,
          padding: { mainAxisStart: LengthMetrics.vp(4), mainAxisEnd: LengthMetrics.vp(4) },
          // 是否显示分组内子项按压态效果
          stateEffect: false
        }),
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Font' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Options' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.checkmark_circle')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Options' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Insert Table' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.grid')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Insert Table' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Insert Attachment' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.paperclip')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Insert Attachment' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Pencil' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.pencil_tip')) }),
        groupID: 'edit-group',
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Pencil' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Search' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.search_things')) }),
        // 尾随区域独立项，不参与分组
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Search' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'Share' }),
        icon: new ToolBarV2SymbolGlyph({ normal: new SymbolGlyphModifier($r('sys.symbol.share')) }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        action: () => {
          this.promptAction.showToast({ message: 'Share' });
        }
      }),
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: 'More' }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        isShowText: false,
        // 溢出菜单按钮，收纳空间不足的子项
        isShowOverflowMenu: true
      })
    ],
    // 停靠顶部，固定态
    initialParams: { dockArea: DockArea.TOP, state: ToolBarState.FIXED },
    advancedToolBarModifier: new AdvancedToolBarV2Modifier()
      // 交叉轴长度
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
          // 顶部PADDING避让，标题区不被内容覆盖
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

