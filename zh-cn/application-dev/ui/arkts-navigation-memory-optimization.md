# Navigation内存优化
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @huangxiaolinabc-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @Giacinta-->
<!--Adviser: @Brilliantry_Rui-->

随着应用页面层级加深，[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)路由栈中的[NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md)页面数量不断增多，页面持有的组件树、图片、视频等资源会持续占用内存；应用退至后台后，也可能因系统内存紧张被终止进程，导致用户丢失当前浏览进度。针对这些问题，Navigation提供了如下内存优化能力：

| 能力 | 说明 |
| --- | --- |
| [限制活跃页面节点数量](#限制活跃页面节点数量) | 限制路由栈中活跃页面节点数量，超限自动销毁较早入栈的页面节点。 |
| [设置内存不足时回收页面](#设置内存不足时回收页面) | 收到低内存信号时自动回收不可见页面节点。 |
| [保存与恢复页面状态](#保存与恢复页面状态) | 页面被回收销毁前保存自定义状态，重建时恢复。 |
| [后台应用被系统终止后恢复路由栈](#后台应用被系统终止后恢复路由栈) | 应用在后台因系统资源不足被系统终止进程后，冷启动时自动恢复路由栈；普通应用崩溃（如CPP Crash、JS Crash）不触发。 |

> **说明：**
>
> - 前三种能力解决的是“页面节点占内存”的问题：页面被销毁后，其[NavPathInfo](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navpathinfo10)（页面名称、参数等路由信息）仍完整保留在路由栈中，用户返回或再次进入该页面时系统会自动重建页面。第四种能力解决的是“应用在后台被系统因资源不足终止进程后路由栈丢失”的问题，普通应用崩溃不会触发该恢复机制。
> - 无论是否开启上述能力，都建议在NavDestination的[onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10)中主动释放页面独占的高内存占用资源（如视频播放器、地图实例、大图解码缓存等），在[onShown()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onshown10)中恢复，生命周期说明参考[Navigation子页面](./arkts-navigation-navdestination.md#页面生命周期)。

## 限制活跃页面节点数量

路由栈过深是应用内存持续增长的常见原因。从API版本26.0.0开始，支持通过Navigation的[configuration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#configuration)接口设置[stackSizeLimit](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationconfiguration)，可以限制路由栈中活跃页面节点的数量。其中：

- 取值为0（默认值）或小于0时，不限制路由栈中页面节点数量。
- 取值大于0时，活跃页面节点数量被限制为指定值。超过限制后，系统按照先入先出顺序自动销毁较早入栈的页面节点。
- 页面节点销毁后，其NavPathInfo完整保留在路由栈中，用户返回到该页面时，系统会重新创建页面（重新走完整的页面创建生命周期）。

下面的示例通过一个全局单例统计当前活跃的页面节点数量：NavDestination在aboutToAppear()中加1、在aboutToDisappear()中减1，各页面实时显示该计数，便于观察超过上限后页面节点被销毁、返回时重新创建的过程（例如stackSizeLimit为3时，连续push 4个详情页后计数保持为3，返回时被销毁的页面重新创建）。

> **说明：**
>
> - 被销毁的只是页面节点（组件实例），路由栈的层级、顺序、名称与参数均不受影响，[size()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#size10)、[getAllPathName()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getallpathname10)、[getIndexByName()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getindexbyname10)、[getParamByIndex()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getparambyindex10)、[getParamByName()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getparambyname10)、[getPathStack()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#getpathstack19)等查询接口的结果不变。
> - 页面重建时会使用入栈时传递的初始参数，因此初始参数必须可序列化；页面运行期间产生的临时状态不会自动保留，需要配合[保存与恢复页面状态](#保存与恢复页面状态)使用。
> - 上限值需结合业务场景设置，一般建议取3~5：取值过小会导致页面频繁重建、返回时出现加载过程，取值过大则内存优化效果有限；页面普遍较轻时可以不设置，保持默认的不限制。
> - 页面内的长列表建议配合[LazyForEach](rendering-control/arkts-rendering-control-lazyforeach.md)按需加载数据，减少单个页面自身的内存占用，与限制活跃页面节点数量功能配合使用可获得更好的内存收益。

<!-- @[StackSizeLimit](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/memory/NavigationStackSizeLimit.ets) -->

```TypeScript
// 全局单例：统计当前存活的NavDestination页面节点数量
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
  // 与全局单例共享一个计数，计数变化时自动刷新显示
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
        // 继续入栈，便于观察超过上限后最早入栈的页面节点被销毁、返回时重新创建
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
    // 限制路由栈中最多同时存在3个活跃页面节点，超出的最早入栈页面节点将被销毁
    .configuration({ stackSizeLimit: 3 })
  }
}
```

![navigation-memory-stackSizeLimit](figures/navigation-memory-stackSizeLimit.gif)

## 设置内存不足时回收页面

设备内存紧张时，系统会向应用发出低内存信号。从API版本26.0.1开始，支持通过[configuration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#configuration)接口将[recyclePagesOnLowMemory](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationconfiguration)设置为true，Navigation会在收到低内存信号时自动回收不可见的NavDestination页面节点：

- 仅回收不可见页面，栈顶正在显示的页面不受影响。
- 被回收页面的NavPathInfo保留，用户返回到该页面时自动重建。

> **说明：**
>
> - 该配置适合页面较重（含大图、列表、视频封面等）且用户会深层跳转的应用；对于内存占用本身较小的轻量页面，可以不开启，避免不必要的重建开销。
> - 常规应用开启该配置即可在内存紧张时自动释放不可见页面，接入成本最低。
> - stackSizeLimit与recyclePagesOnLowMemory作用互补、互不冲突：前者限制活跃页面节点数量，后者应对系统内存紧张，两者可按需同时开启。深层路由栈应用（比如存在深层页面跳转的应用）建议同时开启stackSizeLimit与recyclePagesOnLowMemory，并为复杂内容的页面实现[保存与恢复页面状态](#保存与恢复页面状态)功能。

<!-- @[LowMemory](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/memory/NavigationLowMemory.ets) -->

```TypeScript
@Component
struct DetailPageForLowMemoryTest {
  private pageStack: NavPathStack | undefined = undefined;

  // 页面节点创建时触发：首次入栈时创建，被低内存回收后返回本页面时重新创建
  aboutToAppear(): void {
    hilog.info(DOMAIN, 'testTag', 'DetailPage aboutToAppear');
  }

  // 页面节点销毁时触发：收到低内存信号回收不可见页面节点时打印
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
      // 首页内容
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
    // 收到低内存信号时回收不可见页面节点
    .configuration({ recyclePagesOnLowMemory: true })
  }
}
```

验证方法（模拟低内存信号触发页面回收）：

1. 工程运行成功后，首页点击“push DetailPage”进入详情页，再在详情页内持续点击“push DetailPage”，向路由栈中压入较多页面。
2. 开启日志过滤，以`testTag`为关键字过滤日志（可在DevEco Studio的Log窗口中过滤，或执行`hdc shell hilog -T testTag`）。
3. 另开一个命令行窗口，输入`hdc shell`，回车后输入`pidof 工程包名`，查询pid值。
4. 输入`aa send-memory-level -p pid值 -l 2`回车，模拟系统发出低内存信号。
5. 观察日志中出现大量`DetailPage aboutToDisappear`输出，说明路由栈中不可见的详情页节点已被回收，栈顶正在显示的页面不受影响。
6. 点击返回上一个页面，观察日志输出`DetailPage aboutToAppear`，说明返回时被回收的页面已自动重建。

## 保存与恢复页面状态

页面因[限制活跃页面节点数量](#限制活跃页面节点数量)或[设置内存不足时回收页面](#设置内存不足时回收页面)被销毁后，重建时只能拿到入栈时的初始参数，用户在页面上产生的交互状态（如输入内容、滚动位置、选中项）会丢失。NavDestination提供了[onSaveState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onsavestate)/[onRestoreState()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onrestorestate)回调（从API版本26.0.0开始支持）来解决该问题：

- onSaveState()：在页面[onHidden()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onhidden10)生命周期之后触发，返回一个可序列化的`Record<string, Object>`对象作为页面自定义状态；返回null表示不保存。
- onRestoreState()：页面被重建时触发，入参为onSaveState()保存的状态对象；如果没有保存过状态，入参为null。

onSaveState()/onRestoreState()的使用步骤如下：

1. 在NavDestination上通过onSaveState()返回需要保存的自定义状态（只保存增量状态，页面初始参数由Navigation单独保留，无需重复保存）。
2. 在onRestoreState()回调中读取状态并刷新成员变量。若恢复逻辑需要操作组件（如列表滚动位置），先记录待恢复标记，在onWillShow()回调中消费标记并执行。
3. 在Navigation上通过configuration()开启stackSizeLimit或recyclePagesOnLowMemory。

以下示例可运行验证：详情页支持逐级入栈，stackSizeLimit设为2，入栈第3个详情页时会销毁最早入栈的详情页；返回时被销毁的页面重新创建，输入内容和列表滚动位置自动恢复。示例在aboutToAppear()/aboutToDisappear()中通过Toast提示页面的创建与销毁，便于观察生命周期。

> **说明：**
>
> - onSaveState()返回的状态对象必须可序列化，包含方法、闭包、不可序列化对象（如PixelMap）的属性无法被保存。
> - 只建议保存轻量的增量数据（文本、索引、开关状态等），数据量建议控制在KB级；列表数据、图片等大数据应在页面重建时通过初始参数或网络请求重新加载，避免序列化保存的开销过大。
> - 页面重建会重新走aboutToAppear()、onReady()等完整创建流程，业务初始化逻辑需要保证可重入。
> - onRestoreState()触发时NavDestination内部的组件尚未创建完成，不建议在回调中直接操作组件（如Scroller.scrollTo），应记录待恢复标记，在onWillShow()中消费标记后执行。

<!-- @[OnSaveState](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/memory/NavigationOnSaveState.ets) -->

```TypeScript
// 路由参数：携带页面层级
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
    // 页面节点被创建（首次进入或销毁后重建）时触发
    this.getUIContext().getPromptAction().showToast({ message: `DetailPage${this.level} aboutToAppear` });
    for (let i = 0; i < 100; i++) {
      this.items.push(i);
    }
  }

  aboutToDisappear(): void {
    // 页面节点被销毁（超出stackSizeLimit或低内存回收）时触发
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
    // 页面隐藏后触发，保存自定义状态。状态对象必须可序列化
    .onSaveState(() => {
      let state: Record<string, Object> = {
        'inputText': this.inputText,
        'scrollOffset': this.scrollOffset
      };
      return state;
    })
    // 页面重建时触发，恢复自定义状态
    .onRestoreState((savedState: Record<string, Object> | null) => {
      if (savedState) {
        this.inputText = savedState['inputText'] as string;
        this.scrollOffset = savedState['scrollOffset'] as number;
        // 此时NavDestination内部的组件尚未创建完成，不建议直接操作组件，仅记录待恢复标记
        this.needRestoreScroll = true;
      }
    })
    // 页面即将显示时触发，此时列表组件已创建，消费恢复标记并恢复滚动位置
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
    // 最多同时存在2个活跃节点，入栈第3个详情页时最早入栈的详情页被销毁
    .configuration({ stackSizeLimit: 2, recyclePagesOnLowMemory: true })
  }
}
```

![navigation-memory-onSaveState](figures/navigation-memory-onSaveState.gif)

验证方法：

1. 首页点击“push DetailPage1”，在详情页1中输入文本并向下滚动列表。
2. 在详情页1中点击“push DetailPage2”，再点击“push DetailPage3”，此时活跃页面节点超过上限，详情页1被销毁，弹出内容为“DetailPage1 aboutToDisappear”的Toast提示。
3. 连续返回，回到详情页1时页面重新创建（弹出内容为“DetailPage1 aboutToAppear”的Toast提示），输入内容与列表滚动位置恢复。

## 后台应用被系统终止后恢复路由栈

当应用退到后台后，由于系统资源限制等原因被系统终止进程，可通过[recoverable()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#recoverable14)能力（从API版本14开始支持）在应用再次冷启动时自动恢复路由栈，使用步骤如下：

1. 为Navigation设置通用属性[id](../reference/apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#id)并配置recoverable(true)（不设置id则接口无效）。
2. 为需要恢复的NavDestination配置[recoverable()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#recoverable14)为true（NavDestination默认可恢复，需配合Navigation的recoverable()生效）。
3. 在应用模块初始化时启用UIAbility的备份恢复功能，参考[UIAbility备份恢复](../application-models/ability-recover-guideline.md)。

其中步骤3需要在UIAbility的onCreate中调用[setRestoreEnabled()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#setrestoreenabled14)启用备份恢复功能，代码如下：

<!-- @[setRestoreEnabled](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationRecoverableSample/entry/src/main/ets/entryability/EntryAbility.ets) -->

```TypeScript
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onCreate');
    this.context.setRestoreEnabled(true);
  }
```

有断点续用诉求的应用（如阅读、表单填写）建议配置该能力，保证应用在后台被系统因资源不足终止进程后，冷启动时可以恢复到退出前的页面与浏览进度。

以下示例为单个`Index.ets`文件（另需按步骤3启用UIAbility备份恢复）：示例包含三个不同页面，各页面在onReady()中通过NavPathInfo获取入栈时传递的参数并展示，便于在恢复后确认参数是否保留。

> **说明：**
>
> - 普通应用崩溃（如CPP Crash、JS Crash）不会触发该恢复机制。
> - 恢复过程中，不可序列化的信息（如不可序列化的入参、用户设置的onPop回调等）会被丢弃，页面重建后需要通过初始参数或持久化数据自行恢复完整状态。

<!-- @[Recoverable](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationRecoverableSample/entry/src/main/ets/pages/Index.ets) -->

```TypeScript
// 路由参数：各页面在onReady中通过NavPathInfo读取并展示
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
      // 通过NavPathInfo获取入栈时传递的参数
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
    .id('mainNavigation') // recoverable生效的前提
    .recoverable(true)
  }
}
```

验证方法（模拟进程异常退出并重新冷启动）：

1. 工程运行成功后，首页点击“push PageOne”进入PageOne，再依次点击页面内按钮“push PageTwo”“push PageThree”，将三个页面依次入栈，确认各页面显示对应的参数。
2. 应用上滑回退到后台，开启命令行窗口。
3. 输入`hdc shell`，回车后输入`pidof 工程包名`，查询pid值。
4. 输入`aa force-stop 工程包名 -p pid值 -r RESOURCE_CONTROL`回车，模拟资源不足导致的应用退出。
5. 点击应用重新进入，路由栈恢复到退出前的PageThree，页面参数正确显示；逐级返回时PageTwo、PageOne同样保留各自参数。

更多组件导航与页面路由的整体介绍，请参考[组件导航和页面路由概述](arkts-navigation-introduction.md)。
