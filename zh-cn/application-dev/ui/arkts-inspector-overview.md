# 检查页面布局
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @pengzhiwen3-->
<!--Designer: @dutie123-->
<!--Tester: @fredyuan0912-->
<!--Adviser: @Brilliantry_Rui-->

inspector用于检查页面布局，通过双向定位功能帮助开发者在DevEco Studio中快速定位组件、修改属性和调试组件，以提高开发效率。双向定位指在inspector组件树中选中节点，可以定位并高亮页面上对应的组件；在页面中选中组件，也可以定位到inspector组件树中的对应节点，便于在组件树与界面之间相互对照查看。

ArkUI获取当前显示页面中所有组件的信息，包括组件树的父子结构、尺寸、位置、样式、属性和状态。获取组件树信息后，生成并展示为inspector组件树。DevEco Studio的使用具体可以参考[Inspector调试能力](ui-inspector-profiler.md#inspector调试能力)。

inspector针对UI组件的布局或绘制送显完成，还提供了注册与取消监听函数的C API接口，具体使用可以参考[添加事件监听](ndk-add-component-events.md)。

## 使用约束

1. 不支持动效类组件的组件树实时刷新功能。

2. 支持获取组件的属性和样式，但不支持获取controller和Builder对象。

3. 不支持获取组件的方法、事件。

## UIContext查询组件树和组件信息能力

ArkUI提供@ohos.arkui.UIContext([UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md))扩展能力，通过[getFilteredInspectorTree](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getfilteredinspectortree12)获取组件树及组件属性，通过[getFilteredInspectorTreeById](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getfilteredinspectortreebyid12)获取指定的组件及其子组件的属性。支持设置过滤条件进行查询。

下述示例，展示了getFilteredInspectorTree和getFilteredInspectorTreeById的基本用法。

<!-- @[uiContextTree_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/checkpage/entry/src/main/ets/pages/ComponentPage.ets) --> 

``` TypeScript
import { UIContext } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

interface InspectorNode {
  $type: string;
  $ID?: number;
  $children?: InspectorNode[];
}

@Entry
@Component
struct ComponentPage {
  loopConsole(node: InspectorNode, i: string) {
    if (node.$ID === undefined) {
      hilog.info(0x0000, 'InsTree', 'InsTree %{public}s| type: %{public}s', i, node.$type);
    } else {
      hilog.info(0x0000, 'InsTree', 'InsTree %{public}s| type: %{public}s, ID: %{public}d', i, node.$type, node.$ID);
    }
    if (node.$children) {
      i += '-';
      for (let index = 0; index < node.$children.length; index++) {
        this.loopConsole(node.$children[index], i);
      }
    }
  }

  build() {
    Column() {
      Text('Hello World')
        .fontSize(20)
        .id('TEXT')
      Button('content').onClick(() => {
        const uiContext: UIContext = this.getUIContext();
        const inspectorStr = uiContext.getFilteredInspectorTree(['content']);
        hilog.info(0x0000, 'InsTree', 'getFilteredInspectorTree(filters=%{public}s) -> %{public}s',
          '[content]', inspectorStr);
        try {
          this.loopConsole(JSON.parse(inspectorStr) as InspectorNode, '-');
        } catch (e) {
          hilog.error(0x0000, 'InsTree', 'getFilteredInspectorTree(filters=%{public}s) error: %{public}s',
            '[content]', `${e}`);
        }
      })
      Button('isLayoutInspector').onClick(() => {
        const uiContext: UIContext = this.getUIContext();
        const inspectorStr = uiContext.getFilteredInspectorTree(['isLayoutInspector']);
        hilog.info(0x0000, 'InsTree', 'getFilteredInspectorTree(filters=%{public}s) -> %{public}s',
          '[isLayoutInspector]', inspectorStr);
        try {
          this.loopConsole(JSON.parse(inspectorStr).content as InspectorNode, '-');
        } catch (e) {
          hilog.error(0x0000, 'InsTree', 'getFilteredInspectorTree(filters=%{public}s) error: %{public}s',
            '[isLayoutInspector]', `${e}`);
        }
      })
      Button('getFilteredInspectorTreeById').onClick(() => {
        const uiContext: UIContext = this.getUIContext();
        try {
          let inspectorStr = uiContext.getFilteredInspectorTreeById('TEXT', 1, ['id', 'src']);
          hilog.info(0x0000, 'InsTree',
            'result1: getFilteredInspectorTreeById(id=%{public}s, depth=%{public}d, filters=%{public}s) -> %{public}s',
            'TEXT', 1, '[id, src]', inspectorStr);
          inspectorStr = JSON.stringify(JSON.parse(inspectorStr)['$children'][0]);
          hilog.info(0x0000, 'InsTree',
            'result2: $children[0] (id=%{public}s, depth=%{public}d, filters=%{public}s) -> %{public}s',
            'TEXT', 1, '[id, src]', inspectorStr);
          inspectorStr = uiContext.getFilteredInspectorTreeById('TEXT', 1, ['src']);
          inspectorStr = JSON.stringify(JSON.parse(inspectorStr)['$children'][0]);
          hilog.info(0x0000, 'InsTree',
            'result3: $children[0] (id=%{public}s, depth=%{public}d, filters=%{public}s) -> %{public}s',
            'TEXT', 1, '[src]', inspectorStr);
        } catch (e) {
          hilog.error(0x0000, 'InsTree', 'getFilteredInspectorTreeById(id=%{public}s) error: %{public}s', 'TEXT',
            `${e}`);
        }
      })

    }
    .width('100%')
    .height('100%')
  }
}
```

## 布局回调

通过[@ohos.arkui.inspector (布局回调)](../reference/apis-arkui/js-apis-arkui-inspector.md)提供注册组件布局和组件绘制完成的回调通知能力。

下述示例，展示了布局回调的基本用法。

<!-- @[uiContextInspector_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/checkpage/entry/src/main/ets/pages/ImagePage.ets) --> 

``` TypeScript
import { inspector } from '@kit.ArkUI';

@Entry
@Component
struct ImageExample {
  build() {
    Column() {
      Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Start }) {
        Row({ space: 5 }) {
          // 请将$r('app.media.startIcon')替换为实际资源文件
          Image($r('app.media.startIcon'))
            .width(110)
            .height(110)
            .border({ width: 1 })
            .id('IMAGE_ID')
        }
        .id('ROW_ID')
      }
    }.height(320).width(360).padding({ right: 10, top: 10 })
  }

  listenerForImage: inspector.ComponentObserver = this.getUIContext().getUIInspector().createComponentObserver('IMAGE_ID');
  listenerForRow: inspector.ComponentObserver = this.getUIContext().getUIInspector().createComponentObserver('ROW_ID');

  aboutToAppear() {
    let onLayoutComplete: () => void = (): void => {
      // 补充待实现的功能
    };
    let onDrawComplete: () => void = (): void => {
      // 补充待实现的功能
    };
    let onDrawChildrenComplete: () => void = (): void => {
      // 补充待实现的功能
    };
    let funcLayout = onLayoutComplete; // 绑定当前js对象
    let funcDraw = onDrawComplete; // 绑定当前js对象
    let funcDrawChildren = onDrawChildrenComplete; // 绑定当前js对象
    let offFuncLayout = onLayoutComplete; // 绑定当前js对象
    let offFuncDraw = onDrawComplete; // 绑定当前js对象
    let offFuncDrawChildren = onDrawChildrenComplete; // 绑定当前js对象

    this.listenerForImage.on('layout', funcLayout);
    this.listenerForImage.on('draw', funcDraw);
    this.listenerForRow.on('drawChildren', funcDrawChildren);

    // 通过句柄向对应的查询条件取消注册回调，由开发者自行决定在何时调用。
    // this.listenerForImage.off('layout', offFuncLayout)
    // this.listenerForImage.off('draw', offFuncDraw)
    // this.listenerForRow.off('drawChildren', offFuncDrawChildren)
  }
}
```

## 组件标识属性的扩展能力

通过getInspectorByKey、getInspectorTree、sendEventByKey提供组件标识属性扩展能力，具体如下：
- [getInspectorByKey()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#getinspectorbykey9)，获取指定id的组件的所有属性。
- [getInspectorTree()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#getinspectortree9)，获取组件树及组件属性。
- [sendEventByKey()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#sendeventbykey9)，给指定id的组件发送事件。

下述示例，展示了getInspectorByKey、getInspectorTree和sendEventByKey的基本用法。

<!-- @[componentIdentifier_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/checkpage/entry/src/main/ets/pages/ComponentPage1.ets) --> 

``` TypeScript
import { hilog } from '@kit.PerformanceAnalysisKit';
@Entry
@Component
struct ComponentPage {
  build() {
    Column() {
      Text('Hello World')
        .fontSize(20)
        .id('TEXT')
        .onClick(() => {
          hilog.info(0x0000, 'isClicked', 'Text is clicked');
        })
      Button('getInspectorByKey').onClick(() => {
        let result = getInspectorByKey('TEXT');
        hilog.info(0x0000, 'result', 'result is %{public}s', result);
      })
      Button('getInspectorTree').onClick(() => {
        let result = getInspectorTree();
        hilog.info(0x0000, 'result', 'result is %{public}s', JSON.stringify(result));
      })
      Button('sendEventByKey').onClick(() => {
        sendEventByKey('TEXT', 10, '');
      })
    }
    .width('100%')
    .height('100%')
  }
}
```
