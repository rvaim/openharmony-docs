# 监听页面变化事件

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 简介

从API版本26.1.0开始，应用可以通过ArkUI NDK接口监听指定目标UI实例的显著变化。在智能化或自动化运维测试场景中，应用可根据相关事件判断页面变化的进度，在变化完成后执行控件树采集或命令注入等操作。

UI显著变化事件的上报范围、数据获取方式及线程要求如下。

- UI实例的显著变化事件包括：页面路由、Swiper与Tabs切换、Scroll等组件的滚动、弹窗菜单类控件的显隐。如果有动效，UI变化结束事件在动效结束后上报。弹窗菜单类控件分别在显示完成和消失完成时上报。
- 事件以JSON对象形式提供给开发者。开发者可在回调内通过[OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson)接口获取JSON封装对象，再通过[OH_ArkUI_NativeModule_UIJsonWrapperGetData()](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata)接口获取完整JSON字符串并解析事件详细内容。
- 注册订阅和注销订阅接口仅限在目标UI实例的UI线程调用，从非UI线程调用会导致进程终止。事件发生时，回调在UI线程触发。

## 事件监听注册流程

监听指定UI实例的变化时，先确认订阅所需的[调用线程与上下文](#调用线程与上下文)，并了解[回调参数生命周期](#回调参数生命周期)，以便在回调中安全地读取和保存事件数据。注册需要监听的事件时，可根据[UI显著变化事件的上报规格](#ui显著变化事件的上报规格)判断何时会收到回调，再按业务需要[配置ignoreType过滤上报事件](#配置ignoretype过滤上报事件)。

### 调用线程与上下文

UI上下文决定应用监听哪个UI实例。注册订阅、执行回调和注销订阅都在该实例的UI线程上进行。

- 注册订阅和注销订阅接口必须在目标UI实例的UI线程调用；从非UI线程调用会导致进程终止。
- 回调在注册订阅时指定UI上下文关联的UI线程上同步执行。回调内不要执行耗时操作，避免阻塞UI线程。
- 每个订阅只接收对应UI上下文中的事件。多窗口场景需为每个UI实例分别注册订阅，并在回调中通过读取的上下文区分事件归属。
- 注册订阅后返回的订阅ID在其所属UI上下文内唯一，注销订阅时须传入注册订阅时使用的同一上下文和对应订阅ID。
- 页面或窗口销毁后，该UI上下文的全部订阅停止回调，请勿使用失效的UI上下文注册新订阅。

### 回调参数生命周期

开发者通过设置回调函数响应UI显著变化事件，在注册订阅时将该函数传给ArkUI框架。每当匹配订阅参数的事件发生时，框架就会调用该函数。该回调函数接收指向只读事件对象的指针event和应用在注册订阅时提供的userData。在回调函数中处理事件时，需注意事件对象、事件详情JSON对象和userData各自的有效生命周期。

- event指向的事件对象仅在回调执行期间有效。回调返回后，框架会销毁该对象，继续访问该对象可能导致程序崩溃。
- 事件对象中的JSON对象生命周期由框架管理，框架会在回调返回后销毁该对象，通过[OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson)取得该JSON的引用，请勿对其调用[OH_ArkUI_NativeModule_UIJsonWrapperDestroy()](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy)，否则会造成重复销毁，导致崩溃。需要保留内容时，在回调内复制字符串数据。
- userData的生命周期由应用管理，框架仅原样回传，不访问也不释放。开发者须保证userData在订阅存续期间有效；注销订阅成功且无活跃回调使用后，才可释放。

### UI显著变化事件的上报规格

正式开始注册监听前，需要配置允许上报和主动过滤的事件类型。

支持监听的事件类别与可忽略的事件类型，请参见[OH_ArkUI_NativeModule_UIContentChangeEventCategory](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventcategory)和[OH_ArkUI_NativeModule_UIContentChangeIgnoreType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeignoretype)。

为兼顾性能与信息有效性，ArkUI对以下上报场景做了特殊处理。

- Swiper开启autoPlay时不上报事件。[Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md)开启[autoPlay](../reference/apis-arkui/arkui-ts/ts-container-swiper.md#autoplay)期间，该Swiper的全部切换事件（SWIPER_START、SWIPER_END、SWIPER_CANCEL）不上报，以避免自动翻页造成高频回调。该Swiper的自动翻页、手势滑动、属性或控制器切换在此期间同样不上报。需要接收事件时，应关闭autoPlay，之后新的切换事件恢复正常上报。

- 自动化滚动是指应用通过代码调用滚动接口，使组件滚动到指定位置或按指定偏移量滚动。例如，用户点击“回到顶部”按钮后，应用调用[scrollTo()](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scrollto)将列表滚动到顶部。用户直接拖动列表则属于手势滚动。两种滚动默认都会上报滚动事件，未发生真实位移时均不上报滚动事件。如需过滤自动化滚动事件，请参见[配置ignoreType过滤上报事件](#配置ignoretype过滤上报事件)。

- 浮层事件仅上报本应用进程内的浮层实例。浮层是悬浮于页面内容之上、独立于页面路由结构呈现的界面层，典型组件包括[Dialog](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md)、[CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md)、[ActionSheet](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md)、[半模态转场](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md)（bindSheet）、[全屏模态转场](../reference/apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md)（bindContentCover）、[菜单控制](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md)（bindMenu）、[Popup](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md)气泡和[PromptAction](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md)的Toast提示等，通常具有独立的显示与关闭动效，不随页面切换流转。UIExtension的跨进程系统弹窗、[Web](../reference/apis-arkweb/arkts-basic-components-web.md)组件的内部弹窗和[XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md)的自绘制弹窗不上报。各类浮层对应的overlayType取值见[JSON对象说明](#json对象说明)。

- 结束事件以动效实际结束为准，不会在动效过程中上报。滚动结束（SCROLL_END）在滚动交互及其后续的惯性滚动均结束后上报，拖动和惯性滚动属于同一连续事件，不重复上报。Swiper切换结束（SWIPER_END）在切换动画完成后上报，页面切换结束（PAGE_CHANGE_END）在转场完成后上报。浮层仅在显示完成（OVERLAY_SHOW）和消失完成（OVERLAY_HIDE）时上报。每个组件的事件独立触发，互不等待，例如两个滚动节点先后开始滚动时，各自在自身动画停止时上报各自的结束事件，不会等待所有节点动画停止。

- 某些场景可能上报开始事件，但没有结束事件。例如切换进行到一半松手回弹、页面最终无变化的场景，不会上报正常完成的结束事件。Swiper、Tabs切换到其他页签的中途，松手回弹、回到起始索引时，上报SWIPER_CANCEL、TABS_CANCEL。CANCEL事件仅在设置withStart=true时上报。Navigation交互式转场（例如拖动返回）未达到提交条件松手回退时，只上报开始事件（PAGE_CHANGE_START），没有结束事件，也没有取消事件。如果某一组件正处于动效状态，在目标节点或其祖先下树、销毁时，会上报一次对应的结束事件作为收尾。

### 配置ignoreType过滤上报事件

同一类别的事件可能来自不同操作，例如滚动事件可以同时通过系统接口和用户真实手势上报。此外，界面变化可能不含有效信息，例如Toast提示这类短时显隐事件。注册订阅时，可以从[OH_ArkUI_NativeModule_UIContentChangeIgnoreType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeignoretype)中选择要忽略的事件类型（ignoreType），将对应的枚举值传给注册接口的ignoreMask参数，过滤不希望上报的界面变化场景。

| 应用场景 | 忽略类型（ignoreType） | 过滤效果 |
|---|---|---|
| 过滤非手势滑动引起的滚动 | OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO | 过滤[scrollTo()](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scrollto)、[scrollToIndex()](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scrolltoindex)和[scrollToItemInGroup()](../reference/apis-arkui/arkui-ts/ts-container-list.md#scrolltoitemingroup11)等定位到滚动列表指定位置、索引或分组内列表项触发的滚动事件。 |
| 过滤非手势滑动引起的滚动 | OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY | 过滤[scrollBy()](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scrollby9)从当前位置按指定偏移量滚动时触发的事件。 |
| 过滤短暂的消息提示 | OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_TOAST | 过滤Toast的显示和消失事件，其他浮层事件仍按订阅选项上报。 |

多个忽略类型的组合方式见[注册订阅](#注册订阅)中的CombineIgnoreMask()示例。

## 接口说明

监听页面UI变化涉及的关键接口如下表所示，完整参数、枚举和错误码说明见[ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md)和[ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md)。

| 接口 | 功能描述 |
|---|---|
| [OH_ArkUI_NativeModule_RegisterUIContentChangeEvent()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_registeruicontentchangeevent) | 注册所选类别的事件订阅，输出订阅ID。 |
| [OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_unregisteruicontentchangeevent) | 注销仍然有效的订阅。 |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetType()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgettype) | 在回调内读取事件类型。 |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgettimestamp) | 在回调内读取事件的单调时间戳，单位为纳秒。 |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetContext()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontext) | 在回调内读取事件所属的UI上下文。 |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson) | 在回调内读取事件详情JSON。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData()](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | 读取只读JSON字符串。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetSize()](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) | 读取JSON文本的UTF-8字节数。 |

## JSON对象说明

在回调内调用[OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson)可获取事件详情。JSON包含以下字段，可能的事件类型见[OH_ArkUI_NativeModule_UIContentChangeEventType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventtype)。

| 字段 | 类型 | 说明 |
|---|---|---|
| schemaVersion | number | 协议版本，当前为1。 |
| eventType | number | 事件类型，详情参考[OH_ArkUI_NativeModule_UIContentChangeEventType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventtype)。 |
| category | string | 事件类别为page、scroll或overlay。Swiper和Tabs事件属于page。 |
| targetNode | object | 目标节点引用，包含节点ID和组件名，具体结构见下方JSON示例。页面事件标识目标页面，滚动事件标识发生滚动的节点，浮层事件标识浮层节点。 |
| triggerNode | object或null | 触发节点，即引起页面变化的节点，与targetNode结构相同。浮层事件存在可公开的触发节点时返回，否则为null；页面事件和滚动事件无法提供触发节点，为null。 |
| overlayType | string或null | 浮层类型，仅浮层事件返回，非浮层事件为null。各浮层的对应取值见下方取值表。 |
| subtree | object或null | 目标节点子树快照。正常完成（非节点下树或销毁时上报）的PAGE_CHANGE_END和OVERLAY_SHOW事件包含目标节点子树快照，其余事件为null。 |

节点引用中的id为节点ID的十进制字符串，是数据而非可调用句柄，不能传给节点操作接口；type为ArkUI组件名。节点快照仅包含id、type和children三个字段，children为按子节点顺序排列、结构相同的快照数组，叶子节点的children为空数组，不包含文本和属性数据。节点销毁后节点ID可能被复用，业务不应把节点ID当作长期唯一标识。

浮层事件overlayType的取值如下。

| overlayType | 对应浮层 |
|---|---|
| dialog | [Dialog](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md)、[半模态转场](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md)（bindSheet）、[全屏模态转场](../reference/apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md)（bindContentCover）。 |
| customDialog | [CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md)。 |
| actionSheet | [ActionSheet](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md)。 |
| popup | [Popup](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md)、[AlphabetIndexer](../reference/apis-arkui/arkui-ts/ts-container-alphabet-indexer.md)气泡。 |
| menu | [菜单控制](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md)（bindMenu）。 |
| toast | [PromptAction](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md)的Toast。 |
| overlay | [OverlayManager](../reference/apis-arkui/arkts-apis-uicontext-overlaymanager.md)普通内容和有序内容。 |

页面切换结束事件的JSON示例（数值仅用于格式说明）。

```json
{
  "schemaVersion": 1,
  "eventType": 1,
  "category": "page",
  "targetNode": { "id": "66", "type": "NavDestination" },
  "triggerNode": null,
  "overlayType": null,
  "subtree": {
    "id": "66",
    "type": "NavDestination",
    "children": []
  }
}
```

浮层显示完成事件的JSON示例。

```json
{
  "schemaVersion": 1,
  "eventType": 4,
  "category": "overlay",
  "targetNode": { "id": "128", "type": "SheetPage" },
  "triggerNode": { "id": "42", "type": "Button" },
  "overlayType": "dialog",
  "subtree": {
    "id": "128",
    "type": "SheetPage",
    "children": [
      { "id": "129", "type": "Column", "children": [] }
    ]
  }
}
```

事件详情JSON的读取示例见[定义UI显著变化事件回调函数](#定义ui显著变化事件回调函数)。

## 开发步骤

本示例由ArkTS页面发起事件监听，Native侧负责注册订阅、处理回调和注销订阅。下图展示了一次订阅从注册到注销的过程。

![ArkTS页面、Native侧与ArkUI框架监听页面变化事件的交互流程](figures/ndk-ui-content-change-event-flow.png)

下面以在ArkTS页面展示UI显著变化事件为例，介绍如何[准备工程](#准备工程)、[定义UI显著变化事件回调函数](#定义ui显著变化事件回调函数)、[注册订阅](#注册订阅)和[注销订阅](#注销订阅)。

### 准备工程

参考[基于NDK构建UI概述](ndk-build-ui-overview.md)和[接入ArkTS页面](ndk-access-the-arkts-page.md)，在DevEco Studio中创建包含ArkTS页面和Native C++模块的工程。通过N-API连接两端，使ArkTS页面能够将目标页面的UI上下文和订阅选项传给Native模块，并接收Native模块转发的事件记录。

在ArkTS页面中，提供选择事件类别、启动监听和停止监听的操作，并用列表展示收到的事件。用户在页面上滚动列表或切换页签时，可以在事件列表中查看对应的事件类型和时间戳。

在Native模块的napi_init.cpp中引入以下头文件，用于监听页面变化事件、读取事件详情JSON和输出日志。

<!-- @[ui_change_event_include](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// 本示例页面变化事件特性所需的头文件。
#include "arkui/ui_info_collection.h"
#include "arkui/ui_json_wrapper.h"
#include "hilog/log.h"
#include <cinttypes>
```

在CMakeLists.txt中为entry模块链接libace_ndk.z.so、libace_napi.z.so和libhilog_ndk.z.so，分别用于调用ArkUI NDK接口、实现N-API桥接和输出日志。

<!-- @[ui_change_event_link](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/CMakeLists.txt) -->

```cmake
find_library(libace-lib ace_ndk.z)

find_library(libnapi-lib ace_napi.z)

find_library(libhilog-lib hilog_ndk.z)

target_link_libraries(entry PUBLIC ${libace-lib} ${libnapi-lib} ${libhilog-lib})
```

示例使用[OH_LOG_Print()](../reference/apis-performance-analysis-kit/capi-log-h.md#oh_log_print)输出日志。SAMPLE_LOG_DOMAIN（0xF811）和SAMPLE_LOG_TAG（UiInfoCollection）分别为示例定义的日志域和标签，可通过hilog -T UiInfoCollection过滤示例日志。

ArkTS页面通过[getUIContext()](../reference/apis-arkui/arkui-ts/ts-custom-component-api.md#getuicontext)获取目标页面的[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)，将其作为第一个参数，连同订阅选项一起传给Native侧。Native侧在目标UI实例的UI线程上调用[OH_ArkUI_GetContextFromNapiValue()](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue)，将UIContext转换为注册订阅和注销订阅所需的[ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md)。

本示例只监听一个UI实例。GetContext()首次获取上下文句柄后将其缓存，后续调用直接返回该句柄。UI实例销毁时，应清除缓存。实例重建后，需通过新的UIContext重新获取句柄并注册订阅。

<!-- @[ui_change_event_context_cache](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// 本示例仅缓存一个UI实例的上下文句柄。
// 监听多个UI实例时，应为每个UI实例分别缓存上下文句柄，并在页面退出时清理。
std::mutex g_contextMutex;
ArkUI_ContextHandle g_cachedContext = nullptr;
```

<!-- @[ui_change_event_context](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
ArkUI_ContextHandle GetContext(napi_env env, napi_value value)
{
    std::lock_guard<std::mutex> lock(g_contextMutex);
    if (g_cachedContext != nullptr) {
        return g_cachedContext;
    }
    ArkUI_ContextHandle context = nullptr;
    if (OH_ArkUI_GetContextFromNapiValue(env, value, &context) != ARKUI_ERROR_CODE_NO_ERROR ||
        context == nullptr) {
        napi_throw_type_error(env, nullptr, "Cannot obtain the ArkUI context of this UI instance");
        return nullptr;
    }
    g_cachedContext = context;
    return context;
}
```

### 定义UI显著变化事件回调函数

为将目标UI实例的变化通知ArkTS页面，在Native侧定义符合[OH_ArkUI_NativeModule_UIContentChangeEventCallback](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventcallback)类型的回调函数OnContentChangeEvent()。每当匹配订阅参数的事件发生时，ArkUI框架都会在目标UI实例的UI线程上同步调用该函数，传入只读事件快照和应用提供的userData。

为每个订阅准备一个ContentChangeListener对象，用于保存订阅ID、已收到的事件数和各类事件的起始时间戳。注册订阅时，将该对象的地址作为userData传入。应用需保证回调执行期间该对象始终有效。

<!-- @[ui_change_event_listener](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// 参与事件时长统计的事件类型：页面、滚动、浮层、Swiper、Tabs；末尾枚举值表示类型数量。
enum ContentChangeEventFamilyIndex : int32_t {
    CONTENT_CHANGE_FAMILY_PAGE,
    CONTENT_CHANGE_FAMILY_SCROLL,
    CONTENT_CHANGE_FAMILY_OVERLAY,
    CONTENT_CHANGE_FAMILY_SWIPER,
    CONTENT_CHANGE_FAMILY_TABS,
    CONTENT_CHANGE_FAMILY_COUNT
};

// 本示例的用户数据：订阅生效期间subscriptionId非零，事件计数在每次回调时更新，
// 各事件类型的起始时间戳记录待配对的开始事件，用于计算事件时长。
struct ContentChangeListener {
    uint64_t subscriptionId = 0;
    uint32_t eventCount = 0;
    // 各事件类型的起始时间戳；对应类型没有待配对的开始事件时为0。
    uint64_t startTimestamps[CONTENT_CHANGE_FAMILY_COUNT] = {0};
};
```

回调日志中使用以下函数将事件类型枚举转为可读文本。

<!-- @[ui_change_event_name](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// 把事件类型枚举格式化为日志可读文本。
const char* ContentChangeEventName(int32_t type)
{
    switch (type) {
        case OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_START:
            return "PAGE_CHANGE_START";
        case OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END:
            return "PAGE_CHANGE_END";
        case OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_START:
            return "SCROLL_START";
        case OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END:
            return "SCROLL_END";
        case OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_SHOW:
            return "OVERLAY_SHOW";
        case OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE:
            return "OVERLAY_HIDE";
        case OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_START:
            return "SWIPER_START";
        case OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_END:
            return "SWIPER_END";
        case OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_CANCEL:
            return "SWIPER_CANCEL";
        case OH_ARKUI_NATIVEMODULE_EVENT_TABS_START:
            return "TABS_START";
        case OH_ARKUI_NATIVEMODULE_EVENT_TABS_END:
            return "TABS_END";
        case OH_ARKUI_NATIVEMODULE_EVENT_TABS_CANCEL:
            return "TABS_CANCEL";
        default:
            return "UNKNOWN";
    }
}
```

计算一次页面切换或滚动的时长时，用结束事件的时间戳减去对应开始事件的时间戳。收到取消事件时，示例清除对应的起始时间戳，不计算时长。浮层显示时长统计从显示完成（OVERLAY_SHOW）到消失完成（OVERLAY_HIDE）的时间间隔。

以下示例将事件分为页面、滚动、浮层、Swiper和Tabs五组，每组只保存一个起始时间戳，用于计算五种事件的上报起止时间。

<!-- @[ui_change_event_duration](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// 把事件类型映射到其统计类型：0=页面，1=滚动，2=浮层，3=Swiper，4=Tabs。
// 开始与结束事件构成一个事件时长统计窗口。
int32_t ContentChangeEventFamily(int32_t type)
{
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END) {
        return CONTENT_CHANGE_FAMILY_PAGE;
    }
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END) {
        return CONTENT_CHANGE_FAMILY_SCROLL;
    }
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE) {
        return CONTENT_CHANGE_FAMILY_OVERLAY;
    }
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_CANCEL) {
        return CONTENT_CHANGE_FAMILY_SWIPER;
    }
    return CONTENT_CHANGE_FAMILY_TABS;
}

// 在注册的事件回调中对每个上报事件调用：开始事件开启统计窗口，同类型结束事件关闭窗口。
// 结束事件关闭已开启的窗口时返回该窗口的时长（纳秒）；取消事件只关闭待配对窗口，
// 不返回时长。
uint64_t MeasureContentChangeDuration(ContentChangeListener* listener, int32_t type, uint64_t timestamp)
{
    uint64_t& startedAt = listener->startTimestamps[ContentChangeEventFamily(type)];
    switch (type) {
        case OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_START:
        case OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_START:
        case OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_SHOW:
        case OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_START:
        case OH_ARKUI_NATIVEMODULE_EVENT_TABS_START:
            startedAt = timestamp;
            return 0;
        case OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END:
        case OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END:
        case OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE:
        case OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_END:
        case OH_ARKUI_NATIVEMODULE_EVENT_TABS_END:
            if (startedAt != 0 && timestamp >= startedAt) {
                const uint64_t duration = timestamp - startedAt;
                startedAt = 0;
                return duration;
            }
            return 0;
        default:
            startedAt = 0;
            return 0;
    }
}
```

OnContentChangeEvent()从事件快照中读取事件类型、时间戳、所属UI上下文和详情JSON，更新事件计数，计算配对事件的时长并输出日志。

<!-- @[ui_change_event_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// 读取事件快照，写入hilog并把复制后的记录转交应用层。事件快照、借用的上下文句柄与
// JSON封装只在本次回调内有效：不得销毁该封装，也不得缓存指针供回调返回后使用。
void OnContentChangeEvent(const OH_ArkUI_NativeModule_UIContentChangeEvent* event, void* userData)
{
    auto* listener = static_cast<ContentChangeListener*>(userData);
    if (listener == nullptr) {
        return;
    }
    OH_ArkUI_NativeModule_UIContentChangeEventType type = OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_START;
    uint64_t timestamp = 0;
    ArkUI_ContextHandle context = nullptr;
    const OH_ArkUI_NativeModule_UIJsonWrapper* json = nullptr;
    if (OH_ArkUI_NativeModule_UIContentChangeEventGetType(event, &type) != ARKUI_ERROR_CODE_NO_ERROR ||
        OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp(event, &timestamp) != ARKUI_ERROR_CODE_NO_ERROR ||
        OH_ArkUI_NativeModule_UIContentChangeEventGetContext(event, &context) != ARKUI_ERROR_CODE_NO_ERROR) {
        return;
    }
    const auto jsonCode = OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson(event, &json);
    if (jsonCode != ARKUI_ERROR_CODE_NO_ERROR) {
        return;
    }
    ++listener->eventCount;
    const uint64_t duration = MeasureContentChangeDuration(listener, type, timestamp);
    // JSON文本需要在本次回调之后继续使用时，请在此处复制。
    const char* data = json == nullptr ? nullptr : OH_ArkUI_NativeModule_UIJsonWrapperGetData(json);
    const uint32_t size = json == nullptr ? 0 : OH_ArkUI_NativeModule_UIJsonWrapperGetSize(json);
    OH_LOG_Print(LOG_APP, LOG_INFO, SAMPLE_LOG_DOMAIN, SAMPLE_LOG_TAG,
        "event=%{public}s timestampNs=%{public}" PRIu64 " context=%{public}p jsonBytes=%{public}u "
        "json=%{public}s", ContentChangeEventName(type), timestamp, context, size,
        data == nullptr ? "" : data);
    // 把复制后的记录转交应用层；本示例转发给示例页面的ArkTS回调。
    ForwardContentChangeEvent(listener, type, timestamp, duration, data, size);
}
```

事件快照只在当前回调中有效。示例在回调返回前通过ForwardContentChangeEvent()复制需要保留的数据，并将事件记录转发给ArkTS页面。页面解析事件记录后，更新事件列表。需要耗时处理时，可将复制后的数据交给工作线程或任务队列。

如果未收到对应的起始事件，示例函数MeasureContentChangeDuration()返回0，表示无法确定实际时长。此时不能据此判断事件耗时为0。

设置withStart=false时，订阅不会收到页面切换、滚动、Swiper切换和Tabs切换的开始事件。即使设置了withStart=true，在切换或滚动开始后才注册订阅，也不会补发开始事件。浮层的OVERLAY_SHOW和OVERLAY_HIDE均为完成事件，不受withStart影响。收到同一浮层配对的显示和消失事件后，仍可计算其显示时长。

上述四个读取接口只会在参数为空时失败；回调内按需读取即可，同一回调内重复读取同一事件数据，结果不变。

### 注册订阅

准备好UI上下文和回调函数后，在目标UI实例的UI线程上调用[OH_ArkUI_NativeModule_RegisterUIContentChangeEvent()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_registeruicontentchangeevent)，传入UI上下文句柄、订阅选项、监听状态对象的地址和回调函数OnContentChangeEvent()。

以监听滚动为例，若只需在滚动停止后[采集控件树](ndk-ui-info-collect-tree.md)，可将eventMask设为OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL，withStart设为false，ignoreMask设为0。此时应用可以在收到SCROLL_END后发起采集。如果还需要记录滚动开始的时间，将withStart设为true即可接收SCROLL_START。

以下示例用ContentChangeRegistration保存ArkTS页面传入的订阅选项。StartContentChangeListening()将选中的事件类别和忽略类型分别按位或组合为eventMask和ignoreMask，再发起订阅。

<!-- @[ui_change_event_register](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
struct ContentChangeRegistration {
    // 是否接收开始事件和取消事件，单独传给withStart参数。
    bool withStart = false;
    // 选择要监听的事件类别，组合为eventMask。
    bool watchPage = false;
    bool watchScroll = false;
    bool watchOverlay = false;
    // 选择要忽略的事件来源，组合为ignoreMask。
    bool ignoreScrollBy = false;
    bool ignoreScrollTo = false;
    bool ignoreToast = false;
};

// 把选中的事件类别组合为eventMask参数。
uint32_t CombineEventMask(const ContentChangeRegistration& options)
{
    return (options.watchPage ? OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_PAGE : 0U) |
        (options.watchScroll ? OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL : 0U) |
        (options.watchOverlay ? OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_OVERLAY : 0U);
}

// 把选中的忽略来源组合为ignoreMask参数。
uint32_t CombineIgnoreMask(const ContentChangeRegistration& options)
{
    return (options.ignoreScrollBy ? OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY : 0U) |
        (options.ignoreScrollTo ? OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO : 0U) |
        (options.ignoreToast ? OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_TOAST : 0U);
}

// 在目标UI上下文的UI线程上注册监听。eventMask必须至少包含一个类别位，
// 否则注册失败并返回ARKUI_ERROR_CODE_PARAM_INVALID。
ArkUI_ErrorCode StartContentChangeListening(ArkUI_ContextHandle context,
    ContentChangeListener* listener, const ContentChangeRegistration& options)
{
    if (context == nullptr || listener == nullptr) {
        return ARKUI_ERROR_CODE_PARAM_INVALID;
    }
    const uint32_t eventMask = CombineEventMask(options);
    const uint32_t ignoreMask = CombineIgnoreMask(options);
    if (eventMask == 0) {
        return ARKUI_ERROR_CODE_PARAM_INVALID;
    }
    return OH_ArkUI_NativeModule_RegisterUIContentChangeEvent(context, options.withStart, eventMask,
        ignoreMask, listener, OnContentChangeEvent, &listener->subscriptionId);
}
```

每次注册成功后，框架都会创建独立的订阅，并通过subscriptionId输出在当前UI上下文内唯一的非零订阅ID。应用需保存该UI上下文和订阅ID，以便注销订阅。订阅生效期间，应用可以持续接收匹配的事件，无需重复注册。

### 注销订阅

ArkTS页面请求停止监听时，Native侧在原UI实例的UI线程上调用[OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_unregisteruicontentchangeevent)，传入注册时使用的UI上下文和订阅ID。注销成功后，示例将订阅ID复位，后续事件不再触发该订阅的回调。

如果在回调内注销当前订阅，当前回调仍会执行完毕。注销成功且没有回调再使用userData后，应用才可释放其指向的监听状态对象。

<!-- @[ui_change_event_unregister](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// 在目标UI上下文的UI线程上注销订阅。调用成功后，后续事件不再触发已移除的订阅；
// 释放用户数据前请先将订阅ID复位。
ArkUI_ErrorCode StopContentChangeListening(ArkUI_ContextHandle context, ContentChangeListener* listener)
{
    if (context == nullptr || listener == nullptr || listener->subscriptionId == 0) {
        return ARKUI_ERROR_CODE_PARAM_INVALID;
    }
    ArkUI_ErrorCode result = OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent(context,
        listener->subscriptionId);
    if (result == ARKUI_ERROR_CODE_NO_ERROR) {
        listener->subscriptionId = 0;
    }
    return result;
}
```
