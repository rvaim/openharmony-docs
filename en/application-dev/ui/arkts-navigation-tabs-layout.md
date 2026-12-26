# Setting the Tabs Layout Mode
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=63d23ba3ef8bf6a2707d4e2324a9c8a283f73307 translatedAt=2026-12-21T02:41:11.537Z pushedAt=2026-12-22T10:47:04.888Z nl=1 -->

The Tabs component supports three layout modes: bottom navigation, top navigation, and side navigation, each suitable for different scenarios.

## Choosing an Appropriate Layout Mode

Different layout modes are suitable for different business scenarios. You can choose an appropriate layout mode based on your actual requirements.

| Layout Mode | Navigation Bar Position | Applicable Scenarios |
| -------- | -------- | -------- |
| Bottom Navigation | Bottom | Main navigation of an application, such as switching between function modules like Home, Discover, Recommended, and Me, with 3 to 5 tabs for convenient one-handed operation |
| Top Navigation | Top | Content subdivision, such as news categories (Following, Video, Digital, etc.) and theme categories (image, video, font, etc.), with many categories that require frequent and quick switching |
| Side Navigation | Side | Function module switching in landscape/wide-screen mode, such as switching function modules on tablets and foldable devices in wide-screen state; for advanced capabilities such as region composition customization and breakpoint adaptation, use barStyle(SIDEBAR) to enhance the side navigation. For details, see [Setting the Enhanced Side Navigation Bar for Tabs](arkts-navigation-tabs-sidebar.md) |

## Setting the Bottom Navigation Bar

Bottom navigation is the most common navigation mode in applications. The bottom navigation bar is located at the bottom of the level-1 page of the application. It enables the user to quickly have a picture of the feature categories the moment they open the application. In addition, it facilitates one-hand operations of the user. Bottom navigation generally exists as a main navigation form of an application, in that it provides convenient access to primary destinations anywhere in the application.


  **Figure 1** Bottom navigation bar  

![bottom-navigation](figures/bottom-navigation.gif)


The position of the navigation bar is specified by the [barPosition](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabsoptions15) attribute of **Tabs**. By default, **barPosition** is set to **BarPosition.Start**, which means that the navigation bar is located on the top. To display the navigation bar at the bottom, set **barPosition** to **BarPosition.End**.


<!-- @[bottom_navigation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/BottomTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.End }) {
  // Content of TabContent: Home, Discover, Recommended, Me
  // ...
}
```

You can customize the appearance of the bottom navigation bar by setting the [BottomTabBarStyle](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#bottomtabbarstyle9) attribute of **TabContent**. For details, see [Example 8: Using Symbol Icons for Bottom Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#example-8-set-bottom-tab-to-use-symbol-icon).

## Setting the Top Navigation Bar

Top navigation comes in handy when there are many content categories and users need to frequently switch between them. It is usually a further subdivision of the categories in the bottom navigation bar. For example, a theme application may provide a top navigation bar that classifies themes into image, video, and font.

  **Figure 2** Top navigation bar  

![top-navigation](figures/top-navigation.gif)


<!-- @[top_navigation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/TopTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.Start }) {
  // Content of TabContent: Following, Video, Games, Digital, Technology, Sports, Movies
  // ...
}
```

## Setting the Side Navigation Bar

Side navigation is seldom used in applications. It is more applicable to landscape screens. Because the natural eye movement pattern is from left to right, the side navigation bar is located on the left side by default.

Side navigation is implemented through the `vertical` attribute and is suitable for simple vertical tab layouts, with relatively basic capabilities. Starting from API version 26.0.1, Tabs also provides a more feature-rich and customizable enhanced sidebar capability, supporting features such as region composition customization, display mode adaptive breakpoints, expand/collapse control, and tab grouping and color schemes. For details, see [Setting the Enhanced Side Navigation Bar for Tabs](arkts-navigation-tabs-sidebar.md).

  **Figure 3** Side navigation bar  

![side-navigation](figures/side-navigation.png)


To implement the side navigation bar, set the [vertical](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#vertical) attribute of the **Tabs** component to **true** (**false** by default), indicating that the content page and navigation bar are aligned vertically.



<!-- @[side_navigation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/SideTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.Start }) {
  // Content of TabContent: Home, Discover, Recommended, Me
  // ...
}
// ...
.vertical(true)
.barWidth(100)
.barHeight(200)
```


>**NOTE**
>
> - When the **vertical** attribute is set to **false**, the tab bar takes up the whole screen width by default. Set [barWidth](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barwidth) to a proper value.
>
> - When the **vertical** attribute is set to **true**, the tab bar takes up the actual content height by default. Set [barHeight](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barheight) to a proper value.
