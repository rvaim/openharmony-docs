# 安全区域延伸常见问题
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

本文提供安全区域延伸开发过程中的常见问题及解决措施。安全区域延伸的基本概念、实现原理与能力范围，请参见[安全区域延伸概述](arkts-safearea-expand-overview.md)；典型场景的开发步骤与示例，请参见[安全区域延伸开发指导](arkts-safearea-expand-guide.md)。

## 调用UIContext.applyDefaultImmersiveStrategy()设置全局策略后不生效

**问题现象**

在页面已经显示后、路由跳转后的二级页面，或在按钮点击、异步请求等事件回调中调用[UIContext.applyDefaultImmersiveStrategy()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy)配置应用默认安全区域策略（如列表默认裁剪或挖孔避让），页面表现未发生变化。

**可能原因**

- 该接口不支持运行时动态更新，仅在应用首次布局流程开始前调用才生效。应用完成首次布局后（包括路由跳转进入的非首屏页面中执行aboutToAppear时）再调用，当前的默认策略不会改变。
- 单个组件显式配置了对应的局部属性（例如List显式设置了[clipContent()](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)）时，以该组件自身的设置为准。

**解决措施**

1. 将[UIContext.applyDefaultImmersiveStrategy()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy)的调用提前至应用首次布局之前，推荐在EntryAbility的onWindowStageCreate中loadContent回调内调用，或仅在应用启动加载的首个入口页面的aboutToAppear生命周期中调用。
2. 若业务确需在运行时切换应用默认策略，先保存新的策略状态，再调用[ApplicationContext.restartApp()](../reference/apis-ability-kit/js-apis-inner-application-applicationContext.md#applicationcontextrestartapp12)重启应用，使新策略在下一次启动的首次布局前生效。
3. 核对目标组件是否显式设置了同功能属性，按需移除冗余的局部覆盖。

**代码示例**

```ts
// EntryAbility.ets
import { UIAbility } from '@kit.AbilityKit';
import { UIContext, window } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';

export default class EntryAbility extends UIAbility {
  onWindowStageCreate(windowStage: window.WindowStage): void {
    windowStage.loadContent('pages/Index', (err: BusinessError) => {
      if (err.code) {
        console.error(`Failed to load content. Code: ${err.code}, message: ${err.message}`);
        return;
      }
      const uiContext: UIContext = windowStage.getMainWindowSync().getUIContext();
      uiContext.applyDefaultImmersiveStrategy(ImmersiveStrategy.LIST_EXPAND_SAFE_AREA);
    });
  }
}
```

**参考链接**

- [UIContext.applyDefaultImmersiveStrategy()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy)
- [ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)
- [为多个List统一设置默认裁剪策略](arkts-safearea-expand-guide.md#为多个list统一设置默认裁剪策略)

## 带挖孔屏幕的设备中应用页面未避让摄像头挖孔

**问题现象**

应用在带摄像头挖孔或刘海屏幕的设备上全屏显示，或旋转至横屏后，页面内容直接延伸覆盖到挖孔区域，未自动留出避让空间。

**可能原因**

ArkUI全屏主窗默认仅避让状态栏、底部导航区域与固定态软键盘，默认不避让摄像头挖孔区域，需要开发者显式启用。

**解决措施**

根据应用形态任选以下方式启用挖孔避让：

- 方式一：从API版本26.1.0开始，可在应用首次布局前调用[UIContext.applyDefaultImmersiveStrategy()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy)传入[ImmersiveStrategy.AVOID_CUTOUT](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)（调用时机参见[调用UIContext.applyDefaultImmersiveStrategy()设置全局策略后不生效](#调用uicontextapplydefaultimmersivestrategy设置全局策略后不生效)）。该策略的优先级低于module.json5中的avoid_cutout配置，两者同时配置时以module.json5为准。

- 方式二：在[module.json5配置文件](../quick-start/module-configuration-file.md)的[metadata标签](../quick-start/module-configuration-file.md#metadata标签)中添加avoid_cutout配置项，将value设为"true"。

  ```json5
  {
    "module": {
      // 其他配置项省略
      "metadata": [
        {
          "name": "avoid_cutout",
          "value": "true"
        }
      ]
    }
  }
  ```

**参考链接**

- [安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)
- [ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)
- [屏幕旋转时的延伸与挖孔避让](arkts-safearea-expand-guide.md#屏幕旋转时的延伸与挖孔避让)

## 设备横竖屏切换时应用页面不跟随旋转

**问题现象**

设备已启用系统自动旋转并横置屏幕，但应用页面仍固定在竖屏方向，未能随屏幕旋转重新布局并更新安全区域。

**可能原因**

[module.json5配置文件](../quick-start/module-configuration-file.md)中对应UIAbility未配置支持自动旋转的orientation属性，默认由系统决定或被固定为portrait等单方向取值。

**解决措施**

1. 在[module.json5配置文件](../quick-start/module-configuration-file.md)的[abilities标签](../quick-start/module-configuration-file.md#abilities标签)中，为目标UIAbility配置orientation为"auto_rotation"（或按需选择受控制中心开关约束的"auto_rotation_restricted"等取值）。

   ```json5
   {
     "module": {
       // 其他配置项省略
       "abilities": [
         {
           "name": "EntryAbility",
           // 其他字段省略
           "orientation": "auto_rotation"
         }
       ]
     }
   }
   ```

2. 若需要在运行期间按不同页面动态切换旋转策略，可调用窗口的[setPreferredOrientation()](../reference/apis-arkui/arkts-apis-window-Window.md#setpreferredorientation9)接口设置首选方向。

**参考链接**

- [abilities标签](../quick-start/module-configuration-file.md#abilities标签)
- [窗口旋转](../windowmanager/window-rotation.md)
- [屏幕旋转时的延伸与挖孔避让](arkts-safearea-expand-guide.md#屏幕旋转时的延伸与挖孔避让)
