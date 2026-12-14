# 设置Tabs增强侧边导航栏
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->

[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)组件除了支持底部导航、顶部页签切换外，还支持侧边栏导航。侧边栏导航适用于宽屏场景下的功能模块切换，通过页签栏在容器侧边的纵向排布，将功能分类呈现给用户，提升宽屏设备上的空间利用率和切换效率。

Tabs组件可通过vertical(true)属性实现基础的侧边导航，该方式仅支持简单的纵向页签排布，适用于功能分类较少、无需复杂定制的场景。从API版本26.0.1开始，Tabs提供了功能更丰富、可定制性更强的侧边栏能力，通过Tabs的[barStyle](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barstyle)属性可以将页签栏切换为侧边栏样式，并配合一系列`sidebar`前缀的属性对侧边栏的位置、组成区域、样式、断点自适应等进行定制，适用于宽屏设备上对功能模块划分、区域组成定制、显示模式自适应等有较高要求的场景。

## 开启Tabs增强侧边栏

增强侧边栏由多个区域自上而下、由内而外组成，每个区域可通过对应的属性自定义内容。

<!--RP1--><!--RP1End-->

1. TitleBar（标题栏）：通过[sidebarTitleBar](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebartitlebar)属性设置，显示在Header区域上方，包含图标和文本。

2. Header（页头）：通过[sidebarHeader](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarheader)属性设置，自定义头部内容，不随页签列表滚动。

3. Search（搜索栏）：通过[sidebarSearchable](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarsearchable)属性开启，位于Header下方、TabList上方，支持自定义搜索过滤逻辑。

