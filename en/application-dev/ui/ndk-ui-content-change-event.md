# Listening to Page Change Events

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=8f78680a6d7c5af12626547264d2ed61e0c17589 translatedAt=2026-12-10T03:33:11.929Z pushedAt=2026-12-10T06:22:26.678Z nl=1 -->

## Description

Starting from API version 26.1.0, an application can register, through ArkUI NDK APIs, to listen for significant page change events of its own UI instance, and obtain the page change events and their timestamps in the callback. Significant page content change events are reported to the developer when the related animation effect of the event completes. They are an important source of UI awareness information. In intelligent scenarios or automated O&M test scenarios, the application can determine that the UI has changed and entered a stable state based on these events, and then decide on subsequent control tree collection or command injection operations.

Page change event listening has the following characteristics.

- Only key events such as the start, end, and cancel of stable state changes of the three categories (page, scroll, and overlay) are reported. Animation process frames, frame-by-frame scroll offsets, and minor content updates on the page are not reported.
- Events are delivered in the callback as read-only snapshots. The application can read the event type, timestamp, owning UI context, and event details JSON in the callback.
- The register and unregister APIs can be called only on the UI thread of the target UI instance. Calling them from a non-UI thread causes process termination. The callback is also triggered synchronously on the UI thread of that UI instance.

