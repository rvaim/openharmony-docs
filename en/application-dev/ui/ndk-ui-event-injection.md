# Injecting Interaction Commands
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=60eb287555722f8fda052ea8951071f4a64d0766 translatedAt=2026-12-10T02:03:07.827Z pushedAt=2026-12-10T02:44:17.140Z nl=1 -->

## Overview

Starting from API version 26.1.0, you can use [OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectrelaxedinteraction) to inject interaction commands into a specified UI instance, simulating operations such as click, scroll, content switch, return, and key. An interaction command is described by JSON. The system determines how to execute it based on the execution mode, and the execution result is notified through a callback.

## Constraints

| Constraint | Description |
| --- | --- |
| Injection scope | Commands can only be injected into UI instances of the current application. Cross-application injection is not supported. |
| Thread requirements | The API is thread-safe and can be called on any thread without blocking the calling thread. Command execution and callbacks are performed on the UI thread of the target UI instance. |
| Concurrency and cancellation | Multiple commands can be submitted simultaneously, and the execution and callback order is not guaranteed. The API does not support cancellation. |
| Instance invalidation | After a command is accepted, if the target UI instance is no longer available, the callback returns [TARGET_NOT_FOUND](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode). |
| Callback timing | The callback is triggered once when command execution completes, without waiting for the delayed effects or rendering of components. When called on the target UI thread, the callback occurs after the API returns. When called on other threads, the callback may occur before the API returns. |
| Coordinates | All position coordinates are relative to the window, in physical pixels (px). |

## Available APIs

[OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectrelaxedinteraction)([ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md) uiContext, const [OH_ArkUI_NativeModule_UIJsonWrapper](../reference/apis-arkui/capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) \*command, [OH_ArkUI_NativeModule_UIEventInjectionCallback](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback) callback, void \*userData) Injects an interaction command into the specified UI instance.

After the injected interaction command completes execution, a callback is triggered. The callback can be NULL, indicating that the execution result is not of interest.

## Interaction Command Description

A command is described by a JSON string. If the input JSON is invalid, a required field is missing, or a value is out of the valid range, the API synchronously returns [ARKUI_ERROR_CODE_PARAM_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). The command is not executed and no callback is triggered. The top-level structure is as follows.

```json
{
    "schemaVersion": 1,
    "cmd": {
        "type": "<command type>",
        "mode": "<execution mode>",
        "action_info": {}
    }
}
```

Here, schemaVersion indicates the version of the command format, which is currently fixed to 1; type indicates the command type; mode indicates the execution mode, which is used only by click, scroll, and content_switch; action_info indicates the command parameters, whose fields differ for different commands.

The values of type and their descriptions are as follows.

| Command | mode value | action_info key fields | Description |
| --- | --- | --- | --- |
| click | auto (default), simulating, target | coordinates.x1, coordinates.y1 (required) | Clicks the specified coordinates. |
| scroll | auto (default), simulating, target | coordinates.x1, coordinates.y1 (required), coordinates.x2, coordinates.y2 (optional, scroll end point); direction (optional, values forward, backward, left, right, up, down, default forward); distance (optional, non-negative physical pixel value, defaults to 1/3 of the window height) | Scrolls from the start point to the end point. |
| content_switch | target (required) | coordinates.pos.x, coordinates.pos.y (required); direction (optional, forward or backward, default forward); count (optional, positive integer, default 1) | Switches content at the specified position, for example, page turning. |
| backpress | Not applicable | Not applicable | Executes a return operation. |
| key | Not applicable | code (required, virtual key code) | Injects a key event. |

For click and scroll, mode is optional (defaults to auto). For content_switch, mode is required and can only be target. backpress and key do not use mode.

The values of mode and their meanings are as follows.

| Execution mode | Description |
| --- | --- |
| auto (default) | The system determines the execution method: it first locates the component hit at the coordinates and executes directly; if no component is hit, it falls back to simulating a touch event. |
| simulating | Does not locate a component and directly dispatches a complete touch event sequence (down, move, up). |
| target | Directly triggers the gesture of the component hit at the coordinates. If no component is hit, the callback receives [TARGET_NOT_FOUND](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode). |

The JSON examples of the commands are as follows, in order.

