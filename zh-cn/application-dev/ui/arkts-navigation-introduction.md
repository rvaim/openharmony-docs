# 组件导航和页面路由概述
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @tsj_20201-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->

页面是指由布局、组件、交互逻辑等构成的可视化交互单元，承载着特定功能逻辑与信息展示，是用户与应用进行操作交互的核心界面载体。一个完整的应用往往由多个页面组成，组件导航（[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)）和页面路由（[@ohos.router](../reference/apis-arkui/arkts-apis-uicontext-router.md)）均提供了应用内的页面跳转能力。

- 在组件导航（Navigation）框架下，“页面”通过[NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md)组件承载，特指一个NavDestination组件包含的内容。
- 在页面路由（@ohos.router）框架下，“页面”特指@Entry装饰的自定义组件。

相较而言，组件导航（Navigation）将页面放在Navigation组件内部进行跳转，具备更强的一次开发多端部署能力，可以进行更加灵活的页面栈操作，同时支持更丰富的动效和生命周期。因此，推荐使用组件导航（Navigation）来实现页面跳转以及组件内的跳转，以获得更佳的使用体验。

## 架构差异

从ArkUI组件树层级上来看，原先由Router管理的Page在页面栈管理节点Stage的下面。Navigation作为导航容器组件，可以挂载在单个page节点下，也可以叠加、嵌套。Navigation管理了标题栏、内容区和工具栏，内容区用于显示用户自定义页面的内容，并支持页面的路由能力。Navigation的这种设计上有如下优势：

![image](figures/Navigation和Router架构图.png)

1. 接口上显式区分标题栏、内容区和工具栏，实现更加灵活的管理和UX动效能力；

2. 显式提供路由容器概念，由开发者决定路由容器的位置，支持在全模态、半模态、弹窗中显示；

3. 整合UX设计和一次开发多端部署能力，默认提供统一的标题显示、页面切换和单双栏适配能力；

4. 基于通用[@Builder](../ui/state-management/arkts-builder.md)能力，由开发者决定页面别名和页面UI对应关系，提供更加灵活的页面配置能力；

5. 基于组件属性动效和共享元素动效能力，将页面切换动效转换为组件属性动效实现，提供更加丰富和灵活的切换动效；

6. 开放了页面栈对象，开发者可以继承，能更好地管理页面显示。

## 能力对比

| 业务场景                                      | Navigation                            | Router                                 |
| --------------------------------------------- | ------------------------------------- | -------------------------------------- |
| 一次开发多端部署能力                                      | 支持，Auto模式自适应单栏和双栏显示。    | 不支持                                 |
| 跳转指定页面                                  | [pushPath](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pushpath10) & [pushDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pushdestination11)            | [pushUrl](../reference/apis-arkui/arkts-apis-uicontext-router.md#pushurl) & [pushNamedRoute](../reference/apis-arkui/arkts-apis-uicontext-router.md#pushnamedroute)               |
| 跳转HSP中页面                                 | 支持                                  | 支持                                   |
| 跳转HAR中页面                                 | 支持                                  | 支持                                   |
| 跳转传参                                      | 支持                                  | 支持                                  |
| 获取指定页面参数                              | 支持                                  | 不支持                                 |
| 传参类型                                      | 传参为对象形式。                        | 传参为对象形式，对象中暂不支持方法变量。 |
| 跳转结果回调                                  | 支持                                  | 支持                                   |
| 跳转单例页面                                  | 支持                                  | 支持                                   |
| 页面返回                                      | 支持                                  | 支持                                   |
| 页面返回传参                                  | 支持                                  | 支持                                   |
| 返回指定路由                                  | 支持                                  | 支持                                   |
| 页面返回弹窗                                  | 支持，通过路由拦截实现。                | [showAlertBeforeBackPage](../reference/apis-arkui/arkts-apis-uicontext-router.md#showalertbeforebackpage)             |
| 路由替换                                      | [replacePath](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#replacepath11) & [replacePathByName](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#replacepathbyname11)        | [replaceUrl](../reference/apis-arkui/arkts-apis-uicontext-router.md#replaceurl) & [replaceNamedRoute](../reference/apis-arkui/arkts-apis-uicontext-router.md#replacenamedroute)          |
| 路由栈清理                                    | [clear](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#clear10)                                 | [clear](../reference/apis-arkui/arkts-apis-uicontext-router.md#clear)                                  |
| 清理指定路由                                  | [removeByIndexes](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#removebyindexes11) & [removeByName](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#removebyname11)        | 不支持                                 |
| 转场动画                                      | 支持                                  | 支持                                   |
| 自定义转场动画                                | 支持                                  | 支持，动画类型受限。                     |
| 屏蔽转场动画                                  | 支持全局和单次。                        | 支持，在[pageTransition()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#pagetransition9)中将PageTransitionEnter()与PageTransitionExit()的duration设为0，或将type设为RouteType.None。 |
| geometryTransition共享元素动画                | 支持（NavDestination之间共享）。        | 不支持                                 |
| 页面生命周期监听                              | [UIObserver.on('navDestinationUpdate')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onnavdestinationupdate11) | [UIObserver.on('routerPageUpdate')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onrouterpageupdate11)     |
| 获取页面栈对象                                | 支持                                  | 不支持                                 |
| 路由拦截                                      | 支持通过[setInterception](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#setinterception12)做路由拦截。      | 不支持                                 |
| 路由栈信息查询                                | 支持                                  | [getState()](../reference/apis-arkui/arkts-apis-uicontext-router.md#getstate)|
| 路由栈move操作                                | [moveToTop](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#movetotop10)   & [moveIndexToTop](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#moveindextotop10)             | 不支持                                 |
| 沉浸式效果                                    | 支持，参考[使用Navigation实现页面级沉浸式效果](./arkts-navigation-page-level-config.md)。    | 不支持，需通过window配置。               |
| 页面节点数量限制与内存回收                          | 支持，通过[configuration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#configuration)配置，参考[Navigation内存优化](./arkts-navigation-memory-optimization.md)。 | 不支持                                 |
| 页面状态保存与恢复                                | [onSaveState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onsavestate) & [onRestoreState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onrestorestate) | 不支持                                 |
| 后台应用被系统终止后恢复路由栈                          | 支持，通过[recoverable()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#recoverable14)配置。 | 支持，通过[RouterOptions](../reference/apis-arkui/js-apis-router.md#routeroptions)或[NamedRouterOptions](../reference/apis-arkui/js-apis-router.md#namedrouteroptions10)的recoverable字段配置（默认为true）。 |
| 页面级旋转                                      | [preferredOrientation()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#preferredorientation19) | 不支持，需通过window配置。               |
| 页面级状态栏样式                                  | [systemBarStyle()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systembarstyle12) | 不支持，需通过window配置。               |
| 设置页面标题栏（titlebar）和工具栏（toolbar） | 支持                                  | 不支持                                 |
| 模态嵌套路由                                  | 支持                                  | 不支持                                 |