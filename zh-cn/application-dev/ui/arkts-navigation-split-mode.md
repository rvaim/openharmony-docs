# Navigation分栏开发
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @huangxiaolinabc-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @Giacinta-->
<!--Adviser: @Brilliantry_Rui-->

[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)作为一个容器组件，提供了两种布局样式：单栏布局、分栏布局。分栏布局一般适用于宽屏设备，在分栏布局下，导航栏（navBar）会固定显示，子页面（[NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md)）通过导航控制器（[NavPathStack](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navpathstack10)）切换显示，在导航栏和子页面之间有一条分割线，可以通过分割线拖拽控制左右显示的比例。架构图详见[Navigation基础架构介绍](./arkts-navigation-architecture.md)。

下面提供几种常见的分栏场景开发指导，以及[MultiNavigation迁移至Navigation分栏](#multinavigation迁移至navigation分栏)的迁移说明与[使用Navigation分栏实现新闻浏览](#使用navigation分栏实现新闻浏览)的完整示例。

## 设置分栏布局

分栏布局由多个接口组合而成：[mode()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#mode9)决定单栏还是分栏，[navBarWidthRange()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navbarwidthrange10)与[minContentWidth()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#mincontentwidth10)共同约束导航栏与内容区的宽度边界，[enableDragBar()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#enabledragbar14)控制拖拽条是否显示，[divider()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#divider23)定制分割线样式。

下面演示一种常见的分栏布局配置：设置为AUTO_WITH_ASPECT_RATIO模式，导航栏宽度范围设为Navigation宽度的40%~60%，内容区最小宽度为360vp，同时开启拖拽条并自定义分割线的颜色与上下边距。运行后，窗口宽度足够且高宽比合适时左侧显示导航栏、右侧显示内容区，拖动分割线可在40%~60%之间调整导航栏宽度，内容区不会被压缩到360vp以下；窗口变窄或高宽比过大时自动回落为单栏。

<!-- @[SplitLayout](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/splitmode/NavigationSplitLayout.ets) -->

```TypeScript
@Entry
@Component
struct SplitLayoutDemo {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      // 导航栏内容
      Column({ space: 12 }) {
        Text('NavBar')
          .fontSize(20)
          .fontWeight(FontWeight.Bold)
        Button('push DetailPage')
          .onClick(() => {
            this.pageStack.pushPath({ name: 'DetailPage' });
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('SplitLayout')
    // 按宽度与高宽比自适应：宽度足够且高宽比合适时分栏，否则回落为单栏
    .mode(NavigationMode.AUTO_WITH_ASPECT_RATIO)
    // 导航栏宽度范围：Navigation宽度的40%~60%
    .navBarWidthRange(['40%', '60%'])
    // 内容区最小宽度360vp，与navBarWidthRange共同约束导航栏与内容区的宽度边界
    .minContentWidth(360)
    // 显示分割线拖拽条
    .enableDragBar(true)
    // 自定义分割线样式：颜色、分割线上下两端与导航栏顶/底端的边距
    .divider({ color: Color.Black, startMargin: 24, endMargin: 24 })
    .navDestination(this.pageMap)
    .width('100%')
    .height('100%')
  }

  // 页面映射：根据路由名称加载对应的NavDestination子页
  @Builder
  pageMap(name: string) {
    if (name === 'DetailPage') {
      DetailPage()
    }
  }
}

@Component
struct DetailPage {
  build() {
    NavDestination() {
      Column() {
        Text('DetailPage')
          .fontSize(20)
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('DetailPage')
  }
}
```

![navigation-split-mode-SplitLayout](figures/navigation-split-mode-SplitLayout.gif)

## 设置NavDestination为主页

分栏模式下，导航栏区域默认由写在`Navigation() {}`中的内容（即[NavBar](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navbar12)）承载。NavBar只是Navigation的一个子组件、不是路由页面，不具备NavDestination的任何页面级能力。从API版本20开始，Navigation的构造函数新增支持参数[homeDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigation20)，可以把一个NavDestination指定为主页显示在导航栏位置，使得此NavDestination既是“主页”，又是一个具备完整能力的页面。

NavBar和主页NavDestination的差异及使用场景如下：

| 对比项 | NavBar | 主页NavDestination |
| --- | --- | --- |
| 页面生命周期 | 无。依赖外层@Entry页面的[onPageShow()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onpageshow)/[onPageHide()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onpagehide)感知应用前后台。 | 支持[onShown()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onshown10)/[onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10)/[onActive()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onactive17)/[onInactive()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#oninactive17)/[onBackPressed()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onbackpressed10)等生命周期函数，能感知页面级的显示、隐藏与遮挡变化。 |
| 标题栏与工具栏的配置入口 | Navigation的[title()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#title)、[menus()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#menus)、[toolbarConfiguration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10)。 | 主页NavDestination自身的title()、menus()、toolbarConfiguration()，设置后Navigation对应属性不生效。 |
| 状态保存与恢复 | 不支持。 | 支持[onSaveState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onsavestate)/[onRestoreState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onrestorestate)，可配合[Navigation内存优化](./arkts-navigation-memory-optimization.md)使用。 |
| 路由栈 | 不入栈。 | 不入栈，不受[pop()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pop10)、[clear()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#clear10)等栈操作影响。 |
| 适用场景 | 主页只是静态入口或简单列表、不需要页面级能力时更简单：少一层页面结构，也不必为主页单独注册路由。 | 主页需要感知页面级生命周期（如onShown()时刷新列表、onHidden()时暂停播放、onActive()/onInactive()处理弹窗遮挡、onBackPressed()拦截返回），或需要参与页面状态保存与恢复、复用NavDestination的其他页面级能力。 |

以下示例把Homepage这个NavDestination指定为分栏模式下的主页，用于对比它与NavBar在使用上的差别：Navigation构造函数的第二个参数传入{ name: 'HomePage' }，name需与navDestination()（或系统路由表）中注册的页面名一致，此时Navigation的组件内容留空即可；主页自身通过title()配置标题栏、通过hideBackButton()隐藏返回键（主页无需返回上一级），[navBarWidth()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navbarwidth9)等导航栏属性仍然作用于它，用于控制其在分栏布局中的宽度。运行后主页固定显示在左侧导航栏区域并带有自己的标题栏，点击按钮即在右侧内容区push出详情页；主页不在路由栈中，pop()、clear()等栈操作不会影响它。

<!-- @[HomeDestination](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/splitmode/NavigationHomeDestination.ets) -->

```TypeScript
// 主页NavDestination：作为Navigation的导航栏内容
@Component
struct Homepage {
  private pageStack: NavPathStack | undefined = undefined;

  build() {
    NavDestination() {
      Column({ space: 12 }) {
        Button('push DetailPage')
          .width('80%')
          .onClick(() => {
            this.pageStack?.pushPathByName('DetailPage', null);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('HomePage')
    .hideBackButton(true)
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
    })
  }
}

// 详情页：显示在右侧内容区
@Component
struct MyDetailPage {
  build() {
    NavDestination() {
      Text('Detail Content')
        .fontSize(20)
    }
    .title('DetailPage')
  }
}

@Entry
@Component
struct NavigationHomeDestination {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    // 第二个参数指定主页NavDestination的名称
    Navigation(this.pageStack, { name: 'HomePage' }) {
    }
    .mode(NavigationMode.Split)
    // 导航栏宽度等属性控制主页NavDestination的布局
    .navBarWidth('40%')
    .navDestination(this.pageMap)
  }

  @Builder
  pageMap(name: string) {
    if (name === 'HomePage') {
      Homepage()
    } else if (name === 'DetailPage') {
      MyDetailPage()
    }
  }
}
```

![navigation-split-mode-HomeDestination](figures/navigation-split-mode-HomeDestination.gif)

## 设置页面全屏

分栏模式下，图片查看器、视频播放、文档预览这类页面需要临时脱离分栏布局、独占整块屏幕。在该场景下，API版本26.0.0之前，需要监听路由变化调整布局或修改为弹出全模态页面，前者需要开发者记录和还原布局状态、易出错，后者会脱离路由栈，失去统一的转场、返回键与侧滑返回管理。

从API版本26.0.0开始，支持通过NavDestination的[fullScreenOverlay()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#fullscreenoverlay)属性声明本页面需要全屏覆盖显示，此时，

- 全屏页和路由栈中的其他页面行为无差异，[pushPath()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pushpath10)/pop()、转场动画、返回键、侧滑返回的行为与普通分栏页完全一致，只是显示范围覆盖整个Navigation（包含导航栏与内容区）。
- 进出全屏由系统随路由自动完成，退出页面即恢复分栏布局，无需开发者记录和还原任何布局状态。
- 全屏页之上继续入栈的页面默认跟随全屏显示，连续跳转到下一级页面时（如从大图页再看评论）不会中途回到分栏布局。

[fullScreenOverlay()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#fullscreenoverlay)各取值的具体行为与继承规则请查阅API参考文档。

以下示例中，首页push的详情页显示在右侧内容区；点击详情页内的按钮再push一个图片查看页，该页面设置了fullScreenOverlay(true)并隐藏标题栏，会覆盖整个Navigation（包含左侧导航栏）显示；点击图片查看页右下角的关闭按钮pop()返回后，页面自动恢复为分栏布局。

<!-- @[FullscreenPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/splitmode/NavigationFullscreenPage.ets) -->

```TypeScript
// 分栏模式下从详情页push全屏页示例
// 详情页：显示在右侧内容区，内含进入全屏页的按钮
@Component
struct TestDetailPage {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    NavDestination() {
      Column({ space: 16 }) {
        Text('DetailPage Content')
          .fontSize(20)
        Button('ViewImage(Fullscreen)')
          .onClick(() => {
            this.pageStack.pushPathByName('ImageViewerPage', null);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('DetailPage')
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
    })
  }
}

// 全屏页：覆盖整个Navigation（包括导航栏和内容区）
@Component
struct ImageViewerPage {
  private pageStack: NavPathStack | undefined = undefined;

  build() {
    NavDestination() {
      Stack({ alignContent: Alignment.TopEnd }) {
        // 请将$r('app.media.startIcon')替换为实际图片资源
        Image($r('app.media.startIcon'))
          .width('100%')
          .height('100%')
          .objectFit(ImageFit.Contain)
        Button('close')
          .margin(16)
          .onClick(() => {
            this.pageStack?.pop();
          })
      }
      .width('100%')
      .height('100%')
      .backgroundColor(Color.Black)
    }
    .hideTitleBar(true)
    // 分栏模式下覆盖整个Navigation，全屏显示
    .fullScreenOverlay(true)
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
    })
  }
}

@Entry
@Component
struct NavigationFullscreenPage {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      Column() {
        Button('push DetailPage')
          .width('80%')
          .onClick(() => {
            this.pageStack.pushPathByName('DetailPage', null);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('MainPage')
    .mode(NavigationMode.Split)
    // 导航栏宽度占40%
    .navBarWidth('40%')
    .navDestination(this.pageMap)
  }

  @Builder
  pageMap(name: string) {
    if (name === 'DetailPage') {
      TestDetailPage()
    } else if (name === 'ImageViewerPage') {
      ImageViewerPage()
    }
  }
}
```

![navigation-split-mode-FullScreenOverlay](figures/navigation-split-mode-FullScreenOverlay.gif)

## 开启默认占位页

从API版本20开始，支持通过[splitPlaceholder()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#splitplaceholder20)为空白的右侧内容区设置默认占位页。分栏模式下，如果用户未选择任何条目路由栈是空的，右侧内容区默认一片空白，在宽屏设备上尤其突兀。设置默认占位页可用来承载引导文案、品牌插画或推荐内容，让用户一进入应用就看到完整的界面；占位页只作展示、不响应交互，因此不要在其中放按钮、输入框这类交互组件。

占位页由系统按路由栈状态自动显示与让位：有页面入栈时自动隐藏，pop()回到空栈时自动恢复，开发者不需要监听路由栈变化、也不需要手动增删这块内容。占位页通过[ComponentContent](../reference/apis-arkui/js-apis-arkui-ComponentContent.md)构建。

以下示例在路由栈为空时，于右侧内容区显示一张图片加一行引导文案作为占位页；从左侧push任意页面后占位页自动让位，pop()回到空栈时再次显示。

<!-- @[Placeholder](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/splitmode/NavigationPlaceholder.ets) -->

```TypeScript
import { ComponentContent } from '@kit.ArkUI';

@Builder
function PlaceholderBuilder() {
  Column({ space: 8 }) {
    // 请将$r('app.media.startIcon')替换为实际资源文件
    Image($r('app.media.startIcon'))
      .width(64)
      .height(64)
    Text('push Page from left Side')
      .fontSize(16)
      .fontColor('#99000000')
  }
  .width('100%')
  .height('100%')
  .justifyContent(FlexAlign.Center)
  .backgroundColor('#FFF1F3F5')
}

// 详情页
@Component
struct DetailPage {
  build() {
    NavDestination() {
      Column() {
        Text('DetailPage Content')
          .fontSize(20)
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('DetailPage')
  }
}

@Entry
@Component
struct NavigationPlaceholder {
  private pageStack: NavPathStack = new NavPathStack();
  private placeholder: ComponentContent<Object> | undefined = undefined;

  aboutToAppear(): void {
    this.placeholder = new ComponentContent(this.getUIContext(), wrapBuilder(PlaceholderBuilder))
  }

  aboutToDisAppear(): void {
    this.placeholder?.dispose();
    this.placeholder = undefined;
  }

  build() {
    Navigation(this.pageStack) {
      Column() {
        Button('push DetailPage')
          .width('80%')
          .onClick(() => {
            // push后详情页显示在右侧内容区，覆盖默认占位页
            this.pageStack.pushPathByName('DetailPage', null);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('MainPage')
    .mode(NavigationMode.Split)
    .navDestination(this.pageMap)
    .splitPlaceholder(this.placeholder!)
  }

  @Builder
  pageMap(name: string) {
    if (name === 'DetailPage') {
      DetailPage()
    }
  }
}
```

![navigation-split-mode-Placeholder](figures/navigation-split-mode-Placeholder.gif)

## 开启左起右清栈

分栏应用中，左侧为主页（导航栏或主页列表），右侧为详情页。用户在左侧连续选择不同条目时，期望右侧只显示最新选择的详情；如果不做处理，详情页会随每次点击持续入栈，路由栈越来越深、内存随之增长，用户按返回键还会依次退回此前看过的每一条详情，与“左侧选中即右侧显示”的交互心智不符。

左起右清栈针对的正是这一场景：从主页侧发起跳转时，系统自动清除右侧此前入栈的详情页，开发者不必在每次跳转前主动执行clear()操作，也不会因为漏写而造成栈累积。从API版本26.0.1开始，Navigation支持通过[configuration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#configuration)接口的clearContentStackOnPrimaryNavigation配置项开启左起右清栈，触发条件与清栈范围参考[NavigationOptions](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationoptions12)中该配置项的说明。在右侧详情页内继续跳转（如查看大图、评论列表）不会触发清栈，多级详情页之间的返回链路不受影响。

API版本26.0.1之前，可在主页侧跳转前手动清栈，具体操作如下：

```TypeScript
// 手动实现左起右清栈：跳转前清空页面栈，再入栈新详情页
this.pageStack.clear();
this.pageStack.pushPathByName('DetailPage', null);
```

也可结合[LaunchMode.MOVE_TO_TOP_SINGLETON](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#launchmode12枚举说明)将同名详情页移动到栈顶复用（此时通过[onNewParam()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onnewparam19)接收新参数），避免页面重建。

以下示例中，主页（导航栏）提供三个条目按钮，每点击一个就在右侧内容区显示对应的详情页；开启该配置后，连续点击不同条目时右侧始终只显示最新选择的详情页，此前入栈的详情页被自动清除，路由栈不会随点击次数不断增长。

<!-- @[ClearStack](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/splitmode/NavigationClearStack.ets) -->

```TypeScript
// 详情页：显示主页传入的条目名称
@Component
struct DetailPageForClearStack {
  @State item: string = '';

  build() {
    NavDestination() {
      Column() {
        Text(`content: ${this.item}`)
          .fontSize(20)
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('DetailPage')
    .onReady((context: NavDestinationContext) => {
      this.item = context.pathInfo.param as string;
    })
  }
}

@Entry
@Component
struct NavigationClearStack {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      // 主页（导航栏）：连续点击不同条目，右侧只显示最新详情页
      Column({ space: 12 }) {
        ForEach(['ItemA', 'ItemB', 'ItemC'], (item: string) => {
          Button(item)
            .width('80%')
            .onClick(() => {
              // 从主页侧发起跳转，跳转前系统自动清除上一个详情页
              this.pageStack.pushPathByName('DetailPage', item);
            })
        }, (item: string) => item)
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('MainPage')
    .mode(NavigationMode.Split)
    .navDestination(this.pageMap)
    // 开启左起右清栈
    .configuration({ clearContentStackOnPrimaryNavigation: true })
  }

  @Builder
  pageMap(name: string) {
    if (name === 'DetailPage') {
      DetailPageForClearStack()
    }
  }
}
```

![navigation-split-mode-clearStack](figures/navigation-split-mode-clearStack.gif)

## MultiNavigation迁移至Navigation分栏

[MultiNavigation](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-MultiNavigation.md)是为分栏场景提供的高级组件，用于统一管理主页、详情页、全屏页等多层页面栈。

**新开发的应用不建议使用MultiNavigation**，原因如下：

1. 多层页面栈结构复杂：主页、详情页、全屏页各自维护子栈，路由行为的理解和问题定位成本高。
2. 接口兼容性受限：MultiNavPathStack继承自NavPathStack，NavPathStack的方法都能直接调用、编译也不会报错，但MultiNavigation只适配并说明了其中一部分；对于[getParent()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getparent11)、[setInterception()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#setinterception12)、[pushDestination()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pushdestination11)这类未作适配说明的继承方法，在主页、详情页、全屏页各自维护子栈的结构下调用，可能出现无法预期的问题。
3. 动效限制：深层嵌套场景下可能存在路由动效异常。
4. Navigation已覆盖这些能力：MultiNavigation的核心能力（左起右清栈、全屏页、占位页等）Navigation自身均已具备，直接使用Navigation即可获得完整的NavPathStack能力（路由拦截、预加载、页面栈恢复等）。

如无强烈的分层栈管理诉求，可以基于本文档介绍的分栏Navigation能力开发，MultiNavigation与Navigation的映射关系如下：

| 场景 | MultiNavigation | Navigation分栏 |
| --- | --- | --- |
| 分栏模式与切换 | MultiNavigation组件、onNavigationModeChange()。 | [mode()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#mode9)（Split/Auto）+ [onNavigationModeChange()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#onnavigationmodechange11)。 |
| 详情页跳转 | SplitPolicy.DETAIL_PAGE | 详情页按普通页面push入栈；如需左起右清栈，可通过[configuration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#configuration)（clearContentStackOnPrimaryNavigation）[开启左起右清栈](#开启左起右清栈)。 |
| 全屏页 | SplitPolicy.FULL_PAGE、switchFullScreenState。 | [fullScreenOverlay()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#fullscreenoverlay)，见[设置页面全屏](#设置页面全屏)。 |
| 默认占位页 | setPlaceholderPage。 | [splitPlaceholder()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#splitplaceholder20)，见[开启默认占位页](#开启默认占位页)。 |
| 主页宽度调节 | setHomeWidthRange。 | [navBarWidthRange()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navbarwidthrange10) / [minContentWidth()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#mincontentwidth10) + [enableDragBar()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#enabledragbar14)。 |
| 主页页面无需入栈/保留栈底 | keepBottomPage。 | 无需替代：Navigation首页位于导航栏内容区，本身不入路由栈，不受pop()、clear()影响；如需主页具备NavDestination能力，可使用[设置NavDestination为主页](#设置navdestination为主页)。 |
| 主页页面跳转 | SplitPolicy.HOME_PAGE。 | 推荐改用[NavDestination主页](#设置navdestination为主页)（homeDestination）：主页不在路由栈中，不受pop()、clear()等栈操作影响，同时可触发NavDestination生命周期。 |
| 路由拦截、页面预加载功能 | 不支持。 | NavPathStack已支持：[setInterception()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#setinterception12)、[preloadPath()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#preloadpath)。 |

**存量应用迁移建议**：

MultiNavigation已不再演进，导航组件后续的新功能只会在Navigation上提供，希望持续跟进这些能力的存量应用推荐迁移。迁移步骤如下：

1. 将MultiNavigation组件替换为Navigation，MultiNavPathStack替换为NavPathStack。
2. 去掉跳转接口中的SplitPolicy参数：MultiNavPathStack的入栈接口pushPath()、pushPathByName()用最后一个参数policy（[SplitPolicy](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-MultiNavigation.md#splitpolicy)）标记页面类型，NavPathStack的同名接口没有这个参数，直接删掉即可；原先由SplitPolicy决定的显示效果，按上方映射表改用Navigation对应的能力。
3. 原先用SplitPolicy.HOME_PAGE入栈的主页，改用主页NavDestination（homeDestination）。MultiNavigation把主页也当作NavDestination页面入了栈，pop()、clear()会把栈底的主页一并出栈，所以需要keepBottomPage(true)把主页保留在栈底；而主页NavDestination本身不在路由栈中，pop()、clear()都不会影响它，因此keepBottomPage()相关逻辑可以直接删除。此外主页NavDestination是一个真正的页面，能拿到onShown()、onHidden()等页面生命周期，这是写在Navigation里的NavBar内容拿不到的。
4. 迁移后回归验证分栏切换、清栈、全屏页进出与转场动效。

## 使用Navigation分栏实现新闻浏览

以开发一个新闻app的demo来演示如何使用Navigation分栏相关接口。

1. 新闻主页内容会放到左侧NavBar中，其中内容是一个新闻列表，用户点击每一条新闻标题时，右边会push一个详情页，用来展示新闻的信息。

2. 给左侧NavBar设置一个宽度范围，右侧子页区域也设置一个最小宽度。

运行后左侧固定显示新闻列表，点击任意一条新闻即在右侧内容区显示对应的详情页，拖动分割线可在设定范围内调整左右两栏的宽度。示例由路由表、详情页与主页三部分组成。

配置的路由表：

``` json
{
  "routerMap": [
    {
      "name": "NewsDetail",
      "pageSourceFile": "src/main/ets/pages/navigation/splitmode/NewsDetail.ets",
      "buildFunction": "NewsDetailPageBuilder",
      "data": {
        "description": "this is NewsDetail"
      }
    }
  ]
}
```

子页代码：

<!-- @[NewsDetail](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/splitmode/NewsDetail.ets) -->

``` TypeScript
// 自定义的参数类型，用于在push页面时给子页传递参数
export class NewsItem {
  public title: string;
  public overview: string;
  public content: string;

  constructor(title: string, overview: string, content: string) {
    this.title = title;
    this.overview = overview;
    this.content = content;
  }
}

@Builder
export function NewsDetailPageBuilder() {
  NewsDetail()
}

@Component
struct NewsDetail {
  @State title: string = '';
  @State content: string = '';

  build() {
    NavDestination() {
      Column() {
        Text(this.content)
      }
    }
    .title(this.title)
    .backgroundColor('#fff6e3c8')
    .onReady((ctx: NavDestinationContext) => {
      // 在onReady生命周期拿到传来的页面参数
      let param = ctx.pathInfo.param as NewsItem;
      this.title = param?.title;
      this.content = param?.content;
    })
  }
}
```

主页代码：

<!-- @[SplitNavigation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/splitmode/SplitNavigation.ets) -->

``` TypeScript
import { NewsItem } from './NewsDetail'

@Component
struct NewsHome {
  private newsItemArray: Array<NewsItem> = [];
  private stack: NavPathStack | undefined = undefined;

  aboutToAppear(): void {
    // 这里省略了从网络获取新闻信息的过程
    for (let i = 0; i < 50; i++) {
      this.newsItemArray.push(new NewsItem(`新闻标题${i + 1}`, `新闻概述${i + 1}`, `新闻详情${i + 1}`))
    }
    let info = this.queryNavigationInfo();
    this.stack = info?.pathStack;
  }

  build() {
    List() {
      ForEach(this.newsItemArray, (item: NewsItem, index: number) => {
        ListItem() {
          Column() {
            Text(`${item.title}`).margin(15).fontSize(25).fontColor(Color.Black)
            Text(`${item.overview}`).fontSize(13).fontColor(Color.Gray)
          }.margin({bottom: 15}).backgroundColor('#eeeeee').width('100%')
          .borderRadius(15).height(120).onClick(() => {
            // 用户点击某一个新闻标签时，就在右侧子页区域push一个NavDestination页面，用来展示新闻详情
            this.stack?.pushPath({name: 'NewsDetail', param: item})
          })
        }.width('100%')
      }, (item: NewsItem, index: number) => {
        return item.title;
      })
    }.width('100%').height('100%').padding(15)
  }
}

@Entry
@Component
struct Index {
  private stack: NavPathStack = new NavPathStack();
  @State navWidth: number = 100;

  build() {
    RelativeContainer() {
      Navigation(this.stack) {
        NewsHome().width('100%').height('100%')
      }
      .mode(NavigationMode.Split)
      .enableDragBar(true)
      .hideNavBar(false)
      .navBarWidthRange([100, 700]) // 指定NavBar区域的宽度范围
      .minContentWidth(100) // 指定子页区域的最小宽度
      .hideTitleBar(true)
      .hideToolBar(true)
      .height('100%')
      .width(`${this.navWidth}%`)
      .alignRules({
        top: { anchor: '__container__', align: VerticalAlign.Top },
        left: { anchor: '__container__', align: HorizontalAlign.Start }
      })
    }
  }
}
```

![img](figures/NavigationSplitModeExample.gif)
