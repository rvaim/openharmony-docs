# UI Information Data Format Description

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=f53010ff35ec177189640db7116a80e11b9b056e translatedAt=2026-12-10T02:11:37.553Z pushedAt=2026-12-10T02:50:18.458Z nl=1 -->

## Overview

Starting from API version 26.1.0, ArkUI provides the [OH_ArkUI_NativeModule_UIJsonWrapper](../reference/apis-arkui/capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) object (hereinafter referred to as JSONWrapper) to pass service JSON data for UI information capture and interaction injection. This topic describes the construction format of the service JSON string, and the methods for creating, reading, parsing, and destroying a JSONWrapper object.

JSONWrapper saves UTF-8-encoded JSON text, and applications access the data through APIs. JSONWrapper is not a structure with fixed node fields; its fields are defined by the specific capture or command protocol.

## Constraints

- JSONWrapper objects are not automatically shared, and no reference counting is performed. When the pointer to the same object is passed to multiple modules, a unique owner should be identified to destroy the object. Pointer copies do not create new owners or extend the validity period; other modules can use the object only before it is destroyed.
- The create, read, and destroy APIs of JSONWrapper do not call application callbacks, and do not provide asynchronous completion or cancellation operations.
- Different objects can be operated independently. Creating and destroying require applying for or freeing memory, and the time consumed fluctuates with the system state, so the execution duration cannot be guaranteed.

## Available APIs

The following table lists the key APIs for creating, reading, and destroying JSONWrapper. For details about the APIs, see [ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md).

| API                                                                                                                                    | Description                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [OH_ArkUI_NativeModule_UIJsonWrapperCreate](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate)   | Creates a JSONWrapper object based on the JSON string provided by the caller. |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | Obtains the JSON string saved in the object.                        |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) | Obtains the byte length of the JSON string.                           |
| [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) | Destroys the JSONWrapper object owned by the caller and releases the resources held internally.         |

## JSONWrapper Object Format

When using JSONWrapper to carry data, first construct a UTF-8-encoded JSON string according to the format requirements of the corresponding service scenario, and then call [OH_ArkUI_NativeModule_UIJsonWrapperCreate](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate) to encapsulate the string into a JSONWrapper object. JSONWrapper does not provide a separate field setting API. If the content needs to be modified after creation, construct a new JSON string and call the API again to create a new object.

The input should be a string that is syntactically valid and can be parsed as a valid JSON object. Its content fields are defined by the protocol of the specific scenario. The field names, required status, and values vary with the scenario. For the detailed structure, see the corresponding service development guide.

- Command-related: [Inject Widget Command](ndk-ui-command-injection.md), [Inject Interaction Command](ndk-ui-event-injection.md)
- Capture result: [Capture Widget Tree Information](ndk-ui-info-collect-tree.md), [Capture Text Information](ndk-ui-info-collect-text.md)
- Listen for data: [Listen for Global Gestures](ndk-sense-gestures-and-events.md), [Listen for Page Change Events](ndk-ui-content-change-event.md)

Construction and parsing follow the same common logic: when constructing a command, organize the service fields according to the scenario protocol; when parsing a capture result or listened data, validate the schemaVersion value first, and then parse the remaining service fields according to the scenario protocol. The following provides a typical example of injecting a widget command. For the complete project, see [UI Information Capture and Interaction Injection Sample Project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection).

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

The following describes the meaning of each field in the example:

