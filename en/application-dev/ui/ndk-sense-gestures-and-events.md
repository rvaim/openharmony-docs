# Listening to Global Gestures
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=56e9bf91c5581338669389e8cae7ec518fa835cd translatedAt=2026-12-10T01:57:30.912Z pushedAt=2026-12-10T02:04:42.915Z nl=1 -->

## Overview

Starting from API version 26.1.0, you can register an interaction event observer for a specified UI instance through the [OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionregisterinteractionobserver) API to globally sense nine types of interaction events: click, long press, drag, pinch, rotation, fling, unified drag, and raw touch. Events are described in JSON, carry the node information hit when the interaction occurs, and are delivered through callbacks.

The observer is a **read-only global observation**: unlike [bound gesture events](ndk-bind-gesture-events.md) (handling interactions on a specific node yourself), the observer does not require binding callbacks node by node, does not change any gesture recognition, hit testing, or event dispatch behavior, and is suitable for scenarios that require in-process, real-time, full event streams, such as in-application agents, automated testing, and interaction tracking.

## Constraints

| Constraint | Description |
| --- | --- |
| Thread requirement | Registration, unregistration, and event callbacks must all be executed on the UI main thread. Calling the register/unregister APIs from a non-UI thread causes process termination. |
| Borrowed semantics | The json object in the callback is a borrowed object, valid only during the current callback execution. It must not be retained or used after the callback returns, and [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) must not be called to destroy it. When data needs to be retained, you must copy it within the callback. |
| eventMask | Only the flag bits between TAP and TOUCH are valid; bits outside this range are ignored. When no valid flag bit is included, the API synchronously returns [ARKUI_ERROR_CODE_PARAM_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). |
| Multiple observers | Multiple observers can be registered for the same UI instance. Registering repeatedly with the same callback and userData combination creates a new independent observer and assigns a new registration ID. |
| Unregistration discipline | The observer must be unregistered when no longer in use. After unregistration, the callback is no longer triggered. The observer (including itself) can be safely unregistered within the callback, which does not change the batch of callbacks currently being dispatched. |
| Read-only sensing | Sensing does not change any interaction behavior. When no observer is registered, there is almost no overhead. |
| Coordinates | All position coordinates are relative to the screen (display), in physical pixels (px). |

## Available APIs

[OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionregisterinteractionobserver)([ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md) uiContext, uint32_t eventMask, uint32_t \*registerID, [OH_ArkUI_NativeModule_UIInfoCollectionInteractionJsonCallback](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectioninteractionjsoncallback) callback, void \*userData) registers an interaction event observer for the specified UI instance. The observer receives only the event callbacks of the types specified by eventMask.

callback cannot be null. Event data is delivered in the callback through a JSON object wrapped by [OH_ArkUI_NativeModule_UIJsonWrapper](../reference/apis-arkui/capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md). When the observer is no longer in use, [OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionunregisterinteractionobserver)(registerID) must be called to unregister it.

## Interaction Event Description

Events are described by JSON strings. The top-level structure is as follows.

```json
{
    "schemaVersion": 1,
    "type": "<event type>"
}
```

Here, schemaVersion indicates the version number of the event format, currently fixed to 1; type indicates the event type; the remaining fields vary with the event type. Nodes are identified by id (node ID).

At registration, the event scope of interest is specified through eventMask, which is formed by the bitwise OR combination of the enum values defined by [OH_ArkUI_NativeModule_UIInfoCollection_InteractionEventType](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollection_interactioneventtype). Except for NONE, which indicates no event, all other enum values in this enumeration are bit flags, and the events they identify correspond one-to-one with the values of type.

The values of type and their corresponding descriptions are as follows.

