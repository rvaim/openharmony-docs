# Injecting Control Commands

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=66a142f8eddc2a1cddf3e9ff4f7e78c5871cf6b6 translatedAt=2026-12-10T02:01:36.258Z pushedAt=2026-12-10T02:43:08.556Z nl=1 -->

## Overview

Starting from API version 26.1.0, an application can inject control commands into target nodes in its own UI instance.

This guide describes the command injection process from node positioning to effect verification. For control command parameters and component behavior, see [Control Command Parameters and Behavior](ndk-ui-appendix.md#control-command-parameters-and-behaviors) in the appendix.

Before reading, it is recommended that you first understand [Constraints](#constraints), then refer to [Available APIs](#available-apis) and [Control Command Format](#control-command-format), combine them with [Command Usage Recommendations](#command-usage-recommendations), and finally follow [How to Develop](#how-to-develop) to complete the integration.

> **NOTE**
>
> - The examples in this topic provide only the calling methods of the core APIs. For the complete example project, see <!--RP1-->[UI Information Collection and Interaction Injection Example Project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection)<!--RP1End-->.

## Constraints

Before calling, confirm the validity of the target instance, thread, and node, and manage requests and callbacks according to the following requirements.

> **NOTE**
>
> Feasible ways to confirm the validity of the target instance, thread, and node:
>
> - **Target instance**: Obtain the context from the [UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md) of the current page. For obtaining and reusing restrictions, see [Managing the Context Lifecycle](ndk-ui-info-collect-tree.md#managing-the-context-lifecycle). Do not cache it across instances. When the instance becomes invalid, the injection API synchronously returns [ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). Re-obtain the context of a valid instance before submitting again.
> - **Thread**: Call on the UI thread of the target instance. A feasible way is to initiate the call from an ArkTS page event (such as `onClick`). The page event callback runs on the UI thread. For a normal submission example, see [How to Develop](#how-to-develop). If the injection API detects a thread violation, it terminates the process. This error cannot be confirmed or remedied through the return value and can only be avoided by ensuring the call source.
> - **Node**: Before injection, locate the target node from the latest collection result and read the integer node ID. Re-collect and re-locate after page changes. When the node becomes invalid, the injection API synchronously returns [ARKUI_ERROR_CODE_NODE_NOT_FOUND](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). Re-locate before deciding whether to submit. For handling suggestions, see [Handling Return Values](#handling-return-values).

- Call the injection API on the UI thread of the target Context. Calling it on a non-UI thread terminates the process. For thread requirements, see the parameter description of [OH_ArkUI_NativeModule_UIEventInjectCompositeCommand](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectcompositecommand).
- `uniqueId` must belong to the passed-in Context. For details, see the parameter description of [OH_ArkUI_NativeModule_UIEventInjectCompositeCommand](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectcompositecommand). Obtain the integer ID from the current tree result or the node query API. Do not use the string value of the component `.id()` as a substitute.
- Within the same process, do not submit a new request before the previous command completes. Submitting at this time returns [ARKUI_ERROR_CODE_COMMAND_UNFINISHED](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). For the timing when the restriction is lifted and the retry rules, see the return value description of [OH_ArkUI_NativeModule_UIEventInjectCompositeCommand](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectcompositecommand).
- Do not block the UI thread waiting for the completion callback. The completion callback only reports the immediate processing result of the command. For callback semantics, see [OH_ArkUI_NativeModule_UIEventInjectionCallback](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback). The final effect is verified through the component's existing business callback or subsequent business operations.
- Do not release `userData` in advance because the page exits. The completion callback of an accepted request may arrive after the instance is destroyed. For ownership and validity rules, see the parameter description of [OH_ArkUI_NativeModule_UIEventInjectCompositeCommand](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectcompositecommand).

## Available APIs

The key APIs for control command injection are listed in the following table. For detailed API descriptions, see the API reference [ui_event_injection.h](../reference/apis-arkui/capi-ui-event-injection-h.md) and [ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md). For the construction, creation, reading, and destruction of JSONWrapper objects, see [UI Information Data Format Description](ndk-ui-info-data-structure.md).

**Table 1** Functions of control command injection APIs

| API | Description |
| --- | --- |
| [OH_ArkUI_NativeModule_UIJsonWrapperCreate](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate) | Creates a JSONWrapper object from a JSON string. |
| [OH_ArkUI_NativeModule_UIEventInjectCompositeCommand](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectcompositecommand) | Submits an asynchronous command to a node in the specified Context. |
| [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) | Destroys a JSONWrapper object owned by the application. |

## Control Command Format

This section describes the common JSON structure, command selection method, and usage recommendations. For detailed command parameters, component behavior, and boundary rules, see [Control Command Parameters and Behavior](ndk-ui-appendix.md#control-command-parameters-and-behaviors) in the appendix.

### JSONWrapper Object Format

Each request uses one JSON object to describe one command: the top level contains the protocol version field `schemaVersion` (fixed value 1) and the command object `cmd`; `cmd` contains the command type `type` and the command parameter `action_info`. Even if the command does not require additional parameters, an empty `action_info` object must be retained. For the common description of the top-level structure, fixed fields, and business fields, see [UI Information Data Format Description](ndk-ui-info-data-structure.md#jsonwrapper-object-format).

The following uses the setText command as an example:

```json
{
  "schemaVersion": 1,
  "cmd": {
    "type": "setText",
    "action_info": {
      "value": "Sample text"
    }
  }
}
```

The meaning of each field in the example:

| Field | Category | Description |
|---|---|---|
| `schemaVersion` | Fixed field | Protocol version, fixed value 1. |
| `cmd` | Business field | Command object that carries the command type and parameters. |
| `cmd.type` | Business field | Command type string, whose value is a supported command name. In this example, it is setText. |
| `cmd.action_info` | Business field | Command parameter object. Even if the command does not require additional parameters, an empty object must be retained. |
| `cmd.action_info.value` | Business field | Required parameter of setText: the text content to be set. An empty string means setting the content to empty. |

For the required and optional definitions of the business parameters of each command, see [Control Command Parameters and Behavior](ndk-ui-appendix.md#control-command-parameters-and-behaviors) in the appendix. Based on the target component and operation purpose, refer to the appendix for the supported commands, required and optional parameters, and boundary behavior. Text indexing, out-of-bounds handling, and business interception rules vary by component. Confirm the corresponding description before constructing `action_info`.

## Command Usage Recommendations

During continuous editing, selection, copying, or content switching, manage preconditions, request order, and resources according to the following requirements.

- When a required field is missing or a field type does not match, the request is rejected. For return value semantics, see the return value description of [OH_ArkUI_NativeModule_UIEventInjectCompositeCommand](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectcompositecommand).
- Integer parameters must be JSON integers within the signed 32-bit range. Strings or decimals cannot be passed in. Omitting an optional field and passing in `null` have different meanings. For common conventions, see [Control Command Parameters and Behavior](ndk-ui-appendix.md#control-command-parameters-and-behaviors).
- Text positions are processed according to the index semantics of the target component, not UTF-8 byte offsets. TextInput and TextArea use UTF-16 text positions.
- Parameter type validation is not equivalent to component range validation. Parameters that are negative, exceed the text length, or exceed the number of sub-items are processed according to the component rules of each command.
- Check the target component type and current state before submitting. A command with a correct format sent to a component that does not support it also fails during the execution phase, for example, submitting setText to Text.
- Use the current content length and the number of sub-items to validate parameters. Do not rely on the out-of-bounds fallback rules of different components. In particular, do not apply the selection rules of RichEditor to TextInput, or the index rules of Tabs to Swiper.
- Commands with dependencies should be executed step by step. After setting text, first confirm the content change, and then select based on the new length. Text selection in the Text component may depend on layout completion. Therefore, even if the injection completion callback is received, do not immediately assume that the copy condition is met.
- Copying does not automatically select all text. First establish a valid selection, and check the component copy configuration and business callback. The completion result does not return clipboard data.
- Modifications such as `setText` and `addText` may be affected by input filtering, length restrictions, or business callbacks. [OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_SUCCESS](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode) only indicates that the component has processed the command. It does not guarantee that all passed-in characters are displayed as-is.
- Only for requests that are explicitly rejected, decide whether to retry after correcting the condition. When a request has been accepted but no UI change has been observed, do not directly resubmit commands such as addText and deleteText, to avoid modifying the content repeatedly.

## How to Develop

For general NDK integration, ArkTS and Native bridging, and build configuration, see [Overview of Building UI Based on NDK](ndk-build-ui-overview.md) and [Accessing the ArkTS Page](ndk-access-the-arkts-page.md). The following describes, based on the UI information collection and interaction injection example project, how to locate the target node and how to submit control commands and process results. The code snippets must be used together with the complete project.

### Locating the Target Node

Control commands address the target component through an integer node ID. The node ID comes from the latest collection result or the node query API. Therefore, locate the target node before submitting a command. Open the example project and select the component to operate. The page sets a unified string identifier `commandTarget` for the current target. When submitting, find this identifier through the control tree, read the real integer node ID, and then use the same [UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md) to submit the command. You can also obtain the node ID directly without collecting the control tree. See [How to Obtain the Target Node ID Without Collecting the Control Tree](#how-to-obtain-the-target-node-id-without-collecting-the-control-tree).

For node positioning logic, refer to the parsing and lookup functions in [Collecting Control Tree Information](ndk-ui-info-collect-tree.md#parsing-results-and-calling-from-the-page). Re-locate after page changes. Do not cache old node IDs as long-term valid references. Context obtaining and reusing must still follow the restrictions in [Manage Context Lifecycle](ndk-ui-info-collect-tree.md#managing-the-context-lifecycle).

### Constructing Control Commands

The `InjectCommand` in the example is a self-defined NAPI bridge function. It reads the Context, node ID, and JSON string, creates a `JSONWrapper` object, calls the public API, and destroys the self-created `JSONWrapper` object after the call returns. The 64 KiB command size limit in the example is only an application-layer example constraint, not a new specification limit added by the platform itself.

Auxiliary definitions such as Arguments, ReadNodeId, GetContext, AddPending, RejectSubmission, and the parameter count and subscript constants are all located in the same source file. They respectively handle bridge parameters, context reuse, and Promise tasks, and do not belong to new SDK APIs.

<!-- @[ui_command_inject_native](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
napi_value InjectCommand(napi_env env, napi_callback_info info)
{
    napi_value args[3];
    if (!Arguments(env, info, COMMAND_ARG_COUNT, args)) {
        return nullptr;
    }
    int32_t nodeId = 0;
    if (!ReadNodeId(env, args[NODE_ID_ARG], nodeId)) {
        return nullptr;
    }
    size_t length = 0;
    if (napi_get_value_string_utf8(env, args[COMMAND_ARG], nullptr, 0, &length) != napi_ok ||
        length == 0 || length > MAX_COMMAND_BYTES) {
        napi_throw_range_error(env, nullptr, "Sample command must contain 1 to 65536 UTF-8 bytes");
        return nullptr;
    }
    std::vector<char> bytes(length + 1);
    size_t copied = 0;
    if (napi_get_value_string_utf8(env, args[COMMAND_ARG], bytes.data(), bytes.size(), &copied) != napi_ok) {
        return nullptr;
    }
    auto context = GetContext(env, args[CONTEXT_ARG]);
    if (!context) {
        return nullptr;
    }
    OH_ArkUI_NativeModule_UIJsonWrapper* command = nullptr;
    auto code = OH_ArkUI_NativeModule_UIJsonWrapperCreate(bytes.data(), static_cast<uint32_t>(copied), &command);
    if (code != ARKUI_ERROR_CODE_NO_ERROR) {
        return Throw(env, "JSON creation", code);
    }

    napi_value promise = nullptr;
    auto token = AddPending(env, promise);
    if (token) {
        code = OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(context, static_cast<uint32_t>(nodeId), command,
            OnCommand, reinterpret_cast<void*>(token));
        RejectSubmission(token, code);
    }
    OH_ArkUI_NativeModule_UIJsonWrapperDestroy(command);
    return promise;
}
```

### Handling the Completion Callback

The OnCommand in the same file receives the [OH_ArkUI_NativeModule_UIEventInjectionCallback](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback) parameter, writes the execution result into the example's CommandResult object, and fulfills the Promise returned by `injectCommand` through `napi_resolve_deferred`. The code on the ArkTS side that awaits then immediately obtains the execution result. For the bridging mechanism between Promise and deferred, see [Using Node-API to Handle Asynchronous Operations](../napi/use-napi-about-promise.md). TakePending is used to retrieve the example business task corresponding to the current request, to avoid delivering a late result to a page that has already exited.

<!-- @[ui_command_completion](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
void OnCommand(OH_ArkUI_NativeModule_UIEventInjection_ResultCode resultCode, void* userData)
{
    auto job = TakePending(reinterpret_cast<uintptr_t>(userData));
    if (!job) {
        return;
    }
    napi_env env = job->owner->env;
    napi_handle_scope scope = nullptr;
    if (napi_open_handle_scope(env, &scope) != napi_ok) {
        return;
    }
    napi_value result = nullptr;
    if (napi_create_object(env, &result) == napi_ok && NumberProperty(env, result, "result", resultCode)) {
        napi_resolve_deferred(env, job->deferred, result);
    } else {
        Reject(job, "command bridge", -1);
    }
    napi_close_handle_scope(env, scope);
}
```

### Injecting Control Commands

The `injectCommand` in the example returns `Promise<CommandResult>`, where the `result` field is used to return the execution result of the asynchronous callback, not the synchronous return value of the injection API. For the definitions and imports of `CommandResult` and `UIContext`, see the example file.

<!-- @[ui_command_bridge_type](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/types/libentry/Index.d.ts) -->

``` TypeScript
export const injectCommand: (context: UIContext, nodeId: number, command: string) => Promise<CommandResult>;
```

The submit method in the example initiates the request from a page event. The imports of collectTree, parseTree, requireNodeId, and failure, and the page state definitions are located in the complete example project. The following snippet is excerpted from this method.

<!-- @[ui_command_submit_ets](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/CommandPage.ets) -->

``` TypeScript
private async submit(): Promise<void> {
  if (this.busy) { return; }
  this.busy = true;
  this.status = 'pending';
  try {
    const context = this.getUIContext();
    const tree = parseTree(nativeUi.collectTree(context, FULL_TREE));
    const id = requireNodeId(tree, 'commandTarget');
    const value = await nativeUi.injectCommand(context, id, this.command);
    if (this.active) { this.status = `result=${value.result}; node=${id}`; }
  } catch (error) {
    if (this.active) { this.status = failure(error); }
  } finally {
    if (this.active) { this.busy = false; }
  }
}
```

The example handles parameter or submission phase failures through the exception path, and displays the asynchronous execution result through CommandResult.result. Page operations use serial submission, and the target text or selected index is displayed separately for verifying the actual business effect.

Creating a JSONWrapper object, submitting a command, and completing execution are three phases. During troubleshooting, first determine the phase in which the failure occurs. For the definitions of error codes and result codes, see [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) and [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode), respectively.

### Handling Return Values

The direct return value of the command injection API is used to determine whether the request is accepted. After the request is accepted, the command enters the asynchronous execution process. The application should first record the submission result, then wait for the completion callback. Do not assume that the text modification or animation has been completed immediately after submission.

| Handling Scenario | Application-side Judgment | Recommended Handling |
| --- | --- | --- |
| Request parameters or command not applicable | The command format, parameters, target component, or component state does not meet the requirements. | Check the parameters and target component against the appendix, correct the conditions, and then decide whether to submit. |
| Target or Context invalid | The node has been destroyed, the node does not belong to the current Context, or the page instance has exited. | Re-obtain the Context and node from the current valid instance; do not retry on the old instance. |
| The previous command has not completed | There are still unfinished requests in the same process. | Wait for the previous command to complete before deciding whether to submit; do not retry in a loop or block the UI thread. |

Calling from a non-target UI thread terminates the process (see [Constraints](#constraints)), which is not a failure that can be handled through the return value described above. Do not rely on catching exceptions or waiting for an error code to recover from a cross-thread call.

After command execution completes, the framework reports the execution result through the completion callback. For the definition and values of the result codes, see [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode). When command processing completes, in some scenarios (such as appending an empty string, deleting an empty range, performing selection when RichEditor has no focus, switching when Tabs has no child items, etc.), the expected content change may not occur. Therefore, determine whether the goal is achieved based on the actual business state such as component content, selection, or index. You can check the request return value, execution logs, and the final component content separately for verification. For example, after submitting an index switch command to a Swiper or Tabs containing at least two items, use the final selected item as the verification basis; do not equate the callback result with proof that drawing, copying, or animation has completed.

| Handling Scenario | Situation Developers May Encounter | Recommended Handling |
| --- | --- | --- |
| Target becomes invalid before execution | The target exists at submission, but before execution the node is removed, the page exits, or the association between the target and the specified instance changes. | Re-obtain the current instance and target node, and then determine whether a new request needs to be submitted; record this separately from the node-not-exist error at the submission stage. |
| The command cannot be processed by the component | The command does not match the component, or the component state, boundary, or configuration does not meet the execution conditions. | Check item by item based on the target type, parameters, and component state, correct the conditions, and then decide whether to submit a new request. |

When customizing **userData**, the API retains only the pointer value. For ownership and validity requirements, see the parameter description of [OH_ArkUI_NativeModule_UIEventInjectionCallback](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback).

## FAQs

The following summarizes common issues during command injection.

### Why Cannot the Next Command Be Submitted Immediately in a Component Callback

The previous command may still be executing; the component's own callback is not equivalent to the completion callback of the injection API. Wait for the injection completion callback, or submit the command in a subsequent independent business operation.

### Why Is There No Expected Content After the Copy Command Is Executed

Copying depends on a valid selection and the component's copy configuration. First confirm the selection through the target component, then submit the copy command. Do not equate the result of the injection completion callback with the result of reading the clipboard content.

### How to Obtain the Target Node ID Without Collecting the Control Tree

When the page code already holds a reference to the target component's FrameNode, you can directly call [getUniqueId](../reference/apis-arkui/js-apis-arkui-frameNode.md#getuniqueid12) to obtain the integer node ID without collecting the control tree. For how to obtain the FrameNode reference, see [Custom Component Node (FrameNode)](arkts-user-defined-arktsNode-frameNode.md#searching-for-nodes-and-obtaining-basic-information). The getUniqueId return value corresponds to a physical node only when it is greater than 0; non-positive values should not be used for submitting commands. This node ID must belong to the Context passed in when the command is submitted, see [Constraints](#constraints). After the component is destroyed, the node ID becomes invalid; re-locate the target node.
