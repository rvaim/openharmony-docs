# 设置Tabs布局方式
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->

Tabs组件支持底部导航、顶部导航、侧边导航三种布局方式，分别适用于不同的场景。

## 选择合适的布局方式

不同布局方式适用于不同的业务场景，开发者可根据实际需求选择合适的布局方式。

| 布局方式 | 导航栏位置 | 适用场景 |
| -------- | -------- | -------- |
| 底部导航 | 底部 | 应用主导航，如首页、发现、推荐、我的等功能模块切换，页签数量3-5个，方便单手操作 |
| 顶部导航 | 顶部 | 内容细分，如资讯分类（关注、视频、数码等）、主题分类（图片、视频、字体等），分类较多、需要频繁快速切换 |
| 侧边导航 | 侧边 | 横屏/宽屏功能模块切换，如平板、折叠屏宽屏状态下进行功能模块切换；若需区域组成定制、断点自适应等高级能力，可使用barStyle(SIDEBAR)增强侧边导航，详见[设置Tabs增强侧边导航栏](arkts-navigation-tabs-sidebar.md) |

## 设置底部导航栏

底部导航是应用中最常见的一种导航方式。底部导航位于应用一级页面的底部，用户打开应用，能够分清整个应用的功能分类，以及页签对应的内容，并且其位于底部更加方便用户单手操作。底部导航一般作为应用的主导航形式存在，其作用是将用户关心的内容按照功能进行分类，迎合用户使用习惯，方便在不同模块间的内容切换。


  **图1** 底部导航栏  

![底部导航](figures/底部导航.gif)


导航栏位置使用Tabs的[barPosition](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabsoptions15)属性进行设置。默认情况下，导航栏位于顶部，此时，barPosition为BarPosition.Start。设置为底部导航时，需要将barPosition设置为BarPosition.End。


<!-- @[bottom_navigation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/BottomTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.End }) {
  // TabContent的内容：首页、发现、推荐、我的
  // ...
}
```

底部导航栏可通过设置TabContent的[BottomTabBarStyle](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#bottomtabbarstyle9)来实现底部页签样式，详细示例请参考：[示例8（设置底部页签使用symbol图标）](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#示例8设置底部页签使用symbol图标)。

## 设置顶部导航栏

当内容分类较多，用户对不同内容的浏览概率相差不大，需要经常快速切换时，一般采用顶部导航模式进行设计，作为对底部导航内容的进一步划分，常见一些资讯类应用对内容的分类为关注、视频、数码，或者主题应用中对主题进行进一步划分为图片、视频、字体等。

  **图2** 顶部导航栏  

![顶部导航](figures/顶部导航.gif)


<!-- @[top_navigation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/TopTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.Start }) {
  // TabContent的内容:关注、视频、游戏、数码、科技、体育、影视
  // ···
}
```

## 设置侧边导航栏

侧边导航是应用较为少见的一种导航模式，更多适用于横屏界面，用于对应用进行导航操作，由于用户的视觉习惯是从左到右，侧边导航栏默认为左侧侧边栏。

侧边导航通过vertical属性实现，适用于简单的纵向页签排布，能力较为基础。从API版本26.0.1开始，Tabs还提供了功能更丰富、可定制性更强的增强侧边栏能力，支持区域组成定制、显示模式自适应断点、展开收起控制、页签分组与配色等特性，详见[设置Tabs增强侧边导航栏](arkts-navigation-tabs-sidebar.md)。

  **图3** 侧边导航栏  

![侧边导航](figures/侧边导航.png)


实现侧边导航栏需要将Tabs的[vertical](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#vertical)属性设置为true，vertical默认值为false，表明内容页和导航栏垂直方向排列。



<!-- @[side_navigation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/SideTabBar.ets) -->

``` TypeScript
  Tabs({ barPosition: BarPosition.Start }) {
    // TabContent的内容:首页、发现、推荐、我的
    // ···
  }
// ···
  .vertical(true)
  .barWidth(100)
  .barHeight(200)
```


>**说明：**
>
> - vertical为false时，tabbar的宽度默认为撑满屏幕的宽度，需要设置[barWidth](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barwidth)为合适值。
>
> - vertical为true时，tabbar的高度默认为实际内容的高度，需要设置[barHeight](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barheight)为合适值。