| Event | Enumeration Value | Trigger Timing | Event data fields |
| --- | --- | --- | --- |
| Click gesture (Tap) | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TAP | The TapGesture bound to the node is recognized successfully | id, point, count, fingers |
| Click event (**Click**) | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_CLICK | The built-in click event such as onClick set on the node is recognized successfully | id, point, count, fingers |
| Long press (LongPress) | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_LONG_PRESS | Reported once when the long press completes (lift) | id, point, actualDuration, action |
| Drag gesture (Pan) | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PAN | Drag start, end, or cancel | id, point, direction, action |
| Pinch | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PINCH | Pinch start, end, or cancel; scale is carried only at end | id, point, fingers, action, scale |
| Rotation | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_ROTATION | Rotation start, end, or cancel; angle is carried only at end | id, point, fingers, action, angle |
| Fling (Swipe) | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_SWIPE | Reported once when the swipe completes (lift and the speed meets the threshold) | id, downPoint, upPoint, direction, speed, actualSpeed |
| Unified drag (Drag) | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_DRAG | Unified drag start, end | See the description below |
| Raw touch (Touch) | OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TOUCH | Any finger press or lift | action, fingerId, point; id is also carried on press |

The difference between Tap and Click: Tap corresponds to the TapGesture explicitly bound by the developer, while Click corresponds to the built-in click event such as onClick of the component. The two have the same data structure, and a single "click on a component" usually triggers only one of them. Tap, Click, Swipe, and LongPress are completion-type events, each reported once when the interaction completes. For LongPress, action is fixed to end, and actualDuration carries the actual press duration (in milliseconds). Pan, Pinch, and Rotation are continuous-type events, carrying the action field (start, end, cancel) to distinguish the interaction phase. The scale of Pinch and the angle of Rotation are carried only at end.

Unified drag (Drag) carries id (the drag source node), point, hostName (the package name of the owning application), and actualDuration (the duration from press to drag start) at start (action is start). At end (action is end), it carries point, dropResult (success or fail), and hostName, and carries id (this time the drop target node ID) only when the drag succeeds.

Raw touch (Touch) is sensed at the event dispatch layer, earlier than gesture recognition, and does not require hitting any interactive component. On press (action is down), it carries the id of the hit node; on lift (action is up), it does not carry the node ID. Touch cancellation is not reported to the observer.

The JSON examples of each event are as follows in order (coordinates are in screen physical pixels).

- Example of the click gesture.

  ```json
  { "schemaVersion": 1, "type": "Tap", "id": 12, "point": [540, 1210], "count": 1, "fingers": 1 }
  ```

- Example of the click event.

  ```json
  { "schemaVersion": 1, "type": "Click", "id": 12, "point": [540, 1210], "count": 1, "fingers": 1 }
  ```

- Example of long press complete.

  ```json
  { "schemaVersion": 1, "type": "LongPress", "id": 12, "point": [540, 1210], "actualDuration": 1520, "action": "end" }
  ```

- Example of drag start.

  ```json
  { "schemaVersion": 1, "type": "Pan", "id": 8, "point": [542, 1230], "direction": 3, "action": "start" }
  ```

- Example of pinch end.

  ```json
  { "schemaVersion": 1, "type": "Pinch", "id": 8, "point": [[512, 1100], [570, 1310]], "fingers": 2, "action": "end", "scale": 1.5 }
  ```

- Example of rotation end.

  ```json
  { "schemaVersion": 1, "type": "Rotation", "id": 8, "point": [[512, 1100], [570, 1310]], "fingers": 2, "action": "end", "angle": 45.0 }
  ```

- Example of fling.

  ```json
  { "schemaVersion": 1, "type": "Swipe", "id": 5, "downPoint": [[540, 1500]], "upPoint": [[540, 900]], "direction": 4, "speed": 800.0, "actualSpeed": 842.5 }
  ```

- Examples of unified drag start and end.

  ```json
  { "schemaVersion": 1, "type": "Drag", "action": "start", "id": 5, "point": [540, 1500], "hostName": "com.example.demo", "actualDuration": 320 }
  ```

  ```json
  { "schemaVersion": 1, "type": "Drag", "action": "end", "point": [540, 800], "dropResult": "success", "id": 9, "hostName": "com.example.demo" }
  ```

