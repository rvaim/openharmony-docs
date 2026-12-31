# 弹窗跟手
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @fenglinbailu-->
<!--Designer: @fenglinbailu-->
<!--Tester: @l30014443-->
<!--Adviser: @Brilliantry_Rui-->

弹窗跟手是指弹窗类组件和半模态组件适配单手操作习惯的能力。从API版本26.1.0开始，开发者可以为弹窗设置跟手模式，弹窗弹出时根据跟手模式向指定一侧偏移显示，缩短单手握持设备时拇指的触达路径，提升单手操作场景下的交互效率与舒适度。

跟手模式通过弹窗选项中的[adaptToHandedness](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md#alertdialogparam对象说明)属性设置（支持该属性的弹窗选项见[支持的接口范围](#支持的接口范围)），该属性的类型为[HandednessFollowMode](../reference/apis-arkui/js-apis-dialog.md#handednessfollowmode)枚举，支持以下三种模式。

| 模式 | 值 | 说明 |
| -------- | -------- | -------- |
| NONE | 0 | 不跟手，弹窗保持默认布局，为默认模式。 |
| FOLLOW_ANCHOR | 1 | 指向性跟手，弹窗跟随触发它的组件（最近交互的组件）的位置偏移。 |
| FOLLOW_GRIP_HAND | 2 | 智感握姿跟手，握持手状态由多模态融合感知服务识别，操作手状态来自ArkUI触摸事件中携带的操作手信息，偏移方向判定规则如下表。 |

| 握持手状态 | 操作手状态 | 弹窗位置 |
| -------- | -------- | -------- |
| 左手握持 | 左手操作或未识别 | 向左偏移 |
| 左手握持 | 右手操作 | 默认布局 |
| 右手握持 | 右手操作或未识别 | 向右偏移 |
| 右手握持 | 左手操作 | 默认布局 |
| 双手握持 | 左手操作 | 向左偏移 |
| 双手握持 | 右手操作 | 向右偏移 |
| 双手握持 | 未识别 | 默认布局 |
| 未握持、未识别或握持手识别失败 | 任意 | 默认布局 |

## 使用场景

在宽度断点大于等于[WIDTH_MD](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#widthbreakpoint13)且高度断点大于等于[HEIGHT_MD](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#heightbreakpoint13)，或宽度断点大于等于[WIDTH_LG](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#widthbreakpoint13)的宽屏窗口上，弹窗与半模态常以居中方式显示在窗口中央。用户单手握持设备、以拇指操作时，拇指的自然触达范围往往难以覆盖屏幕中央，弹窗上的按钮可能超出拇指舒适区，用户需要调整握持姿势或改为双手操作才能完成交互。

开启弹窗跟手后，弹窗向触发组件或握持手一侧偏移，使弹窗上的按钮尽量落在拇指舒适区内。拇指无需大幅移动即可触达按钮，既降低了手指过度伸展导致的误触风险，也减少了视线在屏幕中心与操作区域之间的移动。

开发者可根据弹窗与触发场景的关联程度，选择合适的跟手模式：弹窗跟手仅在满足上述断点条件的宽屏窗口上生效；指向性跟手不依赖设备感知能力，智感握姿跟手要求设备支持智感握姿能力，具体要求见[设备限制](#设备限制)。

| 场景特征 | 推荐模式 | 典型示例 |
| -------- | -------- | -------- |
| 弹窗由页面中某个组件触发，且内容与该组件强相关，操作完成后期望用户继续在该组件附近操作。 | 指向性跟手（FOLLOW_ANCHOR） | 列表项上点击“更多”按钮弹出的操作确认弹窗、长按头像弹出的信息修改弹窗。 |
| 弹窗与触发位置无关，属于全局操作，用户可能从页面任意位置触发。 | 智感握姿跟手（FOLLOW_GRIP_HAND） | 设置页中的账号注销确认弹窗、视频播放中的清晰度切换弹窗。 |
| 弹窗内容需要居中展示以强调视觉焦点，或操作本身与位置无关且无需快速触达。 | 不跟手（NONE） | 加载进度弹窗、系统级重要通知弹窗。 |

指向性跟手模式下，弹窗向触发它的组件一侧偏移：

![指向性跟手](../reference/apis-arkui/arkui-ts/figures/alertdialoghandedness.gif)

智感握姿跟手模式下，半模态综合握持手状态与操作手状态确定偏移方向，向对应一侧偏移。下图中，设备分别以左手、右手握持：半模态弹出时向对应握持手一侧偏移，拇指无需跨过屏幕中央即可触达内容：

![智感握姿跟手](../reference/apis-arkui/arkui-ts/figures/sheetgriphandedness.gif)

## 实现原理

弹窗跟手能力的业务交互流程如下。

1. 设置跟手模式：通过弹窗选项设置adaptToHandedness属性，支持该属性的选项包括[AlertDialogParam](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md#alertdialogparam对象说明)、[ActionSheetOptions](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md#actionsheetoptions对象说明)、[CustomDialogControllerOptions](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明)、[DatePickerDialogOptions](../reference/apis-arkui/arkui-ts/ts-methods-datepicker-dialog.md#datepickerdialogoptions对象说明)、[TimePickerDialogOptions](../reference/apis-arkui/arkui-ts/ts-methods-timepicker-dialog.md#timepickerdialogoptions对象说明)、[TextPickerDialogOptionsExt](../reference/apis-arkui/arkui-ts/ts-methods-textpicker-dialog.md#textpickerdialogoptionsext20对象说明)、[CalendarDialogOptions](../reference/apis-arkui/arkui-ts/ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明)、[ShowDialogOptions](../reference/apis-arkui/js-apis-promptAction.md#showdialogoptions)、[ActionMenuOptions](../reference/apis-arkui/js-apis-promptAction.md#actionmenuoptions)、[BaseDialogOptions](../reference/apis-arkui/js-apis-promptAction.md#basedialogoptions11)、[DialogBaseOptions](../reference/apis-arkui/js-apis-dialog.md#dialogbaseoptions)以及[SheetOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#sheetoptions)。
2. 确定偏移方向：弹窗弹出时，ArkUI根据adaptToHandedness中设置的跟手模式确定偏移方向并显示：
   - 指向性跟手（FOLLOW_ANCHOR）：根据最近交互记录定位触发组件（锚点），弹窗向锚点所在一侧偏移。
   - 智感握姿跟手（FOLLOW_GRIP_HAND）：向多模态融合感知服务查询握持手状态，并结合操作手状态确定偏移方向（判定规则见上文表格），不满足偏移条件时弹窗保持默认布局。
   - 不跟手（NONE）：不进行偏移计算，弹窗保持默认布局。

## 约束与限制

### 智感握姿跟手限制

智感握姿跟手依赖多模态融合感知服务的握持手感知能力（智感握姿），该能力的介绍见[获取用户动作开发指导](../device/stationary/motion-guidelines.md#获取握持手状态开发指导)。智感握姿存在以下使用限制：

- 此功能当前支持部分机型，若设备不支持智感握姿能力，@ohos.multimodalAwareness.motion (动作感知能力)中的[motion.on()](../reference/apis-multimodalawareness-kit/js-apis-awareness-motion.md#motiononoperatinghandchanged)接口将返回801错误码。
- 设备屏幕需处于亮屏且解锁状态；如果存在设备保护壳，则厚度不得超过3毫米。
- 需以五指自然握持设备，同时掌心区域接触设备（或拇指外的四指及掌心区域接触）；佩戴手套会显著降低识别准确率。
- 握持时屏幕需朝向握持人，且不得同时接触其他物体（如桌面、其他身体部位等）。

同时，操作手识别存在以下限制（影响依赖操作手状态的相关能力）：

- 指关节操作不属于使用手操作场景。
- 窗口旋转场景、多指同时操作场景不支持。
- 能力有效范围不包含距离屏幕边缘8mm内区域。

当握持手状态为未识别、未握持，或握持手识别失败时，弹窗保持默认布局。单手握持时操作手未识别，弹窗仍向握持手一侧偏移。

### 权限要求

使用智感握姿跟手（FOLLOW_GRIP_HAND）模式时，应用需要在module.json5配置文件中声明[ohos.permission.DETECT_GESTURE](../security/AccessToken/permissions-for-all.md#ohospermissiondetect_gesture)权限，该权限允许应用感知用户握持姿态、操作手等相关信息。声明方式请参考[声明权限](../security/AccessToken/declare-permissions.md)。

指向性跟手（FOLLOW_ANCHOR）与不跟手（NONE）模式不依赖感知能力，无需申请权限。

### 支持的接口范围

adaptToHandedness属性支持的接口范围如下。

| 接口 | 所属选项 | 说明 |
| -------- | -------- | -------- |
| [AlertDialog](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md) | [AlertDialogParam](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md#alertdialogparam对象说明) | 当[alignment](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md#alertdialogparam对象说明)不为DialogAlignment.Default，或者[offset](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md#alertdialogparam对象说明)值不为0时，该接口不生效。 |
| [ActionSheet](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md) | [ActionSheetOptions](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md#actionsheetoptions对象说明) | 当[alignment](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md#actionsheetoptions对象说明)不为DialogAlignment.Default，或者[offset](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md#actionsheetoptions对象说明)值不为0时，该接口不生效。 |
| [CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md) | [CustomDialogControllerOptions](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明) | 当[customStyle](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明)为true，或者[alignment](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明)不为DialogAlignment.Default，或者[offset](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明)值不为0时，该接口不生效。 |
| [DatePickerDialog](../reference/apis-arkui/arkui-ts/ts-methods-datepicker-dialog.md) | [DatePickerDialogOptions](../reference/apis-arkui/arkui-ts/ts-methods-datepicker-dialog.md#datepickerdialogoptions对象说明) | 当[alignment](../reference/apis-arkui/arkui-ts/ts-methods-datepicker-dialog.md#datepickerdialogoptions对象说明)不为DialogAlignment.Default，或者[offset](../reference/apis-arkui/arkui-ts/ts-methods-datepicker-dialog.md#datepickerdialogoptions对象说明)值不为0时，该接口不生效。 |
| [TimePickerDialog](../reference/apis-arkui/arkui-ts/ts-methods-timepicker-dialog.md) | [TimePickerDialogOptions](../reference/apis-arkui/arkui-ts/ts-methods-timepicker-dialog.md#timepickerdialogoptions对象说明) | 当[alignment](../reference/apis-arkui/arkui-ts/ts-methods-timepicker-dialog.md#timepickerdialogoptions对象说明)不为DialogAlignment.Default，或者[offset](../reference/apis-arkui/arkui-ts/ts-methods-timepicker-dialog.md#timepickerdialogoptions对象说明)值不为0时，该接口不生效。 |
| [TextPickerDialog](../reference/apis-arkui/arkui-ts/ts-methods-textpicker-dialog.md) | [TextPickerDialogOptionsExt](../reference/apis-arkui/arkui-ts/ts-methods-textpicker-dialog.md#textpickerdialogoptionsext20对象说明) | 当[alignment](../reference/apis-arkui/arkui-ts/ts-methods-textpicker-dialog.md#textpickerdialogoptionsext20对象说明)不为DialogAlignment.Default，或者[offset](../reference/apis-arkui/arkui-ts/ts-methods-textpicker-dialog.md#textpickerdialogoptionsext20对象说明)值不为0时，该接口不生效。 |
| [CalendarPickerDialog](../reference/apis-arkui/arkui-ts/ts-methods-calendarpicker-dialog.md) | [CalendarDialogOptions](../reference/apis-arkui/arkui-ts/ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明) | - |
| [showDialog()](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md#showdialog-1)、[openCustomDialog()](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md#opencustomdialog12-1) | [ShowDialogOptions](../reference/apis-arkui/js-apis-promptAction.md#showdialogoptions)、[BaseDialogOptions](../reference/apis-arkui/js-apis-promptAction.md#basedialogoptions11) | 当[alignment](../reference/apis-arkui/js-apis-promptAction.md#showdialogoptions)不为DialogAlignment.Default，或者[offset](../reference/apis-arkui/js-apis-promptAction.md#showdialogoptions)值不为0时，该接口不生效。 |
| [showActionMenu()](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md#showactionmenu11) | [ActionMenuOptions](../reference/apis-arkui/js-apis-promptAction.md#actionmenuoptions) | 该选项不包含alignment、offset属性，无上述对齐与偏移限制。 |
| [present()](../reference/apis-arkui/arkts-apis-uicontext-dialogpresenter.md#present-1) | [DialogBaseOptions](../reference/apis-arkui/js-apis-dialog.md#dialogbaseoptions) | 当[customStyle](../reference/apis-arkui/js-apis-dialog.md#dialogcustomoptions)为true，或者[alignment](../reference/apis-arkui/js-apis-dialog.md#dialogbaseoptions)不为DialogBaseAlignment.DEFAULT，或者[offset](../reference/apis-arkui/js-apis-dialog.md#dialogbaseoptions)值不为0时，该接口不生效。 |
| [半模态转场](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md) | [SheetOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#sheetoptions) | 仅在preferType设置为SheetType.CENTER（居中弹窗）时生效，其他弹窗样式下该属性不生效。 |

### 设备限制

- 断点限制（适用于指向性跟手与智感握姿跟手两种模式）：弹窗跟手仅在当前实例所在窗口的宽度断点大于等于WIDTH_MD且高度断点大于等于HEIGHT_MD，或者宽度断点大于等于WIDTH_LG时生效，不满足时弹窗保持默认布局。其中，宽度断点与高度断点指当前实例所在窗口的断点，可通过[getWindowWidthBreakpoint()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getwindowwidthbreakpoint13)与[getWindowHeightBreakpoint()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getwindowheightbreakpoint13)获取，断点取值说明分别参考[WidthBreakpoint](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#widthbreakpoint13)与[HeightBreakpoint](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#heightbreakpoint13)。
- 智感握姿能力（仅智感握姿跟手）：智感握姿跟手需要设备支持智感握姿能力，设备支持情况见[动作感知能力](../reference/apis-multimodalawareness-kit/js-apis-awareness-motion.md)；设备不支持或能力不可用时，弹窗保持默认布局，详见[智感握姿跟手限制](#智感握姿跟手限制)。指向性跟手与不跟手模式不依赖智感握姿能力。

## 与相关Kit的关系

弹窗跟手中的智感握姿跟手能力由ArkUI内置提供，应用无需自行接入感知服务；其使用的握持手感知能力由多模态融合感知服务（Multimodal Awareness Kit）提供，该服务对应用通过[@ohos.multimodalAwareness.motion (动作感知能力)](../reference/apis-multimodalawareness-kit/js-apis-awareness-motion.md)模块开放。开发者设置跟手模式后即可直接使用。

- 感知能力的提供方：智感握姿跟手使用的握持手状态由多模态融合感知服务提供（应用可通过motion模块的holdingHandChanged事件订阅同类状态，API version 20起），通过传感器数据结合识别算法输出；操作手状态来自ArkUI触摸事件中携带的操作手信息，不依赖多模态融合感知服务。
- 感知能力的消费方：智感握姿跟手场景下，ArkUI在弹窗或半模态弹出时自动查询握持手状态，并结合触摸事件记录的操作手状态确定偏移方向，应用无需自行订阅感知事件、无需编写偏移计算逻辑，仅声明ohos.permission.DETECT_GESTURE权限并设置adaptToHandedness属性即可。
- 自定义感知场景：若应用需要在弹窗以外的场景使用动作感知能力（如根据握持手调整页面布局、调整工具栏位置等），可自行调用motion模块接口订阅操作手或握持手状态，开发指导请参考[获取用户动作开发指导](../device/stationary/motion-guidelines.md)。

## 开发指导

本节以AlertDialog与bindSheet（居中弹窗样式）为例，分别提供指向性跟手、智感握姿跟手、不跟手三种模式的开发指导。

### 指向性跟手

指向性跟手通过将adaptToHandedness属性设置为HandednessFollowMode.FOLLOW_ANCHOR，弹窗弹出时向触发它的组件（最近交互的组件）一侧偏移。

以下示例与AlertDialog组件中[设置弹窗跟手](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md#示例9设置弹窗跟手)的示例保持一致，点击按钮弹出AlertDialog，弹窗向触发它的组件一侧偏移。

<!-- @[follow_anchor_import](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/followanchor/FollowAnchorAlertDialog.ets) -->

``` TypeScript
import { HandednessFollowMode } from '@kit.ArkUI';
```

<!-- @[follow_anchor_alert_dialog](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/followanchor/FollowAnchorAlertDialog.ets) -->

``` TypeScript
this.getUIContext().showAlertDialog({
  title: 'AlertDialog Title',
  message: 'AlertDialog Text',
  primaryButton: {
    value: '确定',
    action: () => {
      console.info('primaryButton');
    }
  },
  secondaryButton: {
    value: '取消',
    action: () => {
      console.info('secondaryButton');
    }
  },
  adaptToHandedness: HandednessFollowMode.FOLLOW_ANCHOR
});
```

该示例的运行效果如下图，弹窗弹出时向触发它的组件（图中顶部的按钮）一侧偏移：

![设置弹窗跟手](../reference/apis-arkui/arkui-ts/figures/alertdialoghandedness.gif)

半模态同样支持指向性跟手。以下示例与bindSheet属性中[示例13（半模态跟手）](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#示例13半模态跟手)的示例保持一致，在[SheetOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#sheetoptions)中设置adaptToHandedness属性，半模态弹出时向触发组件一侧偏移。注意preferType需设置为SheetType.CENTER（居中弹窗），否则该属性不生效。

<!-- @[follow_anchor_sheet_builder](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/followanchor/FollowAnchorSheet.ets) -->

``` TypeScript
@Builder
myBuilder() {
  Column() {
    Text('Sheet Content')
      .margin(20)
      .fontSize(20)
  }
  .justifyContent(FlexAlign.Center)
  .width('100%')
}
```

<!-- @[follow_anchor_sheet](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/followanchor/FollowAnchorSheet.ets) -->

``` TypeScript
.bindSheet($$this.isShow, this.myBuilder(), {
  preferType: SheetType.CENTER,
  width: 400,
  showClose: true,
  title: { title: 'title', subtitle: 'subtitle' },
  adaptToHandedness: HandednessFollowMode.FOLLOW_ANCHOR,
})
```

该示例的运行效果如下图，分别点击左侧、中间、右侧的按钮触发半模态时，半模态向触发组件所在一侧偏移显示：

![设置半模态跟手](../reference/apis-arkui/arkui-ts/figures/sheetanchorhandedness.gif)


### 智感握姿跟手

智感握姿跟手通过将adaptToHandedness属性设置为HandednessFollowMode.FOLLOW_GRIP_HAND，弹窗弹出时综合握持手状态与操作手状态确定偏移方向（判定规则见上文表格）。

开发步骤如下。

1. 应用需要使用智感握姿跟手能力前，需申请[ohos.permission.DETECT_GESTURE](../security/AccessToken/permissions-for-all.md#ohospermissiondetect_gesture)权限，申请方式参考[权限要求](#权限要求)。

2. 在弹窗选项中设置adaptToHandedness属性为HandednessFollowMode.FOLLOW_GRIP_HAND。

以下示例与指向性跟手中的AlertDialog示例结构一致，仅将adaptToHandedness属性设置为HandednessFollowMode.FOLLOW_GRIP_HAND。单手握持设备时弹出AlertDialog，弹窗向握持手一侧偏移（操作手为对侧手时保持默认布局）；双手握持时弹窗向操作手一侧偏移；握持手未识别或未握持时，弹窗保持默认布局。

<!-- @[follow_grip_hand_import](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/followgriphand/FollowGripHandAlertDialog.ets) -->

``` TypeScript
import { HandednessFollowMode } from '@kit.ArkUI';
```

<!-- @[follow_grip_hand_alert_dialog](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/followgriphand/FollowGripHandAlertDialog.ets) -->

``` TypeScript
this.getUIContext().showAlertDialog({
  title: 'AlertDialog Title',
  message: 'AlertDialog Text',
  primaryButton: {
    value: '确定',
    action: () => {
      console.info('primaryButton');
    }
  },
  secondaryButton: {
    value: '取消',
    action: () => {
      console.info('secondaryButton');
    }
  },
  adaptToHandedness: HandednessFollowMode.FOLLOW_GRIP_HAND
});
```

下图分别为左手、右手握持设备时该示例的显示效果，弹窗向握持手一侧偏移：

![智感握姿跟手](../reference/apis-arkui/arkui-ts/figures/alertdialoggriphandedness.gif)

半模态的智感握姿跟手与指向性跟手类似，在[SheetOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#sheetoptions)中设置adaptToHandedness属性即可。

<!-- @[follow_grip_hand_sheet](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/followgriphand/FollowGripHandSheet.ets) -->

``` TypeScript
.bindSheet($$this.isShow, this.myBuilder(), {
  preferType: SheetType.CENTER,
  width: 400,
  showClose: true,
  title: { title: 'title', subtitle: 'subtitle' },
  adaptToHandedness: HandednessFollowMode.FOLLOW_GRIP_HAND,
})
```

下图分别为左手、右手握持设备时该示例的显示效果，半模态向握持手一侧偏移：

![智感握姿跟手](../reference/apis-arkui/arkui-ts/figures/sheetgriphandedness.gif)


### 不跟手

不跟手为adaptToHandedness属性的默认行为，可通过以下两种方式实现。

- 不设置adaptToHandedness属性，弹窗默认不跟手。
- 显式设置adaptToHandedness属性为HandednessFollowMode.NONE。

<!-- @[no_follow_alert_dialog](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ArkUIHandedness/entry/src/main/ets/pages/nofollow/NoFollowAlertDialog.ets) -->

``` TypeScript
this.getUIContext().showAlertDialog({
  title: 'AlertDialog Title',
  message: 'AlertDialog Text',
  primaryButton: {
    value: '确定',
    action: () => {
      console.info('primaryButton');
    }
  },
  secondaryButton: {
    value: '取消',
    action: () => {
      console.info('secondaryButton');
    }
  },
  adaptToHandedness: HandednessFollowMode.NONE
});
```

