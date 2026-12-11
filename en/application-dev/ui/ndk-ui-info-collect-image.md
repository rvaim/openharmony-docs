# Collecting Image Information

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=f53010ff35ec177189640db7116a80e11b9b056e translatedAt=2026-12-10T03:30:44.230Z pushedAt=2026-12-10T06:26:47.837Z nl=1 -->

## Overview

Starting from API version 26.1.0, an application can collect the image of a target node by node ID through the [OH_ArkUI_NativeModule_GetImagesByNodeIdAsync](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_getimagesbynodeidasync) API.

When an [Image](../reference/apis-arkui/arkui-ts/ts-basic-components-image.md) node can retrieve the source image, the complete source image is returned. In other cases, the rendered content within the node's bounds is captured.

Image collection is usually used together with other UI information capabilities. An application can first obtain the integer node ID of the target node by [collecting the component tree information](ndk-ui-info-collect-tree.md), and then collect the image by node ID, thereby avoiding maintaining the correspondence between node identifiers and node IDs by itself.

## Available APIs

The following table describes the key APIs for node image collection. For details about the APIs, see the API reference [ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md).

| API | Description |
| --- | --- |
| [OH_ArkUI_NativeModule_GetImagesByNodeIdAsync](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_getimagesbynodeidasync) | Asynchronously collects the image corresponding to the specified node ID. |
| [OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_imagecollectiontakeitembynodeid) | Retrieves the result item corresponding to the specified node ID. |
| [OH_ArkUI_NativeModule_ImageCollectionDestroy](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_imagecollectiondestroy) | Destroys the image collection and releases the PixelMap instances that have not been retrieved. |

## Before Collection

This section describes the preparations that need to be completed before collection.

For the ArkTS and native bridge and build configuration, see [Accessing the ArkTS Page](ndk-access-the-arkts-page.md). These must be completed before initiating collection.

Node image collection uses `<arkui/ui_info_collection.h>`. The APIs return results in the form of PixelMap. After obtaining the results on the native side, the application converts them to ArkTS objects and hands them over to the Image component, or processes the pixel data as required by the business. The conversion requires the PixelMap APIs of Image Kit. In addition to linking `libace_ndk.z.so` and `libace_napi.z.so`, the native build script of the sample project also links `libpixelmap.so`.

The collection API requires the context handle to point to the UI instance of the target page, and the handle must be obtained before initiating collection. For context acquisition and reuse constraints, see [Managing the Context Lifecycle](ndk-ui-info-collect-tree.md#managing-the-context-lifecycle). The sample project obtains the context through [NodeContent](../reference/apis-arkui/js-apis-arkui-NodeContent.md) on the page. On the native side, an empty node is mounted in it, and then [OH_ArkUI_GetContextByNode](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_getcontextbynode) is used to reverse lookup from the node.

The example mounts an anchor node on the native side and looks up the context from the anchor node. The implementation is as follows.

<!-- @[ndk_image_anchor](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// The collection API requires the ArkUI context of the target page, but the node declared in ArkTS does not expose the context.
// Therefore, the page mounts a small native node through NodeContent, and the example reverse looks up the context from the node.
ArkUI_NodeHandle g_imageAnchor = nullptr;
ArkUI_NodeContentHandle g_imageContent = nullptr;

bool AttachImageAnchor(napi_env env, ArkUI_NodeContentHandle content)
{
    if (g_imageAnchor != nullptr) {
        return true;
    }
    ArkUI_NativeNodeAPI_1* api = nullptr;
    OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_NODE, ArkUI_NativeNodeAPI_1, api);
    if (api == nullptr) {
        napi_throw_error(env, nullptr, "Cannot obtain the ArkUI node API");
        return false;
    }
    ArkUI_NodeHandle anchor = api->createNode(ARKUI_NODE_COLUMN);
    if (anchor == nullptr || OH_ArkUI_NodeContent_AddNode(content, anchor) != 0) {
        // The node fails to mount to the page content. Release it here directly instead of waiting until removal.
        if (anchor != nullptr) {
            api->disposeNode(anchor);
        }
        napi_throw_error(env, nullptr, "Cannot host the capture anchor node");
        return false;
    }
    g_imageAnchor = anchor;
    g_imageContent = content;
    return true;
}

// Remove the anchor node from the page content and destroy it.
void DetachImageAnchor()
{
    if (g_imageAnchor == nullptr) {
        return;
    }
    if (g_imageContent != nullptr) {
        (void)OH_ArkUI_NodeContent_RemoveNode(g_imageContent, g_imageAnchor);
    }
    ArkUI_NativeNodeAPI_1* api = nullptr;
    OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_NODE, ArkUI_NativeNodeAPI_1, api);
    if (api != nullptr) {
        api->disposeNode(g_imageAnchor);
    }
    g_imageAnchor = nullptr;
    g_imageContent = nullptr;
}
```

<!-- @[ndk_image_context](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
ArkUI_ContextHandle GetImageContext(napi_env env)
{
    if (g_imageAnchor == nullptr) {
        napi_throw_error(env, nullptr, "The capture anchor node is not attached");
        return nullptr;
    }
    auto context = OH_ArkUI_GetContextByNode(g_imageAnchor);
    if (context == nullptr) {
        napi_throw_error(env, nullptr, "Cannot get the capture context from the anchor node");
    }
    return context;
}
```