- Examples of raw touch press and lift.

  ```json
  { "schemaVersion": 1, "type": "Touch", "action": "down", "fingerId": 0, "point": [540, 1210], "id": 12 }
  ```

  ```json
  { "schemaVersion": 1, "type": "Touch", "action": "up", "fingerId": 0, "point": [541, 1212] }
  ```

## How to Develop

Taking registering an observer and sensing interaction events as an example, first include the header file.

```C++
#include <hilog/log.h>
#include <arkui/native_node_napi.h>
#include <arkui/ui_info_collection.h>
#include <arkui/ui_json_wrapper.h>

#define LOG_DOMAIN 0x0000
#define LOG_TAG "GestureEventObserver"
```

In the example, uiContext is the [ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md) of the target UI instance. On the ArkTS side, obtain the UIContext through getUIContext() and pass it to the Native module. On the Native side, map it to ArkUI_ContextHandle through [OH_ArkUI_GetContextFromNapiValue()](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue) before registration.

<!-- @[interaction_observer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/GestureEventObserver/entry/src/main/cpp/NativeEntry.cpp) -->

```C++
// Event callback: json is a borrowed object, valid only during the execution of this function.
static void OnInteractionEvent(const OH_ArkUI_NativeModule_UIJsonWrapper* json, void* userData)
{
    const char* data = OH_ArkUI_NativeModule_UIJsonWrapperGetData(json);
    if (data == nullptr || OH_ArkUI_NativeModule_UIJsonWrapperGetSize(json) == 0) {
        return;
    }
    // When data needs to be retained, copy it within this callback, for example: std::string payload(data, size);
    OH_LOG_Print(LOG_APP, LOG_INFO, LOG_DOMAIN, LOG_TAG, "interaction event: %{public}s", data);
}

// Register an interaction event observer through ArkUI_ContextHandle (must be called on the UI thread) to sense all nine types of interaction events.
void RegisterObserverCommand(ArkUI_ContextHandle uiContext)
{
    // Combine the event types of interest as needed. Here, all events are used as an example.
    uint32_t eventMask =
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TAP |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_CLICK |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_LONG_PRESS |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PAN |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_PINCH |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_ROTATION |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_SWIPE |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_DRAG |
        OH_ARKUI_NATIVEMODULE_UIINFOCOLLECTION_INTERACTION_EVENT_TOUCH;

    ArkUI_ErrorCode ret = OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver(
        uiContext, eventMask, &g_observerId, OnInteractionEvent, nullptr);
    if (ret != ARKUI_ERROR_CODE_NO_ERROR) {
        OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_DOMAIN, LOG_TAG,
            "register observer failed, error code: %{public}d", static_cast<int>(ret));
    }
}

// Unregister the interaction event observer (must be called on the UI thread).
void UnregisterObserverCommand()
{
    OH_ArkUI_NativeModule_UIInfoCollectionUnregisterInteractionObserver(g_observerId);
    g_observerId = 0;
}
```

Both the register and unregister APIs report the result through the synchronous return value. The values are as follows:

- Register return values: [ARKUI_ERROR_CODE_NO_ERROR](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode), [ARKUI_ERROR_CODE_PARAM_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) (a required pointer is null or eventMask does not include any supported flag bit), [ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) (the UI context is null or invalid), [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) (the Native implementation is unavailable)
- Unregister return values: [ARKUI_ERROR_CODE_NO_ERROR](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode), [ARKUI_ERROR_CODE_PARAM_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) (the registration ID is invalid), [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)

When registration fails, registerID is set to 0. CAPI_INIT_ERROR usually means that the current system does not include this capability. You can confirm that the API version of the runtime environment is 26.1.0 or later.
