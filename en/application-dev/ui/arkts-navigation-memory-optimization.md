# Navigation Memory Optimization
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @huangxiaolinabc-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @Giacinta-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=b4568b801e826c4548b212f5330377b554788b50 translatedAt=2026-12-21T03:08:32.625Z pushedAt=2026-12-22T10:33:28.022Z nl=1 -->

As the page level of an app deepens, the number of [NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md) pages in the [Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md) route stack keeps increasing, and resources such as the component tree, images, and videos held by the pages continuously occupy memory. After an app moves to the background, its process may also be terminated due to system memory pressure, causing the user to lose the current browsing progress. To address these problems, Navigation provides the following memory optimization capabilities:

| Capability | API | Description |
| --- | --- | --- |
| [Limit the Number of Active Page Nodes](#limit-the-number-of-active-page-nodes) | [configuration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#configuration) (stackSizeLimit) | Limits the number of active page nodes in the route stack. When the limit is exceeded, earlier-pushed page nodes are automatically destroyed. |
| [Reclaim Pages When Memory Is Insufficient](#reclaim-pages-when-memory-is-insufficient) | [configuration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#configuration) (recyclePagesOnLowMemory) | Automatically reclaims invisible page nodes when a low memory signal is received. |
| [Save and Restore Page State](#save-and-restore-page-state) | [onSaveState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onsavestate) / [onRestoreState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onrestorestate) | Saves custom state before a page is reclaimed and destroyed, and restores it when the page is re-created. |
| [Restoring the Routing Stack After a Background App Is Terminated by the System](#restoring-the-routing-stack-after-a-background-app-is-terminated-by-the-system) | [Navigation.recoverable](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#recoverable14) + [NavDestination.recoverable](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#recoverable14) | Automatically restores the routing stack on cold start after the app process is terminated by the system in the background due to insufficient system resources. A normal app crash (such as a CPP crash or JS crash) does not trigger this. |

> **NOTE**
>
> - The first three capabilities address the problem of "page nodes occupying memory": after a page is destroyed, its [NavPathInfo](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navpathinfo10) (routing information such as the page name and parameters) is still fully retained in the route stack, and the system automatically re-creates the page when the user returns to or re-enters the page. The fourth capability addresses the problem of "the routing stack being lost after the app process is terminated by the system in the background due to insufficient resources"; a normal app crash does not trigger this restore mechanism.
> - Regardless of whether the preceding capabilities are enabled, it is recommended to proactively release high-memory resources exclusively occupied by a page (such as a video player, a map instance, and a large image decoding cache) in [onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10) of NavDestination, and restore them in [onShown()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onshown10). For the lifecycle description, see [Navigation subpages](./arkts-navigation-navdestination.md#page-lifecycle).

## Limit the Number of Active Page Nodes

A deep routing stack is a common cause of continuous memory growth in an app. Starting from API version 26.0.0, you can set `stackSizeLimit` through the `configuration()` API of Navigation to limit the number of **active page nodes** in the route stack:

- When the value is 0 (the default value) or less than 0, the number of page nodes in the route stack is not limited.
- When the value is greater than 0, the number of active page nodes is limited to the specified value. After the limit is exceeded, the system automatically destroys earlier-pushed page nodes in **first-in-first-out** order.
- After a page node is destroyed, its NavPathInfo is fully retained in the route stack. When the user returns to the page, the system re-creates the page (going through the complete page creation lifecycle again).

The following example uses a global singleton to count the current number of active page nodes: NavDestination increments the count by 1 in `aboutToAppear()` and decrements it by 1 in `aboutToDisappear()`, and each page displays the count in real time. This makes it easy to observe the process in which page nodes are destroyed after the upper limit is exceeded and re-created when returning (for example, when `stackSizeLimit` is 3, the count remains 3 after four detail pages are pushed consecutively, and the destroyed page is re-created when returning).

> **NOTE**
>
> - Only the page node (component instance) is destroyed. The level, order, name, and parameters of the route stack are unaffected, and the results of query APIs such as [size()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#size10), [getAllPathName()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getallpathname10), [getIndexByName()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getindexbyname10), [getParamByIndex()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getparambyindex10), [getParamByName()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getparambyname10), and [getPathStack()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getpathstack19) remain unchanged.
> - When a page is re-created, the initial parameters passed when it was pushed are used. Therefore, the **initial parameters must be serializable**. Temporary state generated while the page is running is not automatically retained and must be used in conjunction with [Save and Restore Page State](#save-and-restore-page-state).
> - The upper limit must be set based on the business scenario. A value of 3 to 5 is generally recommended: a value that is too small causes frequent page re-creation and a loading process when returning, while a value that is too large limits the memory optimization effect. When pages are generally lightweight, you can leave it unset to keep the default of no limit.
> - For long lists within a page, it is recommended to load data on demand with [LazyForEach](rendering-control/arkts-rendering-control-lazyforeach.md) to reduce the memory usage of a single page. Using it in conjunction with the feature of limiting the number of active page nodes yields better memory benefits.

<!-- @[StackSizeLimit](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/memory/NavigationStackSizeLimit.ets) -->

```TypeScript
// Global singleton: count the number of currently alive NavDestination page nodes.
class PageInstanceCounter {
  public static readonly instance: PageInstanceCounter = new PageInstanceCounter();
  private static readonly KEY: string = 'pageInstanceCount';

  increase(): void {
    AppStorage.setOrCreate(PageInstanceCounter.KEY,
      (AppStorage.get<number>(PageInstanceCounter.KEY) ?? 0) + 1);
  }

  decrease(): void {
    AppStorage.setOrCreate(PageInstanceCounter.KEY,
      (AppStorage.get<number>(PageInstanceCounter.KEY) ?? 0) - 1);
  }
}

@Component
struct DetailPageForStackSizeTest {
  private pageStack: NavPathStack | undefined = undefined;
  // Share a count with the global singleton and automatically refresh the display when the count changes.
  @StorageLink('pageInstanceCount') instanceCount: number = 0;

  aboutToAppear(): void {
    PageInstanceCounter.instance.increase();
  }

  aboutToDisappear(): void {
    PageInstanceCounter.instance.decrease();
  }

  build() {
    NavDestination() {
      Column({ space: 15 }) {
        Text(`Current stack page instance count: ${this.instanceCount}`)
        // Continue pushing to observe that the earliest-pushed page node is destroyed after the upper limit is exceeded and re-created when returning.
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
    .title('DetailPage')
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
    })
  }
}

@Entry
@Component
struct NavigationStackSizeLimit {
  private pageStack: NavPathStack = new NavPathStack();
  @StorageLink('pageInstanceCount') instanceCount: number = 0;

  @Builder
  pageMap(name: string) {
    if (name === 'DetailPage') {
      DetailPageForStackSizeTest()
    }
  }

  build() {
    Navigation(this.pageStack) {
      Column({ space: 15 }) {
        Text(`Current page instance count: ${this.instanceCount}`)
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
    .navDestination(this.pageMap)
    // Limit the route stack to at most three active page nodes at the same time. The earliest-pushed page node that exceeds the limit is destroyed.
    .configuration({ stackSizeLimit: 3 })
  }
}
```

![navigation-memory-stackSizeLimit](figures/navigation-memory-stackSizeLimit.gif)

## Reclaim Pages When Memory Is Insufficient

When device memory is under pressure, the system sends a low memory signal to the app. By setting `recyclePagesOnLowMemory` through the `configuration()` API (supported starting from API version 26.0.1), Navigation automatically reclaims **invisible** NavDestination page nodes when a low memory signal is received:

- Only invisible pages are reclaimed. The page currently displayed at the top of the stack is unaffected.
- The NavPathInfo of a reclaimed page is retained, and the page is automatically re-created when the user returns to it.
- The default value is `false`, meaning no reclamation.

> **NOTE**
>
> - This configuration is suitable for apps whose pages are heavy (containing large images, lists, video covers, and so on) and where users navigate deeply. For lightweight pages with low memory usage, you can leave it disabled to avoid unnecessary re-creation overhead.
> - For a normal app, enabling this configuration automatically releases invisible pages under memory pressure, with the lowest integration cost.
> - `stackSizeLimit` and `recyclePagesOnLowMemory` complement each other and do not conflict: the former limits the number of active page nodes, while the latter responds to system memory pressure. They can be enabled at the same time as needed. For apps with a deep routing stack (for example, apps with deep page navigation), it is recommended to enable both and implement the [Save and Restore Page State](#save-and-restore-page-state) feature for pages with complex content.

<!-- @[LowMemory](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/memory/NavigationLowMemory.ets) -->

```TypeScript
@Component
struct DetailPageForLowMemoryTest {
  private pageStack: NavPathStack | undefined = undefined;

  // Triggered when a page node is created: created when first pushed, and re-created when returning to this page after low-memory reclamation.
  aboutToAppear(): void {
    hilog.info(DOMAIN, 'testTag', 'DetailPage aboutToAppear');
  }

  // Triggered when a page node is destroyed: printed when invisible page nodes are reclaimed upon receiving a low memory signal.
  aboutToDisappear(): void {
    hilog.info(DOMAIN, 'testTag', 'DetailPage aboutToDisappear');
  }

  build() {
    NavDestination() {
      Column() {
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
    .title('DetailPage')
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
    })
  }
}

@Entry
@Component
struct RecyclePagesOnLowMemory {
  private pageStack: NavPathStack = new NavPathStack();

  @Builder
  pageMap(name: string) {
    if (name === 'DetailPage') {
      DetailPageForLowMemoryTest()
    }
  }

  build() {
    Navigation(this.pageStack) {
      // Home page content.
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
    .navDestination(this.pageMap)
    // Reclaim invisible page nodes when a low memory signal is received.
    .configuration({ recyclePagesOnLowMemory: true })
  }
}
```

Verification method (simulate a low memory signal to trigger page reclamation):

1. After the project runs successfully, tap **push DetailPage** on the home page to enter the detail page, and then continuously tap **push DetailPage** on the detail page to push more pages onto the route stack.
2. Enable log filtering and filter logs by the keyword `testTag` (you can filter in the Log window of DevEco Studio, or run `hdc shell hilog -T testTag`).
3. Open another command-line window, enter `hdc shell`, and after pressing Enter, enter `pidof <project bundle name>` to query the pid value.
4. Enter `aa send-memory-level -p <pid value> -l 2` and press Enter to simulate the system sending a low memory signal.
5. Observe that a large number of `DetailPage aboutToDisappear` outputs appear in the log, indicating that the invisible detail page nodes in the route stack have been reclaimed and the page currently displayed at the top of the stack is unaffected.
6. Tap to return to the previous page and observe the log output `DetailPage aboutToAppear`, indicating that the reclaimed page has been automatically re-created when returning.

## Save and Restore Page State

After a page is destroyed due to [Limit the Number of Active Page Nodes](#limit-the-number-of-active-page-nodes) or [Reclaim Pages When Memory Is Insufficient](#reclaim-pages-when-memory-is-insufficient), only the initial parameters passed when it was pushed can be obtained when it is re-created, and the interaction state generated by the user on the page (such as input content, scroll position, and selected items) is lost. NavDestination provides the `onSaveState()`/`onRestoreState()` callbacks (supported starting from API version 26.0.0) to resolve this problem:

- `onSaveState()`: triggered after the [onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10) lifecycle of the page, and returns a serializable `Record<string, Object>` object as the custom state of the page. Returning `null` means no state is saved.
- `onRestoreState()`: triggered when the page is re-created, with the state object saved by `onSaveState()` as the input parameter. If no state was saved, the input parameter is `null`.

Usage steps:

1. On NavDestination, return the custom state to be saved through `onSaveState()` (save only the incremental state; the initial page parameters are retained separately by Navigation and do not need to be saved again).
2. In the `onRestoreState()` callback, read the state and refresh the member variables. For restore logic that needs to operate on the component (such as the list scroll position), first record a pending restore flag, and then consume the flag and execute it in the `onWillShow()` callback.
3. On Navigation, enable `stackSizeLimit` or `recyclePagesOnLowMemory` through `configuration()`.

The following example can be run for verification: the detail page supports pushing level by level, `stackSizeLimit` is set to 2, and pushing the third detail page destroys the earliest detail page pushed onto the stack. When returning, the destroyed page is re-created, and the input content and list scroll position are automatically restored. In the example, a Toast prompt is used in `aboutToAppear()`/`aboutToDisappear()` to indicate page creation and destruction, for ease of observing the lifecycle.

> **NOTE**
>
> - The state object returned by `onSaveState()` must be serializable. Properties that contain methods, closures, or non-serializable objects (such as PixelMap) cannot be saved.
> - It is recommended to save only lightweight incremental data (text, indexes, switch states, and so on), with the data size controlled at the KB level. Large data such as list data and images should be reloaded through initial parameters or network requests when the page is re-created, to avoid excessive serialization overhead.
> - Page re-creation goes through the complete creation process again, including `aboutToAppear()` and `onReady()`. The business initialization logic must be reentrant.
> - When `onRestoreState()` is triggered, the components inside NavDestination have not been fully created. It is not recommended to directly operate components (such as `Scroller.scrollTo`) in the callback. Instead, record a pending restore flag and execute it after consuming the flag in `onWillShow()`.

<!-- @[OnSaveState](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/memory/NavigationOnSaveState.ets) -->

```TypeScript
// Routing parameter: carries the page level.
interface DetailPageParam {
  level: number;
}

@Component
struct DetailPageForSaveState {
  private pageStack: NavPathStack | undefined = undefined;
  private scroller: Scroller = new Scroller();
  private items: number[] = [];
  private level: number = 1;
  private needRestoreScroll: boolean = false;
  @State inputText: string = '';
  @State scrollOffset: number = 0;

  aboutToAppear(): void {
    // Triggered when a page node is created (first entered or re-created after destruction).
    this.getUIContext().getPromptAction().showToast({ message: `DetailPage${this.level} aboutToAppear` });
    for (let i = 0; i < 100; i++) {
      this.items.push(i);
    }
  }

  aboutToDisappear(): void {
    // Triggered when a page node is destroyed (exceeding stackSizeLimit or low-memory reclamation).
    this.getUIContext().getPromptAction().showToast({ message: `DetailPage${this.level} aboutToDisappear` });
  }

  build() {
    NavDestination() {
      Column({ space: 15 }) {
        TextInput({ placeholder: 'Input(for OnSaveState Test)', text: this.inputText })
          .width('90%')
          .onChange((value: string) => {
            this.inputText = value;
          })
        List({ scroller: this.scroller }) {
          ForEach(this.items, (item: number) => {
            ListItem() {
              Text(`ListItem ${item}`)
                .width('100%')
                .height(72)
                .textAlign(TextAlign.Center)
                .backgroundColor('#FFF1F3F5')
            }
          }, (item: number) => item.toString())
        }
        .width('90%')
        .layoutWeight(1)
        .onDidScroll(() => {
          this.scrollOffset = this.scroller.currentOffset().yOffset;
        })
        Button(`push DetailPage${this.level + 1}`)
          .width('90%')
          .onClick(() => {
            let param: DetailPageParam = { level: this.level + 1 };
            this.pageStack?.pushPathByName('DetailPage', param);
          })
      }
      .width('100%')
      .height('100%')
      .padding({ top: 16 })
    }
    .title(`DetailPage${this.level}`)
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
    })
    // Triggered after the page is hidden. Save the custom state. The state object must be serializable.
    .onSaveState(() => {
      let state: Record<string, Object> = {
        'inputText': this.inputText,
        'scrollOffset': this.scrollOffset
      };
      return state;
    })
    // Triggered when the page is re-created. Restore the custom state.
    .onRestoreState((savedState: Record<string, Object> | null) => {
      if (savedState) {
        this.inputText = savedState['inputText'] as string;
        this.scrollOffset = savedState['scrollOffset'] as number;
        // The components inside NavDestination have not been fully created at this point. Do not operate components directly; only record a pending restore flag.
        this.needRestoreScroll = true;
      }
    })
    // Triggered when the page is about to be displayed. The list component has been created at this point. Consume the restore flag and restore the scroll position.
    .onWillShow(() => {
      if (this.needRestoreScroll) {
        this.scroller.scrollTo({ xOffset: 0, yOffset: this.scrollOffset });
        this.needRestoreScroll = false;
      }
    })
  }
}

@Entry
@Component
struct NavigationOnSaveState {
  private pageStack: NavPathStack = new NavPathStack();

  @Builder
  pageMap(name: string, param: Object) {
    if (name === 'DetailPage') {
      DetailPageForSaveState({ level: (param as DetailPageParam).level })
    }
  }

  build() {
    Navigation(this.pageStack) {
      Column({ space: 15 }) {
        Button('push DetailPage1')
          .width('80%')
          .onClick(() => {
            let param: DetailPageParam = { level: 1 };
            this.pageStack.pushPathByName('DetailPage', param);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('MainPage')
    .navDestination(this.pageMap)
    // At most two active nodes exist at the same time. When the third detail page is pushed, the earliest-pushed detail page is destroyed.
    .configuration({ stackSizeLimit: 2, recyclePagesOnLowMemory: true })
  }
}
```

![navigation-memory-onSaveState](figures/navigation-memory-onSaveState.gif)

Verification method:

1. Tap **push DetailPage1** on the home page, enter text on detail page 1, and scroll down the list.
2. On detail page 1, tap **push DetailPage2**, and then tap **push DetailPage3**. At this point, the number of active page nodes exceeds the upper limit, detail page 1 is destroyed, and a Toast prompt with the content "DetailPage1 aboutToDisappear" is displayed.
3. Return consecutively. When returning to detail page 1, the page is re-created (a Toast prompt with the content "DetailPage1 aboutToAppear" is displayed), and the input content and list scroll position are restored.

## Restoring the Routing Stack After a Background App Is Terminated by the System

The above capabilities target memory optimization while the app is alive. After the app moves to the background, if its process is terminated by the system due to reasons such as insufficient system resources, the `recoverable()` capability (supported from API version 14) can automatically restore the routing stack during the next cold start. Note that a normal app crash (such as a CPP crash or JS crash) does not trigger this recovery mechanism:

1. Set the universal attribute [id](../reference/apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#id) for Navigation and configure `recoverable(true)` (the API is ineffective if `id` is not set).
2. Configure `recoverable(true)` for the NavDestination that needs to be restored (NavDestination is recoverable by default and takes effect in conjunction with the `recoverable()` of Navigation).
3. Enable the backup and restore feature of UIAbility when the app module is initialized. For details, see [UIAbility Backup and Restore](../application-models/ability-recover-guideline.md).

In step 3, call [setRestoreEnabled()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#setrestoreenabled14) in the onCreate of UIAbility to enable the backup and restore feature. The code is as follows:

<!-- @[setRestoreEnabled](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationRecoverableSample/entry/src/main/ets/entryability/EntryAbility.ets) -->

```TypeScript
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onCreate');
    this.context.setRestoreEnabled(true);
  }
```

For apps that require resumable usage (such as reading and form filling), it is recommended to configure this capability to ensure that, after the app in the background has its process terminated by the system due to insufficient resources, it can restore to the page and browsing progress before exit during a cold start.

The following example is a single `Index.ets` file (step 3 is also required to enable UIAbility backup and restore). The example includes three different pages. Each page obtains the parameters passed when pushed through NavPathInfo in onReady() and displays them, to facilitate confirming whether the parameters are retained after restoration.

> **NOTE**
>
> During the restoration process, non-serializable information (such as non-serializable input parameters and the onPop callback set by the user) is discarded. After the page is re-created, the complete state must be restored through the initial parameters or persisted data.

<!-- @[Recoverable](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationRecoverableSample/entry/src/main/ets/pages/Index.ets) -->

```TypeScript
// Routing parameters: each page reads and displays them through NavPathInfo in onReady.
interface PageParam {
  text: string;
}

@Component
struct PageOne {
  private pageStack: NavPathStack | undefined = undefined;
  @State paramText: string = '';

  build() {
    NavDestination() {
      Column({ space: 15 }) {
        Text(`Page param: ${this.paramText}`)
        Button('push PageTwo')
          .width('80%')
          .onClick(() => {
            let param: PageParam = { text: 'This is PageTwo param' };
            this.pageStack?.pushPathByName('PageTwo', param);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('PageOne')
    .recoverable(true)
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
      // Obtain the parameters passed when pushed through NavPathInfo.
      let param = context.pathInfo?.param as PageParam;
      this.paramText = param ? param.text : '';
    })
  }
}

@Component
struct PageTwo {
  private pageStack: NavPathStack | undefined = undefined;
  @State paramText: string = '';

  build() {
    NavDestination() {
      Column({ space: 15 }) {
        Text(`Page param: ${this.paramText}`)
        Button('push PageThree')
          .width('80%')
          .onClick(() => {
            let param: PageParam = { text: 'This is PageThree param' };
            this.pageStack?.pushPathByName('PageThree', param);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('PageTwo')
    .recoverable(true)
    .onReady((context: NavDestinationContext) => {
      this.pageStack = context.pathStack;
      let param = context.pathInfo?.param as PageParam;
      this.paramText = param ? param.text : '';
    })
  }
}

@Component
struct PageThree {
  @State paramText: string = '';

  build() {
    NavDestination() {
      Column({ space: 15 }) {
        Text(`Page param: ${this.paramText}`)
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('PageThree')
    .recoverable(true)
    .onReady((context: NavDestinationContext) => {
      let param = context.pathInfo?.param as PageParam;
      this.paramText = param ? param.text : '';
    })
  }
}

@Entry
@Component
struct NavigationRecoverable {
  private pageStack: NavPathStack = new NavPathStack();

  @Builder
  pageMap(name: string) {
    if (name === 'PageOne') {
      PageOne()
    } else if (name === 'PageTwo') {
      PageTwo()
    } else if (name === 'PageThree') {
      PageThree()
    }
  }

  build() {
    Navigation(this.pageStack) {
      Column({ space: 15 }) {
        Button('push PageOne')
          .width('80%')
          .onClick(() => {
            let param: PageParam = { text: 'This is PageOne param' };
            this.pageStack.pushPathByName('PageOne', param);
          })
        Button('push PageTwo')
          .width('80%')
          .onClick(() => {
            let param: PageParam = { text: 'This is PageTwo param' };
            this.pageStack.pushPathByName('PageTwo', param);
          })
        Button('push PageThree')
          .width('80%')
          .onClick(() => {
            let param: PageParam = { text: 'This is PageThree param' };
            this.pageStack.pushPathByName('PageThree', param);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('MainPage')
    .navDestination(this.pageMap)
    .id('mainNavigation') // Prerequisite for recoverable to take effect.
    .recoverable(true)
  }
}
```

Verification method (simulate an abnormal process exit and a subsequent cold start):

1. After the project runs successfully, tap **push PageOne** on the home page to enter PageOne, then tap the buttons **push PageTwo** and **push PageThree** within the page in sequence to push the three pages onto the stack. Confirm that each page displays the corresponding parameters.
2. Swipe up to move the app to the background, and open a command line window.
3. Input `hdc shell`, and input `pidof project bundle name` after pressing Enter to query the pid value.
4. Input `aa force-stop project bundle name -p pid value -r RESOURCE_CONTROL` and press Enter to simulate the app exit caused by insufficient resources.
5. Tap the app to re-enter it. The routing stack is restored to PageThree before exit, and the page parameters are displayed correctly. When returning level by level, PageTwo and PageOne also retain their respective parameters.