Alternatively, the page can pass [UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md) as a parameter to the native side, and convert it to [ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md) through [OH_ArkUI_GetContextFromNapiValue](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue). This path does not require mounting an anchor node. Both paths obtain the handle of the same UI instance. Choose one of them as required by the project. The example caches the obtained handle to avoid obtaining it repeatedly on each call.

<!-- @[ui_change_event_context_cache](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// This example reuses the context handle of its single UI instance instead of obtaining it again on each call;
// before reusing this approach in a multi-instance scenario, read the notes first.
std::mutex g_contextMutex;
ArkUI_ContextHandle g_cachedContext = nullptr;
```

<!-- @[ui_change_event_context](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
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

## How to Develop

This section provides the complete process from obtaining the node ID to displaying the result. The judgment and processing of the return value of each API are subject to the API declaration and [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode).

1. Obtain the target node ID.

   The target node ID is obtained from the [UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md) of the page: first obtain the FrameNode through [getFrameNodeById](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getframenodebyid12) by the string identifier set by the component id(), and then call [getUniqueId](../reference/apis-arkui/js-apis-arkui-frameNode.md#getuniqueid12) to obtain the integer node ID.

   The node ID is valid only while the node exists. The example reads it again before each collection and does not cache it. An empty return from [getFrameNodeById](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getframenodebyid12) indicates that the identifier currently has no corresponding node. In this case, abandon this collection and do not submit the request with an invalid value.

   <!-- @[ndk_image_node_id](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/ImagePage.ets) -->

   ``` TypeScript
   private nodeId(componentId: string): number {
     const node: FrameNode | null = this.getUIContext().getFrameNodeById(componentId);
     return node === null ? -1 : node.getUniqueId();
   }
   ```

2. Submit the collection request.

   When submitting, hand over the node ID array and the callback to the collection API. The framework invokes the callback once on the UI thread of the target UI instance. The example wraps the callback result in a Promise, and the page side processes it as an asynchronous process.

   In the following code block, Arguments, ReadNodeIds, NumberProperty, ImageItem, ImageRequest, GetImageContext, IMAGE_ARG_COUNT, IMAGE_NODE_IDS_ARG, OnImages, and nativeUi, as well as failure, DOMAIN, and TAG in the page code, are helper functions, structures, or constants implemented by the sample project itself.

   <!-- @[ndk_image_collect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   // Bridge entry called by the page: collectImages(nodeIds).
   // The returned Promise completes after the request is accepted. The result contains the acceptance result and all result items.
   napi_value CollectImages(napi_env env, napi_callback_info info)
   {
       napi_value args[IMAGE_ARG_COUNT];
       if (!Arguments(env, info, IMAGE_ARG_COUNT, args)) {
           return nullptr;
       }
       auto context = GetImageContext(env);
       if (!context) {
           return nullptr;
       }
       std::vector<int32_t> nodeIds;
       if (!ReadNodeIds(env, args[IMAGE_NODE_IDS_ARG], nodeIds)) {
           return nullptr;
       }
       napi_value promise = nullptr;
       auto* request = new (std::nothrow) ImageRequest();
       if (request == nullptr || napi_create_promise(env, &request->deferred, &promise) != napi_ok) {
           delete request;
           napi_throw_error(env, nullptr, "Cannot create the image collection promise");
           return nullptr;
       }
       request->env = env;
       request->nodeIds = nodeIds;
       // The framework copies the node IDs before this function returns. The request holds its own copy,
       // so the caller can release the array immediately.
       const auto code = OH_ArkUI_NativeModule_GetImagesByNodeIdAsync(context, request->nodeIds.data(),
           static_cast<uint32_t>(request->nodeIds.size()), OnImages, request);
       if (code != ARKUI_ERROR_CODE_NO_ERROR) {
           // Request rejected: no callback will be received. Return the acceptance result directly and end.
           napi_value rejected = nullptr;
           napi_value empty = nullptr;
           if (napi_create_object(env, &rejected) == napi_ok && napi_create_array(env, &empty) == napi_ok) {
               NumberProperty(env, rejected, "submitError", static_cast<int32_t>(code));
               NumberProperty(env, rejected, "overallError", static_cast<int32_t>(code));
               napi_set_named_property(env, rejected, "items", empty);
               napi_resolve_deferred(env, request->deferred, rejected);
           }
           delete request;
       }
       return promise;
   }
   ```

3. Obtain the collection result.

   The callback is executed on the UI thread of the target UI instance. The result collection is transferred to the application in the callback, and the application is responsible for retrieving and destroying it. The example retrieves all result items in request order within the callback and completes the cleanup before the callback returns.

   The following three cases need to be processed within the callback:

   - A NULL collection indicates that this request has no available result collection. In this case, process it directly according to the overall error code and do not call the retrieval API.
   - Release the retrieved PixelMap immediately after converting it to an ArkTS object, to avoid holding a native object across this callback.
   - Regardless of whether all retrievals succeed, destroy the collection before the callback ends to release the PixelMaps that have not been retrieved.

   <!-- @[ndk_image_take_item](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   // Each accepted request is executed once on the UI thread: retrieve and convert all result items,
   // and release the collection before returning.
   void OnImages(ArkUI_ErrorCode overallError, OH_ArkUI_NativeModule_ImageCollection* collection, void* userData)
   {
       auto* request = static_cast<ImageRequest*>(userData);
       if (request == nullptr) {
           // No business object receives this result: the collection must still be destroyed to release the images in it.
           OH_ArkUI_NativeModule_ImageCollectionDestroy(collection);
           return;
       }
       napi_env env = request->env;
       napi_handle_scope scope = nullptr;
       if (napi_open_handle_scope(env, &scope) != napi_ok) {
           OH_ArkUI_NativeModule_ImageCollectionDestroy(collection);
           delete request;
           return;
       }
       napi_value result = nullptr;
       napi_value items = nullptr;
       bool built = napi_create_object(env, &result) == napi_ok &&
           napi_create_array(env, &items) == napi_ok;
       if (built) {
           uint32_t count = 0;
           for (int32_t nodeId : request->nodeIds) {
               OH_PixelmapNative* pixelmap = nullptr;
               // An empty collection indicates that this request produced no result items and cannot be retrieved.
               ArkUI_ErrorCode itemError = collection == nullptr ? overallError : ARKUI_ERROR_CODE_NO_ERROR;
               const ArkUI_ErrorCode takeError = collection == nullptr ? overallError :
                   OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId(collection, nodeId, &pixelmap, &itemError);
               napi_value item = ImageItem(env, nodeId, takeError, itemError, pixelmap);
               if (pixelmap != nullptr) {
                   // Ownership has been transferred here upon retrieval, and the conversion above is complete.
                   OH_PixelmapNative_Destroy(&pixelmap);
               }
               if (item != nullptr) {
                   napi_set_element(env, items, count, item);
                   count += 1;
               }
           }
           built = NumberProperty(env, result, "submitError", 0) &&
               NumberProperty(env, result, "overallError", static_cast<int32_t>(overallError)) &&
               napi_set_named_property(env, result, "items", items) == napi_ok;
       }
       if (built) {
           napi_resolve_deferred(env, request->deferred, result);
       } else {
           napi_value error = nullptr;
           if (napi_create_string_utf8(env, "image result bridge failed", NAPI_AUTO_LENGTH, &error) == napi_ok) {
               napi_reject_deferred(env, request->deferred, error);
           }
       }
       OH_ArkUI_NativeModule_ImageCollectionDestroy(collection);
       napi_close_handle_scope(env, scope);
       delete request;
   }
   ```

4. Display the collection result on the page.

   After the result items are converted to ArkTS objects, they are handed over to the page for rendering. The bridge result of the example contains the acceptance result, the overall result, and the result item array. Among them, the acceptance result indicates whether the request was accepted, the overall result indicates the overall result of this batch, and each result item contains the node ID, the retrieval result, the per-item error code, the pixel size, and an optional PixelMap.

   <!-- @[ndk_image_result_type](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/types/libentry/Index.d.ts) -->

   ``` TypeScript
   export interface ImageItemResult {
     // Node ID of this result item. Each requested node ID has one item, including failed items.
     nodeId: number;
     // Result of retrieving this item from the collection. 0 indicates successful retrieval.
     takeError: number;
     // Collection result of the image of this node. A non-zero value indicates that this item has no image.
     itemError: number;
     // Pixel size of the image. These two fields do not exist when this item has no image.
     width?: number;
     height?: number;
     // Collected image. The example does not release it here; the object is held by ArkTS.
     pixelMap?: image.PixelMap;
   }

   export interface ImageCollectionResult {
     // Acceptance result of the request. A non-zero value indicates that the request was rejected and there are no result items.
     submitError: number;
     // Overall result reported by the callback. All result items are still returned on partial failure.
     // Callback is not executed when the request is rejected. This is the same as submitError here.
     overallError: number;
     items: ImageItemResult[];
   }
   ```

   The page reads the node ID before calling collection, and renders each item in request order after obtaining the result. The example uses active to mark whether the page still exists, and no longer modifies the state after page exit.

   <!-- @[ndk_image_page_collect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/ImagePage.ets) -->

   ``` TypeScript
   private async capture(nodeIds: number[]): Promise<void> {
     if (this.busy) {
       return;
     }
     this.busy = true;
     this.status = 'pending';
     hilog.info(DOMAIN, TAG, 'collectImages begin, nodes=%{public}d', nodeIds.length);
     try {
       const result: ImageCollectionResult = await nativeUi.collectImages(nodeIds);
       if (!this.active) {
         return;
       }
       this.items = result.items;
       this.status = `submitError=${result.submitError}; overallError=${result.overallError}; ` +
         `items=${result.items.length}`;
       hilog.info(DOMAIN, TAG, 'collectImages done, submitError=%{public}d, overallError=%{public}d, items=%{public}d',
         result.submitError, result.overallError, result.items.length);
     } catch (error) {
       const reason: string = failure(error);
       if (this.active) {
         this.status = reason;
         hilog.error(DOMAIN, TAG, 'collectImages failed, reason=%{public}s', reason);
       }
     } finally {
       if (this.active) {
         this.busy = false;
       }
     }
   }
   ```

## FAQs

The following issues cover image size, resource release, and callback processing after page exit, helping distinguish collection results from call exceptions.

### The Collected Image Size Is Inconsistent with the Page Display

**Symptom**

The image collected from an Image node is much larger than the page display size, or the image size of other nodes does not match the expectation.

**Possible Causes**

When an Image node can retrieve the source image, the collection result is the complete source image of the component. The pixel size is determined by the source image and is independent of the page display size (in the example, the source image is 640×480 and the page display is 96vp). When the source image cannot be retrieved, the content is captured by node boundary. Other nodes are uniformly captured by node boundary, and the size changes with the display size.

**Solution**

Process the business according to the source image size. When consistency with the display size is required, the application scales it by itself. Do not infer the layout from the collection result.

### Memory Keeps Growing After Prolonged Collection

**Symptom**

After multiple collections, the application memory keeps growing and will not fall back.

**Possible Causes**

Only the PixelMap is retrieved without being released, or the result collection is saved across callbacks without being destroyed. PixelMap and the collection are two layers of ownership; releasing only one layer still retains the memory of the other layer.

**Solution**

After the retrieved PixelMap is converted or used, call [OH_PixelmapNative_Destroy](../reference/apis-image-kit/capi-pixelmap-native-h.md#oh_pixelmapnative_destroy) to release it. Destroy the collection before the callback ends, and do not save the collection pointer in the page state for a long time.

### Callbacks Still Received After Page Exit

**Symptom**

When returning to the previous page during collection, accessing the page state upon callback arrival causes an exception.

**Possible Causes**

After the request is accepted, the callback and the bridge result may still arrive after the page exit.

**Solution**

Maintain a valid mark in the page lifecycle. When the result arrives, check the mark. If the page has already exited, perform only cleanup without modifying the UI state, and release the PixelMap and destroy the result collection.

### Image Collection Takes a Long Time

**Symptom**

A single collection takes noticeably longer than expected, or individual nodes do not return results for a long time.

**Possible Causes**

Image collection needs to capture the rendered content of a node and read its pixels, which is a time-consuming operation. The more complex the nodes and the greater their number, the longer the collection takes.

**Solution**

Initiate requests as required by the business, and do not retry the same request in an infinite loop. Process the result of this collection before deciding on the next operation.