For the supported event categories, see [Event Category and Ignore Type](#event-category-and-ignore-type).

## Constraints

Before using the page change event listening capability, confirm the calling thread, bound context, event data validity period, and the reporting differences among different components.

### Calling Thread and Context

Registration, unregistration, and callback execution are all bound to the UI thread and UI context of the target UI instance.

- The register and unregister APIs must be called on the UI thread of the target UI instance. Calling them from a non-UI thread causes process termination.
- The callback is executed synchronously on the UI thread associated with the UI context specified at registration. Do not perform time-consuming operations in the callback to avoid blocking the UI thread.
- A subscription receives only events from the UI context passed in at registration. In a multi-window scenario, register separately for each UI instance, and distinguish event ownership in the callback by the context read.
- The subscription ID returned by registration is unique within its owning UI context. When unregistering, pass in the same context and the corresponding subscription ID as those at registration.
- After a page or window is destroyed, all subscriptions of that UI context stop callbacks. Do not use an invalid UI context to register a new subscription.

### Callback Parameter Lifecycle

The type of the event callback is [OH_ArkUI_NativeModule_UIContentChangeEventCallback](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventcallback). The parameter object received by the callback is destroyed after the callback function exits, so it should be processed in the callback. Saving the parameter object received by the callback and continuing to use it after the callback returns may cause a program crash.

- The lifecycle of the JSON object in the callback parameter is managed by the framework. The framework destroys the object after the callback returns. The reference to the JSON is obtained through [OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson). Do not call [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) on it, otherwise duplicate destruction occurs and causes a crash. When the content needs to be retained, copy the string data in the callback.
- The lifecycle of `userData` is managed by the application. The framework only passes it back as is, without accessing or releasing it. The application must ensure that `userData` remains valid during the lifetime of the subscription. It can be released only after the subscription is unregistered successfully and no active callback is in use.

### Reporting Specifications for Significant UI Change Events

In general, stable state changes such as page switch, scrolling, and overlay display/hide are reported in pairs of start and end events. To balance performance and information validity, ArkUI applies special handling to some reporting scenarios, as described below.

1. When `autoPlay` is enabled for Swiper, events are not reported. During the period when [Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md) has [autoPlay](../reference/apis-arkui/arkui-ts/ts-container-swiper.md#autoplay) enabled, all switch events of that Swiper (SWIPER_START, SWIPER_END, SWIPER_CANCEL) are not reported, to avoid high-frequency callbacks caused by automatic page turning. Automatic page turning, gesture swiping, and attribute- or controller-based switching are also not reported during this period. To receive events, disable `autoPlay`, after which new switch events resume normal reporting.

2. Automated scrolling such as `scrollTo` and `scrollBy` is reported by default and can be filtered by configuring parameters. When the developer implements automated scrolling through APIs such as [scrollTo](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scrollto), [scrollBy](../reference/apis-arkui/arkui-ts/ts-container-scroll.md#scrollby9), `scrollToIndex`, and `scrollToItemInGroup`, these scrolls are reported as scroll events by default, following the same determination rules as gesture scrolling. To avoid high-frequency callbacks triggered by automated scrolling, set the corresponding ignore bits in `ignoreMask` at registration. `IGNORE_SCROLLTO` filters complete scroll events triggered by commands that scroll to a specified position (positioning sources such as `scrollTo`, `scrollToIndex`, and `scrollToItemInGroup`), and `IGNORE_SCROLLBY` filters complete scroll events triggered by `scrollBy` displacement commands. The ignore bits take effect per command source, filtering only the entire event of the corresponding source (including animation and inertial scrolling) without affecting scroll events from other sources. A command without actual displacement does not generate an event.

3. Toast events are reported by default and can be filtered specifically. The Toast of [PromptAction](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md) is a transient message. By default, it reports display complete (OVERLAY_SHOW) and disappearance complete (OVERLAY_HIDE) events under the OVERLAY category. Each Toast instance reports once at its own completion point. When `closeToast` is called or a new Toast replaces an old Toast, the old instance reports a disappearance complete event once. When Toast events are not needed, set `IGNORE_TOAST` in `ignoreMask` to filter them. This affects only Toast and does not affect other overlays.

4. Overlay events report only overlay instances within the application's own process. An overlay is an interface layer that floats above the page content and is presented independently of the page routing structure. Typical components include [Dialog](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md), [CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md), [ActionSheet](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md), [half-modal transition](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md) (`bindSheet`), [full-screen modal transition](../reference/apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md) (`bindContentCover`), [menu control](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md) (`bindMenu`), [Popup](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md) bubbles, and the Toast prompt of [PromptAction](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md). They usually have independent show and hide animations and do not transition with page switches. Cross-process system popups of UIExtension, internal popups of the [Web](../reference/apis-arkweb/arkts-basic-components-web.md) component, and self-drawn popups of [XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md) are not reported. For the reportable overlays and their `overlayType` values, see the `overlayType` description in [Event Details JSON Format](#event-details-json-format).

5. End events are based on the actual completion of the animation effect and are not reported during the animation process. Scroll end (SCROLL_END) is reported after both the scroll interaction and its subsequent inertial scrolling are complete. Dragging and inertial scrolling belong to the same continuous event and are not reported repeatedly. Swiper switch end (SWIPER_END) is reported after the switch animation completes, and page switch end (PAGE_CHANGE_END) is reported after the transition completes. Overlays are reported only at display complete (OVERLAY_SHOW) and disappearance complete (OVERLAY_HIDE). Display/hide without animation is still reported at actual completion. The events of each component are triggered independently and do not wait for each other. For example, when two scroll nodes start scrolling one after another, each reports its own end event when its own animation stops, without waiting for the animations of all nodes to stop.

6. There may be scenarios with a start event but no end event. In a scenario where the switch is released halfway and bounces back, and the page ultimately does not change, a normally completed end event is not reported. When Swiper or Tabs is released halfway through switching to another tab and bounces back to the starting index, SWIPER_CANCEL and TABS_CANCEL are reported. CANCEL is reported only in subscriptions with `withStart=true`, and the subscription must have already received the corresponding start event. When an interactive Navigation transition (for example, drag-to-return) is released without meeting the commit condition and rolls back, only the start event (PAGE_CHANGE_START) is reported, with no end event and no cancel event. When the context becomes invalid, all subscriptions of that context stop calling callbacks. If a component is in an animation state and the target node or its ancestor is removed from the tree or destroyed, a corresponding end event is reported once as a wrap-up.

## Available APIs

The key APIs involved in this development guide are listed in the following table. For complete parameters, enumerations, and error codes, see [ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md) and [ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md).

| API | Description |
|---|---|
| [OH_ArkUI_NativeModule_RegisterUIContentChangeEvent](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_registeruicontentchangeevent) | Registers an event subscription for the selected categories and outputs the subscription ID. |
| [OH_ArkUI_NativeModule_UnRegisterUIContentChangeEvent](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_unregisteruicontentchangeevent) | Unregisters a subscription that is still valid. |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgettype) | Reads the event type in the callback. |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetTimestamp](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgettimestamp) | Reads the monotonic timestamp of the event in the callback, in nanoseconds. |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetContext](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontext) | Reads the UI context to which the event belongs in the callback. |
| [OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson) | Reads the event details JSON in the callback. |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | Reads the read-only JSON string. |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) | Reads the number of UTF-8 bytes of the JSON text. |