4. TabList（页签列表区域）：承载页签项，可滚动。支持通过[sidebarSection](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#sidebarsection)属性设置页签分组，将页签按标题归类展示。

5. Footer（尾部）：通过[sidebarFooter](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarfooter)属性设置，随页签列表滚动，位于页签列表尾部。

6. BottomBar（固定底部）：通过[sidebarBottomBar](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarbottombar)属性设置，不随页签列表滚动，固定在侧边栏底部。

7. ControlButton（控制按钮）：通过[showSidebarControlButton](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#showsidebarcontrolbutton)属性设置是否显示，点击该按钮可控制侧边栏的展开或收起，详见[展开收起Tabs增强侧边栏](#展开收起tabs增强侧边栏)。

Header、Footer、BottomBar均接收[ComponentContent](../reference/apis-arkui/js-apis-arkui-ComponentContent.md)类型的参数，支持传入自定义组件内容。各区域及页签分组的详细属性说明请参考[Tabs组件参考](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)和[TabContent组件参考](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md)。

以下示例展示了固定侧边栏样式的基本用法，通过barStyle设置TabBarStyle.SIDEBAR，并配置Header、Footer、BottomBar、Searchable及控制按钮，构建包含各区域组成的完整侧边导航栏。

> **说明**
>
> 页签列表滚动时，Header和BottomBar边缘会产生渐变模糊遮罩效果，实现页签列表与固定区域之间的视觉过渡。

<!-- @[sidebar_tabs_page](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SidebarTabs/entry/src/main/ets/pages/SidebarTabsPage.ets) -->

``` TypeScript
import { ComponentContent } from '@kit.ArkUI';

/**
 * SidebarTabsPage：固定侧边栏样式页面。
 * 使用 TabBarStyle.SIDEBAR，并配置 sidebarHeader / sidebarFooter / sidebarBottomBar / sidebarSearchable。
 */
@Builder
function sidebarHeaderBuilder() {
  Column() {
    Text('Header')
  }.width('100%').height(64).justifyContent(FlexAlign.Center)
}

@Builder
function sidebarFooterBuilder() {
  Column() {
    Text('Footer')
  }.width('100%').height(48).justifyContent(FlexAlign.Center)
}

@Builder
function sidebarBottomBarBuilder() {
  Column() {
    Text('BottomBar')
  }.width('100%').height(64).justifyContent(FlexAlign.Center)
}

// ...
      Tabs() {
        // ...
      }
      .barStyle(TabBarStyle.SIDEBAR)
      .sidebarHeader(new ComponentContent(this.getUIContext(), wrapBuilder(sidebarHeaderBuilder)))
      .sidebarFooter(new ComponentContent(this.getUIContext(), wrapBuilder(sidebarFooterBuilder)))
      .sidebarBottomBar(new ComponentContent(this.getUIContext(), wrapBuilder(sidebarBottomBarBuilder)))
      .sidebarSearchable({ placeholder: $r('app.string.search_placeholder') })
      .showSidebarControlButton(true)
```

设置页签栏的显示样式为侧边页签栏样式，即可开启增强侧边栏能力。通过[barStyle](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barstyle)属性设置[TabBarStyle](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabbarstyle)枚举，可以设置增强侧边栏样式，支持设置的样式包括：

- 固定侧边页签栏样式，页签栏始终以侧边栏形式显示。
- 自适应侧边页签栏样式，页签栏可根据Tabs容器宽度在底部页签栏样式和侧边栏样式之间自动切换，具体切换规则参见[根据设备尺寸自适应切换Tabs增强侧边栏](#根据设备尺寸自适应切换tabs增强侧边栏)。

侧边页签栏的位置通过[sidebarPosition](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarposition)属性设置，可选值为[BarPosition](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barposition枚举说明).Start和BarPosition.End，默认值为BarPosition.Start。Start表示侧边页签栏位于Tabs容器的起始侧，End表示位于结束侧。

## 展开收起Tabs增强侧边栏

通过[showSidebarControlButton](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#showsidebarcontrolbutton)属性设置是否显示控制侧边栏展开或收起的按钮，默认不显示。点击该按钮可以控制侧边栏展开或收起，切换过程有过渡动画。

该按钮的默认位置在侧边栏左侧。当同时设置了[sidebarTitleBar](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebartitlebar)标题栏时，按钮会从默认的左侧位置移动到标题栏的右侧。

<!-- @[sidebar_tabs_title_bar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SidebarTabs/entry/src/main/ets/pages/AdaptiveSidebarTabsPage.ets) -->

``` TypeScript
Tabs() {
  // ...
}
.barStyle(TabBarStyle.SIDEBAR_ADAPTABLE)
.sidebarTitleBar({ icon: $r('sys.media.ohos_app_icon'), text: 'TitleBar' })
// ...
.showSidebarControlButton(true)
```

<!--RP2--><!--RP2End-->

## 根据设备尺寸自适应切换Tabs增强侧边栏

当使用`TabBarStyle.SIDEBAR_ADAPTABLE`自适应样式时，页签栏会根据Tabs容器宽度在底部页签栏和侧边栏之间自动切换，切换后的显示模式通过[TabBarDisplayMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabbardisplaymode)枚举表示。

Tabs容器宽度断点划分为三档（全局默认值）：

| 断点 | 宽度范围 |
| -------- | -------- |
| sm | [0, 600vp) |
| md | [600vp, 840vp) |
| lg | [840vp, +∞) |

未通过[barDisplayModeBreakpoint](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#bardisplaymodebreakpoint)自定义断点时，默认判定规则为：

- 容器宽度 ≥ 840vp（lg）：TabBarDisplayMode.SIDEBAR
- 容器宽度 < 840vp（sm/md）：TabBarDisplayMode.BOTTOM_TABBAR

> **说明**
>
> 当设置了分割线（[sidebarDivider](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebardivider)）且分割线显形时，若`minSidebarWidth + minContentWidth`大于容器宽度，由于宽度约束无法满足，会强制降级显示为`BOTTOM_TABBAR`样式。分割线不显形时，该项约束不生效。

通过[barDisplayModeBreakpoint](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#bardisplaymodebreakpoint)属性可以自定义不同容器宽度断点下的显示模式，仅当`barStyle`设置为`TabBarStyle.SIDEBAR_ADAPTABLE`时生效。[TabsBreakpointType&lt;T&gt;](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabsbreakpointtypet)提供`sm`、`md`、`lg`三个可选字段，分别对应不同宽度范围的值。未通过该接口设置时，默认值为：`{ sm: BOTTOM_TABBAR, md: BOTTOM_TABBAR, lg: SIDEBAR }`。设置该属性且非null时，将完全按照自定义的三档返回显示模式，覆盖默认的840vp判定规则；设置为undefined时恢复默认显示模式。

<!-- @[sidebar_tabs_display_mode_breakpoint](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SidebarTabs/entry/src/main/ets/pages/AdaptiveSidebarTabsPage.ets) -->

``` TypeScript
Tabs() {
  // ...
}
.barStyle(TabBarStyle.SIDEBAR_ADAPTABLE)
// ...
.barDisplayModeBreakpoint(
  {
    sm: TabBarDisplayMode.BOTTOM_TABBAR,
    md: TabBarDisplayMode.BOTTOM_TABBAR,
    lg: TabBarDisplayMode.SIDEBAR,
  }
)
```

通过[onBarDisplayModeChange](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#onbardisplaymodechange)事件可以监听显示模式的切换，回调参数为切换后的[TabBarDisplayMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabbardisplaymode)值。

<!-- @[sidebar_tabs_on_display_mode_change](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SidebarTabs/entry/src/main/ets/pages/AdaptiveSidebarTabsPage.ets) -->

``` TypeScript
Tabs() {
  // ...
}
.barStyle(TabBarStyle.SIDEBAR_ADAPTABLE)
// ...
.onBarDisplayModeChange((mode: TabBarDisplayMode) => {
  hilog.info(DOMAIN, TAG, 'TabBarDisplayMode change to %{public}s', `${mode}`)
})
```

通过[TabsController](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabscontroller)的[getBarDisplayMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#getbardisplaymode)方法可以主动查询当前Tabs组件的显示模式。
