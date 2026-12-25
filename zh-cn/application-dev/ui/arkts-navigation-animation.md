# Navigation转场动画
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @huangxiaolinabc-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @Giacinta-->
<!--Adviser: @Brilliantry_Rui-->

[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)存在默认转场动画，此外也提供了自定义转场和共享元素转场能力。其中自定义转场又包含Navigation自定义转场、[NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md)自定义转场、可交互转场。

## 使用场景

不同转场方式对应的使用场景图如下：

| 转场类型 | 作用范围 | 动画驱动方式 | 是否支持手势 | 使用场景 |
| --- | --- | --- | --- | --- |
| [系统默认转场](#系统默认转场) | 单个NavDestination页面 | 系统内置动画，时长不可控；可通过[disableAnimation()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#disableanimation11)全局关闭，或在[pushPath()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pushpath10)、[pop()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pop10)等接口的animated参数上单次关闭。 | 不支持 | 无定制诉求，直接使用系统统一的转场风格。 |
| [Navigation自定义转场](#navigation自定义转场) | 当前Navigation内所有页面的转场 | 开发者自行调用[animateTo()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#animateto)驱动，动画结束后必须调用[finishTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#finishtransition)通知系统。 | 支持 | 需要全局统一的转场风格，或需要手势跟手。 |
| [NavDestination自定义转场](#navdestination自定义转场) | 单个NavDestination页面参与的转场 | 在event闭包中修改状态变量，系统按duration、curve、delay自动生成动画，无需调用animateTo()与finishTransition()。 | 不支持 | 个别页面需要特殊转场效果，如底部弹起、淡入淡出。 |
| [可交互转场](#可交互转场) | 当前Navigation内所有页面的转场 | 由手势进度调用[updateTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#updatetransition12)驱动，结束时调用finishTransition()完成转场，或[cancelTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#canceltransition12)取消转场。 | 支持 | 侧滑返回跟手，由手指滑动进度决定完成还是取消转场。 |
| [共享元素转场](#共享元素转场) | 两个NavDestination设置了相同id的组件 | 将路由操作放入animateTo()闭包，并关闭系统默认转场，避免两种动画叠加。 | 不支持 | 一镜到底效果，如列表项图片过渡到详情页大图。 |

> **说明：**
>
> - 同时设置[customNavContentTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#customnavcontenttransition11)与[customTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#customtransition15)时，customNavContentTransition()优先级更高；
> - customTransition()与[systemTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systemtransition14)同时设置时，后设置的属性生效；
> - 配置了共享元素转场的页面需要关闭系统默认转场，否则默认动画会与共享元素动画叠加，导致效果异常。

## 系统默认转场

系统提供了多种默认转场类型，可以通过[NavDestination.systemTransition](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systemtransition14)接口实现，具体示例请参考[设置指定的NavDestination系统转场](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#示例3设置指定的navdestination系统转场)。

> **说明：**
>
> - NavDestination的默认转场动画使用[弹簧曲线](./arkts-spring-curve.md)，其时长与物理曲线参数有关，而且不同设备上的默认动画不同，因此默认转场动画时长不可控，不建议与业务耦合，若需要监听动画结束，建议使用[自定义转场](#自定义转场)。
> - [Dialog](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#navdestinationmode枚举说明11)类型的NavDestination默认无转场动画；从API version 13开始，Dialog类型的NavDestination默认存在系统转场动画。

默认转场动画支持关闭，有两种方式：

- 全局关闭。
  
  Navigation可以通过NavPathStack提供的[disableAnimation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#disableanimation11)接口，关闭或打开当前Navigation的所有转场动画。

  <!-- @[PageAnimated](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/template1/PageAnimated.ets) -->
  
  ``` TypeScript
  pageStack: NavPathStack = new NavPathStack();
  
  aboutToAppear(): void {
    this.pageStack.disableAnimation(true);
  }
  ```

- 单次关闭。
  
  NavPathStack中提供的[pushPath](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pushpath10)、[pop](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#pop10)、[replacePath](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#replacepath11)等接口可以设置animated参数，该参数用于设置是否有转场动画。需要单次关闭转场动画，可以将animated置为false，设置后不影响下次转场动画。

## 自定义转场

Navigation提供了两种自定义转场接口：作用于整个Navigation的[customNavContentTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#customnavcontenttransition11)、作用于单个页面的[customTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#customtransition15)（从API版本15开始支持），两者的差异见[使用场景](#使用场景)。同时使用时，customNavContentTransition()优先级更高。

### Navigation自定义转场

customNavContentTransition()在每次页面切换时被调用，入参为切换前后的页面信息[NavContentInfo](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navcontentinfo11)（含页面名称、栈索引、页面模式、navDestinationId）和操作类型[NavigationOperation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationoperation11枚举说明)（PUSH/POP/REPLACE）。开发者需返回一个转场协议对象[NavigationAnimatedTransition](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationanimatedtransition11)，返回undefined则使用系统默认转场。

实现步骤：

1. 实现一个自定义转场动画工具类，通过Map管理各页面的动画回调。页面在创建时（[onReady()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#onready11)）注册，在销毁时取消注册。
2. 在Navigation上设置customNavContentTransition()，返回上述NavigationAnimatedTransition对象。其中transition是动画的具体实现处，典型写法是：先将出场页、入场页设置到动画起始状态（无动画），再在animateTo()闭包中把两个页面修改到结束状态，并在animateTo()的onFinish中调用proxy.finishTransition()通知系统转场结束；自定义动画时长必须小于timeout，否则超时后系统会强制结束转场；若需要手势跟手，将isInteractive置为true，见[可交互转场](#可交互转场)。

下面实现一个“入场页从右侧滑入、出场页向左偏移形成视差”的完整示例，分为四步：实现动画注册工具类、页面注册动画回调、在Navigation上设置customNavContentTransition()、配置路由表。

> **说明：**
>
> - transition回调中若不调用finishTransition()，系统会在timeout（默认1000ms）后强制结束转场，表现为页面切换明显卡顿，务必保证所有分支（包括异常分支）都调用了finishTransition()；
> - 起始状态的设置（setup）必须放在animateTo()闭包外，结束状态的设置（play）必须放在animateTo()闭包内，否则动画不生效或起止状态被同时动画化；
> - 通过from.mode、to.mode排除DIALOG页面，通过`from.index === -1 || to.index === -1`排除Navigation首页（首页没有navDestinationId），让这些场景回落到系统默认转场。

1. 实现动画注册工具类。

   <!-- @[AnimationUtils](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/animation/CustomNavigationUtils.ets) -->

   ```TypeScript
   // 单个页面注册的动画回调
   export interface PageAnimation {
     // 设置动画起始状态，在animateTo外调用（无动画立即生效）
     // isPush: 本次转场是否为push (含replace)；isEnter：当前页面是否为入场页
     setup: (isPush: boolean, isEnter: boolean) => void;
     // 设置动画结束状态，必须在animateTo闭包内调用
     play: (isPush: boolean, isEnter: boolean) => void;
     // 取消可交互转场时恢复页面到静止状态
     reset: () => void;
   }
   
   const animateParamMap: Map<string, PageAnimation> = new Map();
   
   export class CustomTransition {
     private static instance: CustomTransition = new CustomTransition();
   
     static getInstance(): CustomTransition {
       return CustomTransition.instance;
     }
   
     // 页面创建时注册，key为NavDestinationContext中的navDestinationId
     registerAnimateParam(id: string, animation: PageAnimation): void {
       animateParamMap.set(id, animation);
     }
   
     // 页面销毁时取消注册
     unRegisterAnimateParam(id: string): void {
       animateParamMap.delete(id);
     }
   
     getAnimateParam(id: string): PageAnimation | undefined{
       return animateParamMap.get(id);
     }
   
     // 可交互转场：保存transition回调传入的proxy，供手势事件驱动
     proxy: NavigationTransitionProxy | undefined = undefined;
     // 当前转场操作类型，用于换算手势进度
     operation: NavigationOperation = NavigationOperation.PUSH;
     // 本次转场是否由手势触发
     interactive: boolean = false;
   
     updateProgress(progress: number): void {
       // push时手指进度表示“返回”的程度，pop时表示“完成”的程度
       const rate: number = this.operation === NavigationOperation.PUSH ? 1 - progress : progress;
       this.proxy?.updateTransition?.(rate);
     }
   
     finishInteractiveAnimation(rate: number): void {
       const isFinish: boolean =
         this.operation === NavigationOperation.PUSH ? rate <= 0.5 : rate > 0.5;
       if (isFinish) {
         this.proxy?.finishTransition();
       } else {
         this.proxy?.cancelTransition?.();
       }
     }
   }
   ```

2. 页面注册动画回调。

   页面通过状态变量translateX驱动位移动画，在onReady()中注册动画的起始/结束状态，在[onDisAppear()](../reference/apis-arkui/arkui-ts/ts-universal-events-show-hide.md#ondisappear)中取消注册：

   <!-- @[PageOne](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/animation/PageOne.ets) -->

   ```TypeScript
   @Component
   export struct PageOne {
     private pageStack: NavPathStack = new NavPathStack();
     private pageId: string = '';
     @State translateX: string = '0';
   
     build() {
       NavDestination() {
         Column() {
           Button('push PageTwo')
             .width('80%')
             .height(40)
             .onClick(() => {
               this.pageStack.pushPathByName('animation-PageTwo', null);
             })
         }
         .width('100%')
         .height('100%')
         .justifyContent(FlexAlign.Center)
       }
       .title('PageOne')
       .backgroundColor('#FFF1F3F5')
       // 动画由translateX驱动
       .translate({ x: this.translateX })
       .onReady((context: NavDestinationContext) => {
         this.pageStack = context.pathStack;
         if (context.navDestinationId) {
           this.pageId = context.navDestinationId;
           const animation: PageAnimation = {
             setup: (isPush: boolean, isEnter: boolean) => {
               if (isPush) {
                 // push：入场页起始于屏幕右侧外，出场页保持原位
                 this.translateX = isEnter ? '100%' : '0';
               } else {
                 // pop：入场页（下层页）起始于左侧30%偏移处，出场页保持原位
                 this.translateX = isEnter ? '-30%' : '0';
               }
             },
             play: (isPush: boolean, isEnter: boolean) => {
               if (isPush) {
                 // push：入场页滑动到原位，出场页向左偏移30%
                 this.translateX = isEnter ? '0' : '-30%';
               } else {
                 // pop：入场页回到原位，出场页滑出屏幕右侧
                 this.translateX = isEnter ? '0' : '100%';
               }
             },
             reset: () => {
               this.translateX = '0';
             }
           };
           CustomTransition.getInstance().registerAnimateParam(this.pageId, animation);
         }
       })
       .onDisAppear(() => {
         CustomTransition.getInstance().unRegisterAnimateParam(this.pageId);
       })
     }
   }
   ```

   PageTwo的实现与PageOne基本一致，区别在于标题、背景色不同，且按钮用于返回上一页（触发pop()转场）：

   <!-- @[PageTwo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/animation/PageTwo.ets) -->

   ```TypeScript
   @Component
   export struct PageTwo {
     private pageStack: NavPathStack = new NavPathStack();
     private pageId: string = '';
     @State translateX: string = '0';
   
     build() {
       NavDestination() {
         Column() {
           Button('pop')
             .width('80%')
             .height(40)
             .onClick(() => {
               this.pageStack.pop();
             })
         }
         .width('100%')
         .height('100%')
         .justifyContent(FlexAlign.Center)
       }
       .title('PageTwo')
       .backgroundColor('#FFDDEEFF')
       // 动画由translateX驱动
       .translate({ x: this.translateX })
       .onReady((context: NavDestinationContext) => {
         this.pageStack = context.pathStack;
         if (context.navDestinationId) {
           this.pageId = context.navDestinationId;
           const animation: PageAnimation = {
             setup: (isPush: boolean, isEnter: boolean) => {
               if (isPush) {
                 // push：入场页起始于屏幕右侧外，出场页保持原位
                 this.translateX = isEnter ? '100%' : '0';
               } else {
                 // pop：入场页（下层页）起始于左侧30%偏移处，出场页保持原位
                 this.translateX = isEnter ? '-30%' : '0';
               }
             },
             play: (isPush: boolean, isEnter: boolean) => {
               if (isPush) {
                 // push：入场页滑动到原位，出场页向左偏移30%
                 this.translateX = isEnter ? '0' : '-30%';
               } else {
                 // pop：入场页回到原位，出场页滑出屏幕右侧
                 this.translateX = isEnter ? '0' : '100%';
               }
             },
             reset: () => {
               this.translateX = '0';
             }
           };
           CustomTransition.getInstance().registerAnimateParam(this.pageId, animation);
         }
       })
       .onDisAppear(() => {
         CustomTransition.getInstance().unRegisterAnimateParam(this.pageId);
       })
     }
   }
   ```

3. 在Navigation上设置customNavContentTransition()。

   <!-- @[CustomAnimation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/animation/NavigationCustomAnimation.ets) -->

   ```TypeScript
   @Entry
   @Component
   struct CustomTransitionDemo {
     private pageStack: NavPathStack = new NavPathStack();
   
     aboutToAppear(): void {
       this.pageStack.pushPathByName('animation-PageOne', null);
     }
   
     build() {
       Navigation(this.pageStack) {
       }
       .hideNavBar(true)
       .title('MainPage')
       .customNavContentTransition((from: NavContentInfo, to: NavContentInfo,
         operation: NavigationOperation): NavigationAnimatedTransition | undefined => {
         // 弹窗类型页面与Navigation首页（index为-1）使用系统默认转场
         if (from.mode === NavDestinationMode.DIALOG || to.mode === NavDestinationMode.DIALOG) {
           return undefined;
         }
         if (from.index === -1 || to.index === -1) {
           return undefined;
         }
         // REPLACE操作按PUSH处理
         const isPush: boolean = operation !== NavigationOperation.POP;
         return {
           // 自定义动画时长500ms，超时时长需大于动画时长
           timeout: 2000,
           onTransitionEnd: (isSuccess: boolean) => {
             hilog.info(DOMAIN, 'testTag', `custom transition end, success: ${isSuccess}`);
           },
           transition: (proxy: NavigationTransitionProxy) => {
             if (!from.navDestinationId || !to.navDestinationId) {
               proxy.finishTransition();
               return;
             }
             const fromAnimation: PageAnimation | undefined =
               CustomTransition.getInstance().getAnimateParam(from.navDestinationId);
             const toAnimation: PageAnimation | undefined =
               CustomTransition.getInstance().getAnimateParam(to.navDestinationId);
             if (!fromAnimation || !toAnimation) {
               proxy.finishTransition();
               return;
             }
             // 1. 在animateTo外设置动画起始状态，立即生效、无动画
             fromAnimation.setup(isPush, false);
             toAnimation.setup(isPush, true);
             // 2. 在animateTo闭包中修改到结束状态，系统自动生成过渡动画
             this.getUIContext()?.animateTo({
               duration: 500,
               curve: Curve.EaseInOut,
               onFinish: () => {
                 // 3. 动画结束后必须通知系统转场完成，否则系统会在timeout后强制结束转场
                 proxy.finishTransition();
               }
             }, () => {
               fromAnimation.play(isPush, false);
               toAnimation.play(isPush, true);
             });
           }
         }
       })
     }
   }
   ```

4. 配置路由表。在`src/main/module.json5`的module字段中配置`"routerMap": "$profile:router_map"`，并在`src/main/resources/base/profile/router_map.json`中注册页面：

   ```json
   {
     "routerMap": [
       {
         "name": "animation-PageOne",
         "pageSourceFile": "src/main/ets/pages/navigation/animation/PageOne.ets",
         "buildFunction": "PageOneBuilder"
       },
       {
         "name": "animation-PageTwo",
         "pageSourceFile": "src/main/ets/pages/navigation/animation/PageTwo.ets",
         "buildFunction": "PageTwoBuilder"
       }
     ]
   }
   ```

![navigation-animation-NavigationCustomAnimation](figures/navigation-animation-NavigationCustomAnimation.gif)

### NavDestination自定义转场

customTransition()（从API版本15开始支持）用于控制单个页面的转场效果，其入参为转场代理函数[NavDestinationTransitionDelegate](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#navdestinationtransitiondelegate15)。

每次该页面参与转场时，系统以“操作类型 + 该页面是入场页还是出场页”调用代理函数，共四种组合（PUSH入场、PUSH出场、POP入场、POP出场）。开发者针对每种组合返回一个或多个转场协议对象[NavDestinationTransition](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#navdestinationtransition15)，其中event是必填的动画闭包，duration、curve、delay、onTransitionEnd为可选；返回undefined则使用系统默认动画，返回多个转场协议对象时动画效果逐层叠加。

与Navigation自定义转场不同，event闭包中的状态修改由系统自动生成过渡动画，开发者无需调用animateTo()，也无需调用finishTransition()。

下面实现一个“底部弹起”式转场：新页面从屏幕底部滑入覆盖当前页，返回时向下滑出，被覆盖页面保持静止。

> **说明：**
>
> - 示例中SheetPageOne、SheetPageTwo两个页面复用同一个SheetPage组件，页面通过`context.pathInfo.name`区分当前页面，路由表配置见上方。
> - 若希望“被覆盖页面保持静止”，必须为该组合返回空event的转场协议对象。直接返回undefined会回落到系统默认转场（平移+缩放），与底部弹起的入场页动画风格不一致。
> - customTransition()与[systemTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systemtransition14)同时设置时，后设置的属性生效。
> - 该接口不支持在attributeModifier()中调用。

<!-- @[SheetPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/animation/SheetPage.ets) -->

```TypeScript
@Component
export struct SheetPage {
  private pageStack: NavPathStack = new NavPathStack();
  @State name: string = '';
  // 动画由translateY驱动
  @State translateY: string = '0';

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Button('push next page')
          .width('80%')
          .height(40)
          .onClick(() => {
            this.pageStack.pushPathByName(
              this.name === 'SheetPageOne' ? 'SheetPageTwo' : 'SheetPageOne', null);
          })
        Button('pop')
          .width('80%')
          .height(40)
          .onClick(() => {
            this.pageStack.pop();
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title(this.name)
    .backgroundColor(this.name === 'SheetPageOne' ? '#FFF1F3F5' : '#FFDDEEFF')
    .translate({ y: this.translateY })
    .onReady((context: NavDestinationContext) => {
      this.name = context.pathInfo.name;
      this.pageStack = context.pathStack;
    })
    .customTransition((operation: NavigationOperation,
      isEnter: boolean): Array<NavDestinationTransition> | undefined => {
      if (operation === NavigationOperation.PUSH && isEnter) {
        // push入场：先移动到屏幕下方（闭包外立即生效），再在event中滑回原位
        this.translateY = '100%';
        const enterEvent: VoidFunc = () => {
          this.translateY = '0';
        };
        return [{
          duration: 400,
          curve: Curve.Friction,
          event: enterEvent,
          onTransitionEnd: () => {
            hilog.info(DOMAIN, 'testTag', `${this.name} push enter transition end`);
          }
        }];
      }
      if (operation === NavigationOperation.POP && !isEnter) {
        // pop出场：在event中滑出到屏幕下方
        const exitEvent: VoidFunc = () => {
          this.translateY = '100%';
        };
        return [{
          duration: 400,
          curve: Curve.Friction,
          event: exitEvent
        }];
      }
      // push出场、pop入场：返回空event保持页面静止，覆盖系统默认的平移缩放动画
      const stayEvent: VoidFunc = () => {
      };
      return [{
        duration: 400,
        event: stayEvent
      }];
    })
  }
}
```

**入口页与路由表配置**

入口页在启动时将SheetPageOne入栈，并通过路由表加载SheetPage组件：

<!-- @[SheetTransitionDemo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/animation/NavDestinationCustomAnimation.ets) -->

```TypeScript
@Entry
@Component
struct SheetTransitionDemo {
  private pageStack: NavPathStack = new NavPathStack();

  aboutToAppear(): void {
    this.pageStack.pushPathByName('SheetPageOne', null);
  }

  build() {
    Navigation(this.pageStack) {
    }
    .hideNavBar(true)
    .width('100%')
    .height('100%')
  }
}
```

在`src/main/module.json5`的module字段中配置`"routerMap": "$profile:router_map"`，并在`src/main/resources/base/profile/router_map.json`中将SheetPageOne、SheetPageTwo都注册到SheetPage.ets的SheetPageBuilder：

```json
{
  "routerMap": [
    {
      "name": "SheetPageOne",
      "pageSourceFile": "src/main/ets/pages/navigation/animation/SheetPage.ets",
      "buildFunction": "SheetPageBuilder"
    },
    {
      "name": "SheetPageTwo",
      "pageSourceFile": "src/main/ets/pages/navigation/animation/SheetPage.ets",
      "buildFunction": "SheetPageBuilder"
    }
  ]
}
```

![navigation-animation-NavDestinationCustomAnimation](figures/navigation-animation-NavDestinationCustomAnimation.gif)

### 可交互转场

可交互转场指转场过程可由用户手势控制（如侧滑返回时，根据手指滑动进度决定完成还是取消转场）。在Navigation自定义转场的基础上，将NavigationAnimatedTransition的isInteractive置为true，并通过[NavigationTransitionProxy](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationtransitionproxy-11)驱动：updateTransition(progress)按手势进度更新转场状态，finishTransition()完成转场（路由操作生效、页面停留在目标状态），cancelTransition()取消转场（路由操作回滚、页面恢复转场前状态）。

实现要点：

1. 手势onActionStart()中先标记本次转场由手势触发，再执行pushPath()或pop()。
2. transition回调中保存proxy，并设置入场页、出场页的起始状态，启动到结束状态的动画，此时不调用finishTransition()。
3. 手势onActionUpdate()中根据手指位置计算进度，调用proxy.updateTransition(progress)。
4. 手势onActionEnd()中根据进度阈值决定：调用proxy.finishTransition()完成转场，或调用proxy.cancelTransition()取消转场并恢复状态。

下面给出完整示例（复用上文CustomNavigationUtils.ets工具类）。为便于运行，页面组件与入口页放在同一个代码文件中，使用navDestination()注册页面；按钮触发的转场走普通转场（动画按duration自行播放完毕后调用finishTransition()），只有手势触发的转场才走可交互流程：

> **说明：**
>
> - 手势onActionStart()中先设置`interactive = true`再触发路由操作，transition回调据此决定是否走可交互分支；按钮或标题栏返回触发的转场不设置isInteractive，走普通转场由animateTo()按时长播放完毕后调用finishTransition()，避免因无人驱动进度而等待超时。
> - 可交互转场中，transition回调触发时应保存proxy供手势事件使用，转场结束（onTransitionEnd）后需清理proxy，避免误用。
> - cancelTransition()取消转场后，页面可能停留在中间状态，需要在onTransitionEnd中调用reset将页面状态复位。
> - updateTransition()的进度语义与操作类型相关：PUSH时进度表示“返回”的程度，POP时进度表示“完成”的程度，工具类中已按`1 - progress`换算。

<!-- @[InteractiveAnimation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/animation/NavigationInteractiveAnimation.ets) -->

```TypeScript
// 页面组件，PageOne与PageTwo复用
@Component
struct InteractivePage {
  private pageStack: NavPathStack = new NavPathStack();
  private pageId: string = '';
  private rectWidth: number = 0;
  @State name: string = '';
  @State translateX: string = '0';

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Button('push next page')
          .width('80%')
          .height(40)
          .onClick(() => {
            this.pageStack.pushPathByName(this.name === 'PageOne' ? 'PageTwo' : 'PageOne', null);
          })
        Button('pop')
          .width('80%')
          .height(40)
          .onClick(() => {
            this.pageStack.pop();
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title(this.name)
    .backgroundColor(this.name === 'PageOne' ? '#FFF1F3F5' : '#FFDDEEFF')
    .translate({ x: this.translateX })
    .onReady((context: NavDestinationContext) => {
      this.name = context.pathInfo.name;
      this.pageStack = context.pathStack;
      if (context.navDestinationId) {
        this.pageId = context.navDestinationId;
        const animation: PageAnimation = {
          setup: (isPush: boolean, isEnter: boolean) => {
            if (isPush) {
              this.translateX = isEnter ? '100%' : '0';
            } else {
              this.translateX = isEnter ? '-30%' : '0';
            }
          },
          play: (isPush: boolean, isEnter: boolean) => {
            if (isPush) {
              this.translateX = isEnter ? '0' : '-30%';
            } else {
              this.translateX = isEnter ? '0' : '100%';
            }
          },
          reset: () => {
            this.translateX = '0';
          }
        };
        CustomTransition.getInstance().registerAnimateParam(this.pageId, animation);
      }
    })
    .onDisAppear(() => {
      CustomTransition.getInstance().unRegisterAnimateParam(this.pageId);
    })
    .gesture(PanGesture()
      .onActionStart((event: GestureEvent) => {
        this.rectWidth = event.target.area.width as number;
        // 标记本次转场由手势触发
        CustomTransition.getInstance().interactive = true;
        if (event.offsetX < 0) {
          // 左滑：触发push
          this.pageStack.pushPathByName(this.name === 'PageOne' ? 'PageTwo' : 'PageOne', null);
        } else {
          // 右滑
          this.pageStack.pop();
        }
      })
      .onActionUpdate((event: GestureEvent) => {
        // 根据手指位置计算转场进度并实时更新
        const rate: number = event.fingerList[0].localX / this.rectWidth;
        CustomTransition.getInstance().updateProgress(rate);
      })
      .onActionEnd((event: GestureEvent) => {
        // 超过阈值完成转场，否则取消转场并恢复状态
        const rate: number = event.fingerList[0].localX / this.rectWidth;
        CustomTransition.getInstance().finishInteractiveAnimation(rate);
      })
      .onActionCancel((event: GestureEvent) => {
        // 手势取消时复位标记，避免影响后续按钮触发的转场
        CustomTransition.getInstance().interactive = false;
      })
    )
  }
}

@Entry
@Component
struct InteractiveTransitionDemo {
  private pageStack: NavPathStack = new NavPathStack();

  aboutToAppear(): void {
    this.pageStack.pushPathByName('PageOne', null);
  }

  @Builder
  PageMap(name: string) {
    InteractivePage()
  }

  build() {
    Navigation(this.pageStack) {
    }
    .hideNavBar(true)
    .navDestination(this.PageMap)
    .customNavContentTransition((from: NavContentInfo, to: NavContentInfo,
      operation: NavigationOperation): NavigationAnimatedTransition | undefined => {
      // 弹窗类型页面与Navigation首页（index为-1）使用系统默认转场
      if (from.mode === NavDestinationMode.DIALOG || to.mode === NavDestinationMode.DIALOG) {
        CustomTransition.getInstance().interactive = false;
        return undefined;
      }
      if (from.index === -1 || to.index === -1) {
        CustomTransition.getInstance().interactive = false;
        return undefined;
      }
      if (!from.navDestinationId || !to.navDestinationId) {
        CustomTransition.getInstance().interactive = false;
        return undefined;
      }
      const fromAnimation: PageAnimation | undefined =
        CustomTransition.getInstance().getAnimateParam(from.navDestinationId);
      const toAnimation: PageAnimation | undefined =
        CustomTransition.getInstance().getAnimateParam(to.navDestinationId);
      if (!fromAnimation || !toAnimation) {
        CustomTransition.getInstance().interactive = false;
        return undefined;
      }
      const isPush: boolean = operation !== NavigationOperation.POP;
      CustomTransition.getInstance().operation = operation;
      if (CustomTransition.getInstance().interactive) {
        // 手势触发，保存proxy，由手势进度驱动，不调用finishTransition
        return {
          isInteractive: true,
          timeout: 2000,
          transition: (proxy: NavigationTransitionProxy) => {
            CustomTransition.getInstance().proxy = proxy;
            fromAnimation.setup(isPush, false);
            toAnimation.setup(isPush, true);
            // 启动到结束状态的动画，手势进度只决定完成还是取消
            this.getUIContext()?.animateTo({ duration: 1000 }, () => {
              fromAnimation.play(isPush, false);
              toAnimation.play(isPush, true);
            });
          },
          onTransitionEnd: (isSuccess: boolean) => {
            CustomTransition.getInstance().proxy = undefined;
            CustomTransition.getInstance().interactive = false;
            if (!isSuccess) {
              // 取消转场后恢复页面到静止状态
              fromAnimation.reset();
              toAnimation.reset();
            }
          }
        };
      }
      // 非手势触发（点击按钮或标题栏返回键）：走普通转场，动画按duration自行播放，结束后调用finishTransition
      return {
        timeout: 2000,
        transition: (proxy: NavigationTransitionProxy) => {
          fromAnimation.setup(isPush, false);
          toAnimation.setup(isPush, true);
          this.getUIContext()?.animateTo({
            duration: 500,
            curve: Curve.EaseInOut,
            onFinish: () => {
              proxy.finishTransition();
            }
          }, () => {
            fromAnimation.play(isPush, false);
            toAnimation.play(isPush, true);
          })
        }
      }
    })
  }
}
```

![navigation-animation-NavigationInteractiveTransition](figures/navigation-animation-NavigationInteractiveTransition.gif)

## 共享元素转场

NavDestination之间切换时可以通过[geometryTransition](../reference/apis-arkui/arkui-ts/ts-transition-animation-geometrytransition.md#geometrytransition)实现共享元素转场，示例如下。配置了共享元素转场的页面，同时需要关闭系统默认的转场动画，否则默认动画会与共享元素动画叠加，导致效果异常。

1. 为需要实现共享元素转场的组件添加geometryTransition属性，id参数必须在两个NavDestination之间保持一致。

   <!-- @[GeometryTransitionFromPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/template1/GeometryTransition.ets) -->
   
   ``` TypeScript
   // 起始页配置共享元素id
   NavDestination() {
     Column() {
       // ...
       // 请将$r('app.media.startIcon')替换为实际资源文件
       Image($r('app.media.startIcon'))
         .geometryTransition('sharedId')
         .width(100)
         .height(100)
     }
   }.title('FromPage')
   ```

   <!-- @[GeometryTransitionToPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/template1/GeometryTransition.ets) -->
   
   ``` TypeScript
   // 目的页配置共享元素id
   NavDestination() {
     Column() {
       // 请将$r('app.media.startIcon')替换为实际资源文件
       Image($r('app.media.startIcon'))
         .geometryTransition('sharedId')
         .width(200)
         .height(200)
     }
   }
   .title('ToPage')
   ```

2. 将页面路由的操作，放到[animateTo](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#animateto)动画闭包中，配置对应的动画参数以及关闭系统默认的转场。

   <!-- @[GeometryTransitionFromPageOne](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/template1/GeometryTransition.ets) -->
   
   ``` TypeScript
   NavDestination() {
     Column() {
       // $r('app.string.ToPage')需要开发者替换为实际的资源文件，资源文件中的value值为“跳转到目的页”

       Button($r('app.string.ToPage'))
         .width('80%')
         .height(40)
         .margin(20)
         .onClick(() => {
           this.getUIContext()?.animateTo({ duration: 1000 }, () => {
             this.navPathStack.pushPath({ name: 'ToPage' }, false)
           });
         })
       // ...
     }
   }.title('FromPage')
   ```