### Event Category and Ignore Type

[OH_ArkUI_NativeModule_UIContentChangeEventCategory](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventcategory) defines the event categories, which are used to construct `eventMask`.

| Enumeration Value | Description |
|---|---|
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_PAGE | Page switch events, including the switch events of Navigation, Router, Swiper, and Tabs. |
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL | Scroll events, without distinguishing scroll subtypes. |
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_OVERLAY | Overlay events, such as modal, menu, or popup events. |
| OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_ALL | All supported event categories. |

[OH_ArkUI_NativeModule_UIContentChangeIgnoreType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeignoretype) defines the ignorable event types, which are used to construct `ignoreMask`.

| Enumeration Value | Description |
|---|---|
| OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY | Events of scrolling by a specified offset (`scrollBy`). |
| OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO | Events of scrolling to a specified position (`scrollTo`). |
| OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_TOAST | Toast prompt events. |

For a code example of the bitwise OR combination of categories and ignore bits, see [Registering Subscription](#registering-subscription).

### Recommended Usage

Select the registration parameters based on the service objective to control the callback frequency and listening scope.

| Service Objective | Recommended Configuration | Description |
|---|---|---|
| Wait for the UI to enter a stable state before performing operations | `eventMask` set to the required categories, `withStart=false`, `ignoreMask=0` | Receives only end events, with the fewest callbacks. |
| Calculate the duration of switch or scroll events | `withStart=true` | Calculates the duration using the timestamp difference between the end event and the start event. |
| Automated scrolling or batch positioning scenarios | On the basis of the above, set `IGNORE_SCROLLTO` and `IGNORE_SCROLLBY` by source | Filters high-frequency callbacks of programmatic scrolling while retaining gesture scroll events. |
| Focus only on overlays and not on Toast | `eventMask` set to OVERLAY, `ignoreMask` containing `IGNORE_TOAST` | Toast is filtered as needed, and other overlays are reported normally. |
| Distinguish multi-window events | Register separately for each UI context | Distinguishes ownership using the `GetContext` result in the callback. |

### Event Type

[OH_ArkUI_NativeModule_UIContentChangeEventType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventtype) defines the event types, which are read through `GetType`. Start and cancel events are reported only when `withStart=true`.

The enum values of page, scroll, and overlay events are as follows.

| Enumeration Value | Number | Description |
|---|---|---|
| OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_START | 0 | Page switch starts. |
| OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END | 1 | Page switch ends. |
| OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_START | 2 | Scrolling starts. |
| OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END | 3 | Both the scroll interaction and its subsequent inertial scrolling have ended. |
| OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_SHOW | 4 | Overlay display completes. |
| OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE | 5 | Overlay disappearance completes. |

The enum values of Swiper and Tabs events are as follows.

| Enumeration Value | Number | Description |
|---|---|---|
| OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_START | 6 | Swiper switch starts. |
| OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_END | 7 | Swiper switch completes; if a transition animation exists, the animation also completes. |
| OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_CANCEL | 8 | Swiper switch is interrupted and bounces back to the starting index. |
| OH_ARKUI_NATIVEMODULE_EVENT_TABS_START | 9 | Tabs switch starts. |
| OH_ARKUI_NATIVEMODULE_EVENT_TABS_END | 10 | Tabs switch ends; if a transition animation exists, the animation also completes. |
| OH_ARKUI_NATIVEMODULE_EVENT_TABS_CANCEL | 11 | Tabs switch is canceled after it starts and bounces back to the index at the start of the switch. |

Page switch events (PAGE_CHANGE_START, PAGE_CHANGE_END) correspond to the page changes of Navigation and Router. The switches of Swiper and Tabs use events with the SWIPER and TABS prefixes respectively, and both belong to the PAGE category. Navigation and Router page switches have no cancel event type. For an example of reading the event type, see [Defining the Listening State and Callback Function](#defining-the-listening-state-and-callback-function).

### Event Details JSON Format

In the callback, call [OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uicontentchangeeventgetcontentchangeeventjson) to obtain the event details. The top level of the JSON output contains the `schemaVersion` field, and includes the event type, event category, trigger node, target node, overlay type, and the subtree information, which is included or not depending on the event category.

| Field | Type | Description |
|---|---|---|
| schemaVersion | number | Protocol version, currently 1. |
| eventType | number | Event type, with a value from 0 to 11, consistent with the GetType result. |
| category | string | Event category, which is page, scroll, or overlay. Swiper and Tabs events belong to page. |
| targetNode | object | Target node reference, which contains the node ID and component name. For the specific structure, see the JSON example below. A page event identifies the target page, a scroll event identifies the node where scrolling occurs, and an overlay event identifies the overlay node. |
| triggerNode | object or null | Trigger node, that is, the node that causes the page change, with the same structure as targetNode. Returned when an overlay event has a trigger node that can be disclosed; otherwise null. Page events and scroll events cannot provide a trigger node, so it is null. |
| overlayType | string or null | Overlay type, returned only for overlay events; null for non-overlay events. For the corresponding values of each overlay, see the value table below. |
| subtree | object or null | Target node snapshot. PAGE_CHANGE_END and OVERLAY_SHOW events that complete normally (not the final report when a node is removed from the tree or destroyed) include the target node snapshot; other events are null. |

In a node reference, `id` is the decimal string of the node ID. It is data rather than a callable handle and cannot be passed to node operation APIs. `type` is the ArkUI component name. A node snapshot contains only the three fields `id`, `type`, and `children`. `children` is an array of snapshots with the same structure arranged in child node order. The `children` of a leaf node is an empty array and does not include text or attribute data. After a node is destroyed, its node ID may be reused. A service should not treat the node ID as a long-term unique identifier.

The values of `overlayType` for overlay events are as follows.

| overlayType | Corresponding Overlay |
|---|---|
| dialog | [Dialog](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md), [half-modal transition](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md) (bindSheet), [full-screen modal transition](../reference/apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md) (bindContentCover). |
| customDialog | [CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md). |
| actionSheet | [ActionSheet](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md). |
| popup | [Popup](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md), [AlphabetIndexer](../reference/apis-arkui/arkui-ts/ts-container-alphabet-indexer.md) bubble. |
| menu | [Menu control](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md) (bindMenu). |
| toast | Toast of [PromptAction](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md). |
| overlay | Normal content and ordered content of [OverlayManager](../reference/apis-arkui/arkts-apis-uicontext-overlaymanager.md). |

The following is a JSON example of a page switch end event (the values are for illustration of the format only and are not fixed collection results).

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

The following is a JSON example of an overlay display complete event.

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

When parsing, check the types against the field table. The member order and whitespace in the JSON text are not specified. For an example of reading the event details JSON, see [Defining the Listening State and Callback Function](#defining-the-listening-state-and-callback-function).

### Return Value

The registration API returns the following error codes.

| Return Value | Scenario | Handling Method |
|---|---|---|
| ARKUI_ERROR_CODE_NO_ERROR | Registration successful, and a non-zero ID is written to subscriptionId. | Save the subscription ID for unregistration. |
| ARKUI_ERROR_CODE_UI_CONTEXT_INVALID | uiContext is null or no longer active. | Obtain the context again on a valid UI instance and then register. |
| ARKUI_ERROR_CODE_CALLBACK_INVALID | callback is null. | Provide a valid callback and register again. |
| ARKUI_ERROR_CODE_PARAM_INVALID | eventMask is 0 or contains unknown bits, ignoreMask contains unknown bits, or the subscriptionId output pointer is null. | Correct the parameters and register again. On failure, no subscription is created and subscriptionId is not modified. |
| ARKUI_ERROR_CODE_CAPI_INIT_ERROR | The Native module has not been initialized. | Check the runtime environment and then register. |

The unregister API returns the following error codes.

| Return Value | Scenario | Handling Method |
|---|---|---|
| ARKUI_ERROR_CODE_NO_ERROR | Unregistered successfully, and subsequent events no longer trigger the callback of this subscription. | After unregistration, release userData when no active callback is in use. |
| ARKUI_ERROR_CODE_UI_CONTEXT_INVALID | uiContext is null or no longer active. | The subscription has stopped callbacks due to context invalidation; do not retry. |
| ARKUI_ERROR_CODE_PARAM_INVALID | subscriptionId is 0, cannot be recognized, or the corresponding subscription has been removed. | Check the subscription ID and its owning context. Other active subscriptions are not affected. |
| ARKUI_ERROR_CODE_CAPI_INIT_ERROR | The Native module has not been initialized. | Check the runtime environment. |

The four read APIs above return `ARKUI_ERROR_CODE_PARAM_INVALID` when the `event` pointer or the corresponding output pointer is null, and return `ARKUI_ERROR_CODE_NO_ERROR` on success. For the error code values, see [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). Calling registration or unregistration on a non-UI thread causes process termination, which is not a failure that can be handled by an error code.

## How to Develop

The following steps describe how to implement complete event listening based on the example project. After registering the subscription, the application receives callbacks for page switch, scroll, and overlay events, reads the event data in the callback, calculates the event duration, forwards it to the ArkTS page for display, and finally unregisters the subscription.

The overall development process is as follows.

- Step 1: Prepare the project.
- Step 2: Define the listening state and callback function, and read and forward the event data in the callback.
- Step 3: Register the subscription to start listening and receive event callbacks.
- Step 4: Unregister the subscription and release the service data.

### Preparing the Project

Refer to [Building a UI Based on NDK](ndk-build-ui-overview.md) and [Accessing the ArkTS Page](ndk-access-the-arkts-page.md) to prepare a DevEco Studio project that includes an ArkTS page and a Native C++ module. The ArkTS page is used to configure subscription options, trigger various events, and display callback results. The Native module implements the event listening logic. The two are bridged through N-API.

The example uses [OH_LOG_Print](../reference/apis-performance-analysis-kit/capi-log-h.md#oh_log_print) to output logs. The example project includes ArkTS bridging, and `libace_ndk.z.so`, `libace_napi.z.so`, and `libhilog_ndk.z.so` must be linked in `CMakeLists.txt`. In the sample code, `SAMPLE_LOG_DOMAIN` (0xF811) and `SAMPLE_LOG_TAG` (UiInfoCollection) are the log domain and tag constants defined by the example. You can filter example logs with `hilog -T UiInfoCollection`.

<!-- @[ui_change_event_include](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// Header files required for the page change event feature in this example.
#include "arkui/ui_info_collection.h"
#include "arkui/ui_json_wrapper.h"
#include "hilog/log.h"
#include <cinttypes>
```

The `CMakeLists.txt` configuration of the Native module in this example is as follows.

<!-- @[ui_change_event_cmake](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/CMakeLists.txt) -->

```cmake
# Minimum CMake version required.
cmake_minimum_required(VERSION 3.5.0)
project(UiInfoCollectionAndInjection)

set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

if(DEFINED PACKAGE_FIND_FILE)
    include(${PACKAGE_FIND_FILE})
endif()

include_directories(${NATIVERENDER_ROOT_PATH}
                    ${NATIVERENDER_ROOT_PATH}/include)

file(GLOB_RECURSE ENTRY_SOURCES CONFIGURE_DEPENDS
      "${NATIVERENDER_ROOT_PATH}/*.cpp"
  )

add_library(entry SHARED ${ENTRY_SOURCES})

find_library(libace-lib ace_ndk.z)

find_library(libnapi-lib ace_napi.z)

find_library(libhilog-lib hilog_ndk.z)

target_link_libraries(entry PUBLIC ${libace-lib} ${libnapi-lib} ${libhilog-lib})
```

Native-side calls must be executed on the UI thread of the target UI instance. The [ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md) required for the calls is obtained by converting the [UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md) passed from the ArkTS page in the N-API bridge. The example page obtains the `UIContext` through `getUIContext()` and passes it as the first parameter with the bridge call. The bridge function uses [OH_ArkUI_GetContextFromNapiValue](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue) to complete the conversion. This example caches the handle of a single UI instance to avoid obtaining it repeatedly on each call. For notes on multi-instance scenarios, see the comments.

<!-- @[ui_change_event_context](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// This example reuses the context handle of its single UI instance instead of obtaining it again on each call;
// before reusing this approach in a multi-instance scenario, read the constraints and limitations first.
std::mutex g_contextMutex;
ArkUI_ContextHandle g_cachedContext = nullptr;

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

### Defining the Listening State and Callback Function

First define the application's own listening state and implement the callback. `userData` points to this state object. The framework only passes back the pointer, and the application must ensure its validity. The listening state in this example saves the subscription ID, the number of events received, and the start timestamps recorded by event family (page, scroll, overlay, Swiper, Tabs), which are used to calculate the event duration.

<!-- @[ui_change_event_listener](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// Number of event families involved in event duration statistics: page, scroll, overlay, Swiper, Tabs.
constexpr int32_t CONTENT_CHANGE_FAMILY_COUNT = 5;

// Listening state of this example: subscriptionId is non-zero while the subscription is active, the event count is updated on each callback,
// and the start timestamp of each event family records the start event to be paired, used to calculate the event duration.
struct ContentChangeListener {
    uint64_t subscriptionId = 0;
    uint32_t eventCount = 0;
    // Start timestamp of each event family; 0 when the family has no start event to be paired.
    uint64_t startTimestamps[CONTENT_CHANGE_FAMILY_COUNT] = {0};
};
```

The following function is used in the callback log to convert the event type enumeration into readable text.

<!-- @[ui_change_event_name](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// Format the event type enumeration into readable text for the log.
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

The callback calculates the event duration by combining the timestamps of the start event and the end event. The following function records the start timestamp separately by event family (page, scroll, overlay, Swiper, Tabs). A start event opens a timing window (for overlay, `OVERLAY_SHOW` and `OVERLAY_HIDE` serve as the display duration window), an end event closes the window and returns the timestamp difference, and a cancel event only closes the window without timing.

<!-- @[ui_change_event_duration](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// Map the event type to its statistics family: 0=page, 1=scroll, 2=overlay, 3=Swiper, 4=Tabs.
// A start event and an end event form an event duration statistics window.
int32_t ContentChangeEventFamily(int32_t type)
{
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_PAGE_CHANGE_END) {
        return 0;
    }
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_SCROLL_END) {
        return 1;
    }
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_OVERLAY_HIDE) {
        return 2;
    }
    if (type <= OH_ARKUI_NATIVEMODULE_EVENT_SWIPER_CANCEL) {
        return 3;
    }
    return 4;
}

// Call this for each reported event in the registered event callback: a start event opens a statistics window, and an end event of the same family closes the window.
// When an end event closes an opened window, return the duration of that window (in nanoseconds); a cancel event only closes the window to be paired,
// and does not return a duration.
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

The following callback reads the event type, timestamp, owning context, and details JSON, updates the event count, calculates the event duration, and outputs logs.

<!-- @[ui_change_event_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// Read the event snapshot, write it to hilog, and forward the copied record to the application layer. The event snapshot, the borrowed context handle, and
// the JSON wrapper are valid only within this callback: do not destroy the wrapper, and do not cache the pointer for use after the callback returns.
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
        OH_ArkUI_NativeModule_UIContentChangeEventGetContext(event, &context) != ARKUI_ERROR_CODE_NO_ERROR ||
        OH_ArkUI_NativeModule_UIContentChangeEventGetContentChangeEventJson(event, &json) !=
            ARKUI_ERROR_CODE_NO_ERROR) {
        return;
    }
    ++listener->eventCount;
    const uint64_t duration = MeasureContentChangeDuration(listener, type, timestamp);
    // If the JSON text needs to be used after this callback, copy it here.
    const char* data = json == nullptr ? nullptr : OH_ArkUI_NativeModule_UIJsonWrapperGetData(json);
    const uint32_t size = json == nullptr ? 0 : OH_ArkUI_NativeModule_UIJsonWrapperGetSize(json);
    OH_LOG_Print(LOG_APP, LOG_INFO, SAMPLE_LOG_DOMAIN, SAMPLE_LOG_TAG,
        "event=%{public}s timestampNs=%{public}" PRIu64 " context=%{public}p jsonBytes=%{public}u "
        "json=%{public}s", ContentChangeEventName(type), timestamp, context, size,
        data == nullptr ? "" : data);
    // Forward the copied record to the application layer; this example forwards it to the ArkTS callback of the example page.
    ForwardContentChangeEvent(listener, type, timestamp, duration, data, size);
}
```

The event data becomes invalid after the callback returns. Therefore, the example copies the event data into a record object in the callback, forwards it to the ArkTS callback of the example page, and displays it in the event list. In a service implementation, you can deliver the copied data to your own worker thread or task queue to avoid time-consuming waits in the callback.

No duration is generated when no start event can be paired. A subscription with `withStart=false` cannot receive start events, so the event duration is 0. A subscription registered after the activity starts also cannot receive the start event callback of that event.

The four read APIs above fail only when a parameter is null. Read them in the callback as needed. Reading the same event data repeatedly within the same callback returns the same result.

### Registering Subscription

After calling the registration API, the application starts receiving event callbacks for the selected categories. On successful registration, a non-zero subscription ID is output for later unregistration. The following example defines the registration options of the example page as a Boolean structure. The registration function combines the options into `eventMask` and `ignoreMask` by bitwise OR. For the enumeration values, see [Event Category and Ignore Type](#event-category-and-ignore-type).

<!-- @[ui_change_event_register](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// Registration options of the example page: each Boolean value selects a supported event category or ignore source,
// and the mask is formed by bitwise OR of the public enumerations below.
struct ContentChangeRegistration {
    bool withStart = false;
    bool watchPage = false;
    bool watchScroll = false;
    bool watchOverlay = false;
    bool ignoreScrollBy = false;
    bool ignoreScrollTo = false;
    bool ignoreToast = false;
};

// Combine the selected event categories into the eventMask parameter.
uint32_t CombineEventMask(const ContentChangeRegistration& options)
{
    return (options.watchPage ? OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_PAGE : 0U) |
        (options.watchScroll ? OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_SCROLL : 0U) |
        (options.watchOverlay ? OH_ARKUI_NATIVEMODULE_EVENT_CATEGORY_OVERLAY : 0U);
}

// Combine the selected ignore sources into the ignoreMask parameter.
uint32_t CombineIgnoreMask(const ContentChangeRegistration& options)
{
    return (options.ignoreScrollBy ? OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLBY : 0U) |
        (options.ignoreScrollTo ? OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_SCROLLTO : 0U) |
        (options.ignoreToast ? OH_ARKUI_NATIVEMODULE_CONTENTCHANGE_IGNORE_TOAST : 0U);
}

// Register listening on the UI thread of the target UI context. eventMask must contain at least one category bit,
// otherwise registration fails and returns ARKUI_ERROR_CODE_PARAM_INVALID.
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

After successful registration, `subscriptionId` is a non-zero value and is unique within the passed-in UI context. In a multi-window scenario, register separately for each UI context and save the subscription ID for each.

### Unregistering the Subscription

When listening is no longer needed, call the unregister API on the UI thread of the target UI instance. The following example resets the subscription ID after unregistering successfully to avoid unregistering the same subscription repeatedly. Unregistering the current subscription in the callback is supported; after the current callback ends normally, this subscription is no longer called.

<!-- @[ui_change_event_unregister](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```cpp
// Unregister the subscription on the UI thread of the target UI context. After the call succeeds, subsequent events no longer trigger the removed subscription;
// Reset the subscription ID before releasing the listening state.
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

When unregistration is successful and no active callback is in use, you can release the service data pointed to by `userData`. Complete unregistration before the process exits to avoid relying on implicit cleanup upon context invalidation.

## FAQs

The following describes common issues during development, categorized by symptom.

### Why Cannot I Receive the Start Event

If you cannot receive the start event, check the following cases in sequence.

- When `withStart` is `false`, the start event and cancel event are not reported, which is expected behavior.
- Subscriptions registered after the activity starts do not receive historical start events; the subsequent end event can still be received.
- While `autoPlay` is enabled for `Swiper`, the start event of the `Swiper` is also not reported. See [Constraints](#constraints).

### Why Is There No End Event After the Start Event

In the following scenarios, you may receive only the start event without the corresponding end event.

- When `Swiper` or `Tabs` is released halfway through a switch and bounces back, the cancel event is reported instead of the end event. The cancel event callback is received only when `withStart` is `true` and the start event callback of this event has already been received.
- When a `Navigation` interactive transition is not committed and rolls back upon release, only the start event is reported, with no end event or cancel event.
- When the target node has been removed from the tree or destroyed, the end event has already been reported once at the time of removal or destruction; a late completion signal is not reported again.

The service side should not assume that the start event and end event always appear in pairs. The state machine should advance based on the received event type.

### Why Is There No Scroll Callback

If you cannot receive the scroll event callback, check the following cases in sequence.

- When `scrollTo` or `scrollBy` is filtered by the corresponding bit of `ignoreMask`, the entire scroll cycle from the corresponding source is not reported.
- A command without actual displacement (for example, scrolling to the current offset, or an offset equal to the current offset after out-of-bounds clamping) does not generate an event.
- The scroll end event is reported after inertial scrolling ends. Rapid consecutive scrolling belongs to the same continuous event, and no duplicate report occurs in between.

### Why Is There No Overlay Callback

If you cannot receive the overlay event callback, check the following cases in sequence.

- The overlay type is not within the reporting scope. For example, `UIExtension` cross-process system popups, `Web` internal popups, and `XComponent` self-drawn popups are not reported.
- `Toast` is filtered by `IGNORE_TOAST`.
- The display or close animation effect has not completed, or the close intent is intercepted by the service callback and the overlay is still visible.
- Subscriptions registered after the overlay is already displayed do not receive historical display events. When the overlay is actually closed, the disappearance complete event (`OVERLAY_HIDE`) can still be received.

### Why Can't the Timestamp Be Converted to a Date

The timestamp uses a monotonic clock to record the start, end, or cancel moment represented by the event, in nanoseconds, and does not represent calendar time. Different devices have different clock bases, so the values cannot be compared across devices. On the same device, they can be used to calculate the order and time difference between two events.

### Callback Data Invalidation Issues

When callback data is used improperly, common errors fall into the following categories.

- Using `event`, the context handle, the JSON object, or its string pointer after the callback returns is a dangling access after the reference becomes invalid. If you need to retain the data, copy it in the callback.
- Calling the destroy API on the event details JSON is incorrect usage; the object is owned by the framework.
- `userData` should be released only after unregistering successfully and no active callback is in use. When unregistering the current subscription in the callback, release it only after the current callback returns.
