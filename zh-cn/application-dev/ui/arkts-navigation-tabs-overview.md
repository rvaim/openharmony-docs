# Tabs概述
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->


当页面信息较多时，为了让用户能够聚焦于当前显示的内容，需要对页面内容进行分类，提高页面空间利用率。[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)组件可以在一个页面内快速实现视图内容的切换，一方面提升查找信息的效率，另一方面精简用户单次获取到的信息量。

## 组件结构

  Tabs组件的页面组成包含两个部分，分别是[TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md)和[TabBar](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#tabbar)。TabContent是内容页，TabBar是页签栏，页面结构如下图所示，根据不同的导航类型，布局会有区别，可以分为底部导航、顶部导航、侧边导航，其导航栏分别位于底部、顶部和侧边。

  **图1** Tabs组件布局示意图  

![tabs-layout](figures/tabs-layout.png)

>**说明：**
>
> - TabContent组件不支持设置通用宽度属性，其宽度默认撑满Tabs父组件。
>
> - TabContent组件不支持设置通用高度属性，其高度由Tabs父组件高度与TabBar组件高度决定。


Tabs使用花括号包裹TabContent，如图2，其中TabContent显示相应的内容页。


  **图2** Tabs与TabContent使用  

![tabs-tabscontent](figures/tabs-tabscontent.png)


每一个TabContent对应的内容需要有一个页签，可以通过TabContent的[tabBar](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#tabbar)属性进行配置，设置其对应页签中的内容，tabBar作为内容的页签。

设置多个内容时，需在[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)内按照顺序放置多个[TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md)。

## 使用场景

Tabs组件适用于需要对页面内容进行分类、快速切换视图的场景。不同典型场景下的使用指导参考下表：

| 文档 | 说明 |
| ----- | ---- |
| [设置Tabs布局方式](arkts-navigation-tabs-layout.md) | 根据导航栏位置的不同，Tabs组件可分为底部导航、顶部导航、侧边导航三种布局方式，分别适用于应用主导航、内容细分、宽屏功能切换等场景。 |
| [设置Tabs增强侧边导航栏](arkts-navigation-tabs-sidebar.md) | 对于宽屏设备上有区域组成定制、断点自适应、展开收起等高级需求的场景，可使用Tabs增强侧边导航栏。|<!--RP1-->
| [Tabs典型场景开发指导](arkts-navigation-tabs-guide.md) | 关于导航栏滑动限制、固定/滚动/自定义导航栏、切换指定页签、适老化、页面缓存等典型场景的开发指导。 |<!--RP1End-->