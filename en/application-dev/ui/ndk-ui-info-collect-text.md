# Collecting Text Information

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=f53010ff35ec177189640db7116a80e11b9b056e translatedAt=2026-12-10T03:28:54.713Z pushedAt=2026-12-10T06:26:53.773Z nl=1 -->

## Overview

Starting from API version 26.1.0, an application can use [OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext) to synchronously collect the text information of the current page.

The collection result is output in JSON format, including the node ID, window coordinates, and text content of each text component.

## Available APIs

The following table lists the key APIs for page text collection. For details about the APIs, see [ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md) and [ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md).

| API | Description |
| --- | --- |
| [OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext) | Synchronously collects the text of the current page and outputs it in JSON format. |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | Obtains the read-only string stored in the JSON encapsulated object. |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) | Obtains the byte length of the JSON string. |
| [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) | Destroys the JSON encapsulated object and releases its resources. |

## Prerequisites

This section describes the preparations to complete before collection.

For the ArkTS-native bridge and build configuration, see [Accessing ArkTS Pages](ndk-access-the-arkts-page.md). These must be completed before initiating collection.

Page text collection uses `<arkui/ui_info_collection.h>`, and also requires the JSON encapsulation APIs in `<arkui/ui_json_wrapper.h>` to read and release the result.

The collection API requires the context handle to point to the UI instance of the target page, and the handle must be obtained before initiating collection. For details about context acquisition and reuse restrictions, see [Managing Context Lifecycle](ndk-ui-info-collect-tree.md#managing-the-context-lifecycle).

## How to Develop

This section describes how to synchronously collect page text on the UI thread and parse the result. The judgment and processing of the return value of each API are subject to the API declaration and [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode).

1. Collect text information.

   The following example is triggered directly by a UI event (such as a button click) on the ArkTS page, which ensures that the current thread is the target UI thread. After obtaining the `ArkUI_ContextHandle` of the target page, call [OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext) to collect text, read the JSON string, and then call [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) to release the encapsulated object.

   `OH_ArkUI_NativeModule_UIAgentGetPageText` must be called synchronously on the UI thread of the target UI instance.

   In the following code block, `ThrowError`, `GetContext`, `ContextCache`, `JsonOwner`, `SAMPLE_DOMAIN`, and `SAMPLE_TAG` are helper functions, types, or constants implemented by the sample project.

   <!-- @[ui_agent_get_page_text](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UIAgentGetPageText/Library/src/main/cpp/napi_init.cpp) -->

   ``` C++
   napi_value GetPageText(napi_env env, napi_callback_info info)
   {
       size_t argc = 1;
       napi_value argv[1] = {nullptr};
       void *data = nullptr;
       if (napi_get_cb_info(env, info, &argc, argv, nullptr, &data) != napi_ok || argc != 1 || data == nullptr) {
           return ThrowError(env, ARKUI_ERROR_CODE_PARAM_INVALID, "Pass the current page's UIContext.");
       }
       ArkUI_ContextHandle context = nullptr;
       int32_t code = GetContext(env, argv[0], *static_cast<ContextCache *>(data), context);
       if (code != ARKUI_ERROR_CODE_NO_ERROR || context == nullptr) {
           return ThrowError(env, code != ARKUI_ERROR_CODE_NO_ERROR ? code : ARKUI_ERROR_CODE_UI_CONTEXT_INVALID,
               "Cannot obtain the native UI context.");
       }

       // Call synchronously in an ArkUI event on the UI thread. Do not call from a worker thread or an asynchronous task.
       OH_ArkUI_NativeModule_UIJsonWrapper *pageText = nullptr;
       code = OH_ArkUI_NativeModule_UIAgentGetPageText(context, &pageText);
       JsonOwner ownedText(pageText, OH_ArkUI_NativeModule_UIJsonWrapperDestroy);
       if (code != ARKUI_ERROR_CODE_NO_ERROR) {
           return ThrowError(env, code, "OH_ArkUI_NativeModule_UIAgentGetPageText failed.");
       }
       const char *jsonData = OH_ArkUI_NativeModule_UIJsonWrapperGetData(ownedText.get());
       if (jsonData == nullptr) {
           return ThrowError(env, ARKUI_ERROR_CODE_INTERNAL_ERROR, "The collected JSON is unavailable.");
       }
       uint32_t size = OH_ArkUI_NativeModule_UIJsonWrapperGetSize(ownedText.get());
       napi_value result = nullptr;
       // N-API copies the UTF-8 bytes before the function exits and the owning wrapper is destroyed.
       if (napi_create_string_utf8(env, jsonData, size, &result) != napi_ok) {
           return ThrowError(env, ARKUI_ERROR_CODE_INTERNAL_ERROR, "Cannot copy the collected JSON to ArkTS.");
       }
       OH_LOG_Print(LOG_APP, LOG_INFO, SAMPLE_DOMAIN, SAMPLE_TAG, "Collection succeeded, bytes=%{public}u", size);
       return result;
   }
   ```

2. Parse the collection result.

   Parse the returned JSON string on the ArkTS side:

   <!-- @[ui_page_text_parse](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UIAgentGetPageText/Library/src/main/ets/PageText.ets) -->

   ``` TypeScript
   export interface PageTextItem {
     // Native node ID. It differs from the ArkTS component's .id('sampleText').
     id: number;
     // Physical pixel coordinates [x, y, width, height] relative to the target window.
     rect: number[];
     content: string;
   }

   export interface PageTextResult {
     schemaVersion: number;
     texts: PageTextItem[];
   }

   /** Parse the versioned JSON returned by the native page text API. */
   export function parsePageText(json: string): PageTextResult {
     const result: PageTextResult = JSON.parse(json) as PageTextResult;
     if (result.schemaVersion !== 1 || !Array.isArray(result.texts)) {
       throw new Error('Unsupported page text schema');
     }
     return result;
   }
   ```

## FAQs

The following issue describes how to handle the case where page text collection returns an empty array.

### Page Text Collection Succeeds but Returns an Empty Array

**Symptom**

[OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext) returns successfully, but `texts` is an empty array, which is mistakenly regarded as a collection failure.

**Possible Causes**

There is no text item to return on the page.

**Solution**

The API returns an empty `texts` array normally (`{"schemaVersion":1,"texts":[]}`). Do not treat an empty array as an error.
