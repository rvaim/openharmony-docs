# Router切换Navigation
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @huangxiaolinabc-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @Giacinta-->
<!--Adviser: @Brilliantry_Rui-->

鉴于组件导航（[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)）支持更丰富的动效、一次开发多端部署能力和更灵活的栈操作。本文主要从页面跳转、动效和生命周期等方面介绍如何从Router切换到Navigation。关于组件导航与页面路由的整体介绍，请参考[组件导航和页面路由概述](arkts-navigation-introduction.md)。

## 页面结构

### Router的页面结构

Router路由的页面是一个`@Entry`修饰的Component，每一个页面都需要在`main_pages.json`中声明。

```json5
// main_pages.json
{
  "src": [
    "pages/Index",
    "pages/PageOne",
    "pages/PageTwo"
  ]
}
```

以下为Router页面的示例。

<!-- @[router_index](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Index.ets) -->   

``` TypeScript
// Index.ets
import { router } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';
const DOMAIN = 0xF811;
const TAG = '[Sample_ArkTSRouter]';

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';
  @State router: string = 'Examples of Router, Navigation, and NavPathStack';

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
        Button('router to PageOne', { stateEffect: true, type: ButtonType.Capsule })
          .width('80%')
          .height(40)
          .margin(20)
          .onClick(() => {
            this.getUIContext().getRouter().pushUrl({
              url: 'pages/routerToNavigation/router/PageOne' // 目标url
            }, router.RouterMode.Standard, (err) => {
              if (err) {
                hilog.error(DOMAIN, TAG, 'page ON_SHOWN:' + `Invoke pushUrl failed, code is ${err.code}, message is ${err.message}`);
                return;
              }
              hilog.info( DOMAIN, TAG, 'Invoke pushUrl succeeded.');
            });
          })
        // ...
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

<!-- @[router_page_one](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/PageOne.ets) -->  

``` TypeScript
@Entry
@Component
struct PageOne {
  @State message: string = 'This is PageOne';

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
        Button('router back to Index', { stateEffect: true, type: ButtonType.Capsule })
          .width('80%')
          .height(40)
          .margin(20)
          .onClick(() => {
            this.getUIContext().getRouter().back();
          })
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

### Navigation的页面结构

基于Navigation的路由页面分为导航页和子页，导航页又叫[NavBar](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navbar12)，是Navigation包含的子组件，子页是[NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md)包含的子组件。

以下为Navigation导航页的示例。

<!-- @[nav_index](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/navigation/Index.ets) -->  

``` TypeScript
// Index.ets
@Entry
@Component
struct Index1 {
  pathStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pathStack) {
      Column() {
        Button('Push PageOne', { stateEffect: true, type: ButtonType.Capsule })
          .width('80%')
          .height(40)
          .margin(20)
          .onClick(() => {
            this.pathStack.pushPathByName('navigation_PageOne', null);
          })
      }.width('100%').height('100%')
    }
    .title('Navigation')
    .mode(NavigationMode.Stack)
  }
}
```
以下为Navigation子页的示例。

<!-- @[nav_page_one](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/navigation/PageOne.ets) -->

``` TypeScript
@Builder
export function PageOneBuilder() {
  PageOne();
}

@Entry
@Component
export struct PageOne {
  pathStack: NavPathStack = new NavPathStack();

  build() {
    NavDestination() {
      Column() {
        // 请将$r('app.string.routerToNavigation_nav_text1_backHome')替换为实际资源文件，在本示例中该资源文件的value值为"回到首页"
        Button($r('app.string.routerToNavigation_nav_text1_backHome'), { stateEffect: true, type: ButtonType.Capsule })
          .width('80%')
          .height(40)
          .margin(20)
          .onClick(() => {
            this.pathStack.clear();
          })
      }.width('100%').height('100%')
    }.title('PageOne')
    .onReady((context: NavDestinationContext) => {
      this.pathStack = context.pathStack;
    })
  }
}
```

每个子页面也需要配置到系统配置文件`router_map.json`中（参考[系统路由表](./arkts-navigation-cross-package.md#系统路由表)）。

```json5
// 工程配置文件module.json5中配置 {"routerMap": "$profile:router_map"}
// router_map.json
{
  "routerMap": [
    {
      "name": "navigation_PageOne",
      "pageSourceFile": "src/main/ets/pages/routerToNavigation/navigation/PageOne.ets",
      "buildFunction": "PageOneBuilder",
      "data": {
        "description": "this is pageOne"
      }
    }
  ]
}
```

### 页面结构对应关系

Router与Navigation的页面结构对应关系如下，迁移时可逐项替换：

| Router | Navigation | Router向Navigation迁移说明 |
| --- | --- | --- |
| `main_pages.json`中按**文件路径**声明页面 | `router_map.json`中按**路由名**声明页面（name、pageSourceFile、buildFunction） | 页面标识由文件路径变为路由名，跳转入参也随之由url改为name |
| `@Entry`修饰的自定义组件即一个页面 | 仅入口页保留`@Entry`并在其中构建Navigation，其余页面改为普通`@Component`，以[NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md)为根节点 | 去掉`@Entry`后，页面不能再被[pushUrl()](../reference/apis-arkui/arkts-apis-uicontext-router.md#pushurl)直接加载，只能通过[NavPathStack](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navpathstack10)入栈 |
| 页面内容直接写在build()中 | 页面内容整体移入`NavDestination() {}`中 | 业务代码本身无需改动，只是外面多包一层NavDestination |
| `@Entry({ routeName: 'xxx' })`命名路由 | `router_map.json`中的name，配合导出的`@Builder`构建函数 | 页面标识由写在装饰器参数里的routeName改为在路由表中声明name，跳转时改用该name；跨包页面的命名路由同样按此方式迁移，详见[跨包路由](#跨包路由) |
| 任意位置调用`this.getUIContext().getRouter()` | 子页面在[onReady()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onready11)回调中通过`context.pathStack`获取 | Router是全局模块，在任意组件内都能直接获取；NavPathStack是Navigation持有的实例，需要先传递到子页面才能发起跳转，因此页面内的路由调用都要改为先取得pathStack，获取方式详见[路由操作](#路由操作) |
| `router.getParams()`获取入参，不支持接收返回值 | `context.pathInfo.param`获取入参，`pop(result)`配合[onResult()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onresult15)接收返回值 | Router不支持接收返回值，此前通常靠事件订阅（emitter）、全局状态（AppStorage）或在入参中传递回调函数等方式自行实现；迁移后这些逻辑都可以移除 |
| 横竖屏、状态栏样式等需调用window接口自行设置和还原 | NavDestination页面级属性（[preferredOrientation()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#preferredorientation19)、[systemBarStyle()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systembarstyle12)等） | 进入页面自动生效、退出页面自动还原，详见[使用Navigation实现页面级沉浸式效果](./arkts-navigation-page-level-config.md) |
| [onPageShow()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onpageshow)/[onPageHide()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onpagehide)/[onBackPress()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onbackpress) | [onShown()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onshown10)/[onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10)/[onBackPressed()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onbackpressed10) | 详见[生命周期](#生命周期) |
| [sharedTransition()](../reference/apis-arkui/arkui-ts/ts-transition-animation-shared-elements.md#sharedtransition)共享元素转场 | [geometryTransition()](../reference/apis-arkui/arkui-ts/ts-transition-animation-geometrytransition.md#geometrytransition)共享元素转场 | sharedTransition()仅在Router跳转时生效，迁移后必须替换，详见[转场动画](#转场动画) |

### 子页面迁移

Router子页面迁移为NavDestination子页面，步骤如下：

1. 去掉`@Entry`装饰器、保留`@Component`，并把原build()中的全部内容移入NavDestination() {}中。
2. 新增一个导出的`@Builder`构建函数包裹该组件，供系统路由表创建页面使用。
3. 在router_map.json中注册name、pageSourceFile和buildFunction，同时从main_pages.json中删除该页面路径（main_pages.json最终只需保留Navigation所在的入口页）。
4. 在onReady()回调中获取NavPathStack，把页面内的[getRouter()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getrouter).pushUrl()/back()/replaceUrl()/[clear()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#clear10)依次替换为pathStack.pushPath()/[pop()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pop10)/[replacePath()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#replacepath11)/clear()。
5. 替换页面生命周期与返回键回调，详见[生命周期](#生命周期)。

> **说明：**
>
> 原页面中的@State等状态变量、自定义方法、子组件调用均保留，需要迁移的包含页面（@Entry改为NavDestination）、路由API（Router改为NavPathStack）和页面生命周期（onPageShow()/onPageHide()/onBackPress()分别改为onShown()/onHidden()/onBackPressed()）。

### 入口页改造

Router应用中每个页面都是`@Entry`页面，迁移后整个模块只保留一个`@Entry`入口页，在其内部构建Navigation并持有NavPathStack：

- 原首页的内容作为导航页（NavBar）写在Navigation() {}中。此时首页不具备NavDestination的页面生命周期，只能通过入口页的onPageShow()/onPageHide()感知应用前后台切换；
- 如果首页也需要完整的页面生命周期、标题栏和页面级配置能力，推荐使用[主页NavDestination](./arkts-navigation-split-mode.md#设置navdestination为主页)（从API版本20开始支持）把首页也声明为NavDestination；
- 页面构建方式在navDestination()属性（自定义路由表）与系统路由表之间二选一，选型参考[动态路由](#动态路由)。

### 迁移注意事项

- 标题栏：Router页面没有标题栏，而NavDestination在路由栈中默认会显示带返回键的标题栏。若要保持原有的视觉效果，需要通过[hideTitleBar()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#hidetitlebar)隐藏整个标题栏，或通过[hideBackButton()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#hidebackbutton15)只隐藏返回键，也可以使用[title()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#title)的@Builder自定义标题栏。
- 安全区延伸：NavDestination从API版本11开始默认开启安全区延伸；Router页面没有这一默认行为，因此沉浸式页面迁移后的边距表现可能发生变化，可通过重写[expandSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea)覆盖默认行为。
- 布局属性：NavDestination作为页面根容器，不建议在其上设置位置、大小等布局属性。原Router页面根节点上的`width('100%')`、`height('100%')`应下移到NavDestination内部的布局组件上。
- 使用约束：NavDestination必须配合Navigation使用、作为目的页面的根节点，单独使用时只是普通容器组件，不具备路由相关能力，也不要在同一个目的页面内嵌套多个NavDestination。

## 路由操作

Router通过`@ohos.router`模块提供的方法来操作页面，建议使用[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)中的[getRouter](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getrouter)获取[Router](../reference/apis-arkui/arkts-apis-uicontext-router.md)对象。

<!-- @[get_router](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/navPathStack/GetRouter.ets) -->  

``` TypeScript
// 跳转页面
this.getUIContext().getRouter().pushUrl({ url:'pages/PageOne', params: null });

// 返回页面
this.getUIContext().getRouter().back({ url: 'pages/PageOne' });

// 替换当前页面
this.getUIContext().getRouter().replaceUrl({ url: 'pages/PageOne' });

// 清空所有页面
this.getUIContext().getRouter().clear();

// 获取页面栈大小
let size = this.getUIContext().getRouter().getLength();

// 获取页面状态
let pageState = this.getUIContext().getRouter().getState();
```

Navigation通过导航控制器对象[NavPathStack](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navpathstack10)提供的方法来操作页面，需要创建一个栈对象并传入Navigation中。

<!-- @[nav_stack_one](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/navPathStack/Index.ets) -->

``` TypeScript
@Entry
@Component
struct Index {
  pathStack: NavPathStack = new NavPathStack();

  build() {
    // 设置NavPathStack并传入Navigation
    Navigation(this.pathStack) {
      // ...
    }.width('100%').height('100%')
    .title('Navigation, Navigation')
    .mode(NavigationMode.Stack)
  }
}
```
<!-- @[nav_stack_two](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/navPathStack/PathStack.ets) -->  

``` TypeScript
this.pathStack.pop();
// 跳转页面
this.pathStack.pushPath({ name: 'PageOne' });

// 返回页面
this.pathStack.pop();
this.pathStack.popToIndex(1);
this.pathStack.popToName('PageOne');

// 替换当前页面
this.pathStack.replacePath({ name: 'PageOne' });

// 清空所有页面
this.pathStack.clear();

// 获取路由栈大小
let size: number = this.pathStack.size();

// 删除栈中name为PageOne的所有页面
this.pathStack.removeByName('PageOne');

// 删除指定索引的页面
this.pathStack.removeByIndexes([1, 3, 5]);

// 获取栈中所有页面name集合
this.pathStack.getAllPathName();

// 获取索引为1的页面参数
this.pathStack.getParamByIndex(1);

// 获取PageOne页面的参数
this.pathStack.getParamByName('PageOne');

// 获取PageOne页面的索引集合
this.pathStack.getIndexByName('PageOne');
// ...
```

Router作为全局通用模块，可以在任意页面中调用，Navigation作为组件，子页面想要做路由需要拿到Navigation持有的导航控制器对象NavPathStack，可以通过如下几种方式获取：

**方式一**：通过`@Provide`和`@Consume`传递给子页面（有耦合，不推荐）。

<!-- @[router_1](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Router1.ets) -->

``` TypeScript
// Navigation根容器
@Entry
@Component
struct Index {
  // Navigation创建一个Provide修饰的NavPathStack
  @Provide('pathStack') pathStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pathStack) {
      // ...
    }
    .title('Method 1: Navigation')
    .mode(NavigationMode.Stack)
  }
}

// Navigation子页面
@Component
export struct PageOne {
  // NavDestination通过Consume获取到
  @Consume('pathStack') pathStack: NavPathStack;

  build() {
    NavDestination() {
      // ...
    }
    .title('PageOne')
  }
}
```

**方式二**：子页面通过[OnReady](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onready11)回调获取。

<!-- @[router_2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Router2.ets) -->

``` TypeScript
@Entry
@Component
export struct PageOne {
  pathStack: NavPathStack = new NavPathStack();

  build() {
    NavDestination() {
      // ...
    }.title('Method 2: PageOne')
    .onReady((context: NavDestinationContext) => {
      this.pathStack = context.pathStack;
    })
  }
}
```

**方式三**： 通过全局的`AppStorage`接口设置获取。

<!-- @[router_3](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Router3.ets) -->

``` TypeScript
@Entry
@Component
struct Index {
  pathStack: NavPathStack = new NavPathStack();

  // 全局设置一个NavPathStack
  aboutToAppear(): void {
    AppStorage.setOrCreate('PathStack', this.pathStack);
  }

  build() {
    Navigation(this.pathStack) {
      // ...
    }.title('Method 3: AppStorage')
    .mode(NavigationMode.Stack)
  }
}

// Navigation子页面
@Component
export struct PageOne {
  // 子页面中获取全局的NavPathStack
  pathStack: NavPathStack = AppStorage.get('PathStack') as NavPathStack;

  build() {
    NavDestination() {
      // ...
    }
    .title('PageOne')
  }
}
```

**方式四**：通过自定义组件查询接口获取，参考[queryNavigationInfo](../reference/apis-arkui/arkui-ts/ts-custom-component-api.md#querynavigationinfo12)。

<!-- @[router_4](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Router4.ets) --> 

``` TypeScript
// 子页面中的自定义组件
@Entry
@Component
struct CustomNode {
  pathStack: NavPathStack = new NavPathStack();

  aboutToAppear() {
    // 查询navigation信息
    let navigationInfo: NavigationInfo = this.queryNavigationInfo() as NavigationInfo;
    if (navigationInfo !== undefined) {
      this.pathStack = navigationInfo.pathStack ;
    }
  }

  build() {
    Row() {
      Button('Method 4: queryNavigationInfo')
        .onClick(() => {
          this.pathStack.pushPath({ name: 'PageTwo' });
        })
    }
  }
}
```

## 生命周期

> **说明：**
>
> Router页面的生命周期和Navigation页面的生命周期关系如下：
>
> 1. Router页面的跳转会影响其内部Navigation页面的生命周期。
>
> 2. Navigation页面的跳转不会影响其所在Router页面的生命周期。
>
> 3. 应用前后台切换会同时触发Router页面和Navigation页面的生命周期。

### 对比生命周期

- Router生命周期

  Router页面[生命周期](arkts-routing.md#生命周期)承载在@Entry装饰的自定义组件上，由自定义组件生命周期（[aboutToAppear()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#abouttoappear)/[aboutToDisappear()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#abouttodisappear)）和页面生命周期（onPageShow()/onPageHide）共同组成，主要有如下四个：

  <!-- @[life_comm](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/lifeCycle/Comm.ets) -->
  
  ``` TypeScript
  // 页面创建后挂树的回调
  aboutToAppear(): void {
  }
  
  // 页面销毁前下树的回调
  aboutToDisappear(): void {
  }
  
  // 页面显示时的回调
  onPageShow(): void {
  }
  
  // 页面隐藏时的回调
  onPageHide(): void {
  }
  ```

  其生命周期时序如下图所示：

  ![image](figures/router_page_lifecycle.png)

  除上述四个生命周期外，`@Entry`页面还支持[onBackPress()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onbackpress)，可用于拦截返回事件；以及[onNewParam()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onnewparam19)（从API版本19开始支持），在栈中已有的页面通过单实例模式[RouterMode.Single](../reference/apis-arkui/js-apis-router.md#routermode9)移动到栈顶复用时，用于接收新的路由参数。

- Navigation生命周期

  Navigation作为路由容器，其生命周期承载在NavDestination组件上，以组件事件的形式开放，可分为三类，此外还有两个特殊回调：

  - 自定义组件生命周期：[aboutToAppear()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#abouttoappear)、[aboutToDisappear()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#abouttodisappear)，属于NavDestination外层包裹的自定义组件。
  - 通用事件：[onAppear](../reference/apis-arkui/arkui-ts/ts-universal-events-show-hide.md#onappear)在NavDestination挂载到组件树时触发，[onDisAppear()](../reference/apis-arkui/arkui-ts/ts-universal-events-show-hide.md#ondisappear)在NavDestination从组件树上卸载时触发。
  - NavDestination独有事件：创建销毁相关的[onWillAppear()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwillappear12)、[onWillDisappear()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwilldisappear12)，显示隐藏相关的[onWillShow()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwillshow12)、[onShown()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onshown10)、[onWillHide()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwillhide12)、[onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10)，可交互状态相关的[onActive()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onactive17)、[onInactive()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#oninactive17)，以及返回键回调[onBackPressed()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onbackpressed10)。
  - 特殊回调：[onResult()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onresult15)用于接收其他页面[pop()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pop10)时回传的结果，[onNewParam()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onnewparam19)用于单例页面被移动到栈顶时接收新参数。

  具体的生命周期时序和每个回调的详细说明请参考Navigation[页面生命周期](./arkts-navigation-navdestination.md#页面生命周期)。

对比说明

Router页面的生命周期粒度较粗，一次显示、隐藏各只有一个回调；NavDestination把显示、隐藏、创建、销毁都拆出了“即将执行”的时机，并额外提供了激活态与返回值能力。Router与NavDestination生命周期的对应关系如下（“→”表示回调按触发顺序依次执行）：

| 场景 | Router（@Entry页面） | Navigation（NavDestination） | 说明 |
| --- | --- | --- | --- |
| 页面创建 | aboutToAppear() | aboutToAppear() → [onWillAppear()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwillappear12) | Navigation额外提供挂载组件树前的onWillAppear()时机 |
| 挂载到组件树 | onAppear（通用事件） | onAppear（通用事件） | 两者一致 |
| 页面显示 | onPageShow() | [onWillShow()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwillshow12) → [onShown()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onshown10) | Navigation额外提供显示前的onWillShow()时机 |
| 页面隐藏 | [onPageHide()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onpagehide) | [onWillHide()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwillhide12) → [onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10) | Navigation额外提供隐藏前的onWillHide()时机 |
| 页面销毁 | aboutToDisappear() | [onWillDisappear()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onwilldisappear12) → onDisAppear() → aboutToDisappear() | onWillDisappear()在转场动画前执行，适合做销毁前拦截判断 |
| 返回键拦截 | [onBackPress()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onbackpress) | [onBackPressed()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onbackpressed10) | 只有栈顶NavDestination会收到onBackPressed()；若NavPathStack为空（Navigation只显示NavBar内容），返回事件会回落到外层`@Entry`页面的onBackPress() |
| 接收返回值 | 不支持，需借助事件/全局状态 | [onResult()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onresult15) | pop()/popToName()等接口可携带result回传 |
| 激活/非激活态 | 不支持 | [onActive()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onactive17) / [onInactive()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#oninactive17) | NavDestination独有能力，可感知弹窗、全模态、前后台切换等引起的可交互状态变化 |
| 单例页面复用时接收新参数 | [onNewParam()](../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onnewparam19) | [onNewParam()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onnewparam19) | 两者均从API版本19开始支持，在栈中已有页面被移动到栈顶复用时触发；Router配合[RouterMode.Single](../reference/apis-arkui/js-apis-router.md#routermode9)使用，Navigation配合[LaunchMode.MOVE_TO_TOP_SINGLETON](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#launchmode12枚举说明)等启动模式使用 |

切换时需要重点关注以下行为差异：

- 应用前后台切换：Router页面切后台触发onPageHide()、回前台触发onPageShow()；NavDestination切后台触发onHidden()、回前台触发onShown()，两者行为一致。从API版本21开始，onShown()/onHidden()会额外传入[VisibilityChangeReason](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#visibilitychangereason21)说明触发原因：TRANSITION（页面转场）、CONTENT_COVER（全模态）、APP_STATE（前后台切换），可据此区分前后台切换与页面跳转；Router无对应能力。
- 弹窗类型页面：DIALOG类型的NavDestination显示/消失时不影响下层页面的onShown()/onHidden()（两者可同时显示），与Router页面互斥显示的模型不同，涉及曝光统计、播放暂停等逻辑时需注意。
- 生命周期粒度：NavDestination的onActive()/onInactive()能感知半模态、全模态、自定义弹窗、Overlay引起的可交互状态变化，Router无对应能力，迁移后可利用其简化“弹窗遮挡时暂停业务”类逻辑。
- 回调的书写位置：Router的生命周期是`@Entry`组件的成员方法，Navigation的生命周期是NavDestination的链式事件回调，切换时需要把方法体内的逻辑搬进对应的回调闭包。

典型的切换改写示例如下，Router页面：

```TypeScript
@Entry
@Component
struct PageOne {
  onPageShow(): void {
    // 页面每次显示时触发：刷新数据、恢复动画
  }

  onPageHide(): void {
    // 页面每次隐藏时触发：暂停动画、停止播放
  }
}
```

切换为NavDestination页面：

```TypeScript
@Component
struct PageOne {
  build() {
    NavDestination() {
      // 页面内容
    }
    .onShown(() => {
      // 对应onPageShow：页面显示时刷新数据、恢复动画
    })
    .onHidden(() => {
      // 对应onPageHide：页面隐藏时暂停动画、停止播放
    })
  }
}
```

### 监听生命周期

除了在页面内编写生命周期回调，Router和Navigation都支持通过observer在页面外部注册无感监听，常用于埋点统计、页面栈跟踪、统一的数据刷新等场景。

推荐使用[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)的[getUIObserver()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getuiobserver11)获取[UIObserver](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md)对象，再通过该对象的on/off接口注册与反注册监听；且on必须与off配对使用，在组件销毁前（如aboutToDisappear()中）调用off释放监听资源，否则会造成内存泄漏。

Router通过UIObserver的[on('routerPageUpdate')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onrouterpageupdate11)注册监听，在页面状态发生变化时触发回调，开发者可以通过回调入参拿到页面的相关信息，如页面的名字、索引、路径、生命周期状态等。

<!-- @[observer_comm](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/observer/Comm.ets) -->

``` TypeScript
import { UIContext, uiObserver } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { common } from '@kit.AbilityKit';
const DOMAIN = 0xF811;
const TAG = '[Sample_ArkTSRouter]';

export function callbackFunc(info: uiObserver.RouterPageInfo) {
  hilog.info(DOMAIN, TAG, 'RouterPageInfo is : ' + JSON.stringify(info));
}

// 在abilityContext中使用
export function registerRouterPageUpdateWithAbility(context: common.UIAbilityContext): void {
  uiObserver.on('routerPageUpdate', context, callbackFunc);
}

// 在UIContext中使用
export function registerRouterPageUpdateWithUIContext(uiContext: UIContext): void {
  uiObserver.on('routerPageUpdate', uiContext, callbackFunc);
}
```

Navigation同样通过UIObserver注册监听，接口为[on('navDestinationUpdate')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onnavdestinationupdate11)，回调入参为[NavDestinationInfo](../reference/apis-arkui/js-apis-arkui-observer.md#navdestinationinfo)。

<!-- @[observer_index](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/observer/Index.ets) -->

``` TypeScript
// EntryAbility.ets
import { BusinessError } from '@kit.BasicServicesKit';
import { UIObserver, window } from '@kit.ArkUI';
import { UIAbility } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
const DOMAIN = 0xF811;
const TAG = '[Sample_ArkTSRouter]';

export default class EntryAbility extends UIAbility {
  // ...
  onWindowStageCreate(windowStage: window.WindowStage): void {
    // ...
    windowStage.getMainWindow((err: BusinessError, data) => {
      // ...
      let windowClass = data;
      // 获取UIContext实例
      let uiContext: UIContext = windowClass.getUIContext();
      // 获取UIObserver实例
      let uiObserver : UIObserver = uiContext.getUIObserver();
      // 注册NavDestination的状态监听
      uiObserver.on('navDestinationUpdate',(info) => {
        // NavDestinationState.ON_SHOWN = 0, NavDestinationState.ON_HIDE = 1
        if (info.state === 0) {
          // NavDestination组件显示时操作
          hilog.info(DOMAIN, TAG, 'page ON_SHOWN:' + info.name.toString());
        }
      });
    });
  }
}
```

如果关注的是“页面之间的切换”而不是单个页面的状态变化，可以使用UIObserver的[on('navDestinationSwitch')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onnavdestinationswitch12)，其回调入参[NavDestinationSwitchInfo](../reference/apis-arkui/js-apis-arkui-observer.md#navdestinationswitchinfo12)会同时给出切换的源页面from、目的页面to和操作类型operation（PUSH/POP/REPLACE），更贴近Router场景下“从哪个页面跳到哪个页面”的埋点诉求。

两套监听能力的对比如下：

| 对比项 | Router | Navigation |
| --- | --- | --- |
| 单页面状态监听 | [on('routerPageUpdate')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onrouterpageupdate11) | [on('navDestinationUpdate')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onnavdestinationupdate11) |
| 页面切换监听 | 不支持，需在routerPageUpdate回调中自行比对前后页面 | [on('navDestinationSwitch')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onnavdestinationswitch12) |
| 回调入参 | [RouterPageInfo](../reference/apis-arkui/js-apis-arkui-observer.md#routerpageinfo)：context、index、name、path、state、pageId | [NavDestinationInfo](../reference/apis-arkui/js-apis-arkui-observer.md#navdestinationinfo)：navigationId、name、state、index、param、navDestinationId |
| 状态枚举 | [RouterPageState](../reference/apis-arkui/js-apis-arkui-observer.md#routerpagestate)：ABOUT_TO_APPEAR、ABOUT_TO_DISAPPEAR、ON_PAGE_SHOW、ON_PAGE_HIDE、ON_BACK_PRESS | [NavDestinationState](../reference/apis-arkui/js-apis-arkui-observer.md#navdestinationstate)：ON_SHOWN、ON_HIDDEN、ON_APPEAR、ON_DISAPPEAR、ON_WILL_SHOW、ON_WILL_HIDE、ON_WILL_APPEAR、ON_WILL_DISAPPEAR、ON_ACTIVE、ON_INACTIVE、ON_BACKPRESS |
| 监听范围 | 由获取UIObserver的UIContext决定 | 同Router，此外navDestinationUpdate、navDestinationSwitch还支持通过navigationId进一步限定到某个Navigation |

> **说明：**
>
> 两套监听的回调入参与状态枚举并不通用。原先基于`routerPageUpdate`实现的埋点、页面统计等逻辑，迁移后需改为监听`navDestinationUpdate`或`navDestinationSwitch`，并把页面标识由`RouterPageInfo.path`（文件路径）替换为`NavDestinationInfo.name`（路由名）、把`RouterPageState.ON_PAGE_SHOW`等状态替换为`NavDestinationState.ON_SHOWN`等对应状态；同时`on`与`off`的注册、反注册调用点需要成对迁移，避免监听泄漏。

## 转场动画

Router和Navigation都提供了页面切换的转场动画能力，包括系统默认转场动画、自定义转场动画和共享元素转场动画三类，但两者的接口形态与能力范围差别较大。

### 普通转场动画

Router的自定义页面转场通过通用方法[pageTransition()](../reference/apis-arkui/arkui-ts/ts-page-transition-animation.md)实现，在`@Entry`页面中通过[PageTransitionEnter](../reference/apis-arkui/arkui-ts/ts-page-transition-animation.md#pagetransitionenter)和[PageTransitionExit](../reference/apis-arkui/arkui-ts/ts-page-transition-animation.md#pagetransitionexit)指定页面的入场、退场动画，具体可参考Router[页面转场动画](arkts-page-transition-animation.md)。

Navigation作为路由容器组件，其内部的页面切换动画本质上属于组件与组件之间的属性动画，提供了三类能力：

- **系统默认转场**：可通过[systemTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systemtransition14)指定转场类型，也可以通过NavPathStack的[disableAnimation()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#disableanimation11)全局关闭，或在[pushPath()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pushpath10)、pop()等接口的animated参数上单次关闭；
- **自定义转场**：[customNavContentTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#customnavcontenttransition11)控制当前Navigation内所有页面的转场，[customTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#customtransition15)（从API版本15开始支持）控制单个页面参与的转场，两者同时设置时customNavContentTransition()优先级更高；
- **可交互转场**：在自定义转场的基础上将`isInteractive`置为true，由手势驱动转场进度（如侧滑返回跟手），详见Navigation[可交互转场](./arkts-navigation-animation.md#可交互转场)。

具体实现可以参考Navigation[转场动画](./arkts-navigation-animation.md)。

两者的能力对比如下：

| 对比项 | Router | Navigation |
| --- | --- | --- |
| 系统默认转场 | 支持，不可指定转场类型 | 支持，可通过systemTransition()指定转场类型 |
| 关闭默认转场 | 不支持，只能在pageTransition()中将type设为RouteType.None、duration设为0，使页面整体无转场动画 | 支持，disableAnimation()全局关闭或animated参数单次关闭 |
| 自定义转场 | pageTransition()，写在`@Entry`页面中，只能定义整页的入场、退场效果 | customNavContentTransition()（Navigation级，可同时控制出场页与入场页）、customTransition()（页面级） |
| 手势跟手 | 不支持 | 支持可交互转场 |
| DIALOG类型页面 | 不涉及 | API版本13之前默认无转场动画，从API版本13开始支持系统转场动画 |

迁移时需要注意以下几点：

- pageTransition()是`@Entry`页面的成员方法，去掉`@Entry`后不再触发，原有的转场效果需要用customTransition()或customNavContentTransition()重新实现；
- Router的pageTransition()只能定义单个页面的入场或退场效果，Navigation的自定义转场可以同时控制出场页与入场页，能够实现视差、缩放等更丰富的效果，迁移时可以借此优化原有的转场体验；
- 使用customNavContentTransition时，必须在transition回调中调用[finishTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#finishtransition)通知系统转场结束，否则系统会在timeout（默认1000ms）后强制结束转场，表现为页面切换明显卡顿；而customTransition的event闭包由系统自动生成过渡动画，无需调用[animateTo()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#animateto)和finishTransition。

### 共享元素转场动画

页面之间跳转时常常需要共享元素的过渡动画，两个框架的实现方式不同：

- **Router**：通过通用属性[sharedTransition()](../reference/apis-arkui/arkui-ts/ts-transition-animation-shared-elements.md)实现，两个页面中id值相同且不为空的组件即为共享元素。sharedTransition()仅在@ohos.router页面路由跳转时生效，且需要与PageTransitionEnter、PageTransitionExit配合使用；
- **Navigation**：通过[geometryTransition()](../reference/apis-arkui/arkui-ts/ts-transition-animation-geometrytransition.md#geometrytransition)实现一镜到底的共享元素转场。在两个NavDestination中为共享组件设置相同的id，并把路由操作放到[animateTo()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#animateto)闭包中、同时关闭系统默认的转场动画，具体可参考Navigation[共享元素转场](./arkts-navigation-animation.md#共享元素转场)。

迁移时需要注意以下几点：

- sharedTransition()在Navigation的页面切换中不会生效，迁移后必须替换为geometryTransition()。两者的id配对思路一致，但geometryTransition()还需要把pushPath()、pop()等路由操作放进animateTo()闭包，并关闭默认转场，否则默认动画会与共享元素动画叠加，导致效果异常；
- sharedTransition()支持的Static、Exchange两种动效类型没有完全对应的geometryTransition()参数，复杂动效需要在animateTo()中自行配置duration、curve等参数实现。

## 跨包路由

Router可以通过命名路由的方式实现跨包跳转。

1. 在想要跳转到的共享包[HAR](../quick-start/har-package.md)或者[HSP](../quick-start/in-app-hsp.md)页面里，给@Entry修饰的自定义组件[EntryOptions](../ui/state-management/arkts-create-custom-components.md#entry)命名。

   <!-- @[router_hsp11](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Hsp11.ets) -->
   
   ``` TypeScript
   // library/src/main/ets/pages/Index.ets
   // library为新建共享包自定义的名字
   @Entry({ routeName: 'myPage' })
   @Component
   export struct MyComponent {
     build() {
       Row() {
         Column() {
           Text('Library Page')
             .fontSize(50)
             .fontWeight(FontWeight.Bold)
         }
         .width('100%')
       }
       .height('100%')
     }
   }
   ```

2. 使用命名路由方式跳转时，需要在当前应用包的oh-package.json5文件中配置依赖。例如：

   ```ts
   "dependencies": {
       "library": "file:../library",
       // ...
   }
   ```

3. 配置成功后需要在跳转的页面中引入命名路由的页面并跳转。

   <!-- @[router_hsp12](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Hsp12.ets) -->
   
   ``` TypeScript
   import { BusinessError } from '@kit.BasicServicesKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import('library/src/main/ets/pages/routerToNavigation/router/Index'); // 引入共享包中的命名路由页面
   const DOMAIN = 0xF811;
   const TAG = '[Sample_ArkTSRouter]';
   
   @Entry
   @Component
   struct Index {
     build() {
       Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
         Text('Hello World')
           .fontSize(50)
           .fontWeight(FontWeight.Bold)
           .margin({ top: 20 })
           .backgroundColor('#ccc')
           .onClick(() => { // 点击跳转到其他共享包中的页面
             this.getUIContext().getRouter().pushNamedRoute({
                 name: 'myPage',
                 params: {
                   data1: 'message',
                   data2: {
                     data3: [123, 456, 789]
                   }
                 }
               })
               .then(() => {
                 hilog.info(DOMAIN, TAG, 'pushNamedRoute succeeded.');
               })
               .catch((err: BusinessError) => {
                 let code = err.code;
                 let message = err.message;
                 hilog.error(DOMAIN, TAG,`pushNamedRoute failed, code is ${code}, message is ${message}`);
               });
           })
       }
       .width('100%')
       .height('100%')
     }
   }
   ```

Navigation作为路由组件，默认支持跨包跳转。

1. 从HSP（HAR）中完成自定义组件（需要跳转的目标页面）开发，将自定义组件声明为export。

   <!-- @[router_hsp21](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Hsp21.ets) -->
   
   ``` TypeScript
   @Component
   export struct PageInHSP {
     build() {
       NavDestination() {
         // ...
       }
     }
   }
   ```

2. 在HSP（HAR）的Index.ets中导出组件。

   <!-- @[router_hsp22](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Hsp22.ets) -->
   
   ``` TypeScript
   // 在HSP共享包的Index.ets（入口文件）中导出页面：
   // export { PageInHSP } from './src/main/ets/pages/PageInHSP';
   // 在entry模块中，通过相对路径直接引用同目录下的PageInHSP：
   export { PageInHSP } from './Hsp21';
   ```

3. 使用跨包路由方式跳转时，需要在当前应用包的oh-package.json5文件中配置依赖。例如：

   ```ts
   "dependencies": {
       "library": "file:../library",
       // ...
   }
   ```

4. 配置好HSP（HAR）的项目依赖后，在mainPage中导入自定义组件，并添加到pageMap中，即可正常调用。

   <!-- @[router_hsp23](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/router/Hsp23.ets) -->
   
   ``` TypeScript
   // 1.导入跨包的路由页面
   import { PageInHSP } from 'library';
   
   @Entry
   @Component
   struct mainPage {
     pageStack: NavPathStack = new NavPathStack();
   
     @Builder pageMap(name: string) {
       if (name === 'PageInHSP') {
         // 2.定义路由映射表
         PageInHSP();
       }
     }
   
     build() {
       Navigation(this.pageStack) {
         Button('Push HSP Page')
           .onClick(() => {
             // 3.跳转到Hsp中的页面
             this.pageStack.pushPath({ name: 'PageInHSP' });
           })
       }
       .mode(NavigationMode.Stack)
       .navDestination(this.pageMap)
     }
   }
   ```

以上是通过**静态依赖**的形式完成了跨包的路由，在大型的项目中一般跨模块的开发需要解耦，那就需要依赖动态路由的能力。

## 动态路由

动态路由设计的目的是解决多个产品（HAP）之间可以复用相同的业务模块，各个业务模块之间解耦（模块之间跳转通过路由表跳转，不需要互相依赖）和路由功能扩展整合。

业务特性模块对外暴露的就是模块内支持完成具体业务场景的多个页面的集合；路由管理就是将每个模块支持的页面都用统一的路由表结构管理起来。 当产品需要某个业务模块时，就会注册对应的模块的路由表。

**动态路由的优势：**

1. 路由定义除了跳转的URL以外，可以丰富地配置任意扩展信息，如横竖屏默认模式，是否需要鉴权等等，做路由跳转时的统一处理。
2. 给每个路由设置一个名字，按照名称进行跳转而不是ets文件路径。
3. 页面的加载可以使用动态Import（按需加载），防止首个页面加载大量代码导致卡顿。

**Router实现动态路由主要有下面三个过程：**

1. 定义过程： 路由表定义新增路由 -> 页面文件绑定路由名称（装饰器） -> 加载函数和页面文件绑定（动态import函数）<br>
2. 定义注册过程： 路由注册（可在入口ability中按需注入依赖模块的路由表）。<br>
3. 跳转过程： 路由表检查(是否注册过对应路由名称) -> 路由前置钩子（路由页面加载-动态Import） -> 路由跳转  -> 路由后置钩子（公共处理，如打点）。

**Navigation实现动态路由有如下两种实现方案：**

**方案一：** 自定义路由表

基本实现跟上述Router动态路由类似。
1. 开发者自定义路由管理模块，各个提供路由页面的模块均依赖此模块；
2. 构建Navigation组件时，将NavPathStack注入路由管理模块，路由管理模块对NavPathStack进行封装，对外提供路由能力；
3. 各个路由页面不再提供组件，转为提供[@Builder](../reference/apis-arkui/arkui-ts/ts-universal-builder-dynamic.md#builder)封装的构建函数，并再通过[WrappedBuilder](../reference/apis-arkui/arkui-ts/ts-universal-wrapBuilder.md#wrappedbuilder)封装后，实现全局封装；
4. 各个路由页面将模块名称、路由名称、WrappedBuilder封装后构建函数注册到路由模块；
5. 当路由需要跳转到指定路由时，路由模块完成对指定路由模块的动态导入，并完成路由跳转。

<!--RP1--><!--RP1End-->

**方案二：** 系统路由表

从API version 12开始，Navigation支持系统跨模块的路由表方案，整体设计是将路由表方案下沉到系统中管理，即在需要路由的各个业务模块（HSP/HAR）中独立配置`router_map.json`文件，在触发路由跳转时，应用只需要通过`NavPathStack`进行路由跳转，此时系统会自动完成路由模块的动态加载、组件构建，并完成路由跳转功能，从而实现了开发层面的模块解耦。

具体可参考Navigation[系统路由表](./arkts-navigation-cross-package.md#系统路由表)。

## 路由拦截

Router没有提供路由拦截的能力，开发者需要自行封装路由跳转接口，并在自己封装的接口中做路由拦截的判断并重定向路由。

Navigation提供了[setInterception()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#setinterception12)方法，用于设置Navigation页面跳转拦截回调。具体可以参考文档：Navigation[路由拦截](./arkts-navigation-jump.md#路由拦截)

## 查询页面信息

为了实现页面内自定义组件跟页面解耦，自定义组件中提供了全局查询页面信息的接口。

Router可以通过[queryRouterPageInfo](../reference/apis-arkui/arkui-ts/ts-custom-component-api.md#queryrouterpageinfo12)接口查询当前自定义组件所在的Page页面的信息，其返回值包含如下几个属性，其中pageId是页面的唯一标识符：

| 名称                 | 类型                        | 必填 | 说明                           |
| -------------------- | --------------------------- | ---- | ------------------------------ |
| context              | UIAbilityContext/ UIContext | 是   | routerPage页面对应的上下文信息。 |
| index                | number                      | 是   | routerPage在栈中的位置。       |
| name                 | string                      | 是   | routerPage页面的名称。         |
| path                 | string                      | 是   | routerPage页面的路径。         |
| state                | RouterPageState             | 是   | routerPage页面的状态。           |
| pageId<sup>12+</sup> | string                      | 是   | routerPage页面的唯一标识。       |

<!-- @[observer_pageinfo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/observer/PageInfo.ets) -->

``` TypeScript
import { uiObserver } from '@kit.ArkUI';

// 页面内的自定义组件
@Component
struct MyComponent {
  aboutToAppear() {
    let info: uiObserver.RouterPageInfo | undefined = this.queryRouterPageInfo();
  }

  build() {
    // ...
  }
}
```

Navigation也可以通过[queryNavDestinationInfo](../reference/apis-arkui/arkui-ts/ts-custom-component-api.md#querynavdestinationinfo)接口查询当前自定义组件所在的NavDestination的信息，其返回值包含如下几个属性，其中navDestinationId是页面的唯一标识符：

| 名称                          | 类型                | 必填 | 说明                                         |
| ----------------------------- | ------------------- | ---- | -------------------------------------------- |
| navigationId                  | ResourceStr         | 是   | 包含NavDestination组件的Navigation组件的id。 |
| name                          | ResourceStr         | 是   | NavDestination组件的名称。                   |
| state                         | NavDestinationState | 是   | NavDestination组件的状态。                   |
| index<sup>12+</sup>            | number              | 是   | NavDestination在路由栈中的索引。             |
| param<sup>12+</sup>            | Object              | 否   | NavDestination组件的参数。                   |
| navDestinationId<sup>12+</sup> | string              | 是   | NavDestination组件的唯一标识ID。             |

<!-- @[observer_query](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/Navigation/entry/src/main/ets/pages/routerToNavigation/observer/QueryNav.ets) -->

``` TypeScript
import { uiObserver } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';
const DOMAIN = 0xF811;
const TAG = '[Sample_ArkTSRouter]';

@Component
export struct NavDestinationExample {
  build() {
    NavDestination() {
      MyComponent();
    }
  }
}

@Component
struct MyComponent {
  navDesInfo: uiObserver.NavDestinationInfo | undefined;

  aboutToAppear() {
    this.navDesInfo = this.queryNavDestinationInfo();
    hilog.info(DOMAIN, TAG, 'get navDestinationInfo: ' + JSON.stringify(this.navDesInfo));
  }

  build() {
    // ...
  }
}
```
