# 采集文本信息

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

从API版本26.1.0开始，应用可以通过[OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext)接口同步采集自身页面上的文本。接口以JSON格式返回每个文本项的内容、节点ID、相对于目标窗口的位置和布局尺寸。

不同组件可以采集哪些文字，详见附录[文本采集范围](ndk-ui-appendix.md#文本采集范围)。

## 约束与限制

调用前应确认目标UI实例、接口调用线程和采集时机。通用约束见[UI信息采集和交互注入概述](ndk-ui-info-overview.md#约束与限制)。

- 请在目标UI实例的UI线程上同步调用采集接口。在其他线程执行采集会终止应用进程，无法通过检查返回值或捕获异常来恢复。
- 请使用目标UI实例的有效[ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md)，不要跨实例复用句柄。UI实例失效后，请重新获取句柄，详见[管理上下文生命周期](ndk-ui-info-collect-tree.md#管理上下文生命周期)。
- 首次打开页面或更新文本后，请等待页面显示目标文本后再采集。避免逐帧采集或循环重试，以免页面卡顿。

## 文本采集范围

字符串能否被采集取决于它在组件中的用途。以[Hyperlink](../reference/apis-arkui/arkui-ts/ts-container-hyperlink.md)为例，当显示文本`content`为“查看详情”时，采集结果包含“查看详情”，不包含跳转地址；省略`content`且没有子组件时，跳转地址会作为链接文本显示并被采集。

采集结果还会随页面状态变化：

- 如果只需要新页面的文本，请在页面切换完成后采集。转场期间可能同时采集到前后两个页面的文本。
- 对于按需加载的列表，尚未加载的列表项不会出现在结果中。如果目标列表项尚未加载，可先滚动到该项，待内容显示后再采集。
- 已滚出窗口或被其他组件遮挡的文本仍可能出现在结果中。请勿仅凭采集结果判断用户当前能否看到某段文字。

## 组件与其支持采集的内容

一个组件可以返回多个文本项。查看[采集结果](ndk-ui-info-collect-text.md#采集结果示例)时，可在`texts`数组中按`content`查找文字。如果多处文字相同，可结合`id`和`rect`区分。

| 文本来源 | 采集规则 |
| --- | --- |
| 正文和行内文本 | [Text](../reference/apis-arkui/arkui-ts/ts-basic-components-text.md)可返回字符串、资源字符串和[属性字符串](../reference/apis-arkui/arkui-ts/ts-universal-styled-string.md)中的文本。同一Text中多个[Span](../reference/apis-arkui/arkui-ts/ts-basic-components-span.md)的文字可能合并为一个文本项。与ImageSpan或SymbolSpan混排时，仍可采集Span中的文字。 |
| 标签和操作文字 | 可采集[Button](../reference/apis-arkui/arkui-ts/ts-basic-components-button.md)的按钮文字、Chip的标签、ComposeListItem的标题和描述，以及[MenuItem](../reference/apis-arkui/arkui-ts/ts-basic-components-menuitem.md)的内容和辅助文本。 |
| 导航和页签 | 可采集[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)和NavDestination的标题、菜单和工具栏文字，以及Tabs的页签文字。[ComposeTitleBar](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ComposeTitleBar.md)的菜单项`label`可采集。[TabTitleBar](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-TabTitleBar.md)可采集页签标题，但不返回菜单图标的说明文字`label`。 |
| 选项和候选值 | [Select](../reference/apis-arkui/arkui-ts/ts-basic-components-select.md)可返回当前显示值和已展开的选项文字。DatePicker、TimePicker和TextPicker可返回多项候选文字，不能仅凭文本项顺序判断当前选中值。例如，日期选择器可能同时返回多个月份的文字。 |
| 组件生成的文字 | 可采集Badge显示的计数文本（如`12+`）、TextClock和TextTimer显示的格式化时间，以及[Progress](../reference/apis-arkui/arkui-ts/ts-basic-components-progress.md)显示的百分比（如`37%`）。Slider通过[showTips()](../reference/apis-arkui/arkui-ts/ts-basic-components-slider.md#showtips)显示提示气泡时，可采集自定义提示文字或默认百分比（如`47%`）。 |
| 容器和自定义内容 | 可采集List、Grid、WaterFlow等容器中的文字，包括列表分组头部、尾部和侧滑操作区中的文字。通过自定义构建函数或`contentModifier()`添加的Text也可采集，例如[Gauge](../reference/apis-arkui/arkui-ts/ts-basic-components-gauge.md)的自定义描述和[Checkbox](../reference/apis-arkui/arkui-ts/ts-basic-components-checkbox.md)的自定义指示器文本。 |
| 背景和浮层 | 使用[background()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)或[overlay()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-overlay.md#overlay)添加的Text可作为单独的文本项返回。给`overlay()`直接传入字符串时，若组件有正文，正文和浮层文字会出现在同一个`content`中，以换行符分隔。没有正文的Blank、图形组件和XComponent也可返回浮层文字。 |
| 菜单、弹窗和提示 | 与目标UI实例关联的菜单、弹窗、半模态和全屏模态页面显示时，可采集其中的标题、正文、按钮文字和自定义文本。例如，按钮通过[bindPopup()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md#bindpopup)绑定的气泡提示展开后，提示消息和气泡中的按钮文字均可采集。 |

> **说明：**
>
> Text使用[textCase()](../reference/apis-arkui/arkui-ts/ts-basic-components-text.md#textcase)显示大写字母时，采集结果仍可能保留原始大小写。即使页面上只显示了部分文字或通过[obscured()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-obscured.md#obscured)设置了隐私遮罩，采集结果也可能包含完整文本。保存或记录采集结果前，请检查其中是否包含敏感信息。

### 输入和编辑组件

例如，某个Search的占位文本为“请输入关键词”，按钮文字为“搜索”。搜索框为空时，两段文字都可以采集。输入关键词后，只能采集到按钮文字“搜索”，输入的关键词和原占位文本都不会返回。

| 组件 | 可采集的内容 | 不可采集到的内容 |
| --- | --- | --- |
| [TextInput](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md)、[TextArea](../reference/apis-arkui/arkui-ts/ts-basic-components-textarea.md) | 输入框为空时显示的占位文本，包括空密码框为空时的占位文本、TextInput的错误提示、自定义单位文本。 | 用户输入的正文、密码和输入后不再显示的占位文本。开启字数统计后，输入正文仍不返回。 |
| [Search](../reference/apis-arkui/arkui-ts/ts-basic-components-search.md) | 输入为空时的占位文本、搜索按钮的文字。 | 输入值、输入后不再显示的占位文本。 |
| [RichEditor](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md) | 编辑区为空时的普通占位文本和带样式的占位文本。自定义选择菜单中的文字可独立采集。 | 通过`addTextSpan()`或`setStyledString()`设置的正文、通过`addBuilderSpan()`插入编辑区的Text，以及输入后不再显示的占位文本。选中正文也不会使其出现在结果中。 |
| [AtomicServiceSearch](../reference/apis-arkui/arkui-ts/ohos-atomicservice-AtomicServiceSearch.md) | 空输入框的占位文本、非空时的搜索值、搜索按钮文字、选择区的当前值和选项文字。 | 输入后的占位文本，以及功能区`auxiliaryItem`和`independentItem`的`value`。 |

TextInput、TextArea、Search和RichEditor使用自定义键盘时，还可以采集键盘上用Text显示的文字。

部分复合组件的当前值也可能出现在采集结果中，例如AtomicServiceSearch的搜索值，以及[CounterComponent](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-Counter.md#countercomponent)和[CounterV2Component](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-CounterV2.md#counterv2component)的内联数值。

### 不支持采集的内容

如果需要获取评分、选项值等业务数据，建议直接读取应用保存的值。例如，[Rating](../reference/apis-arkui/arkui-ts/ts-basic-components-rating.md)以星形显示3.5分时，采集结果中不会自动出现“3.5”。如果同时用Text显示“3.5分”，则可采集到这段文字。

| 内容类型 | 典型场景 |
| --- | --- |
| 无障碍信息 | `accessibilityText()`、`accessibilityDescription()`、`accessibilityTextHint()`及无障碍虚拟节点中的文字。例如，Chip的标签文字可采集，图标的无障碍说明未被采集。 |
| 标识和配置值 | Text的`key()`、`inspectorLabel()`和字体名称，Checkbox的名称和分组，Radio的选项值和分组，QRCode的编码内容，以及应用启动组件的`appId`。 |
| 图形状态 | Gauge的仪表数值、Rating的星级和ArcSlider的滑块数值仅通过图形呈现时，采集结果中没有对应的数字文本。 |
| 画布、图像和符号 | [Canvas](../reference/apis-arkui/arkui-ts/ts-components-canvas-canvas.md)通过`fillText()`或`strokeText()`绘制的文字、图片及其备用图中的文字、图片动画或视频预览图中的SVG文字，以及SymbolGlyph的符号资源名。 |
| 网页和HTML内容 | [Web](../reference/apis-arkweb/arkts-basic-components-web.md)和[AtomicServiceWeb](../reference/apis-arkui/arkui-ts/ohos-atomicservice-AtomicServiceWeb.md)中的网页文本，以及[RichText](../reference/apis-arkui/arkui-ts/ts-basic-components-richtext.md)显示的HTML正文。 |


## 接口说明

页面文本采集关键接口如下表所示。具体API说明详见API参考[ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md)和[ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md)。

| 接口名 | 描述 |
| --- | --- |
| [OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext) | 同步采集当前页面的文本，并以JSON格式输出。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | 获取只读JSON字符串。返回的指针仅在JSON对象销毁前有效，不可单独释放。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) | 获取完整JSON字符串的UTF-8字节数，不含末尾的空字符。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) | 销毁JSON对象并释放其资源。 |

## 采集前准备

在Native工程中链接`libace_ndk.z.so`。

如果已获取目标页面上的节点句柄，可将其传入`<arkui/native_node.h>`中声明的[OH_ArkUI_GetContextByNode](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_getcontextbynode)接口，获取该页面的上下文句柄（`ArkUI_ContextHandle`）。如果接口返回`nullptr`，请检查该节点是否已挂载到目标页面。

如果由ArkTS页面发起采集，可通过[OH_ArkUI_GetContextFromNapiValue](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue)转换页面传入的UIContext，桥接方式见[UIAgentGetPageText示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/UIAgentGetPageText)。

## 开发步骤

以ArkTS页面发起采集为例，页面文本采集成功时的调用流程如下图所示。Native侧在目标UI实例的UI线程上同步调用采集接口，将返回的JSON字符串复制到`std::string`中，再释放JSON对象。

![页面文本采集流程](figures/ndk-ui-info-collect-text-arch.png)

1. 同步采集页面文本。

   示例函数`CollectPageText`使用目标页面的上下文句柄`context`发起采集。调用前将输出指针`pageText`初始化为`nullptr`。采集失败时直接返回[ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)中定义的错误码，成功时调用步骤2中的`ReadAndReleasePageText`读取并释放结果。

   <!-- @[ui_agent_get_page_text](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UIAgentGetPageText/Library/src/main/cpp/napi_init.cpp) -->

   ```cpp
   #include <arkui/ui_info_collection.h>
   #include <arkui/ui_json_wrapper.h>
   #include <memory>
   #include <string>

   static ArkUI_ErrorCode ReadAndReleasePageText(OH_ArkUI_NativeModule_UIJsonWrapper* pageText, std::string& json);

   static ArkUI_ErrorCode CollectPageText(ArkUI_ContextHandle context, std::string& json)
   {
       json.clear();
       OH_ArkUI_NativeModule_UIJsonWrapper* pageText = nullptr;
       ArkUI_ErrorCode code = OH_ArkUI_NativeModule_UIAgentGetPageText(context, &pageText);
       if (code != ARKUI_ERROR_CODE_NO_ERROR) {
           return code;
       }
       return ReadAndReleasePageText(pageText, json);
   }
   ```

2. 读取并释放采集结果。

   `ReadAndReleasePageText`按UTF-8字节数将只读JSON字符串复制到`json`中。函数返回时，`std::unique_ptr`自动调用`OH_ArkUI_NativeModule_UIJsonWrapperDestroy`释放JSON对象。调用方无需再次释放该对象，可继续使用`json`。

   <!-- @[ui_page_text_read_and_release](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UIAgentGetPageText/Library/src/main/cpp/napi_init.cpp) -->
   
   ```cpp
   static ArkUI_ErrorCode ReadAndReleasePageText(OH_ArkUI_NativeModule_UIJsonWrapper* pageText, std::string& json)
   {
       auto destroy = OH_ArkUI_NativeModule_UIJsonWrapperDestroy;
       std::unique_ptr<OH_ArkUI_NativeModule_UIJsonWrapper, decltype(destroy)> result(pageText, destroy);
       const char* data = OH_ArkUI_NativeModule_UIJsonWrapperGetData(result.get());
       if (data == nullptr) {
           return ARKUI_ERROR_CODE_INTERNAL_ERROR;
       }
       const auto size = OH_ArkUI_NativeModule_UIJsonWrapperGetSize(result.get());
       json.assign(data, size);
       return ARKUI_ERROR_CODE_NO_ERROR;
   }
   ```

3. 在UI线程调用采集函数并处理结果。

   以下代码中，`context`是目标页面的上下文句柄，`env`是桥接传入的Node-API环境。示例的辅助函数`ThrowError`向ArkTS抛出带错误码的异常。采集成功后，可按[采集结果示例](#采集结果示例)解析`json`。

   <!-- @[ui_page_text_collect_in_ui](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UIAgentGetPageText/Library/src/main/cpp/napi_init.cpp) -->
   
   ```cpp
   std::string json;
   const auto collectCode = CollectPageText(context, json);
   if (collectCode != ARKUI_ERROR_CODE_NO_ERROR) {
       return ThrowError(env, collectCode, "Cannot collect page text.");
   }
   ```

## 采集结果示例

下面的示例中，第一个节点同时包含正文“订单详情”和浮层文本“已付款”。节点ID和矩形数值仅用于说明格式。

```json
{
  "schemaVersion": 1,
  "texts": [
    { "id": 42, "rect": [24, 80.5, 320, 48], "content": "订单详情\n已付款" },
    { "id": 57, "rect": [24, 144, 160, 32], "content": "查看物流" }
  ]
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| schemaVersion | number | 协议版本，当前取值为1。 |
| texts | 对象数组 | 文本项按节点ID升序排列。不同节点的文本内容相同时，仍分别保留各节点的文本项。 |
| texts[].id | number | 文本对应的原生节点ID，取值为整数，与ArkTS组件通过`.id()`设置的字符串标识不同。 |
| texts[].rect | number[] | 格式为`[x, y, width, height]`，单位为物理像素（px）。以目标窗口左上角为原点，向右为x轴正方向，向下为y轴正方向。x、y可为负数，宽高非负，四个值均可为小数。 |
| texts[].content | string | 节点的文本内容。正文与字符串浮层同时存在时，两者以换行符分隔。 |

`rect`中的`width`和`height`表示组件的布局宽高。组件缩放、旋转或被部分遮挡时，`rect`表示的范围可能与屏幕上实际可见的区域不同。

## 常见问题

### 页面文本采集成功但返回空数组

**问题现象**

采集接口返回`ARKUI_ERROR_CODE_NO_ERROR`，但结果为`{"schemaVersion":1,"texts":[]}`，或`texts`中缺少预期的文本。

**可能原因**

目标文本不在采集范围内，或发起采集时页面尚未显示目标文本。例如，在同一个按钮点击事件中修改文本后立即采集，结果中可能缺少刚更新的文字。

**解决措施**

接口返回成功时，空数组无需按错误处理。如果结果中缺少预期的文字，可按以下步骤排查。

1. 确认传入的ArkUI_ContextHandle属于目标窗口的UI实例。
2. 参照附录[文本采集范围](ndk-ui-appendix.md#文本采集范围)，确认目标组件在当前状态下能否返回这段文字。
3. 等待页面显示目标文本后再采集。例如，在示例工程中，先点击“切换示例文本”，待页面显示“示例文本已更新”后，再点击“采集页面文本”，即可在返回的`texts`数组中找到这段文字。
