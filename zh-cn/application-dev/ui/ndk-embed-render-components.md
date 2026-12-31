# 构建渲染节点
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @wangyang2022-->
<!--Designer: @wangyang2022-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->


从API版本20开始，ArkUI开发框架针对NDK接口，提供了直接构建渲染节点的能力，包括节点树操作、属性设置及含动画的自定义绘制。开发者通过调用渲染节点相关能力，可以绕过[registerNodeCustomEvent](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#registernodecustomevent)的测量布局过程，直接对节点进行绘制并调整其大小和位置。

从API版本26.0.1开始，ArkUI开发框架对基于渲染节点开发的滚动类型组件提供了性能优化方案，开发者可以开启Dvsync开关，提高渲染节点在抛滑场景的流畅度。

从API版本26.1.0开始，ArkUI开发框架提供了接纳节点并补偿浮层位置的能力。当浮层锚点节点与承载它的组件分离，且两者之间存在纯渲染节点时，开发者可以接纳锚点节点，并补偿纯渲染节点树对浮层位置的影响。


- [渲染节点树操作相关的能力](#节点挂载与基础属性设置) ，例如[OH_ArkUI_RenderNodeUtils_AddRenderNode()](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_addrendernode)、[OH_ArkUI_RenderNodeUtils_AddChild()](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_addchild)等接口用于编辑渲染节点树的结构。仅类型为ARKUI_NODE_CUSTOM且无其他子节点的自定义节点能够挂载渲染节点，且最多挂载一个渲染节点。即渲染节点以子树形式挂载在类型为ARKUI_NODE_CUSTOM的叶子自定义节点上。

- [渲染节点属性设置的能力](#节点挂载与基础属性设置) ，详情请参考[函数](../reference/apis-arkui/capi-native-render-h.md#函数)，查看当前渲染节点支持的属性能力。

- [自定义绘制能力](#自定义绘制及动画)，参考[OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw()](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_setcontentmodifierondraw)及其相关接口，同时可以通过[OH_ArkUI_RenderNodeUtils_SetFloatPropertyValue()](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_setfloatpropertyvalue)这一类绑定在ContentModifier的接口对自定义绘制的内容进行动态修改。

- [使用Dvsync优化渲染节点性能](#使用dvsync优化渲染节点性能)，参考[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)接口打开Dvsync开关，提高抛滑场景下渲染节点的滚动流畅度。Dvsync的原理、功能以及使用限制请参考下文。

- [接纳节点并补偿浮层位置](#接纳节点并补偿浮层位置)，参考[OH_ArkUI_NativeModule_AdoptChildWithPolicy()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_adoptchildwithpolicy)及[OH_ArkUI_NativeModule_SetAdoptedChildOverlayPositionCompensation()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_setadoptedchildoverlaypositioncompensation)接口，接纳浮层锚点节点并补偿纯渲染节点树对浮层位置的影响。


## 节点挂载与基础属性设置

以下示例创建了一个渲染节点，并进行了基础的节点挂载和属性设置操作。

1. 按照[接入ArkTS页面](ndk-access-the-arkts-page.md)创建前置工程。

2. 创建渲染节点能力对象。
   <!-- @[Create_RenderNode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NativeRenderNodeSample/entry/src/main/cpp/NativeEntry.cpp) -->
   
   ``` C++
   std::shared_ptr<ArkUIBaseNode> CreateRenderNodeTreeExample(ArkUI_NativeNodeAPI_1 *nodeAPI)
   {
       auto rootNode = std::make_shared<ArkUIColumnNode>();
       rootNode->SetWidth(g_num300);
       rootNode->SetHeight(g_num600);
   
       auto column = std::make_shared<ArkUIColumnNode>();
       auto text = std::make_shared<ArkUITextNode>();
       text->SetTextContent("查看日志打印，确认renderNode上树情况");
       auto Custom = std::make_shared<ArkUICustomNode>();
   
       // 节点操作类测试
       // 测试挂载创建 result = 0
       auto rsNodeRoot = std::make_shared<ArkUIRenderNode>();
       auto rsNodeFirstChild = std::make_shared<ArkUIRenderNode>();
       auto rsNodeSecondChild = std::make_shared<ArkUIRenderNode>();
       auto rsNodeThirdChild = std::make_shared<ArkUIRenderNode>();
   
       // 测试挂载非custom节点 result = 401
       auto result = column->AddRenderNode(rsNodeRoot);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_NodeUtils_AddRenderNode test001 result=%{public}d", result);
   
       // 测试挂载正常挂载 result = 0
       result = Custom->AddRenderNode(rsNodeRoot);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_NodeUtils_AddRenderNode test002 result=%{public}d", result);
   
       // 测试挂载根节点重复挂载 result = 401
       result = Custom->AddRenderNode(rsNodeRoot);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_NodeUtils_AddRenderNode test003 result=%{public}d", result);
   
       // 测试移除根节点 result = 0
       result = Custom->RemoveRenderNode(rsNodeRoot);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_NodeUtils_RemoveRenderNode test001 result=%{public}d", result);
   
       // 测试再次挂载 result = 0
       result = Custom->AddRenderNode(rsNodeRoot);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_NodeUtils_AddRenderNode test004 result=%{public}d", result);
   
       // 测试挂载RenderNode result = 0, count = 0
       int32_t count = rsNodeRoot->GetChildrenCount();
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_GetChildrenCount test001 count=%{public}d", count);
   
       // 测试挂载RenderNode result = 0
       result = rsNodeRoot->AddChild(rsNodeFirstChild);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_AddChild test002 result=%{public}d", result);
   
       // 测试挂载RenderNode result = 0, count = 1
       count = rsNodeRoot->GetChildrenCount();
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_GetChildrenCount test002 count=%{public}d", count);
   
       // 测试挂载RenderNode result = 0
       result = rsNodeRoot->AddChild(rsNodeSecondChild);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_AddChild test003 result=%{public}d", result);
   
       // 测试挂载RenderNode result = 0, count = 2
       count = rsNodeRoot->GetChildrenCount();
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_GetChildrenCount test003 count=%{public}d", count);
   
       // 测试移除RenderNode result = 0
       result = rsNodeRoot->RemoveChild(rsNodeSecondChild);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_RemoveChild test001 result=%{public}d", result);
   
       // 测试移除RenderNode result = 0, count = 1
       count = rsNodeRoot->GetChildrenCount();
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_RemoveChild test002 count=%{public}d", count);
   
       // 测试标脏CustomNode result = 0, count = 1 pass
       result = Custom->Invalidate();
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_Invalidate test002 except-result=0 - %{public}d", result);
   
       // 初始异常值测试
       result = rsNodeRoot->SetSize(-1, 1);
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager", "error test001 count=106405-%{public}d", result);
   
       // 测试getChild getFirstChild getNextSibling getPreviousSibling insertAfterChild
       // 通过不同尺寸大小判断获取的子节点下标。
       rsNodeRoot->SetSize(300, 300); // 设置根节点为300的尺寸。
       rsNodeRoot->SetBackgroundColor(0xFFFFFFFF);
       rsNodeFirstChild->SetSize(g_num100, g_num100); // 设置第一个子节点为100的尺寸。
       rsNodeSecondChild->SetSize(200, 200);          // 设置第二个子节点为200的尺寸。
       rsNodeThirdChild->SetSize(250, 250);           // 设置第三个子节点为250的尺寸。
   
       rsNodeRoot->AddChild(rsNodeThirdChild);
       count = rsNodeRoot->GetChildrenCount();
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_AddChild test004 count=2-%{public}d", count);
   
       result = rsNodeRoot->InsertChildAfter(rsNodeSecondChild, rsNodeFirstChild);
       count = rsNodeRoot->GetChildrenCount();
       OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "Manager",
                    "OH_ArkUI_RenderNodeUtils_InsertChildAfter test001 count=3-%{public}d", count);
   
       Custom->SetWidth(g_num300);
       Custom->SetHeight(g_num600);
       column->AddChild(text);
       column->AddChild(Custom);
       rootNode->AddChild(column);
       return rootNode;
   }
   
   void SetBaseProperty(const std::shared_ptr<ArkUIBaseNode>& column, const std::shared_ptr<ArkUIRenderNode>& renderNode,
                        std::string textContent)
   {
       auto Custom = std::make_shared<ArkUICustomNode>();
       Custom->SetWidth(g_num100);
       Custom->SetHeight(g_num100);
       renderNode->SetSize(g_num150, g_num150);
       renderNode->SetBackgroundColor(0xFFFF00FF);
       auto result = Custom->AddRenderNode(renderNode);
       auto text = std::make_shared<ArkUITextNode>();
       text->SetTextContent(textContent);
       column->AddChild(text);
       column->AddChild(Custom);
   }
   ```

## 接纳节点并补偿浮层位置

从API版本26.1.0开始，当浮层锚点节点通过ArkUI节点树与承载它的组件分离，且两者之间存在纯渲染节点时，可以使用[OH_ArkUI_NativeModule_AdoptChildWithPolicy()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_adoptchildwithpolicy)接纳锚点节点，并用[OH_ArkUI_NativeModule_SetAdoptedChildOverlayPositionCompensation()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_setadoptedchildoverlaypositioncompensation)补偿纯渲染节点树对浮层位置的影响。被接纳节点不能已有父节点。位置补偿接口需要在接纳成功后调用，并且只能与[OH_ARKUI_NATIVE_MODULE_ADOPT_POLICY_OVERLAY_POSITION_FOLLOWS_ADOPT_PARENT_CHAIN](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_adoptpolicy)策略配合使用。

接口需要同时传入compensationOffset和compensationTransform。它们用于不同的坐标计算路径，不能将两者的结果相加：不需要处理旋转、缩放等变换的偏移计算使用compensationOffset；需要考虑图形变换的坐标计算使用compensationTransform变换坐标点。计算补偿时，遍历接纳父节点与被接纳节点之间的纯渲染节点。设第i个节点bounds左上角的位置为（x_i, y_i），节点自身translate为(t_i^x, t_i^y)，则compensationOffset为这些偏移量的累计值：

```text
offsetX = Σ (x_i + t_i^x)
offsetY = Σ (y_i + t_i^y)
```

compensationTransform是这些节点完整变换矩阵按渲染节点树层级组合后的结果。它包含bounds位置、translate、旋转、缩放、倾斜、透视及pivot对变换的影响。计算矩阵时需将节点位置纳入矩阵，不能只组合旋转和缩放部分。若使用列向量表示点，外层节点矩阵为M0、内层节点矩阵为M1，累计矩阵为`M0 × M1 × ... × Mn`，即先应用最内层节点矩阵，再向外依次应用各层矩阵。

ArkUI_PointF的偏移量单位为px。节点的位置或变换发生变化时，需要重新计算并设置补偿。若接纳链上有多个接纳边界，应针对每个边界分别计算该边界之间纯渲染节点的累计补偿。

以下示例以三层纯渲染节点为例。为便于演示，三层节点只设置位置和缩放，pivot均为(0, 0)，不设置旋转、倾斜和透视。最外层位置为(10, 20)、缩放为2；中间层位置为(30, 40)、缩放为0.5；最内层位置为(5, 6)、缩放为1。偏移量为三层的位置之和(45, 66)。每层矩阵按`T(x, y) × S(sx, sy)`构造，累计矩阵按`M0 × M1 × M2`计算。结果缩放为1，平移为(75, 106)。

<!-- @[Adopt_With_Policy_Node](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NativeRenderNodeSample/entry/src/main/cpp/NativeEntry.cpp) -->

```c
ArkUI_Matrix4ScaleOptions *scale = OH_ArkUI_Matrix4ScaleOptions_Create();
ArkUI_Matrix4TranslationOptions *translation = OH_ArkUI_Matrix4TranslationOptions_Create();

ArkUI_Matrix4 *outer = OH_ArkUI_Matrix4_CreateIdentity();
OH_ArkUI_Matrix4ScaleOptions_SetX(scale, 2.0f);
OH_ArkUI_Matrix4ScaleOptions_SetY(scale, 2.0f);
OH_ArkUI_Matrix4_Scale(outer, scale);
OH_ArkUI_Matrix4TranslationOptions_SetX(translation, 10.0f);
OH_ArkUI_Matrix4TranslationOptions_SetY(translation, 20.0f);
OH_ArkUI_Matrix4_Translate(outer, translation);

ArkUI_Matrix4 *middle = OH_ArkUI_Matrix4_CreateIdentity();
OH_ArkUI_Matrix4ScaleOptions_SetX(scale, 0.5f);
OH_ArkUI_Matrix4ScaleOptions_SetY(scale, 0.5f);
OH_ArkUI_Matrix4_Scale(middle, scale);
OH_ArkUI_Matrix4TranslationOptions_SetX(translation, 30.0f);
OH_ArkUI_Matrix4TranslationOptions_SetY(translation, 40.0f);
OH_ArkUI_Matrix4_Translate(middle, translation);

ArkUI_Matrix4 *inner = OH_ArkUI_Matrix4_CreateIdentity();
OH_ArkUI_Matrix4ScaleOptions_SetX(scale, 1.0f);
OH_ArkUI_Matrix4ScaleOptions_SetY(scale, 1.0f);
OH_ArkUI_Matrix4_Scale(inner, scale);
OH_ArkUI_Matrix4TranslationOptions_SetX(translation, 5.0f);
OH_ArkUI_Matrix4TranslationOptions_SetY(translation, 6.0f);
OH_ArkUI_Matrix4_Translate(inner, translation);

// Combine(oriMatrix, anotherMatrix) 按 anotherMatrix * oriMatrix 合并。
OH_ArkUI_Matrix4_Combine(inner, middle);
OH_ArkUI_Matrix4_Combine(inner, outer);

ArkUI_PointF compensationOffset = { .x = 45.0f, .y = 66.0f };
ArkUI_Matrix4 *compensationTransform = inner;

int32_t result = OH_ArkUI_NativeModule_AdoptChildWithPolicy(
    parentNode, overlayAnchorNode,
    OH_ARKUI_NATIVE_MODULE_ADOPT_POLICY_OVERLAY_POSITION_FOLLOWS_ADOPT_PARENT_CHAIN);
if (result == ARKUI_ERROR_CODE_NO_ERROR && compensationTransform != nullptr) {
    result = OH_ArkUI_NativeModule_SetAdoptedChildOverlayPositionCompensation(
        overlayAnchorNode, &compensationOffset, compensationTransform);
}
OH_ArkUI_Matrix4_Dispose(compensationTransform);
OH_ArkUI_Matrix4_Dispose(outer);
OH_ArkUI_Matrix4_Dispose(middle);
OH_ArkUI_Matrix4ScaleOptions_Dispose(scale);
OH_ArkUI_Matrix4TranslationOptions_Dispose(translation);
```


## 自定义绘制及动画

以下示例创建了一个渲染节点，调用自定义绘制能力并附加动画功能。

1. 按照[接入ArkTS页面](ndk-access-the-arkts-page.md)创建前置工程。

2. 创建渲染节点能力对象。调用createRenderNodeCustomDrawExample时，需要在NodeContent对象后额外传入UIContext对象（例如this.getUIContext()），用于执行动画。
   <!-- @[CustomDraw_RenderNode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NativeRenderNodeSample/entry/src/main/cpp/NativeEntry.cpp) -->
   
   ``` C++
   std::shared_ptr<ArkUIRenderNode> saveRender = nullptr;
   
    std::shared_ptr<ArkUIBaseNode> testRenderNodeCustom(ArkUI_NativeNodeAPI_1 *nodeAPI, ArkUI_ContextHandle context)
   {
       auto scroll = std::make_shared<ArkUIScrollNode>();
       scroll->SetWidth(g_contentWidth);
       scroll->SetHeight(g_contentHeight);
       scroll->SetBackgroundColor(0xff00F100);
   
       auto column = std::make_shared<ArkUIColumnNode>();
       column->SetWidth(g_contentWidth);
       column->SetHeight(g_contentHeight);
       auto text = std::make_shared<ArkUITextNode>();
       text->SetTextContent("RenderNode 自定义绘制示例");
       text->SetWidth(g_num100);
       text->SetHeight(g_num100);
   
       auto Custom = std::make_shared<ArkUICustomNode>();
       Custom->SetWidth(g_num100);
       Custom->SetHeight(g_num100);
       column->AddChild(text);
       column->AddChild(Custom);
       // createRenderNode
       auto renderNode = std::make_shared<ArkUIRenderNode>();
       // 用于保存sharedPtr不被销毁。
       saveRender = renderNode;
       Custom->AddRenderNode(renderNode);
       renderNode->SetSize(g_num300, g_num300);
       renderNode->SetBackgroundColor(0xFFFFFFFF);
       // 标记实际动画可能会执行的脏区，确保包含实际绘制范围。
       renderNode->SetDrawRegion(0, 0, g_numBigSize, g_numBigSize);
   
       // 创建modifier
       renderNode->CreateContentModifier();
       // 关联modifier和property
       renderNode->CreateOrSetFloatAnimatableProperty(g_numBigSize);
       renderNode->CreateOrSetVector2AnimatableProperty(g_numBigSize, g_numBigSize);
       renderNode->CreateOrSetColorAnimatableProperty(0xFFFF11FF);
       // setDrawFunc
       renderNode->SetContentModifierOnDraw(renderNode.get(), [](ArkUI_DrawContext *context, void *userData) {
           ArkUIRenderNode *renderNode = (ArkUIRenderNode *)userData;
           float width = 0;
           float height = 0;
           uint32_t color = 0;
           int32_t NUM_3 = 3;
           int32_t NUM_4 = 4;
           renderNode->GetVector2AnimatableProperty(&width, &height);
           renderNode->GetColorAnimatableProperty(&color);
           auto *canvas1 = OH_ArkUI_DrawContext_GetCanvas(context);
           // 下面使用drawing接口进行自定义绘制。
           OH_Drawing_Canvas *canvas = reinterpret_cast<OH_Drawing_Canvas *>(canvas1);
           auto path = OH_Drawing_PathCreate();
           OH_Drawing_PathMoveTo(path, width / NUM_4, height / NUM_4);
           OH_Drawing_PathLineTo(path, width * NUM_3 / NUM_4, height / NUM_4);
           OH_Drawing_PathLineTo(path, width * NUM_3 / NUM_4, height * NUM_3 / NUM_4);
           OH_Drawing_PathLineTo(path, width / NUM_4, height * NUM_3 / NUM_4);
           OH_Drawing_PathLineTo(path, width / NUM_4, height / NUM_4);
           OH_Drawing_PathClose(path);
   
           auto pen = OH_Drawing_PenCreate();
           OH_Drawing_PenSetWidth(pen, 10); // 设置10px的画笔粗细。
           OH_Drawing_PenSetColor(pen, color);
           OH_Drawing_CanvasAttachPen(canvas, pen);
           OH_Drawing_CanvasDrawPath(canvas, path);
           // 绘制完成后分离画笔并销毁图形对象，避免每次绘制都产生内存泄漏。
           OH_Drawing_CanvasDetachPen(canvas);
           OH_Drawing_PenDestroy(pen);
           OH_Drawing_PathDestroy(path);
       });
   
       // 用户自定义参数
       // animateTo中会同步调用update回调，回调结构体可直接使用栈上对象，无需手动释放。
       ArkUI_ContextCallback update = {};
       update.userData = renderNode.get();
       update.callback = [](void *user) {
           ArkUIRenderNode *renderNode = (ArkUIRenderNode *)user;
           renderNode->CreateOrSetFloatAnimatableProperty(g_num100);
           renderNode->CreateOrSetVector2AnimatableProperty(g_num100, g_num100);
           renderNode->CreateOrSetColorAnimatableProperty(0xFF0011FF);
       };
       // 执行对应的动画
       ArkUI_NativeAnimateAPI_1 *animateApi = nullptr;
       OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_ANIMATE, ArkUI_NativeAnimateAPI_1, animateApi);
   
       // 动画完成回调结构体同样使用栈上对象，由框架按值拷贝保存。
       ArkUI_AnimateCompleteCallback completeCallback = {};
       completeCallback.userData = renderNode.get();
       completeCallback.type = ARKUI_FINISH_CALLBACK_REMOVED;
       completeCallback.callback = [](void *userData) {
           ArkUIRenderNode *renderNode = (ArkUIRenderNode *)userData;
           renderNode->CreateOrSetFloatAnimatableProperty(g_numBigSize);
           renderNode->CreateOrSetVector2AnimatableProperty(g_numBigSize, g_numBigSize);
           renderNode->CreateOrSetColorAnimatableProperty(0xFF0011FF);
       };
   
       ArkUI_AnimateOption *option = OH_ArkUI_AnimateOption_Create();
       OH_ArkUI_AnimateOption_SetDuration(option, 2000); // 设置2000ms的动画播放时长。
       OH_ArkUI_AnimateOption_SetCurve(option, ARKUI_CURVE_EASE);
       OH_ArkUI_AnimateOption_SetIterations(option, 1);
       OH_ArkUI_AnimateOption_SetPlayMode(option, ARKUI_ANIMATION_PLAY_MODE_REVERSE);
       animateApi->animateTo(context, option, &update, &completeCallback);
       // ArkUI_AnimateOption为堆上对象，animateTo执行完成后需要销毁以释放内存。
       OH_ArkUI_AnimateOption_Dispose(option);
       option = nullptr;
   
       scroll->AddChild(column);
       return scroll;
   }
   
   // ...
   
   napi_value CreateRenderNodeCustomDrawExample(napi_env env, napi_callback_info info)
   {
       size_t argc = 2;
       napi_value args[2] = {nullptr, nullptr};
       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);
       // 获取ArkTS侧组件挂载点。
       ArkUI_NodeContentHandle contentHandle;
       int32_t result = OH_ArkUI_GetNodeContentFromNapiValue(env, args[0], &contentHandle);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           return nullptr;
       }
   
       // 获取上下文对象指针。
       if (!g_contextHandle) {
           result = OH_ArkUI_GetContextFromNapiValue(env, args[1], &g_contextHandle);
           if (result != ARKUI_ERROR_CODE_NO_ERROR) {
               g_contextHandle = nullptr;
               return nullptr;
           }
       }
   
       // 创建Native侧组件树根节点。
       auto scrollNode = std::make_shared<ArkUIScrollNode>();
       // 将Native侧组件树根节点挂载到UI主树上。
       result = OH_ArkUI_NodeContent_AddNode(contentHandle, scrollNode->GetHandle());
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           OH_LOG_ERROR(LOG_APP, "OH_ArkUI_NodeContent_AddNode Failed %{public}d", result);
           return nullptr;
       }
       // 保存Native侧组件树。
       g_nodeMap[contentHandle] = scrollNode;
       auto columnNode = testRenderNodeCustom(NativeModuleInstance::GetInstance()->GetNativeNodeAPI(), g_contextHandle);
       scrollNode->AddChild(columnNode);
       return nullptr;
   }
   ```

3. 资源释放说明：
   - 通过[OH_ArkUI_AnimateOption_Create()](../reference/apis-arkui/capi-native-animate-h.md#oh_arkui_animateoption_create)创建的动画参数对象为堆上对象，在animateTo执行完成后需要调用[OH_ArkUI_AnimateOption_Dispose()](../reference/apis-arkui/capi-native-animate-h.md#oh_arkui_animateoption_dispose)销毁，否则会造成内存泄漏。
   - ArkUI_ContextCallback与ArkUI_AnimateCompleteCallback为普通结构体，animateTo执行时由框架按值拷贝保存，可以直接定义为栈上对象，无需手动释放。
   - 在SetContentModifierOnDraw()的自定义绘制回调中，每次绘制都会创建OH_Drawing_Path()与OH_Drawing_Pen()对象，绘制完成后需要调用OH_Drawing_CanvasDetachPen()、OH_Drawing_PenDestroy()、OH_Drawing_PathDestroy()释放，否则会随绘制次数持续泄漏。
   - 页面退出时，ArkTS侧在aboutToDisappear中调用disposeNodeTree，通过[OH_ArkUI_NodeContent_RemoveNode()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodecontent_removenode)将Native侧组件树从UI主树上卸载，并释放保存渲染节点的全局引用，使其随组件树一起销毁。

## 混排挂载原生组件与渲染节点

从API版本22开始，开发者可以高效地混排挂载原生组件与渲染节点。具体操作为：获取原生组件对应的渲染节点，并将其挂载至非原生组件的渲染节点下，从而实现原生组件的渲染节点与非原生组件的渲染节点混排。

进行混排挂载前，需要对原生组件进行接纳操作。父节点接纳目标子节点后，子节点会成为父节点的附属节点，只有附属节点能够获取渲染节点，并将这个渲染节点挂载至渲染节点树的其他位置上。

### 接纳子节点为附属节点

满足以下任一条件的节点，可以作为[OH_ArkUI_NativeModule_AdoptChild()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_adoptchild)接口中的父节点接纳其他节点：
1. 父节点是C-API侧创建的命令式节点。
2. 父节点是ArkTS侧创建的命令式节点。

满足以下任一条件的节点，可以作为OH_ArkUI_NativeModule_AdoptChild()接口中的子节点被其他父节点接纳：
1. 子节点是C-API侧创建的命令式节点。
2. 子节点是ArkTS侧创建的命令式节点。
3. 子节点是BuilderNode下的根节点。

子节点被接纳为附属节点后，不允许再作为常规子节点挂载至其他节点，否则会抛出相应的错误码。但允许该子节点被其他父节点再次接纳，此时该子节点将会成为其他父节点的新附属节点。被接纳的子节点不是其父节点的真实子节点，不在子组件查询接口的查询范围，也不支持像常规子节点那样被操作，同时不接受父节点的测量布局和事件传递，仅接收父节点的[生命周期](../application-models/uiability-lifecycle.md#概述)传递。

### 获取附属节点的渲染节点

节点处于被接纳的附属节点状态下，允许调用[OH_ArkUI_RenderNodeUtils_GetRenderNode()](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_getrendernode)获取它对应的RenderNode。

调用[ArkUI_NativeNodeAPI_1](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md)的[disposeNode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#disposenode)接口主动销毁父节点时，需要额外调用[OH_ArkUI_RenderNodeUtils_DisposeNode()](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_disposenode)释放该渲染节点，否则会发生内存泄漏。


### 操作来自附属节点的渲染节点

从被接纳的附属节点中获取渲染节点后，即可使用该渲染节点进行布局，约束与限制如下：
1. 将来自附属节点的渲染节点挂载至其他渲染节点下。

   来自附属节点的渲染节点只能作为子节点挂载至其他渲染节点下，或者从其他渲染节点下取消挂载，除此之外的任何操作都会执行失败并返回错误码。完成渲染节点挂载后，附属节点将会被绘制在该渲染节点对应的目标位置上。

2. 附属节点的渲染节点依赖离屏挂载状态。

   离屏挂载指子节点被接纳为附属节点后所处的挂载状态：该节点不再是任何父节点的真实子节点，不参与常规组件树的挂载，也不接受父节点的测量布局和事件传递，其对应的渲染节点由开发者在渲染节点树上单独挂载并绘制。

   如果该附属节点被它的父节点调用[OH_ArkUI_NativeModule_RemoveAdoptedChild()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_removeadoptedchild)接口取消离屏挂载状态，那么该渲染节点也会随之一同从渲染节点树上被移除。

3. 来自附属节点的渲染节点，如果它对应的附属节点已不处于离屏挂载状态，不允许重新将它挂载至其他渲染节点上。

### 创建并接纳Web组件以实现混排挂载

在进行如下代码开发前，请参考[接入ArkTS页面](ndk-access-the-arkts-page.md)，创建前置工程。

<!--RP1-->
完整示例请参考[native_render_node_sample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/NativeRenderNodeSample)。
<!--RP1End-->

1. NDK初始化组件环境，并创建对应的渲染节点根节点。

   <!-- @[Create_RootNode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NativeRenderNodeSample/entry/src/main/cpp/NativeEntry.cpp) -->        
   
   ``` C++
   
   std::shared_ptr<ArkUIBaseNode> custom_ = nullptr;
   std::shared_ptr<ArkUIRenderNode> render_ = nullptr;
   
   std::shared_ptr<ArkUIBaseNode> testGetRenderNodeDemo()
   {
       auto scroll = std::make_shared<ArkUIScrollNode>();
       scroll->SetWidth(g_contentWidth);
       scroll->SetHeight(g_contentHeight);
       scroll->SetBackgroundColor(0xff00F100);
   
       auto column = std::make_shared<ArkUIColumnNode>();
       column->SetWidth(g_contentWidth);
       column->SetHeight(g_contentHeight);
       auto text = std::make_shared<ArkUITextNode>();
       text->SetTextContent("挂载从frameNode获取的renderNode示例，点击下方挂载按钮");
       text->SetWidth(g_num300);
       text->SetHeight(g_num100);
   
       auto Custom = std::make_shared<ArkUICustomNode>();
       Custom->SetWidth(g_contentWidth);
       Custom->SetHeight(g_num100);
       column->AddChild(text);
       column->AddChild(Custom);
       custom_ = Custom;
       
       // 布置可挂载环境，将renderNode作为Custom的根节点挂载。
       auto renderNode = std::make_shared<ArkUIRenderNode>();
       Custom->AddRenderNode(renderNode);
       renderNode->SetSize(g_num300, g_num300);
       render_ = renderNode;
   
       scroll->AddChild(column);
       return scroll;
   }
   
   napi_value CreateRenderNodeGetNodeExample(napi_env env, napi_callback_info info)
   {
       size_t argc = 2;
       napi_value args[2] = {nullptr, nullptr};
       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);
       // 获取ArkTS侧组件挂载点。
       ArkUI_NodeContentHandle contentHandle;
       int32_t result = OH_ArkUI_GetNodeContentFromNapiValue(env, args[0], &contentHandle);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           return nullptr;
       }
   
       // 创建Native侧组件树根节点。
       auto scrollNode = std::make_shared<ArkUIScrollNode>();
       // 将Native侧组件树根节点挂载到UI主树上。
       result = OH_ArkUI_NodeContent_AddNode(contentHandle, scrollNode->GetHandle());
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           OH_LOG_ERROR(LOG_APP, "OH_ArkUI_NodeContent_AddNode Failed %{public}d", result);
           return nullptr;
       }
       // 保存Native侧组件树。
       g_nodeMap[contentHandle] = scrollNode;
       auto rootNode = testGetRenderNodeDemo();
       scrollNode->AddChild(rootNode);
       return nullptr;
   }
   ```

2. ArkTS侧创建节点并传递该节点至C-API。

   <!-- @[Create_Node](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NativeRenderNodeSample/entry/src/main/ets/pages/GetNode.ets) -->        
   
   ``` TypeScript
   
   import { BuilderNode, FrameNode, NodeContent, NodeController, typeNode } from '@kit.ArkUI';
   import entry from 'libentry.so';
   import { webview } from '@kit.ArkWeb';
   
   // 定义传递参数的接口
   interface ParamsInterface {
     text: string;
   }
   class MyNodeController extends NodeController {
     private imperativeNode: FrameNode | null = null;
     public rootNode: typeNode.Column |null = null;
     private buildNode: FrameNode | null = null;
   
     makeNode(uiContext: UIContext): FrameNode {
       this.rootNode = typeNode.createNode(uiContext, 'Column');
   
       this.imperativeNode = new FrameNode(uiContext);
       this.rootNode?.appendChild(this.imperativeNode);
       return this.rootNode;
     }
   
     adoptNode(uiContext:UIContext, message:string):void {
       let buildNode = new BuilderNode<[ParamsInterface]>(uiContext);
       // 创建节点树
       buildNode.build(wrapBuilder<[ParamsInterface]>(buildText), {
         text: message
       }, { nestingBuilderSupported: true });
       this.buildNode = buildNode.getFrameNode();
       entry.adopt(buildNode);
     }
     removeAdoptedNode(): void {
       entry.removeAdopt();
     }
   }
   
   @Builder
   function buildTextWithFunc() {
     Web({ src: 'https://www.example.com', controller: new webview.WebviewController() })
   }
   
   @Builder
   function buildText(params: ParamsInterface) {
     Column() {
       buildTextWithFunc()
     }
   }
   
   @Component
   struct CAPIComponent {
     private rootSlot = new NodeContent();
   
     aboutToAppear(): void {
       entry.createRenderNodeGetNodeExample(this.rootSlot, this.getUIContext())
     }
   
     aboutToDisappear(): void {
       // 页面销毁前释放已创建的Native组件。
       entry.disposeNodeTree(this.rootSlot)
     }
   
     build() {
       Column() {
         // Native组件挂载点。
         ContentSlot(this.rootSlot)
       }
     }
   }
   
   @Entry
   @Component
   struct Index {
     @State isShow: boolean = false;
     @State isAdopt: boolean = false;
     @State message: string = 'CreateNodeTree';
     @State adoptmsg: string = 'adopt web component';
   
     private myNodeController: MyNodeController = new MyNodeController();
     build() {
       Flex() {
         Column() {
           Text('create CustomDrawNode，')
             .fontSize(18)
             .fontWeight(FontWeight.Bold)
           Button(this.message)
             .onClick(() => {
               this.isShow = !this.isShow;
             })
           if (this.isShow) {
             CAPIComponent()
   
             Button(this.adoptmsg)
               .onClick(() => {
                 if (this.isAdopt) {
                   this.myNodeController.removeAdoptedNode();
                   this.adoptmsg = 'adopt web component';
                 } else {
                   this.myNodeController.adoptNode(this.getUIContext(),this.message);
                   this.adoptmsg = 'remove adopt web';
                 }
                 this.isAdopt = !this.isAdopt;
               })
   
             NodeContainer(this.myNodeController)
           }
         }.width('100%')
       }.width('100%')
     }
   }
   ```

3. C-API侧获取该节点，接纳节点并获取对应的渲染节点。

   <!-- @[Adopt_Node](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NativeRenderNodeSample/entry/src/main/cpp/NativeEntry.cpp) -->        
   
   ``` C++
   
   napi_value Adopt(napi_env env, napi_callback_info info)
   {
       size_t argc = 1;
       napi_value args[1] = {nullptr};
       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);
       // 获取ArkTS侧节点句柄。
       int32_t result = OH_ArkUI_GetNodeHandleFromNapiValue(env, args[0], &nodeHandle_);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           return nullptr;
       }
       result = OH_ArkUI_NativeModule_AdoptChild(custom_->GetHandle(), nodeHandle_);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           return nullptr;
       }
       result = OH_ArkUI_RenderNodeUtils_GetRenderNode(nodeHandle_, &renderHandle_);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           OH_ArkUI_NativeModule_RemoveAdoptedChild(custom_->GetHandle(), nodeHandle_);
           return nullptr;
       }
       result = OH_ArkUI_RenderNodeUtils_AddChild(render_->GetHandle(), renderHandle_);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           OH_ArkUI_RenderNodeUtils_DisposeNode(renderHandle_);
           renderHandle_ = nullptr;
           OH_ArkUI_NativeModule_RemoveAdoptedChild(custom_->GetHandle(), nodeHandle_);
           return nullptr;
       }
       return nullptr;
   }
   ```

4. C-API侧解除已被接纳节点的接纳状态，释放其对应的渲染节点。

   <!-- @[Remove_Adopt_Node](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NativeRenderNodeSample/entry/src/main/cpp/NativeEntry.cpp) -->       
   
   ``` C++
   
   napi_value RemoveAdopt(napi_env env, napi_callback_info info)
   {
       int32_t result = OH_ArkUI_NativeModule_RemoveAdoptedChild(custom_->GetHandle(), nodeHandle_);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           return nullptr;
       }
       // 解除节点的接纳状态后，需要额外调用OH_ArkUI_RenderNodeUtils_DisposeNode释放对应的渲染节点，否则会导致内存泄漏。
       result = OH_ArkUI_RenderNodeUtils_DisposeNode(renderHandle_);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           return nullptr;
       }
       nodeHandle_ = nullptr;
       renderHandle_ = nullptr;
       return nullptr;
   }
   ```

## 使用Dvsync优化渲染节点性能

从API版本26.0.1开始，开发者在开发滚动类型自定义组件时，能够通过[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)打开Dvsync开关，对渲染节点的抛滑场景进行插帧，提高抛滑的滚动流畅度。

Dvsync是Decoupled Vsync的缩写，表示一种与硬件Vsync解耦的帧时序管理策略。开发者可以通过[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)开启Dvsync，开启后系统会更及时地响应Vsync请求并更频繁地执行渲染任务，帮助减少掉帧，改善动画的流畅度。

当前Dvsync仅用于渲染节点的抛滑场景。在其他场景通过[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)开启Dvsync开关，Dvsync不会生效，请勿在非渲染节点抛滑场景开启Dvsync。使用Dvsync前，请确认当前应用和窗口满足以下条件，使用过程中不满足以下条件会自动关闭，需要重新调用接口开启Dvsync。

| 检查项 | 规则 |
| --- | --- |
| 窗口状态 | 只有前台应用可以开启Dvsync。应用退到后台后，Dvsync会自动关闭。 |
| 窗口焦点 | 开启Dvsync的窗口失去焦点后，Dvsync会自动关闭。 |

<!--RP2--><!--RP2End-->
