# UI信息采集和交互注入概述

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

UI信息采集和交互注入是ArkUI NDK面向UI实例提供的信息采集与交互控制能力。从API版本26.1.0开始，应用可以通过ArkUI NDK接口采集自身UI实例的控件树信息，并向目标节点提交控件命令。例如，先采集控件树并从中定位目标输入框，再构造并提交设置文本命令，最后在完成回调中确认执行结果。

UI信息采集和交互注入提供如下场景开发指导，建议先了解数据格式，再按任务选择对应指南。

- **[UI信息数据格式说明](ndk-ui-info-data-structure.md)**：介绍JSONWrapper的创建、读取和销毁方法，以及业务JSON的组织方式。适用于构造控件命令或解析采集结果的场景。
- **[采集控件树信息](ndk-ui-info-collect-tree.md)**：说明控件树采集从树类型选择、属性配置到同步/异步结果解析的流程。适用于定位节点，或获取交互、无障碍及高级属性信息的场景。
- **[采集图片信息](ndk-ui-info-collect-image.md)**：提供按节点ID采集目标节点图片并获取PixelMap的开发指导。适用于获取节点图像内容的场景。
- **[采集文本信息](ndk-ui-info-collect-text.md)**：介绍UI线程如何同步采集当前页面文本并以JSON格式输出。适用于获取页面文本信息的场景。
- **[注入控件命令](ndk-ui-command-injection.md)**：说明控件命令从构造、提交到回调与验证的完整流程。命令支持文本的设置、插入、删除、选择与复制，以及[Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md)、[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)切换。适用于通过命令修改组件内容或切换页面的场景。
- **[注入交互命令](ndk-ui-event-injection.md)**：介绍如何模拟点击、滚动、内容切换、返回和按键操作，无需指定节点ID。
- **[监听页面变化事件](ndk-ui-content-change-event.md)**：介绍如何订阅页面切换、滚动和浮层显隐事件，以便在界面变化后决定何时采集或注入命令。
- **[监听全局手势](ndk-sense-gestures-and-events.md)**：介绍如何在指定UI实例中监听点击、长按、拖动等交互事件，获取命中的节点信息。
- **[UI结构化数据映射附录](ndk-ui-appendix.md)**：汇总控件命令参数和控件树字段解析，并说明各类组件的[文本采集范围](ndk-ui-appendix.md#文本采集范围)及页面状态对采集结果的影响。用于提交前核对组件与参数，或解析采集结果。

## 亮点特征

- **统一的采集与注入架构**：面向应用自身UI实例提供标准化的控件树信息采集与控件命令注入能力，实现从节点定位到交互控制的完整闭环。
- **按需可配的控件树采集**：支持全量树与可见树采集，可按需配置采集范围以及交互、无障碍、高级属性等字段，并兼顾同步与异步结果解析。
- **丰富的节点交互控制**：支持按节点标识向目标组件提交文本编辑、文本选择、内容复制以及Swiper、Tabs切换等控件命令，满足多样化的UI交互控制需求。
- **结构化的数据封装与映射**：基于JSONWrapper提供统一的业务JSON创建、读取与销毁机制，并提供标准化的命令参数与控件树字段映射，降低构造与解析复杂度。

## 开发流程

获取目标UI实例的上下文句柄[ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md)后，监听业务关注的事件，收到目标事件后再按需发起采集。例如，要获取列表滚动后可见的节点，可以先[订阅滚动事件](ndk-ui-content-change-event.md#推荐使用方案)，等回调报告[滚动结束事件](ndk-ui-content-change-event.md#事件类型)（`SCROLL_END`）后再[采集可见控件树](ndk-ui-info-collect-tree.md#创建并配置控件树采集请求)。如果只需读取当前界面信息，也可以直接发起采集。采集后，如需操作界面，可以向目标节点[注入控件命令](ndk-ui-command-injection.md)，也可以向目标UI实例[注入交互命令](ndk-ui-event-injection.md)。不再需要接收事件时，应注销相应的监听。

![推荐先监听页面变化或全局手势，收到目标事件后采集UI信息，再按需注入命令](figures/ndk-ui-info-overview-flow.png)

- 获取上下文句柄：Native侧可以调用[OH_ArkUI_GetContextFromNapiValue](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue)转换ArkTS页面传入的UIContext，也可以调用[OH_ArkUI_GetContextByNode](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_getcontextbynode)从已挂载到目标页面的节点获取上下文句柄。
- 监听事件：可根据业务需要选择[监听页面变化事件](ndk-ui-content-change-event.md)或[监听全局手势](ndk-sense-gestures-and-events.md)。事件JSON仅在回调期间有效；如需保留，请在回调内进行拷贝。持续监听时无需重复注册，不再需要接收事件时注销对应的监听。
- 采集节点图片或注入控件命令：需要指定整数节点ID。例如，设置输入框文本时，可以在控件树采集结果中按组件标识`compid`找到输入框，读取其`$ID`字段，再用该ID向输入框注入[setText](ndk-ui-appendix.md#settext)命令，并在完成回调中检查执行结果。如果已持有目标节点句柄，可以调用[OH_ArkUI_NodeUtils_GetNodeUniqueId](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_getnodeuniqueid)直接获取节点ID，跳过控件树采集。

接口和回调类型的详细说明见[ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md)、[ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md)和[ui_event_injection.h](../reference/apis-arkui/capi-ui-event-injection-h.md)。

下表列出了[配置控件树采集请求](ndk-ui-info-collect-tree.md#配置控件树采集请求)和[在回调中读取页面变化事件快照](ndk-ui-content-change-event.md#接口说明)时可按需调用的接口。

| 操作 | 接口 |
| --- | --- |
| 过滤纯布局节点 | [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilterpurelayoutnodes) |
| 过滤被完全遮挡的节点（仅限可见树） | [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes) |
| 设置遮挡方的不透明度阈值（仅在可见树启用遮挡过滤时生效） | [OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold) |
| 采集交互信息 | [OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetinteractioninfo) |
| 采集无障碍信息 | [OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetaccessibilityinfo) |
| 采集高级视觉属性 | [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectvisualproperties) |
| 采集高级功能属性 | [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectfunctionalproperties) |
| 获取页面变化事件类型 | [OH_ArkUI_NativeModule_UIContentChangeEventGetType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgettype) |
| 获取事件时间戳 | [OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgettimestamp) |
| 获取事件所属的UI上下文 | [OH_ArkUI_NativeModule_UIContentChangeEventGetContext](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontext) |
| 获取事件详情JSON | [OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson) |

## 约束与限制

- 上下文必须取自当前应用的目标UI实例，不得手动构造句柄；获取与复用限制见[管理上下文生命周期](ndk-ui-info-collect-tree.md#管理上下文生命周期)。
- 页面或窗口销毁后，原上下文随之失效，不得继续使用其发起请求；需要继续操作时，应在当前有效实例中重新获取。
- 采集控件树和页面文本、注入控件命令、注册和注销页面变化事件监听时，必须在目标实例的UI线程调用相应接口。全局手势观察者的注册和注销须在UI主线程执行。采集节点图片和注入交互命令可在任意线程发起。
- 避免逐帧采集或在UI线程循环重试。异步采集控件树仍会占用UI线程。对于异步控件树采集、节点图片采集和控件命令注入，应等前一次同类请求完成后再提交下一次请求。
- 编译时需使用API版本26.1.0及以上的SDK；运行设备的API版本需不低于26.1.0。
