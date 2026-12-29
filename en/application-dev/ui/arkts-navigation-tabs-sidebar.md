# Setting the Tabs Enhanced Side Navigation Bar
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=bd030479981e73d53913c6eb49fd8e166070ceff translatedAt=2026-12-21T03:05:31.636Z pushedAt=2026-12-22T10:47:56.744Z nl=1 -->

In addition to bottom navigation and top tab switching, the [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) component also supports sidebar navigation. Sidebar navigation is suitable for switching function modules in wide-screen scenarios. By arranging the tab bar vertically on the side of the container, it presents function categories to users, improving space utilization and switching efficiency on wide-screen devices.

The Tabs component can implement basic side navigation through the `vertical(true)` property. This method supports only simple vertical tab layout and is suitable for scenarios with few function categories and no complex customization. Starting from API version 26.0.1, Tabs provides a more feature-rich and customizable sidebar capability. Through the [barStyle](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barstyle) property of Tabs, the tab bar can be switched to the sidebar style, and a series of properties with the `sidebar` prefix can be used to customize the sidebar position, area composition, style, and breakpoint adaptivity. This is suitable for scenarios on wide-screen devices that have high requirements for function module division, area composition customization, and display mode adaptivity.

## Enabling the Tabs Enhanced Sidebar

The enhanced sidebar consists of multiple areas arranged from top to bottom and from inside to outside. Each area can be customized with its corresponding property.

<!--RP1--><!--RP1End-->

1. TitleBar: Set through the [sidebarTitleBar](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) property. It is displayed above the Header area and contains an icon and text.

2. Header: Set through the [sidebarHeader](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarheader) property to customize the header content. It does not scroll with the tab list.

3. Search: Enabled through the [sidebarSearchable](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarsearchable) property. It is located below the Header and above the TabList, and supports custom search filtering logic.

4. TabList: Carries the tab items and can scroll. It supports setting tab grouping through the [sidebarSection](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md) property to display tabs by title category.

5. Footer: Set through the [sidebarFooter](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarfooter) property. It scrolls with the tab list and is located at the end of the tab list.

6. BottomBar: Set through the [sidebarBottomBar](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarbottombar) property. It does not scroll with the tab list and is fixed at the bottom of the sidebar.

7. ControlButton: Set whether to display it through the [showSidebarControlButton](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#showsidebarcontrolbutton) property. Clicking this button controls the expand or collapse of the sidebar. For details, see [Expanding and Collapsing the Tabs Enhanced Sidebar](#expanding-and-collapsing-the-tabs-enhanced-sidebar).

Header, Footer, and BottomBar all accept parameters of the [ComponentContent](../reference/apis-arkui/js-apis-arkui-ComponentContent.md) type and support passing in custom component content. For detailed property descriptions of each area and tab grouping, see [Tabs Component Reference](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) and [TabContent Component Reference](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md).

The following example demonstrates the basic usage of the fixed sidebar style. It sets `TabBarStyle.SIDEBAR` through `barStyle` and configures Header, Footer, BottomBar, Searchable, and the control button to build a complete side navigation bar containing all areas.

> **NOTE**
>
> When the tab list scrolls, gradient blur mask effects are generated at the edges of the Header and BottomBar, implementing a visual transition between the tab list and the fixed areas.

<!-- @[sidebar_tabs_page](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SidebarTabs/entry/src/main/ets/pages/SidebarTabsPage.ets) -->

``` TypeScript
import { ComponentContent } from '@kit.ArkUI';

/**
 * SidebarTabsPage: fixed sidebar style page.
 * Use TabBarStyle.SIDEBAR and configure sidebarHeader / sidebarFooter / sidebarBottomBar / sidebarSearchable.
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

Set the display style of the tab bar to the side tab bar style to enable the enhanced sidebar capability. Through the [barStyle](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barstyle) property, set the [TabBarStyle](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabbarstyle) enum to configure the enhanced sidebar style. The supported styles include:

- Fixed side tab bar style, in which the tab bar is always displayed as a sidebar.
- Adaptive side tab bar style, in which the tab bar can automatically switch between the bottom tab bar style and the sidebar style based on the Tabs container width. For the specific switching rules, see [Adaptively Switching the Tabs Enhanced Sidebar Based on Device Size](#adaptively-switching-the-tabs-enhanced-sidebar-based-on-device-size).

The position of the side tab bar is set through the [sidebarPosition](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebarposition) property. The optional values are [BarPosition](../reference/apis-arkui/arkui-ts/ts-container-tabs.md).Start and BarPosition.End, and the default value is BarPosition.Start. Start indicates that the side tab bar is located on the start side of the Tabs container, and End indicates that it is located on the end side.

## Expanding and Collapsing the Tabs Enhanced Sidebar

The [showSidebarControlButton](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#showsidebarcontrolbutton) property sets whether to display the button that controls the expand or collapse of the sidebar. It is not displayed by default. Clicking this button controls the expand or collapse of the sidebar, and the switching process has a transition animation.

The default position of this button is on the left side of the sidebar. When the [sidebarTitleBar](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) title bar is also set, the button moves from the default left position to the right side of the title bar.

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

## Adaptively Switching the Tabs Enhanced Sidebar Based on Device Size

When the `TabBarStyle.SIDEBAR_ADAPTABLE` adaptive style is used, the tab bar automatically switches between the bottom tab bar and the sidebar based on the Tabs container width. The display mode after switching is represented by the [TabBarDisplayMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabbardisplaymode) enum.

The Tabs container width breakpoints are divided into three tiers (global default values):

| Breakpoint | Width range |
| -------- | -------- |
| sm | [0, 600vp) |
| md | [600vp, 840vp) |
| lg | [840vp, +∞) |

When the breakpoints are not customized through [barDisplayModeBreakpoint](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#bardisplaymodebreakpoint), the default determination rule is:

- Container width ≥ 840vp (lg): TabBarDisplayMode.SIDEBAR
- Container width < 840vp (sm/md): TabBarDisplayMode.BOTTOM_TABBAR

> **NOTE**
>
> When a divider ([sidebarDivider](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#sidebardivider)) is set and visible, if `minSidebarWidth + minContentWidth` is greater than the container width, the width constraint cannot be satisfied, and the display is forcibly downgraded to the `BOTTOM_TABBAR` style. When the divider is not visible, this constraint does not take effect.

The [barDisplayModeBreakpoint](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#bardisplaymodebreakpoint) property can customize the display mode under different container width breakpoints. It takes effect only when `barStyle` is set to `TabBarStyle.SIDEBAR_ADAPTABLE`. [TabsBreakpointType&lt;T&gt;](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) provides three optional fields, `sm`, `md`, and `lg`, which correspond to values in different width ranges. When not set through this API, the default value is `{ sm: BOTTOM_TABBAR, md: BOTTOM_TABBAR, lg: SIDEBAR }`. When this property is set and is not null, the display mode is returned completely according to the customized three tiers, overriding the default 840vp determination rule. When it is set to undefined, the default display mode is restored.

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

The [onBarDisplayModeChange](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#onbardisplaymodechange) event can listen for display mode switching. The callback parameter is the [TabBarDisplayMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabbardisplaymode) value after switching.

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

The [getBarDisplayMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#getbardisplaymode) method of [TabsController](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabscontroller) can actively query the current display mode of the Tabs component.
