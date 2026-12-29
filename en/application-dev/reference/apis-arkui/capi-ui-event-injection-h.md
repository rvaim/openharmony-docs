# ui_event_injection.h
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202 -->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=01107e8157c5159c89ee889aa692d6492cc91dc7 translatedAt=2026-12-18T11:33:34.324Z pushedAt=2026-12-21T03:15:52.521Z nl=1 -->

## Overview

Declares the APIs for injecting control commands into specified UI nodes, for use by in-application agents and UI automation.

**File to include**: \<arkui/ui_event_injection.h\>

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

## Summary

### Enums

| Name | typedef Keyword | Description |
| -- | -- | -- |
| [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](#oh_arkui_nativemodule_uieventinjection_resultcode) | OH_ArkUI_NativeModule_UIEventInjection_ResultCode | Enumerates the result codes of UI event injection.<br>All injection APIs share this enumeration, including loose interaction injection (non-precise) and precise injection for specified components. A non-zero result code indicates execution failure, and its specific value indicates the cause of the failure. |

### Functions

| Name | typedef Keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_ArkUI_NativeModule_UIEventInjectionCallback)(OH_ArkUI_NativeModule_UIEventInjection_ResultCode result, void *userData)](#oh_arkui_nativemodule_uieventinjectioncallback) | OH_ArkUI_NativeModule_UIEventInjectionCallback | Defines the callback for injection completion.<br>It is used to notify the dispatch result of the command and the immediate processing result of the component for the command, and does not wait for the component's delayed effect or rendering to complete. Each accepted request is called back exactly once on the original UI thread after the injection API returns. Callbacks on different UI threads are not guaranteed to be executed serially globally. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction(ArkUI_ContextHandle uiContext, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)](#oh_arkui_nativemodule_uieventinjectrelaxedinteraction) | - | Asynchronously injects an interaction command with a non-precise target into the UI.<br>This command expresses a high-level interaction intent (such as a click, content switch, scroll, back key, or key event) but does not target a specific component. The system determines how to execute the command based on the current mode. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(ArkUI_ContextHandle uiContext, uint32_t uniqueId, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)](#oh_arkui_nativemodule_uieventinjectcompositecommand) | - | Asynchronously injects a control command into the target UI node.<br>This API does not provide cancellation or a fixed completion timeout; completion depends on the task processing of the UI thread. A timeout on the caller side does not cancel an accepted request. Instance destruction does not cancel the completion callback of an accepted request. |

## Enum Description

### OH_ArkUI_NativeModule_UIEventInjection_ResultCode

```c
enum OH_ArkUI_NativeModule_UIEventInjection_ResultCode
```

**Description**

Enumerates the result codes of UI event injection.<br>All injection APIs share this enumeration, including loose interaction injection (non-precise) and precise injection for a specified component. A non-zero result code indicates execution failure, and its specific value indicates the cause of the failure.

**Since**: 26.1.0

| Value | Description |
| -- | -- |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_SUCCESS = 0 | The injected command is executed successfully. |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_TARGET_NOT_FOUND = 1 | No component or target that can respond to the injected command is found.<br>For example, the tap coordinates do not hit any component, or the target required by the execution mode cannot be located. |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_COMMAND_NOT_SUPPORTED = 2 | The current UI context cannot execute the command.<br>The command structure is valid, but the current UI state does not support the command type or execution mode. |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_INTERRUPTED_BY_USER = 3 | The injected command is interrupted by a user operation. |

## Function Description

### OH_ArkUI_NativeModule_UIEventInjectionCallback()

```c
typedef void (*OH_ArkUI_NativeModule_UIEventInjectionCallback)(OH_ArkUI_NativeModule_UIEventInjection_ResultCode result, void *userData)
```

**Description**

Defines the callback for injection completion.<br>It is used to notify the dispatch result of the command and the immediate processing result of the component for the command, and does not wait for the component's delayed effect or rendering to complete. Each accepted request is called back exactly once on the original UI thread after the injection API returns. Callbacks on different UI threads are not guaranteed to be executed serially globally.

**Since**: 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode) result | [Input parameter] Result code of the injection execution. For details, see [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode). |
| void *userData | [Input parameter] Pointer to the custom user data passed in during injection. If **NULL** is passed in during injection, this parameter is **NULL**. The framework only saves the pointer value for use by this callback, and does not access the data pointed to by the pointer, nor copy, release, or take ownership of the data. After the request is accepted, the caller must keep the non-**NULL** data valid until the callback returns. |

### OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction(ArkUI_ContextHandle uiContext, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)
```

**Description**

Asynchronously injects an interaction command with a non-precise target into the UI.

This command expresses a high-level interaction intent (such as a click, content switch, scroll, back key, or key event) but does not target a specific component. The system determines how to execute the command based on the current mode.

This command is carried by an [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) object created by [OH_ArkUI_NativeModule_UIJsonWrapperCreate](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate). The top-level structure of the command parameters is as follows:

```text
{
  "schemaVersion": 1,
  "cmd": {
    "type": "<Command type>",
    "mode": "<Execution mode>",
    "action_info": { ... }
  }
}
```

When **type** takes the following values, the corresponding parameters are described as follows. Unless explicitly marked as required, all fields in **action_info** are optional.

- **click**: **mode** is an optional parameter, and its default value is **"auto"**. **action_info.coordinates** contains **x1** and **y1** (both mandatory).
- **content_switch**: **mode** must be set to **"target"**. **action_info.count** must be set to a positive integer (optional, default value is **1**). **action_info.direction** takes the value **"forward"** or **"backward"** (optional, default value is **"forward"**). **action_info.coordinates.pos** contains **x** and **y** (mandatory).
- **scroll**: **mode** is an optional parameter, and its default value is **"auto"**. **action_info.direction** takes the value **"forward"**, **"backward"**, **"left"**, **"right"**, **"up"**, or **"down"** (optional, default value is **"forward"**). The value of **action_info.distance** is a non-negative physical pixel value (optional, default value is one third of the window height). **action_info.coordinates** contains **x1** and **y1** (mandatory), and **x2** and **y2** (optional).
- **backpress**: no parameters.
- **key**: **mode** is not used, and passing it does not affect execution. **action_info.code** indicates the virtual key code and must be a valid key code (mandatory).

All position coordinates are relative to the window, in physical pixels (px). If a mandatory field is missing or a value is out of the valid range, the error code **ARKUI_ERROR_CODE_PARAM_INVALID** is returned.

This API is thread-safe and can be called from any thread. It does not block the caller and is not async-signal-safe.

**Since**: 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | [Input parameter] Pointer to the UI instance, which cannot be **NULL**. |
| const [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) *command | [Input parameter] Pointer to the configured JSON command. It cannot be **NULL** and must remain valid during the call. The framework does not retain this object. |
| [OH_ArkUI_NativeModule_UIEventInjectionCallback](#oh_arkui_nativemodule_uieventinjectioncallback) callback | [Input parameter] Optional callback, invoked once when the injected command is executed. It can be empty. |
| void *userData | [Input parameter] Pointer to the custom user data passed to the callback, which can be **NULL**. The framework does not take over the ownership of the data. The caller must keep it valid until the callback is complete. |

**Return value**

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode): The command is enqueued successfully.<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode): The parameter is invalid or a mandatory field is missing.<br>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode): The UI context is invalid. |

### OH_ArkUI_NativeModule_UIEventInjectCompositeCommand()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(ArkUI_ContextHandle uiContext, uint32_t uniqueId, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)
```

**Description**

Asynchronously injects a control command into the target UI node.<br>This API does not provide cancellation or a fixed completion timeout; completion depends on the task processing of the UI thread. A timeout on the caller side does not cancel an accepted request. Instance destruction does not cancel the completion callback of an accepted request.

**Since**: 26.1.0

**Parameters**

| Parameter | Description |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | [Input parameter] Pointer to the UI instance, which cannot be **NULL**. The caller must call this API on the UI thread of this instance. When a thread violation is detected, a fatal error is triggered and the process is terminated. **uniqueId** must be resolvable to a node within this instance. **uiContext** must remain valid during the call to this API. |
| uint32_t uniqueId | [Input parameter] Unique ID of the target node. The framework resolves this ID to the corresponding node within the **uiContext** instance. |
| const [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) *command | [Input parameter] Pointer to the command data, which cannot be **NULL**. It is carried by an [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) object created by [OH_ArkUI_NativeModule_UIJsonWrapperCreate](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate).<br>The top-level structure of the command content is: `{"schemaVersion": 1, "cmd": {"type": "<command type>", "action_info": { ... }}}`<br>For the supported command types, the constraints on the **action_info** field, and examples, see [Injecting Control Commands](../../ui/ndk-ui-command-injection.md).<br>The JSON data is copied internally before the API returns. The command owned by the caller can be destroyed by calling [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) after this API returns. |
| [OH_ArkUI_NativeModule_UIEventInjectionCallback](capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback) callback | [Input parameter] Completion callback, which cannot be **NULL**. After the request is accepted, it must remain callable until the callback returns. Even if the caller times out, the callback resources cannot be released in advance. |
| void *userData | [Input parameter] Pointer to the custom user data passed to the callback, which can be **NULL**. The user data is managed by the caller. After the request is accepted, non-**NULL** data must remain valid until the callback returns. Even if the caller times out, it cannot be released in advance. |

**Return value**

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | Returns **0** if the request is accepted, and the execution result is reported through callback. Returns a non-zero value if the request is rejected, in which case the command is not executed and the callback is not triggered.<br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) if the request is accepted.<br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) if **command** or **callback** is **NULL**, the command data is invalid, or the command submission fails.<br>Returns [ARKUI_ERROR_CODE_NODE_NOT_FOUND](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) if the ArkUI node corresponding to the node ID (**uniqueId**) is not found within the **uiContext** instance.<br>Returns [ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) if **uiContext** is **NULL**, or the corresponding UI instance is being destroyed or has become invalid.<br>Returns [ARKUI_ERROR_CODE_COMMAND_UNFINISHED](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) if the following error occurs: In the current process, the restriction imposed by the previous command on subsequent requests has not been lifted. After a command is accepted, other valid requests in the same process return this error code.<br>The framework lifts this restriction before invoking the completion callback. A command can be submitted again in the callback, but the parameter and UI thread requirements must still be met. A rejected request can be retried after the restriction is lifted, and whether it can be accepted still depends on other requests in the process. |
