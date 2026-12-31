# 采集图片信息

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

从API版本26.1.0开始，应用可以通过[OH_ArkUI_NativeModule_GetImagesByNodeIdAsync()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_getimagesbynodeidasync)接口按节点ID采集目标节点的图片。

采集通常与其他UI信息能力配合使用。应用可以先通过[采集控件树信息](ndk-ui-info-collect-tree.md)获取目标节点的整数节点ID，再按节点ID采集图片，从而避免自行维护节点标识与节点ID的对应关系。

## 采集范围

应用可以单独采集Image、Text、Button等组件的图片，也可以采集Row、Column等容器组件的整体截图。目标组件不必处于可见状态。单次请求可以传入1到20个互不重复的节点ID；结果集合中每个ID对应一个结果项。

框架默认截取目标节点边界内的渲染内容。对于Image和ImageSpan，框架优先获取源图。下表列出常见组件的采集内容和典型采集场景。

| 目标组件 | 采集内容 | 典型采集场景 |
| --- | --- | --- |
| [Image](../reference/apis-arkui/arkui-ts/ts-basic-components-image.md)、[ImageSpan](../reference/apis-arkui/arkui-ts/ts-basic-components-imagespan.md) | 返回完整的源PixelMap。无法获取源PixelMap时，改为截取节点边界内的渲染内容。 | 单独获取商品主图（Image）或正文中的行内图标（ImageSpan）。 |
| [Text](../reference/apis-arkui/arkui-ts/ts-basic-components-text.md)、[Button](../reference/apis-arkui/arkui-ts/ts-basic-components-button.md)、[Canvas](../reference/apis-arkui/arkui-ts/ts-components-canvas-canvas.md)等 | 截取节点边界内的渲染内容。 | 检查标题是否被截断，查看按钮禁用时的样式，或保存Canvas绘制的图表。 |
| [ImageAnimator](../reference/apis-arkui/arkui-ts/ts-basic-components-imageanimator.md) | 仅返回采集时的节点截图，不会逐帧返回图片。 | 在动画播放过程中截取一张图片作为预览图。 |
| [Row](../reference/apis-arkui/arkui-ts/ts-container-row.md)、[Column](../reference/apis-arkui/arkui-ts/ts-container-column.md)等容器组件 | 截取容器边界内的整体渲染内容，包括在该范围内绘制的子组件。不会为子组件单独生成结果项。 | 截取整张商品卡片，保留商品主图、名称和价格的相对位置。 |
| [Web](../reference/apis-arkweb/arkts-basic-components-web.md)、[Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md)、[XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md)等 | 对ArkUI组件节点进行截图。自渲染内容可能无法完整截取，详见[自渲染场景截图](arkts-uicontext-component-snapshot.md#使用其他能力对自渲染场景实现截图)。Web组件不支持按网页内部元素的ID采集图片。 | 截取内嵌网页或视频播放区域时，传入对应的Web或Video组件的节点ID。 |

常见采集场景如下：
- 当Column中包含一个Text和两个Image时，要获取图文组合的整体截图，请传入Column的节点ID。要分别获取两张图片，请传入两个Image的节点ID。
- 当Text中包含多个[Span](../reference/apis-arkui/arkui-ts/ts-basic-components-span.md)时，要获取整段文字的截图，请传入Text的节点ID。
- 使用[ForEach](../reference/apis-arkui/arkui-ts/ts-rendering-control-foreach.md)生成列表项时，要截取列表当前显示的内容，请传入列表容器的节点ID。要单独截取某一项，请传入该列表项的节点ID。

> **说明：**
>
> Span和ForEach不支持单独采集。传入这类节点的ID或已失效的节点ID时，对应结果项返回[ARKUI_ERROR_CODE_NODE_NOT_FOUND](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)。

## 接口说明

节点图片采集关键接口如下表所示。具体API说明详见API参考[ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md)。

| 接口名 | 描述 |
| --- | --- |
| [OH_ArkUI_NativeModule_GetImagesByNodeIdAsync()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_getimagesbynodeidasync) | 异步采集指定节点ID对应的图片。 |
| [OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_imagecollectiontakeitembynodeid) | 取出指定节点ID对应的结果项。 |
| [OH_ArkUI_NativeModule_ImageCollectionDestroy()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_imagecollectiondestroy) | 销毁图像集合，释放尚未取出的PixelMap实例。 |

## 采集前准备

本节说明采集前需要完成的准备。

ArkTS与Native桥接及构建配置见[接入ArkTS页面](ndk-access-the-arkts-page.md)，需在发起采集前完成。

节点图片采集使用`<arkui/ui_info_collection.h>`，接口以PixelMap形式返回结果，应用在Native侧获取后转换成ArkTS对象再交给Image组件，或按业务需要处理像素数据。转换时需要Image Kit的PixelMap接口，示例工程的Native构建脚本在链接`libace_ndk.z.so`与`libace_napi.z.so`之外，额外链接`libpixelmap.so`。

采集接口要求上下文句柄指向目标页面的UI实例，且必须在发起采集前取得。上下文获取与复用限制见[管理上下文生命周期](ndk-ui-info-collect-tree.md#管理上下文生命周期)。示例工程通过页面上的[NodeContent](../reference/apis-arkui/js-apis-arkui-NodeContent.md)获取上下文，Native侧在其中挂载一个空节点，再用[OH_ArkUI_GetContextByNode()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_getcontextbynode)从该节点反查。

示例在Native侧挂载锚点节点，并从锚点节点反查上下文，实现如下。

<!-- @[ndk_image_anchor](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 采集接口需要目标页面的ArkUI上下文，而ArkTS中声明的节点不对外暴露上下文。
// 页面因此通过NodeContent挂载一个小的native节点，示例再从该节点反查上下文。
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
        // 节点未能挂载到页面内容中，此处直接释放，而不等待移除时释放。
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

// 从页面内容中移除锚点节点并销毁。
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

也可以由页面把[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)作为参数传给Native侧，通过[OH_ArkUI_GetContextFromNapiValue()](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue)转换为[ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md)。这条路径不需要挂载锚点节点，两条路径得到的是同一UI实例的句柄，按工程需要选择其一。下方GetContext只缓存首次获取的句柄，仅适用于单个UI实例。多窗口场景请参考[按UI实例缓存和清理句柄](ndk-ui-info-collect-tree.md#管理上下文生命周期)。

<!-- @[ui_change_event_context_cache](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 本示例仅缓存一个UI实例的上下文句柄。
// 监听多个UI实例时，应为每个UI实例分别缓存上下文句柄，并在页面退出时清理。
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

## 开发步骤

以ArkTS页面发起采集为例，按节点ID异步采集图片的流程如下图所示。Native侧从已挂载的锚点节点获取上下文句柄，提交节点ID数组和回调函数。请求受理后，ArkUI框架在目标UI实例的UI线程上回调一次。

![按节点ID异步采集图片的流程](figures/ndk-ui-info-collect-image-arch.png)

部分节点采集失败时，回调仍会收到结果集合。示例按节点ID逐项检查采集结果，将取出的PixelMap转换为ArkTS对象后释放对应的Native对象，最后销毁集合。各接口返回值的判断与处理以接口声明及[ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)为准。

1. 获取目标节点ID。

   先调用页面[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)的[getFrameNodeById](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getframenodebyid12)方法，根据组件id()设置的字符串标识查找目标组件，再调用该组件节点的[getUniqueId](../reference/apis-arkui/js-apis-arkui-frameNode.md#getuniqueid12)方法获取整数节点ID。

   节点ID只在节点存在期间有效，示例在每次采集前重新读取，不缓存。[getFrameNodeById](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getframenodebyid12)返回空表示该标识当前没有对应节点，此时应放弃本次采集，不要用无效值提交请求。

   <!-- @[ndk_image_node_id](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/ImagePage.ets) -->

   ``` TypeScript
   private nodeId(componentId: string): number {
     const node: FrameNode | null = this.getUIContext().getFrameNodeById(componentId);
     return node === null ? -1 : node.getUniqueId();
   }
   ```

2. 提交采集请求。

   提交时把节点ID数组和回调交给采集接口，由框架在目标UI实例的UI线程回调一次。示例把回调结果包装为Promise，页面侧按异步流程处理。

   以下代码块中的Arguments、ReadNodeIds、NumberProperty、ImageItem、ImageRequest、GetImageContext、IMAGE_ARG_COUNT、IMAGE_NODE_IDS_ARG、OnImages、nativeUi，以及页面代码中的failure、DOMAIN、TAG，均为示例工程自行实现的辅助函数、结构体或常量。

   <!-- @[ndk_image_collect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   // 页面调用的桥接入口：collectImages(nodeIds)。
   // 返回的Promise在请求受理后完成，结果包含受理结果与全部结果项。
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
       // 框架会在本函数返回前复制节点ID，request持有自己的副本，
       // 调用方可以立即释放数组。
       const auto code = OH_ArkUI_NativeModule_GetImagesByNodeIdAsync(context, request->nodeIds.data(),
           static_cast<uint32_t>(request->nodeIds.size()), OnImages, request);
       if (code != ARKUI_ERROR_CODE_NO_ERROR) {
           // 请求被拒绝：不会再收到回调，直接返回受理结果并结束。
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

3. 获取采集结果。

   回调在目标UI实例的UI线程执行，结果集合在回调中转移给应用，由应用负责取出与销毁。示例在回调内按请求顺序取出全部结果项，并在回调返回前完成清理。

   回调内需要处理以下三种情况：

   - collection为NULL表示本次请求没有可用的结果集合，此时直接按整体错误码处理，不要调用取出接口。
   - 取出的PixelMap在转换成ArkTS对象后立即释放，避免在回调中持有Native对象跨出本次回调。
   - 无论取出是否全部成功，回调结束前都销毁集合，释放未被取出的PixelMap。

   <!-- @[ndk_image_take_item](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   // 每个被受理的请求在UI线程执行一次：取出并转换全部结果项，
   // 返回前释放集合。
   void OnImages(ArkUI_ErrorCode overallError, OH_ArkUI_NativeModule_ImageCollection* collection, void* userData)
   {
       auto* request = static_cast<ImageRequest*>(userData);
       if (request == nullptr) {
           // 已无业务对象接收该结果：仍需销毁集合以释放其中的图片。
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
               // 集合为空表示本次请求没有产生任何结果项，无法取出。
               ArkUI_ErrorCode itemError = collection == nullptr ? overallError : ARKUI_ERROR_CODE_NO_ERROR;
               const ArkUI_ErrorCode takeError = collection == nullptr ? overallError :
                   OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId(collection, nodeId, &pixelmap, &itemError);
               napi_value item = ImageItem(env, nodeId, takeError, itemError, pixelmap);
               if (pixelmap != nullptr) {
                   // 取出时所有权已转移到此处，上面的转换已完成。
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

4. 页面展示采集结果。

   结果项被转换成ArkTS对象后交给页面渲染。示例的桥接结果包含受理结果、整体结果和结果项数组，其中受理结果表示请求是否被受理，整体结果表示这一批的总体结果，每个结果项包含节点ID、取出结果、单项错误码、像素尺寸和可选的PixelMap。

   <!-- @[ndk_image_result_type](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/types/libentry/Index.d.ts) -->

   ``` TypeScript
   export interface ImageItemResult {
     // 本结果项的节点ID。每个请求的节点ID都有一项，失败项也包含在内。
     nodeId: number;
     // 从集合中取出该项的结果。0表示取出成功。
     takeError: number;
     // 该节点图片的采集结果。非0表示该项没有图片。
     itemError: number;
     // 图片的像素尺寸。该项没有图片时这两个字段不存在。
     width?: number;
     height?: number;
     // 采集到的图片。示例在此不释放，对象由ArkTS持有。
     pixelMap?: image.PixelMap;
   }

   export interface ImageCollectionResult {
     // 请求的受理结果。非0表示请求被拒绝，没有任何结果项。
     submitError: number;
     // 回调上报的整体结果。部分失败时仍会返回全部结果项。
     // 请求被拒绝时不会执行回调，此处与submitError相同。
     overallError: number;
     items: ImageItemResult[];
   }
   ```

   页面在调用采集前读取节点ID，拿到结果后按请求顺序渲染每一项。示例用active标记页面是否仍然存在，页面退出后不再修改状态。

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

## 常见问题

以下问题覆盖图片尺寸、资源释放和页面退出后的回调处理，帮助区分采集结果与调用异常。

### 采集的图片尺寸与页面显示不一致

**问题现象**

Image节点采集到的图片尺寸远大于页面显示尺寸，或其他节点的图片尺寸与预期不符。

**可能原因**

采集Image或ImageSpan时，如果能获取源PixelMap，采集结果的像素尺寸由源PixelMap决定，与页面显示尺寸无关（示例源图为640×480，页面显示为96vp）。采用组件截图时，图片尺寸由实际截取的节点边界决定，详见[采集范围](#采集范围)。

**解决措施**

按源图尺寸处理业务。需要与显示尺寸一致时由应用自行缩放，不要用采集结果反推布局。

### 长时间采集后内存持续增长

**问题现象**

多次采集后应用内存持续增长，不会回落。

**可能原因**

只取了PixelMap而没有释放，或把结果集合跨回调保存而没有销毁。PixelMap与集合是两层所有权，只释放其中一层仍会保留另一层的内存。

**解决措施**

取出的PixelMap在转换或使用完成后调用[OH_PixelmapNative_Destroy()](../reference/apis-image-kit/capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放，回调结束前销毁集合，不要在页面状态中长期保存集合指针。

### 页面退出后仍收到回调

**问题现象**

采集过程中返回上一页，回调到达时访问页面状态导致异常。

**可能原因**

请求受理后，回调和桥接结果仍可能在页面退出之后到达。

**解决措施**

在页面生命周期中维护有效标记，结果到达时检查该标记，页面已退出时只做清理、不修改界面状态，并释放PixelMap、销毁结果集合。

### 采集图片耗时较长

**问题现象**

单次采集耗时明显长于预期，或个别节点迟迟没有返回结果。

**可能原因**

图片采集需要截取节点渲染内容并读取像素，属于耗时操作；节点越复杂、数量越多，耗时越长。

**解决措施**

按业务需要发起请求，不要对同一请求无限循环重试；处理完本次结果后再决定下一次操作。
