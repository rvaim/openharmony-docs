# 使用Navigation实现页面级沉浸式效果
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @huangxiaolinabc-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @Giacinta-->
<!--Adviser: @Brilliantry_Rui-->

沉浸式页面是指应用内容延伸到状态栏、导航条（导航指示条）等系统栏区域，获得更大显示面积和更强视觉沉浸感的页面形态，常见于图片浏览、视频播放、阅读、地图等场景。[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)和[NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md)提供了页面级的沉浸式能力：状态栏样式、状态栏与导航条显隐、页面显示方向均跟随页面切换自动生效与还原，无需开发者监听页面切换并手动调用window接口完成设置与还原。关于组件导航与页面路由的整体介绍，请参考[组件导航和页面路由概述](arkts-navigation-introduction.md)。

## 使用场景

### 与安全区延伸的关系

Navigation与NavDestination从API版本11开始已默认开启安全区延伸，页面背景及标题栏、工具栏背景可直接延伸到状态栏、导航条之下，无需额外配置；内容区延伸到标题栏之下等更多用法详见[Navigation与安全区延伸](#navigation与安全区延伸)。

### 与窗口沉浸式方案的选择

窗口沉浸式基于window接口（[setWindowLayoutFullScreen](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)、[setWindowSystemBarProperties](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowsystembarproperties9)、[setSpecificSystemBarEnabled](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11)、[setPreferredOrientation](../reference/apis-arkui/arkts-apis-window-Window.md#setpreferredorientation9-1)）实现，作用范围是整个窗口；Navigation页面级能力的作用范围是单个页面。

需要说明的是，Navigation的页面级能力底层仍然是基于窗口的能力实现的，只是在页面维度做了增强：系统在页面进入、退出时自动完成对应窗口状态的设置与还原，等价于把开发者原本要手写的“页面显示时设置、页面隐藏时还原”逻辑收敛进了框架。因此两者并非并列的两套机制——页面级能力的最终效果仍等同于对应的window接口（如enableStatusBar()/enableNavigationIndicator()等同于[setSpecificSystemBarEnabled](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11)、preferredOrientation()等同于[setPreferredOrientation](../reference/apis-arkui/arkts-apis-window-Window.md#setpreferredorientation9-1)），受同样的设备与窗口形态限制，操作的也是同一份窗口状态，这也是两者不建议混用的原因。

两者的能力对比如下：

| 对比项 | 窗口沉浸式 | Navigation页面级能力 |
| --- | --- | --- |
| 作用范围 | 整个窗口，一次设置全局生效。 | 单个NavDestination页面。 |
| 生效与还原 | 需开发者在页面显示、隐藏时手动设置与还原。 | 进入页面自动生效，退出页面自动还原。 |
| 页面切换联动 | 不支持，需自行监听路由变化。 | 随路由栈栈顶页面自动切换。 |
| 使用前提 | 无，任意页面均可使用。 | 需使用Navigation，且主窗口为全屏窗口、Navigation占满整个页面。 |
| 典型场景 | 应用整体沉浸式风格统一，或目标页面不在Navigation中。 | 各页面沉浸式诉求不同，如列表页浅色状态栏、图片浏览页隐藏系统栏、视频页横屏全屏。 |

选择建议：

- 应用已使用Navigation，且不同页面的沉浸式诉求不同：优先使用本文的页面级能力。
- 应用全局使用同一种沉浸式风格，或目标页面不在Navigation中：使用[窗口沉浸式](../windowmanager/immersive-window-feature.md)即可。

## Navigation与安全区延伸

安全区与避让区域的基本概念、安全区延伸的实现原理参考[安全区域延伸](./arkts-layout-development-safearea-expand.md#基本概念)。Navigation提供了两个与安全区延伸相关的能力：

### Navigation衔接系统栏

Navigation与NavDestination从API版本11开始默认开启了安全区域延伸（等同于默认设置了[expandSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea)），无需额外配置即可获得以下效果：

- 给Navigation/NavDestination容器设置背景色、背景图时，背景默认延伸到状态栏、导航条之下（仅背景延伸，布局与前景内容仍位于安全区内）。
- 标题栏、底部工具栏与系统栏接壤时，其背景色与模糊效果默认延伸，栏内的文字与图标仍位于安全区域内。

若对Navigation显式调用expandSafeArea()，默认延伸行为将由显式参数覆盖。

以下示例使用Navigation和[toolbarConfiguration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10)，让底部工具栏背景与系统导航区域默认衔接。若正文内容也需要向外延伸布局，需按[Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12)的约束隐藏对应标题栏或工具栏，或将其设为[BarStyle.STACK](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#barstyle12枚举说明)。示例使用的trail_map.svg需从示例工程的entry/src/main/resources/base/media/目录复制到应用工程的同名目录。

> **说明：**
>
> 布局延伸（[ignoreLayoutSafeArea()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#ignorelayoutsafearea12)）、安全区占位（[safeAreaPadding()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)）等更多用法，参考[安全区域延伸](./arkts-layout-development-safearea-expand.md)。

<!-- @[safe_area_expand_navigation_bars](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/NavigationBars.ets) -->

```TypeScript
// 通过Navigation的底部工具栏提供收藏操作，观察工具栏背景与系统导航区域的衔接。
@Entry
@Component
struct NavigationBars {
  @State saved: boolean = false;

  build() {
    Navigation() {
      Column({ space: 14 }) {
        Image($r('app.media.trail_map'))
          .width('100%')
          .height(270)
          .objectFit(ImageFit.Cover)
          .borderRadius(16)
          .id('navigation-map')

        Text($r('app.string.north_lookout'))
          .fontSize(28)
          .fontWeight(FontWeight.Bold)
          .fontColor('#153637')
        Text($r('app.string.route_stats'))
          .fontSize(15)
          .fontColor('#396261')
        Text($r('app.string.route_intro'))
          .fontSize(16)
          .fontColor('#425A57')
      }
      .alignItems(HorizontalAlign.Start)
      .padding(20)
      .width('100%')
    }
    .title($r('app.string.coastal_reserve'), { backgroundColor: '#B4DED5' })
    .titleMode(NavigationTitleMode.Mini)
    // 底部工具栏接壤系统导航区域时，栏位背景可默认延伸。
    .toolbarConfiguration([{
      value: this.saved ? $r('app.string.saved') : $r('app.string.save_route'),
      action: () => {
        this.saved = !this.saved;
      }
    }], { backgroundColor: '#90C9BB' })
    .backgroundColor('#F5F0E4')
    .width('100%')
    .height('100%')
  }
}
```

如下图所示，绿色底部工具栏背景已延伸至系统导航区域，工具栏文字与图标仍位于导航按键上方。

![绿色工具栏背景延伸到底部系统导航区域，工具栏文字在导航按键上方](figures/safe-area-guide-navigation.jpeg)

### barStyle

Navigation/NavDestination的[title()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#title)属性、Navigation的[toolbarConfiguration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10)属性，均支持通过第二个入参（[NavigationTitleOptions](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationtitleoptions11) / [NavigationToolbarOptions](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationtoolbaroptions11)）指定标题栏（工具栏）选项，其中的barStyle用于指定标题栏（工具栏）与内容区的布局样式，决定内容区是否延伸到标题栏之下，各取值的含义与生效说明参考[BarStyle](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#barstyle12枚举说明)。

沉浸式场景常用的是BarStyle.SAFE_AREA_PADDING：内容区与标题栏保持上下布局，但内容区的渲染可以延伸到标题栏下方，滚动内容从半透明标题栏下方穿过。该模式需要配合滚动组件的[clipContent()](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)属性使用，其中滚动组件的裁剪模式默认为ContentClipMode.BOUNDARY，会把内容裁剪在组件边界内，渲染无法延伸到标题栏之下。需将其设置为ContentClipMode.SAFE_AREA（按安全区裁剪），列表项滚动时才能渲染到标题栏下方，取值说明参考[ContentClipMode](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)。

以下示例中，NavDestination子页将barStyle设置为SAFE_AREA_PADDING、标题栏使用半透明加模糊配置，并把列表组件OrangeList内Scroll的裁剪模式设置为ContentClipMode.SAFE_AREA，列表项滚动时即可渲染到标题栏之下：

<!-- @[BarStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationBarStyle.ets) -->

```TypeScript
// 公用列表内容：clipMode支持配置Scroll的裁剪模式，用于SAFE_AREA_PADDING子页
@Component
struct OrangeList {
  clipMode: ContentClipMode = ContentClipMode.BOUNDARY;
  private arr: Array<number> = [];

  aboutToAppear(): void {
    for (let i = 0; i < 30; ++i) {
      this.arr.push(i);
    }
  }

  build() {
    Scroll() {
      Column({ space: 10 }) {
        ForEach(this.arr, (item: number) => {
          Stack() {
            Text(`${item}`)
              .fontSize(20)
              .fontWeight(FontWeight.Bold)
          }
          .width('95%')
          .height(80)
          .borderRadius(10)
          .backgroundColor(Color.Orange)
        }, (item: number) => `${item}`)
      }
    }
    .width('100%')
    .height('100%')
    .clipContent(this.clipMode)
  }
}

// BarStyle.SAFE_AREA_PADDING：内容区渲染延伸到标题栏下
@Component
struct SafeAreaPaddingTitlePage {
  build() {
    NavDestination() {
      // 按安全区裁剪内容：列表项滚动时可渲染到标题栏之下
      OrangeList({ clipMode: ContentClipMode.SAFE_AREA })
    }
    .title('SAFE_AREA_PADDING', {
      backgroundColor: '#55EEb44f',
      backgroundBlurStyle: BlurStyle.BACKGROUND_THIN,
      barStyle: BarStyle.SAFE_AREA_PADDING
    })
  }
}

@Entry
@Component
struct NavigationBarStyle {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      Column({ space: 12 }) {
        Button('SAFE_AREA_PADDING')
          .width('80%')
          .onClick(() => {
            this.pageStack.pushPathByName('SafeAreaPaddingTitlePage', null);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('barStyle')
    .navDestination(this.pageMap)
    .width('100%')
    .height('100%')
  }

  @Builder
  pageMap(name: string) {
    if (name === 'SafeAreaPaddingTitlePage') {
      SafeAreaPaddingTitlePage()
    }
  }
}
```

![navigation-page-level-config-barStyle-SafeAreaPadding](figures/navigation-page-level-config-barStyle-SafeAreaPadding.gif)

## Navigation页面级能力

### 设置页面级状态栏样式

从API版本12开始，支持通过[systemBarStyle()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systembarstyle12)设置页面显示时的状态栏内容颜色（文字、图标等），Navigation与NavDestination均可配置，具体配置指导及约束如下：

- 配置位置：在Navigation上设置，对Navigation首页（路由栈内没有NavDestination时）生效；在NavDestination上设置，对该页面处于栈顶显示时生效。
- 样式生效与恢复：页面切换时，系统以首页或栈顶NavDestination设置的样式为准，即栈顶页面设置了有效样式则使用该样式，否则恢复为初次设置前备份的样式；页面设置了不同样式时，在页面转场开始时生效。
- 分栏模式：Split分栏模式下，内容区没有NavDestination时遵从Navigation首页的设置，否则遵从栈顶NavDestination的设置。
- 使用限制：仅支持在主窗口的主页面中使用，且Navigation需占满整个页面，非全屏窗口（悬浮窗、分屏等）下不生效。不建议与window的状态栏设置接口（如[setWindowSystemBarProperties](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowsystembarproperties9)）混合使用。

通过systemBarStyle()可以为深色背景页面配置浅色状态栏内容，为浅色背景页面配置深色状态栏内容，全程无需开发者监听页面切换或手动调用window接口记录和还原样式。

以下示例包含首页、浅色页、深色页三个页面，均通过[hideTitleBar()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#hidetitlebar)隐藏标题栏，以聚焦状态栏联动效果：系统默认标题栏文字为深色，在深色背景下需自定义标题将文字设置为浅色，无标题诉求时直接隐藏即可。三个页面的背景色都设置在NavDestination（或Navigation）上，而不是内层内容容器上，这样整个页面区域（含标题栏区域）都能应用对应的背景色。

<!-- @[SystemBarStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationSystemBarStyle.ets) -->

```TypeScript
import { window } from '@kit.ArkUI';

// 统一控制面板：包含跳转浅色、深色页面的按钮，有首页、浅色页、深色页共同引用
// 通过queryNavigationInfo获取所属Navigation的路由栈，无需各页面传入
@Component
struct ControlPanel {
  private stack: NavPathStack | undefined = undefined;

  aboutToAppear(): void {
    let info = this.queryNavigationInfo();
    this.stack = info?.pathStack;
  }

  build() {
    Column({ space: 12 }) {
      Button('push LightPage')
        .onClick(() => {
          this.stack?.pushPathByName('LightPage', null)
        })
      Button('push DarkPage')
        .onClick(() => {
          this.stack?.pushPathByName('DarkPage', null)
        })
    }
    .justifyContent(FlexAlign.Center)
  }
}

// 首页：浅色背景，状态栏内容使用深色
@Entry
@Component
struct NavigationSystemBarStyleDemo {
  private pageStack: NavPathStack = new NavPathStack();
  private homeBarStyle: window.SystemBarStyle = { statusBarContentColor: '#000000' };

  build() {
    Navigation(this.pageStack) {
      Column({ space: 20 }) {
        Text('MainPage')
          .fontSize(20)
        ControlPanel()
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    // 背景设置在Navigation上，整个页面区域均应用该背景色
    .backgroundColor('#FFF5F5F5')
    .systemBarStyle(this.homeBarStyle)
    .navDestination(this.pageMap)
  }

  @Builder
  pageMap(name: string) {
    if (name === 'LightPage') {
      LightPage()
    } else if (name === 'DarkPage') {
      DarkPage()
    }
  }
}

// 浅色页面：浅色背景，状态栏内容使用深色
@Component
struct LightPage {
  private lightBarStyle: window.SystemBarStyle = { statusBarContentColor: '#000000' };

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Text('LightPage')
          .fontSize(20)
        ControlPanel()
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    // 背景设置在NavDestination上，整个页面区域均应用该背景色
    .backgroundColor('#FFE8E8E8')
    .systemBarStyle(this.lightBarStyle)
  }
}

// 深色页面：深色背景，状态栏内容使用浅色
@Component
struct DarkPage {
  private darkBarStyle: window.SystemBarStyle = { statusBarContentColor: '#FFFFFF' };

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Text('DarkPage')
          .fontSize(20)
          .fontColor(Color.White)
        ControlPanel()
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    // 背景设置在NavDestination上，整个页面区域均应用该背景色
    .backgroundColor('#FF1A1A1A')
    .systemBarStyle(this.darkBarStyle)
  }
}
```

![navigation-page-level-config-systemBarStyle](figures/navigation-page-level-config-systemBarStyle.gif)

若设置了systemBarStyle()但状态栏样式未变化，常见原因与解决措施参考[常见问题](#常见问题)中对应条目。

### 设置页面级状态栏与导航条显隐

从API版本19开始，NavDestination通过[enableStatusBar()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#enablestatusbar19)与[enableNavigationIndicator()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#enablenavigationindicator19)控制进入页面后系统状态栏、导航条的显示与隐藏，进入页面自动生效，退出页面自动还原。

生效条件（两个接口相同，需全部满足）：

1. NavDestination属于应用主窗口页面，且主窗口为全屏窗口。
2. NavDestination所属的Navigation占满整个页面。
3. NavDestination占满整个Navigation组件。
4. NavDestination类型为[NavDestinationMode.STANDARD](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#navdestinationmode枚举说明11)。

以下示例中，首页不设置enableStatusBar()和enableNavigationIndicator()属性，状态栏与导航条默认显示；全屏图片浏览子页面设置隐藏状态栏与导航条，隐藏后页面布局自动延伸到原状态栏、导航条区域。

<!-- @[EnableStatusBar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationStatusBar.ets) -->

```TypeScript
// 首页：不设置enableStatusBar/enableNavigationIndicator，默认显示状态栏和导航条
@Entry
@Component
struct NavigationStatusBar {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      Column({ space: 20 }) {
        Text('MainPage')
          .fontSize(20)
        Button('push PhotoPage')
          .onClick(() => {
            this.pageStack.pushPathByName('PhotoPage', null)
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    .navDestination(this.pageMap)
  }

  @Builder
  pageMap(name: string) {
    if (name === 'PhotoPage') {
      PhotoPage()
    }
  }
}

@Component
struct PhotoPage {
  build() {
    NavDestination() {
      // 请将$r('app.media.startIcon')替换为实际图片资源
      Image($r('app.media.startIcon'))
        .width('100%')
        .height('100%')
        .objectFit(ImageFit.Contain)
    }
    .width('100%')
    .height('100%')
    .backgroundColor(Color.Black)
    .hideTitleBar(true)
    .enableStatusBar(false, true) // 进入页面隐藏状态栏
    .enableNavigationIndicator(false) // 进入页面隐藏导航条
  }
}
```

进入图片浏览页后，状态栏与导航条自动隐藏；返回首页后自动恢复显示，全程无需开发者监听页面切换或手动调用窗口接口设置与还原。实际效果依赖设备支持情况，等同于窗口的[setSpecificSystemBarEnabled](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11)接口能力。

![navigation-page-level-config-enableStatusBar](figures/navigation-page-level-config-enableStatusBar.gif)

若设置了enableStatusBar()/enableNavigationIndicator()但系统栏显隐未变化，常见原因与解决措施参考[常见问题](#常见问题)中对应条目。

### 设置页面级方向

针对视频播放、扫码、游戏等页面常需要单独横屏显示的场景，从API版本19开始，NavDestination的[preferredOrientation()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#preferredorientation19)可以用于设置页面对应的显示方向，转场到该页面后系统自动将应用主窗口切换到指定方向，退出页面后自动恢复，其中：

- 生效条件：主窗口为全屏窗口、Navigation占满整个页面、页面类型为[NavDestinationMode.STANDARD](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#navdestinationmode枚举说明11)。
- 实际效果依赖设备支持情况，同窗口[setPreferredOrientation](../reference/apis-arkui/arkts-apis-window-Window.md#setpreferredorientation9-1)接口。

以下示例中，除首页外共有四个页面，分别固定为竖屏（Portrait）、横屏（Landscape）、反向竖屏（PortraitInverted）、反向横屏（LandscapeInverted），四个页面仅preferredOrientation()取值不同，并通过共用的跳转面板在任意页面之间跳转：进入某页面时窗口自动旋转到该页面配置的方向，pop()返回时自动恢复上一页面的方向，全程无需开发者手动调用window接口记录和还原方向。

<!-- @[Orientation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationOrientation.ets) -->

```TypeScript
import { window } from '@kit.ArkUI';

// 跳转面板：首页与四个方向页面公用，用于在不同方向的页面之间跳转
@Component
struct OrientationPanel {
  private stack: NavPathStack | undefined = undefined;

  aboutToAppear(): void {
    let info = this.queryNavigationInfo();
    this.stack = info?.pathStack;
  }

  build() {
    Column({ space: 12 }) {
      Button('push Portrait')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('PortraitPage', null)
        })
      Button('push Landscape')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('LandscapePage', null);
        })
      Button('push PortraitInverted')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('PortraitInvertedPage', null);
        })
      Button('push LandscapeInverted')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('LandscapeInvertedPage', null);
        })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}

// 方向页面：进入页面后窗口自动旋转到指定方向，退出后自动恢复上一页面的方向
@Component
struct OrientationPage {
  pageTitle: string = '';
  orientation: window.Orientation = window.Orientation.PORTRAIT;
  bgColor: ResourceColor = Color.White;

  build() {
    NavDestination() {
      OrientationPanel()
    }
    .title(this.pageTitle)
    .preferredOrientation(this.orientation)
    .backgroundColor(this.bgColor)
  }
}

@Entry
@Component
struct NavigationOrientation {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      OrientationPanel()
    }
    .title('MainPage')
    .navDestination(this.pageMap)
    // 显示指定单栏模式，防止窗口旋转到横屏/反向横屏后Auto模式切换为分栏布局
    .mode(NavigationMode.Stack)
    .width('100%')
    .height('100%')
  }

  @Builder
  pageMap(name: string) {
    if (name === 'PortraitPage') {
      // 竖屏
      OrientationPage({ pageTitle: 'Portrait', orientation: window.Orientation.PORTRAIT, bgColor: Color.White })
    } else if (name === 'LandscapePage') {
      // 横屏
      OrientationPage({ pageTitle: 'Landscape', orientation: window.Orientation.LANDSCAPE, bgColor: '#fff6fcf5' })
    } else if (name === 'PortraitInvertedPage') {
      // 反向竖屏
      OrientationPage({
        pageTitle: 'PortraitInverted',
        orientation: window.Orientation.PORTRAIT_INVERTED,
        bgColor: '#fffffbf0'
      })
    } else if (name === 'LandscapeInvertedPage') {
      // 反向横屏
      OrientationPage({
        pageTitle: 'LandscapeInverted',
        orientation: window.Orientation.LANDSCAPE_INVERTED,
        bgColor: '#fff7f7f7'
      })
    }
  }
}
```

![navigation-page-level-config-preferredOrientation](figures/navigation-page-level-config-preferredOrientation.gif)

若preferredOrientation()不生效，常见原因与解决措施参考[常见问题](#常见问题)中对应条目；此外还需注意不要同时使用window的接口设置应用的Orientation，两者会相互覆盖。

### 视频竖屏小窗与横屏全屏切换示例

视频应用中，视频详情页为竖屏小窗播放，点击小窗右下角的全屏图标后切换为横屏全屏播放，点击全屏页右下角的退出全屏图标后恢复竖屏小窗。该场景结合了以下能力：

- 设置页面级方向：详情页固定竖屏、全屏页固定横屏，pushPath()进入全屏页时窗口自动旋转为横屏，pop()返回时自动恢复竖屏。
- 共享视频节点：视频组件通过[NodeController](../reference/apis-arkui/js-apis-arkui-nodeController.md)、BuilderNode承载，详情页与全屏页经NodeContainer先后挂载同一个视频节点，切换过程中播放不中断。
- 一镜到底转场：通过[customNavContentTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#customnavcontenttransition11)注册自定义转场，让画面看起来是视频组件自身旋转放大到全屏，而不是两个页面各自播放一段动画。

以下提供该场景的示例，示例由两个文件组成，VideoCommon.ets提供共享视频组件与节点控制器，NavigationVideoDemo.ets包含两个页面与转场动画。实现步骤如下：

1. 使用NodeController承载共享视频节点。

   要让视频在两个页面之间切换时不中断播放，详情页与全屏页必须挂载同一个视频节点。示例用BuilderNode承载视频组件，再由一个NodeController统一管理该节点：makeNode()依据isRemove标记决定返回节点还是null，Init()主动创建节点，OnRemove()通过“设置isRemove→rebuild()→复位isRemove”把节点从当前NodeContainer上卸下，使下一个页面的NodeContainer挂载时能取到同一个节点。视频组件需要设置id，供第4步查询小窗所在区域时使用。

   <!-- @[VideoCommon](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/VideoCommon.ets) -->

   ```TypeScript
   // VideoCommon.ets：共享视频组件与节点控制器
   import { BuilderNode, FrameNode, NodeController, UIContext } from '@kit.ArkUI';
   
   @Component
   struct MyVideoComponent {
     build() {
       Stack({ alignContent: Alignment.Center }) {
         // 为了方便演示，此处使用Stack组件，实际使用时可将Stack组件替换为Video组件播放视频
         Stack() {
           Text('VideoArea')
         }
         .width('75%')
         .height('75%')
         .backgroundColor('#fffffbf0')
       }
       .width('100%')
       .height('100%')
       .backgroundColor(Color.Black)
     }
   }
   
   @Builder
   function VideoBuilder() {
     // id用于push前通过componentUtils.getRectangleById获取小窗中视频的区域
     MyVideoComponent()
       .width('100%')
       .height('100%')
       .id('myVideoComponent')
   }
   
   export class VideoNodeController extends NodeController {
     private rootNode: BuilderNode<[]> | null = null;
     private wrapBuilder: WrappedBuilder<[]> = wrapBuilder(VideoBuilder);
     private needCreate: boolean = false;
     private isRemove: boolean = false;
   
     constructor(create: boolean) {
       super();
       this.needCreate = create;
     }
   
     makeNode(uiContext: UIContext): FrameNode | null {
       if (this.isRemove) {
         return null;
       }
       if (this.needCreate && this.rootNode === null) {
         this.rootNode = new BuilderNode(uiContext);
         this.rootNode.build(this.wrapBuilder);
       }
       return this.rootNode?.getFrameNode() ?? null;
     }
   
     // 主动创建视频节点
     Init(uiContext: UIContext): void {
       this.rootNode = new BuilderNode(uiContext);
       this.rootNode.build(this.wrapBuilder)
     }
   
     // 将视频节点从当前挂载的NodeContainer上卸载：
     // 设置isRemove并rebuild，触发已挂载的容器重新调用makeNode拿到null从而卸载节点；
     // 随后复位isRemove，使下一个页面的NodeContainer挂载时makeNode能正常返回节点
     OnRemove(): void {
       this.isRemove = true;
       this.rebuild();
       this.isRemove = false;
     }
   }
   ```

2. 搭建转场回调注册表与工具类

   customNavContentTransition()只能在Navigation上统一注册一处，而动画效果需要由各页面自己定义，因此需要一张以navDestinationId为键的注册表：页面在onReady()中注册自己的动画回调、在onDisAppear()中注销，转场触发时按from与to的navDestinationId取出对应回调并调用。同时用模块级变量持有共享视频节点，并用WindowUtils记录窗口尺寸，窗口尺寸必须动态同步：转场过程中窗口方向始终保持起始页面的方向，直到转场结束时才一帧切换到目标页面的方向、宽高随之互换，因此需监听windowSizeChange同步尺寸，供下一次转场计算使用。此外，小窗视频区域通过getComponentUtils().getRectangleById()按组件id查询，组件若设置过平移、缩放，需按变换后的区域计算。

   <!-- @[CustomTransition](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```TypeScript
   // 视频详情页（竖屏小窗）与全屏播放页（横屏全屏）的一镜到底切换
   import { componentUtils, UIContext, window } from '@kit.ArkUI';
   import { VideoNodeController } from './VideoCommon';
   
   // 共享视频节点（全局单例，两个页面先后挂载同一个节点）
   let myVideoController: VideoNodeController | undefined;
   
   function createVideoNode(context: UIContext): void {
     myVideoController = new VideoNodeController(false);
     myVideoController.Init(context);
   }
   
   function getVideoNode(): VideoNodeController | undefined {
     return myVideoController;
   }
   
   // 自定义转场回调注册表
   // 以页面的navDestinationId为键注册各页面的转场动画，customNavContentTransition触发转场时按键取出并调用
   interface AnimateCallback {
     animation: ((isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => void) | undefined;
   }
   
   const customTransitionMap: Map<string, AnimateCallback> = new Map();
   
   class CustomTransition {
     private constructor() {
     }
   
     private static delegate: CustomTransition = new CustomTransition();
   
     static GetInstance(): CustomTransition {
       return CustomTransition.delegate;
     }
   
     RegisterNavParam(pageId: string,
       animationCallback: (isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => void): void {
       let params: AnimateCallback = { animation: animationCallback };
       customTransitionMap.set(pageId, params);
     }
   
     UnregisterNavParam(pageId: string): void {
       customTransitionMap.delete(pageId);
     }
   
     GetAnimateParam(pageId: string): AnimateCallback {
       return {
         animation: customTransitionMap.get(pageId)?.animation
       }
     }
   }
   
   // 小窗视频区域信息
   class RectInfoInPx {
     public left: number = 0;
     public top: number = 0;
     public right: number = 0;
     public bottom: number = 0;
     public width: number = 0;
     public height: number = 0;
   }
   
   class ComponentAttrUtils {
     // 根据组件id获取其在窗口中的实际区域（px），组件设置过平移、缩放时按变换后的区域计算
     public static GetRectInfoById(context: UIContext, id: string): RectInfoInPx {
       let componentInfo: componentUtils.ComponentInfo = context.getComponentUtils().getRectangleById(id);
       let rstRect: RectInfoInPx = new RectInfoInPx();
       const widthScaleGap = componentInfo.size.width * (1 - componentInfo.scale.x) / 2;
       const heightScaleGap = componentInfo.size.width * (1 - componentInfo.scale.y) / 2;
       rstRect.left = componentInfo.translate.x + componentInfo.windowOffset.x + widthScaleGap;
       rstRect.top = componentInfo.translate.y + componentInfo.windowOffset.y + heightScaleGap;
       rstRect.right =
         componentInfo.translate.x + componentInfo.windowOffset.x + componentInfo.size.width - widthScaleGap;
       rstRect.bottom =
         componentInfo.translate.y + componentInfo.windowOffset.y + componentInfo.size.height - heightScaleGap;
       rstRect.width = rstRect.right - rstRect.left;
       rstRect.height = rstRect.bottom - rstRect.top;
       return rstRect;
     }
   }
   
   // 窗口尺寸信息（转场动画计算的输入）
   class WindowUtils {
     public static window: window.Window | undefined = undefined;
     public static windowWidthPx: number = 0;
     public static windowHeightPx: number = 0;
   }
   ```

3. 实现一镜到底动画。

   一镜到底的关键，是让全屏页的内容容器在转场起始时与详情页的小窗完全重合，再动画放大到全屏。由第2步的转场时序可知，转场过程中进场页面已按目标窗口的大小和方向完成布局，只是整体被系统施加了一个旋转，因此内容容器需要先反向旋转90°、并平移到与小窗吻合的位置来抵消这一旋转；起始平移量取“小窗视频中心”与“全屏内容中心”在横屏坐标系下的差值，依赖当前窗口宽高。随后动画把宽高放大到100%、平移与旋转还原为0，视觉上就像视频组件自身旋转放大到了全屏；pop()返回时播放相反的动画，并在动画结束后交接视频节点：先通过回调让详情页重新挂载，再把节点从全屏页卸载，全程使用同一个BuilderNode，播放不中断。动画结束时必须调用proxy.finishTransition()通知系统转场完成，否则转场会一直等待直到timeout超时。

   <!-- @[AnimationProperties](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   // 一镜到底转场动画
   // 全屏页内容容器的动画属性：
   // push起始状态为与竖屏小窗视频吻合的区域（等宽高+方向旋转90°+平移），
   // 动画将宽高放大到100%、平移与旋转还原为0；pop播放相反动画
   export class AnimationProperties {
     public width: number | string = '100%';
     public height: number | string = '100%';
     public translateX: number | string = 0;
     public translateY: number | string = 0;
     public rotate: number = 0;
   
     public DoAnimation(uiContext: UIContext, nodeInfoInPx: RectInfoInPx, isPush: boolean, isExit: boolean,
       transitionProxy: NavigationTransitionProxy, prePageOnFinish: () => void,
       myNodeController: VideoNodeController | undefined): void {
       if (isPush && !isExit) {
         // push进入全屏页：正向动画。
         // 起始平移量 = 目标中心 - 当前中心。目标中心：小窗视频中心换算到全屏页（横屏）坐标系；
         // 当前中心：转场起始时内容容器的自身中心。NavDestination内容区对子组件默认水平居中、
         // 垂直顶部对齐，容器起始高度又被设为小窗高度，因此当前中心 =
         // （页面宽的一半windowHeightPx/2，容器自身高度的一半nodeInfoInPx.height/2）。
         // 注：竖/横屏轴向的对应关系由rotate(-90)承担（rotate绕组件自身中心，不改变中心位置），
         // 因此fullCenter取旋转前的布局落位即可
         let notFullCenterX: number = nodeInfoInPx.top + nodeInfoInPx.height / 2;
         let notFullCenterY: number = WindowUtils.windowWidthPx - (nodeInfoInPx.left + nodeInfoInPx.width / 2);
         let fullCenterX: number = WindowUtils.windowHeightPx / 2;
         let fullCenterY: number = nodeInfoInPx.height / 2;
         let initTranslateX: number = notFullCenterX - fullCenterX;
         let initTranslateY: number = notFullCenterY - fullCenterY;
   
         // 起始状态：内容区域与小窗视频等宽高、反向旋转90°并平移到与其吻合的位置
         this.width = uiContext.px2vp(nodeInfoInPx.width);
         this.height = uiContext.px2vp(nodeInfoInPx.height);
         this.translateX = uiContext.px2vp(initTranslateX);
         this.translateY = uiContext.px2vp(initTranslateY);
         this.rotate = -90;
   
         // 结束状态：宽高放大到全屏，平移与旋转还原
         uiContext.animateTo({
           duration: 500,
           curve: Curve.EaseInOut,
           onFinish: () => {
             transitionProxy.finishTransition();
           }
         }, () => {
           this.width = '100%';
           this.height = '100%';
           this.translateX = 0;
           this.translateY = 0;
           this.rotate = 0;
         })
       } else if (!isPush && isExit) {
         // pop退出全屏页：反向动画，从全屏还原到与竖屏小窗吻合的区域
         let notFullCenterX: number = nodeInfoInPx.top + nodeInfoInPx.height / 2;
         let notFullCenterY: number = WindowUtils.windowHeightPx - (nodeInfoInPx.left + nodeInfoInPx.width / 2);
         let fullCenterX: number = WindowUtils.windowWidthPx / 2;
         let fullCenterY: number = nodeInfoInPx.height / 2;
         let initTranslateX: number = notFullCenterX - fullCenterX;
         let initTranslateY: number = notFullCenterY - fullCenterY;
   
         uiContext.animateTo({
           duration: 500,
           curve: Curve.EaseInOut,
           onFinish: () => {
             transitionProxy.finishTransition();
             // 动画结束后交接视频节点：
             // 先通过回调让详情页重新挂载视频节点，再将视频节点从全屏页卸载
             prePageOnFinish();
             if (myNodeController != undefined) {
               myNodeController.OnRemove();
             }
           }
         }, () => {
           this.width = uiContext.px2vp(nodeInfoInPx.width);
           this.height = uiContext.px2vp(nodeInfoInPx.height);
           this.translateX = uiContext.px2vp(initTranslateX);
           this.translateY = uiContext.px2vp(initTranslateY);
           this.rotate = -90;
         })
       }
     }
   }
   ```

4. 详情页记录小窗区域并交出视频节点。

   详情页固定竖屏。点击全屏图标时，先记录小窗中视频的区域，连同“动画结束后重新挂载节点”的回调一起作为路由参数传给全屏页，再执行pushPath()，随后把视频节点从本页的NodeContainer上卸载，供全屏页挂载。详情页自身不展示转场动画，但customNavContentTransition()要求转场的进入方与退出方都注册回调，因此这里注册一个空实现。

   <!-- @[VideoDetailPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   // 视频详情页：竖屏小窗播放
   @Component
   struct VideoDetailPage {
     @State nodeController: VideoNodeController | undefined = new VideoNodeController(false);
     private stack: NavPathStack | null = null;
     private pageId: string = '';
   
     aboutToAppear(): void {
       let node = getVideoNode();
       if (node === undefined) {
         createVideoNode(this.getUIContext());
       }
       this.nodeController = getVideoNode();
     }
   
     // pop返回本页、转场动画结束后重新挂载共享视频节点
     private DoFinishTransition(): void {
       this.nodeController = getVideoNode();
     }
   
     PushLandscape(): void {
       // push前记录小窗中视频的区域，与回调一起作为参数传给全屏页
       let nodeInfo: RectInfoInPx = ComponentAttrUtils.GetRectInfoById(this.getUIContext(), 'myVideoComponent');
       let param: Record<string, Object> = {};
       param['nodeRectInfo'] = nodeInfo;
       param['DoDefaultTransition'] = (): void => {
         this.DoFinishTransition();
       };
       if (this.stack) {
         this.stack.pushPath({ name: 'VideoFullscreenPage', param: param });
       }
       // 将视频节点从本页的NodeContainer上卸载，供全屏页挂载
       if (this.nodeController != undefined) {
         this.nodeController.OnRemove();
       }
     }
   
     build() {
       NavDestination() {
         Column() {
           // 小窗视频区域：宽度100%、高度35%，位于页面上方
           Stack({ alignContent: Alignment.BottomEnd }) {
             NodeContainer(this.nodeController)
               .width('100%')
               .height('100%')
             // 右下角全屏图标：点击切换到横屏全屏页
             SymbolGlyph($r('sys.symbol.arrow_up_left_and_arrow_down_right'))
               .fontSize(28)
               .fontColor([Color.White])
               .margin(12)
               .onClick(() => {
                 this.PushLandscape()
               })
           }
           .width('100%')
           .height('35%')
         }
         .width('100%')
         .height('100%')
       }
       .hideTitleBar(true)
       // 详情页固定竖屏
       .preferredOrientation(window.Orientation.PORTRAIT)
       .width('100%')
       .height('100%')
       .onDisAppear(() => {
         CustomTransition.GetInstance().UnregisterNavParam(this.pageId);
         if (this.nodeController != undefined) {
           this.nodeController.OnRemove();
         }
       })
       .onReady((ctx: NavDestinationContext) => {
         this.pageId = ctx.navDestinationId ?? '';
         this.stack = ctx.pathStack;
         // 详情页自身不展示转场动画，注册空实现（customNavContentTransition要求转场双方均注册回调）
         CustomTransition.GetInstance().RegisterNavParam(this.pageId,
           (isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => {})
       })
     }
   }
   ```

5. 全屏页承载动画并接收参数。

   全屏页固定横屏，并隐藏状态栏与导航条以获得完整的观看区域；内容容器绑定AnimationProperties的宽高、平移与旋转，由第3步的动画驱动。页面背景必须保持透明：转场期间内容容器小于页面尺寸，需要透出底下的详情页，一镜到底的画面才连续。onReady()中接收详情页传来的小窗区域与回调，并注册正向（push进入）与反向（pop退出）动画。

   <!-- @[VideoFullscreenPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   // 全屏播放页：横屏全屏播放，页面内容容器承载一镜到底转场动画
   @Component
   struct VideoFullscreenPage {
     @State nodeController: VideoNodeController | undefined = new VideoNodeController(false);
     @State animationProperties: AnimationProperties = new AnimationProperties();
     private stack: NavPathStack | null = null;
     private pageId: string = '';
     private prePageDoFinishTransition: () => void = () => {};
     private nodeRectInfo: RectInfoInPx = new RectInfoInPx();
   
     aboutToAppear(): void {
       this.nodeController = getVideoNode();
     }
   
     build() {
       NavDestination() {
         Stack({ alignContent: Alignment.BottomEnd }) {
           NodeContainer(this.nodeController)
             .width('100%')
             .height('100%')
           // 右下角退出全屏图标：点击返回竖屏详情页
           SymbolGlyph($r('sys.symbol.arrow_down_right_and_arrow_up_left'))
             .fontSize(28)
             .fontColor([Color.White])
             .margin(16)
             .onClick(() => {
               this.stack?.pop();
             })
         }
         // 内容容器绑定动画属性：转场起始时宽高为小窗视频区域、反向旋转90°并平移到吻合位置
         .width(this.animationProperties.width)
         .height(this.animationProperties.height)
         .translate({ x: this.animationProperties.translateX, y: this.animationProperties.translateY })
         .rotate({ angle: this.animationProperties.rotate })
       }
       .hideTitleBar(true)
        // 全屏页固定横屏，并隐藏状态栏与导航条，获得完整的全屏观看区域
        .preferredOrientation(window.Orientation.LANDSCAPE)
       .enableStatusBar(false, false)
       .enableNavigationIndicator(false)
       .width('100%')
       .height('100%')
       // 背景需保持透明：转场动画期间内容容器小于页面，要透出底下的详情页，一镜到底画面才连续
       .backgroundColor(Color.Transparent)
       .onDisAppear(() => {
         CustomTransition.GetInstance().UnregisterNavParam(this.pageId);
       })
       .onReady((ctx: NavDestinationContext) => {
         this.pageId = ctx.navDestinationId ?? '';
         this.stack = ctx.pathStack;
         // 接收详情页push时传入的小窗视频区域与回调
         let param = ctx.pathInfo?.param as Record<string, Object>;
         this.nodeRectInfo = param['nodeRectInfo'] as RectInfoInPx;
         this.prePageDoFinishTransition = param['DoDefaultTransition'] as () => void;
         // 注册转场动画：push进入播放正向动画，pop退出播放反向动画
         CustomTransition.GetInstance().RegisterNavParam(this.pageId,
           (isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => {
             this.animationProperties.DoAnimation(this.getUIContext(), this.nodeRectInfo, isPush, isExit,
               transitionProxy, this.prePageDoFinishTransition, this.nodeController);
           });
       })
     }
   }
   ```

6. 入口页组装并分发转场入口页。

   在aboutToAppear()中获取主窗口、记录窗口尺寸并监听windowSizeChange。customNavContentTransition()的回调中先判断本次转场是否发生在详情页与全屏页之间：不是则返回undefined走系统默认动画；是则取出双方注册的回调，退出侧传isExit=true、进入侧传isExit=false分别执行。这里显式指定mode(NavigationMode.Stack)，防止窗口旋转到横屏后Auto模式切换为分栏布局。

   <!-- @[NavigationVideoDemo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   @Entry
   @Component
   struct NavigationVideoDemo {
     private pageStack: NavPathStack = new NavPathStack();
   
     private InitParam(win: window.Window): void {
       WindowUtils.window = win;
       WindowUtils.windowWidthPx = win.getWindowProperties().windowRect.width;
       WindowUtils.windowHeightPx = win.getWindowProperties().windowRect.height;
       // 转场结束时窗口方向一帧切换到目标页面的方向，宽高随之互换；
       // 需监听windowSizeChange同步，供下一次转场计算使用
       win.on('windowSizeChange', (data) => {
         WindowUtils.windowWidthPx = data.width;
         WindowUtils.windowHeightPx = data.height;
       });
     }
   
     aboutToAppear(): void {
       // 获取主窗口并记录窗口尺寸
       let ctx = this.getUIContext().getHostContext();
       if (ctx) {
         window.getLastWindow(ctx).then((win: window.Window) => {
           this.InitParam(win);
         })
       }
     }
   
     // 仅在详情页与全屏页之间启用一镜到底转场，其余转场（如首页与详情页之间）返回undefined走系统默认动画
     CustomTransition(from: NavContentInfo, to: NavContentInfo,
       operation: NavigationOperation): NavigationAnimatedTransition | undefined {
       let fromPortraitToLandscape: boolean = from.name === 'VideoDetailPage' && to.name === 'VideoFullscreenPage';
       let fromLandscapeToPortrait: boolean = from.name === 'VideoFullscreenPage' && to.name === 'VideoDetailPage';
       if (!fromPortraitToLandscape && !fromLandscapeToPortrait) {
         return undefined;
       }
       let fromParam: AnimateCallback = CustomTransition.GetInstance().GetAnimateParam(from.navDestinationId ?? '');
       let toParam: AnimateCallback = CustomTransition.GetInstance().GetAnimateParam(to.navDestinationId ?? '');
       if (fromParam.animation === undefined || toParam.animation === undefined) {
         return undefined;
       }
       return {
         timeout: 2000,
         transition: (transitionProxy: NavigationTransitionProxy) => {
           // 转场双方分别执行注册的动画：退出侧isExit=true，进入侧isExit=false
           if (fromParam.animation) {
             fromParam.animation(operation === NavigationOperation.PUSH, true, transitionProxy);
           }
           if (toParam.animation) {
             toParam.animation(operation === NavigationOperation.PUSH, false, transitionProxy);
           }
         }
       };
     }
   
     build() {
       Navigation(this.pageStack) {
         Column({ space: 12 }) {
           Button('push VideoDetailPage')
             .width('80%')
             .onClick(() => {
               this.pageStack.pushPathByName('VideoDetailPage', null);
             })
         }
         .width('100%')
         .height('100%')
         .justifyContent(FlexAlign.Center)
       }
       .title('MainPage')
       .navDestination(this.pageMap)
       // 显式指定单栏模式，防止窗口旋转到横屏后Auto模式切换为分栏布局
       .mode(NavigationMode.Stack)
       .customNavContentTransition(this.CustomTransition)
       .width('100%')
       .height('100%')
     }
   
     @Builder
     pageMap(name: string) {
       if (name === 'VideoDetailPage') {
         VideoDetailPage()
       } else if (name === 'VideoFullscreenPage') {
         VideoFullscreenPage()
       }
     }
   }
   ```

![navigation-page-level-config-videoDemo](figures/navigation-page-level-config-videoDemo.gif)

## 常见问题

### 设置systemBarStyle()后状态栏样式未变化

设置了systemBarStyle()但状态栏样式未变化时，可能有如下原因：

1. 在应用非主窗场景中使用该接口，比如子窗中。
2. 应用处于非全屏窗口状态，比如悬浮小窗状态。
3. 对应的Navigation没有占满整个主页面大小，比如设置了'90%'的宽度值。
4. 对应NavDestination不是栈顶页面。
5. 同时使用了window的接口设置了系统状态栏的样式。

解决措施：

1. 必须满足[接口的使用条件](#设置页面级状态栏样式)。
2. 建议不要混用Navigation页面级属性接口和window对应全局接口，因为会存在相互覆盖影响的问题。

### 设置enableStatusBar()与enableNavigationIndicator()后系统栏显隐未变化

设置了enableStatusBar()/enableNavigationIndicator()但系统栏显隐未变化时，可能有如下原因：

1. 在PC/2in1设备，或者自由多窗模式中使用该接口。
2. 在应用非主页面中使用该接口，比如全模态、半模态中。
3. 在应用非主窗场景中使用该接口，比如子窗中。
4. 应用处于非全屏窗口状态，比如悬浮小窗状态。
5. 在UEC提供方中使用该接口。
6. 对应的Navigation没有占满整个主页面大小，比如设置了'90%'的宽度值。
7. NavDestination没有占满整个页面大小，比如Navigation设置了Auto模式，但是转到横屏后进入了分栏状态。

解决措施：

1. 必须满足[生效条件](#设置页面级状态栏与导航条显隐)。
2. 建议不要把Navigation设置为Auto模式，因为Auto模式时容易因为窗口断点的原因进入分栏状态，从而导致页面级属性无法生效。
3. 建议不要混用Navigation页面级属性接口和window对应全局接口，因为会存在相互覆盖影响的问题。

### preferredOrientation()不生效

常见原因与解决措施同[设置enableStatusBar()与enableNavigationIndicator()后系统栏显隐未变化](#设置enablestatusbar与enablenavigationindicator后系统栏显隐未变化)；此外还需注意不要同时使用window的接口设置应用的Orientation，两者会相互覆盖。