- Example of clicking coordinates (100, 200).

  ```json
  { "schemaVersion": 1, "cmd": { "type": "click", "mode": "auto",
      "action_info": { "coordinates": { "x1": 100.0, "y1": 200.0 } } } }
  ```

- Example of scrolling from (100, 200) to (100, 400).

  ```json
  { "schemaVersion": 1, "cmd": { "type": "scroll", "mode": "auto",
      "action_info": { "coordinates": { "x1": 100.0, "y1": 200.0, "x2": 100.0, "y2": 400.0 } } } }
  ```

- Example of switching content forward at (100, 200).

  ```json
  { "schemaVersion": 1, "cmd": { "type": "content_switch", "mode": "target",
    "action_info": { "coordinates": { "pos": { "x": 100.0, "y": 200.0 } }, "direction": "forward" } } }
  ```

- Example of a return operation.

  ```json
  { "schemaVersion": 1, "cmd": { "type": "backpress" } }
  ```

- Example of injecting the Tab key (key code 2049).

  ```json
  { "schemaVersion": 1, "cmd": { "type": "key", "action_info": { "code": 2049 } } }
  ```

## How to Develop

The following uses injecting a single click as an example. First, include the header file.

```C++
#include <hilog/log.h>
#include <sstream>
#include <string>
#include <arkui/ui_event_injection.h>
#include <arkui/ui_json_wrapper.h>

#define LOG_DOMAIN 0x0000
#define LOG_TAG "NdkInject"
```

In the example, uiContext is the ArkUI_ContextHandle of the target UI instance, and x and y are the physical pixel coordinates of the injection point relative to the window. The API returning [ARKUI_ERROR_CODE_NO_ERROR](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) only indicates that the command has been enqueued. After command execution completes, a callback is triggered, and result in the callback indicates the actual execution result.

<!-- @[inject_click](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/InjectGestureCommand/entry/src/main/cpp/NativeEntry.cpp) -->

```C++
// Define the completion callback. It is called once after command execution completes, and result is the execution result.
static void OnInjectionResult(OH_ArkUI_NativeModule_UIEventInjection_ResultCode result, void* userData)
{
    OH_LOG_Print(LOG_APP, LOG_INFO, LOG_DOMAIN, LOG_TAG, "injection result: %{public}d",
        static_cast<int>(result));
}

// Inject a single click gesture command at the specified coordinates (physical pixels relative to the window) via ArkUI_ContextHandle.
void InjectClickCommand(ArkUI_ContextHandle uiContext, double x, double y)
{
    // Construct the command JSON and create the command object.
    std::ostringstream oss;
    oss << R"({"schemaVersion":1,"cmd":{"type":"click","mode":"auto",)"
        << R"("action_info":{"coordinates":{"x1":)" << x << R"(,"y1":)" << y << R"(}}})";
    std::string json = oss.str();
    OH_ArkUI_NativeModule_UIJsonWrapper* command = nullptr;
    ArkUI_ErrorCode ret = OH_ArkUI_NativeModule_UIJsonWrapperCreate(
        json.c_str(), static_cast<uint32_t>(json.length()), &command);
    if (ret != ARKUI_ERROR_CODE_NO_ERROR || command == nullptr) {
        return; // The JSON is invalid or memory allocation fails.
    }

    // Inject the command.
    ret = OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction(uiContext, command, OnInjectionResult, nullptr);

    // The JSON is copied before the API returns, so the command object can be destroyed immediately after returning.
    OH_ArkUI_NativeModule_UIJsonWrapperDestroy(command);
    if (ret != ARKUI_ERROR_CODE_NO_ERROR) {
        return; // The request is rejected and no callback is triggered.
    }
}
```

The synchronous return value indicates whether the command is accepted, while the callback result code indicates the actual execution result of the command. The two have different meanings, and their values are as follows:

- Synchronous return value: [ARKUI_ERROR_CODE_NO_ERROR](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode), [ARKUI_ERROR_CODE_PARAM_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode), [ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)
- Callback result code: [SUCCESS](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode), [TARGET_NOT_FOUND](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode), [COMMAND_NOT_SUPPORTED](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode), [INTERRUPTED_BY_USER](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode)

The JSON is validated and copied before the API returns, so the command object can be destroyed immediately after returning. After the command is accepted, the callback must remain callable. The API does not support cancellation, and an accepted command cannot be revoked. Control the frequency yourself when calling at a high rate.