| Field | Description |
|---|---|
| schemaVersion | Protocol version, currently 1. Before parsing data, validate this field value first to identify and reject unsupported protocol versions, so as to isolate the parsing logic of different protocol versions. |
| cmd | Command object that carries the command type and parameters. |
| cmd.type |  Command type string, whose value is a supported command name. In this example, it is setText. |
| cmd.action_info |  Command parameter object. Even if the command does not require additional parameters, an empty object must be retained. |
| cmd.action_info.value |  The text content to be written to the target widget in this example. For the value requirements, see [setText](ndk-ui-appendix.md#settext). |

> **NOTE**
>
> A valid JSON object must meet the following conditions:
>
> - The text is syntactically valid and can be parsed as JSON. An empty string is invalid, and the JSON text must not contain unescaped null bytes (U+0000 must be represented using JSON escaping). If an unescaped null byte is passed in, the null byte and the content after it do not participate in parsing and validation, which may cause the actual length of the string returned by OH_ArkUI_NativeModule_UIJsonWrapperGetData to differ from the complete number of bytes returned by OH_ArkUI_NativeModule_UIJsonWrapperGetSize.
> - The top level is a JSON object, that is, a key-value structure wrapped in `{` and `}`. A top level of array, string, number, or other JSON type does not meet the requirement.

## Creating a JSONWrapper Object

The following example describes how to create a JSONWrapper object. The main steps are as follows:

1. Prepare a complete JSON string on the ArkTS side. On the native side, use the Node-API [napi_get_value_string_utf8](../napi/use-napi-about-string.md#napi_get_value_string_utf8) to convert ArkTS string data into a UTF-8-encoded C string. When reading, first probe the length, and then allocate a buffer and copy according to the length. Because the create API locates and copies the input content based on the data pointer and the number of bytes, save the obtained byte buffer and the number of bytes, and ensure that both match the actual content. If the buffer is too small, the string is truncated, and the incomplete JSON causes creation to fail. If the number of bytes exceeds the actual content, reading or copying with the incorrect number of bytes causes out-of-bounds memory access, which may lead to data corruption or process crash.

2. Call [OH_ArkUI_NativeModule_UIJsonWrapperCreate](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate) to create a JSONWrapper object and check the return code. On failure, the object pointer in the output parameter is null, and it must not be used to perform capture or injection. The input content is copied into the object at creation time. After the call returns, the original input and the JSONWrapper object are no longer associated.

<!-- @[ui_command_inject_native](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
napi_value InjectCommand(napi_env env, napi_callback_info info)
{
    napi_value args[COMMAND_ARG_COUNT];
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

## Reading JSONWrapper Object Content

The following example uses [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) and [OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) to obtain the JSONWrapper content. For details about the return values, see the corresponding API descriptions. Neither API creates a result object or transfers ownership. When a null pointer is passed in, GetData returns NULL and GetSize returns 0. Such return values indicate invalid input and must not be interpreted as a successful result with empty service content.

JsonString is a helper function in the example. It uses OH_ArkUI_NativeModule_UIJsonWrapperGetData to obtain a null-terminated string, calculates the length with std::strlen, and copies the existing JSONWrapper content into an ArkTS string. The helper function JsonString only reads the parameter content and does not destroy the object.

```C++
napi_value JsonString(napi_env env, const OH_ArkUI_NativeModule_UIJsonWrapper* json)
{
    const char* data = OH_ArkUI_NativeModule_UIJsonWrapperGetData(json);
    if (data == nullptr) {
        napi_throw_error(env, nullptr, "Cannot read the collected JSON payload");
        return nullptr;
    }
    napi_value result = nullptr;
    if (napi_create_string_utf8(env, data, std::strlen(data), &result) != napi_ok) {
        return nullptr;
    }
    return result;
}
```

Use these two read APIs only while the target object is still valid. The returned data pointer is not writable and must not be freed or deleted separately. The pointer returned by [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) points to the JSON string saved inside the object. The destroy API [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) releases the internal data and destroys the object itself. If the content needs to be used after the object is destroyed, copy it to your own string or other storage first.

## Parsing JSONWrapper Object Content

After copying the JSON string into an ArkTS string through [napi_create_string_utf8](../napi/use-napi-about-string.md#napi_create_string_utf8) (which converts a UTF-8-encoded C string into an ArkTS string type), you can parse it with JSON.parse. Parsing and validation are performed in two steps:

1. Validate the schemaVersion value to identify unsupported protocol versions.
2. Validate the type, required status, and value of the remaining service fields according to the service protocol.

The service protocol refers to the service field definitions of a specific scenario. For widget commands, see [Inject Widget Command](ndk-ui-command-injection.md). For capture results, see [Capture Widget Tree Information](ndk-ui-info-collect-tree.md).

The following uses the widget tree capture result as an example (value is the capture result in the form of an ArkTS string. For the complete parsing and lookup example, see [Capture Widget Tree Information](ndk-ui-info-collect-tree.md#parsing-results-and-calling-from-the-page)):

```TypeScript
const parsed = JSON.parse(value);
if (parsed.schemaVersion !== 1) {
  // The protocol version is not supported. Reject or prompt according to the service agreement.
  throw new Error(`Unsupported schema version: ${parsed.schemaVersion}`);
}
if (parsed.treeInfo === null) {
  // No root node exists, which is a normal result. Process it as having no root node.
  return;
}
// Continue to validate the type and optional status of the treeInfo field according to the service protocol before use.
```

Parsing failures should be handled by the application. The pointer returned by [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) points to the object's internal data and becomes invalid when the object is destroyed. For details about the pointer target and the impact of destruction, see [Reading JSONWrapper Object Content](#reading-jsonwrapper-object-content). Do not retain the pointer after the object is destroyed, to avoid continuing to read from or write to a dangling pointer, which may cause access to freed memory, data corruption, or process crash.

## Destroying a JSONWrapper Object

The ownership of a JSONWrapper object refers to the attribution of the destruction responsibility. Each object has only one owner, who calls [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) to destroy the object when it is no longer in use. Merely holding a pointer does not mean obtaining ownership. Before destroying an object, confirm that the caller is the owner of the object, based on the source of the object. Do not call the destroy API on an object whose ownership has not been obtained. After destruction, stop using the object and all its aliases to avoid repeated destruction. The following table describes the processing methods for objects from different sources and their associated data.

| Common JSONWrapper object source                                                                                                                             | Recommended processing method                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Object successfully obtained by the application through the create API                                                                                                                        | The application holds ownership and calls [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) when it is no longer in use. |
| Object passed in as the input of a command injection API                                                                                                                        | The framework copies the JSON data before the API returns. The caller retains ownership and can destroy the object after the injection call returns.                                                                 |
| Capture result returned by a successful widget tree capture                                                                                                                          | The corresponding capture API transfers ownership to the application, which destroys it after reading.                                                                                                                            |
| String returned by [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | Valid before the JSONWrapper is destroyed, cannot be released separately, and the original pointer becomes invalid after destruction.                                                                                                                 |
