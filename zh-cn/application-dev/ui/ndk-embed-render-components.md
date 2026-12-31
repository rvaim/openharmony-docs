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


- [渲染节点树操作相关的能力](#节点挂载与基础属性设置) ，例如[OH_ArkUI_RenderNodeUtils_AddRenderNode](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_addrendernode)、[OH_ArkUI_RenderNodeUtils_AddChild](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_addchild)等接口用于编辑渲染节点树的结构。仅类型为ARKUI_NODE_CUSTOM且无其他子节点的自定义节点能够挂载渲染节点，且最多挂载一个渲染节点。即渲染节点以子树形式挂载在类型为ARKUI_NODE_CUSTOM的叶子自定义节点上。

- [渲染节点属性设置的能力](#节点挂载与基础属性设置) ，详情请参考[函数](../reference/apis-arkui/capi-native-render-h.md#函数)，查看当前渲染节点支持的属性能力。

- [自定义绘制能力](#自定义绘制及动画)，参考[OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_setcontentmodifierondraw)及其相关接口，同时可以通过[OH_ArkUI_RenderNodeUtils_SetFloatPropertyValue](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_setfloatpropertyvalue)这一类绑定在ContentModifier的接口对自定义绘制的内容进行动态修改。

- [使用Dvsync优化渲染节点性能](#使用dvsync优化渲染节点性能)，参考[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)接口打开Dvsync开关，提高抛滑场景下渲染节点的滚动流畅度。Dvsync的原理、功能以及使用限制请参考下文。

- [接纳节点并补偿浮层位置](#接纳节点并补偿浮层位置)，参考[OH_ArkUI_NativeModule_AdoptChildWithPolicy()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_adoptchildwithpolicy)及[OH_ArkUI_NativeModule_SetAdoptedChildOverlayPositionCompensation()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_setadoptedchildoverlaypositioncompensation)接口，接纳浮层锚点节点并补偿纯渲染节点树对浮层位置的影响。


## 节点挂载与基础属性设置

以下示例创建了一个渲染节点，并进行了基础的节点挂载和属性设置操作。

1. 按照[接入ArkTS页面](ndk-access-the-arkts-page.md)创建前置工程。

2. 创建渲染节点能力对象。
   ```c
   // NativeEntry.cpp
   // 自定义容器组件示例。
   #include <arkui/native_animate.h>
   #include <arkui/native_render.h>
   #include <arkui/native_type.h>
   #include <arkui/native_node_napi.h>
   #include <bits/alltypes.h>
   
   #include <string>
   
   #include <arkui/native_interface.h>
   #include <arkui/native_node.h>
   #include <native_drawing/drawing_canvas.h>
   #include <native_drawing/drawing_color.h>
   #include <native_drawing/drawing_path.h>
   #include <native_drawing/drawing_pen.h>
   
   #include "ArkUINode.h"
   #include "NativeEntry.h"
   
   std::shared_ptr<ArkUIBaseNode> testRenderNode(ArkUI_NativeNodeAPI_1 *nodeAPI) {
       // 创建NDK原有容器逻辑。
       ArkUI_NodeHandle scroll = nodeAPI->createNode(ARKUI_NODE_SCROLL);
       ArkUI_NumberValue valueWidth[] = {400};
       ArkUI_AttributeItem itemWidth = {valueWidth, sizeof(valueWidth) / sizeof(ArkUI_NumberValue)};
       nodeAPI->setAttribute(scroll, NODE_WIDTH, &itemWidth);
       ArkUI_NumberValue valueHeight[] = {600};
       ArkUI_AttributeItem itemHeight = {valueHeight, sizeof(valueHeight) / sizeof(ArkUI_NumberValue)};
       nodeAPI->setAttribute(scroll, NODE_HEIGHT, &itemHeight);
       ArkUI_NodeHandle column = nodeAPI->createNode(ARKUI_NODE_COLUMN);
       nodeAPI->setAttribute(column, NODE_WIDTH, &itemWidth);
       nodeAPI->setAttribute(column, NODE_HEIGHT, &itemHeight);
       ArkUI_NodeHandle text = nodeAPI->createNode(ARKUI_NODE_TEXT);
       ArkUI_AttributeItem content = {.string = "黄色背景是C-API页面"};
       nodeAPI->setAttribute(text, NODE_TEXT_CONTENT, &content);
       nodeAPI->addChild(column, text);
   
       // 创建RenderNode容器 -- NDK侧的Custom组件。
       ArkUI_NodeHandle Custom = nodeAPI->createNode(ARKUI_NODE_CUSTOM);
       valueWidth[0].f32 = 400;
       nodeAPI->setAttribute(Custom, NODE_WIDTH, &itemWidth);
       nodeAPI->setAttribute(Custom, NODE_HEIGHT, &itemHeight);
       nodeAPI->addChild(column, Custom);
   
       // 节点操作类接口 创建 - 挂载 - 构建树。
       // 创建部分。
       auto renderRootNode = OH_ArkUI_RenderNodeUtils_CreateNode();
       auto firstChildRenderNode = OH_ArkUI_RenderNodeUtils_CreateNode();
       auto secondChildRenderNode = OH_ArkUI_RenderNodeUtils_CreateNode();
       auto thirdChildRenderNode = OH_ArkUI_RenderNodeUtils_CreateNode();
   
       auto result = OH_ArkUI_RenderNodeUtils_AddRenderNode(Custom, renderRootNode);
       if (result != ARKUI_ERROR_CODE_NO_ERROR) {
           // 通过错误码判断根节点是否挂载成功。
           return std::make_shared<ArkUINode>(scroll);
       }
       
       OH_ArkUI_RenderNodeUtils_AddChild(renderRootNode, firstChildRenderNode);
       OH_ArkUI_RenderNodeUtils_AddChild(renderRootNode, secondChildRenderNode);
       OH_ArkUI_RenderNodeUtils_AddChild(renderRootNode, thirdChildRenderNode);
       
       // 设置节点尺寸与位置。
       OH_ArkUI_RenderNodeUtils_SetSize(renderRootNode, 500, 500);
       OH_ArkUI_RenderNodeUtils_SetSize(firstChildRenderNode, 120, 120);
       OH_ArkUI_RenderNodeUtils_SetSize(secondChildRenderNode, 120, 120);
       OH_ArkUI_RenderNodeUtils_SetSize(thirdChildRenderNode, 120, 120);
   
       OH_ArkUI_RenderNodeUtils_SetPosition(renderRootNode, 300, 100);
       OH_ArkUI_RenderNodeUtils_SetPosition(firstChildRenderNode, 0, 0);
       OH_ArkUI_RenderNodeUtils_SetPosition(secondChildRenderNode, 140, 140);
       OH_ArkUI_RenderNodeUtils_SetPosition(thirdChildRenderNode, 280, 280);
       
       // 设置颜色，方便通过颜色观察到节点的显示范围。
       OH_ArkUI_RenderNodeUtils_SetBackgroundColor(renderRootNode, 0xFFFFFFFF);
       OH_ArkUI_RenderNodeUtils_SetBackgroundColor(firstChildRenderNode, 0xFFFF0000); // R
       OH_ArkUI_RenderNodeUtils_SetBackgroundColor(secondChildRenderNode, 0xFF00FF00); // G
       OH_ArkUI_RenderNodeUtils_SetBackgroundColor(thirdChildRenderNode, 0xFF0000FF); // B
       
       // 简单的属性设置示例。
       OH_ArkUI_RenderNodeUtils_SetRotation(secondChildRenderNode, 45, 45, 0); // xy轴旋转45度，z轴旋转0度
   
       // 边框属性实例。
       auto styleOption = OH_ArkUI_RenderNodeUtils_CreateNodeBorderStyleOption();
       OH_ArkUI_RenderNodeUtils_SetNodeBorderStyleOptionEdgeStyle(styleOption, ArkUI_BorderStyle::ARKUI_BORDER_STYLE_SOLID,
                                                                  ArkUI_EdgeDirection::ARKUI_EDGE_DIRECTION_ALL);
       OH_ArkUI_RenderNodeUtils_SetBorderStyle(firstChildRenderNode, styleOption);
       // 结构体使用完成后，销毁释放内存。
       OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption(styleOption);
       styleOption = nullptr;
       
       auto widthOption = OH_ArkUI_RenderNodeUtils_CreateNodeBorderWidthOption();
       OH_ArkUI_RenderNodeUtils_SetNodeBorderWidthOptionEdgeWidth(widthOption, 5,
                                                                  ArkUI_EdgeDirection::ARKUI_EDGE_DIRECTION_ALL);
       OH_ArkUI_RenderNodeUtils_SetBorderWidth(firstChildRenderNode, widthOption);
       // 结构体使用完成后，销毁释放内存。
       OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption(widthOption);
       widthOption = nullptr;
   
       auto colorOption = OH_ArkUI_RenderNodeUtils_CreateNodeBorderColorOption();
       OH_ArkUI_RenderNodeUtils_SetNodeBorderColorOptionEdgeColor(colorOption, 0xFF000000,
                                                                  ArkUI_EdgeDirection::ARKUI_EDGE_DIRECTION_ALL);
       result = OH_ArkUI_RenderNodeUtils_SetBorderColor(firstChildRenderNode, colorOption);
       // 结构体使用完成后，销毁释放内存。
       OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption(colorOption);
       colorOption = nullptr;
   
       nodeAPI->addChild(scroll, column);
       return std::make_shared<ArkUINode>(scroll);
   }

    napi_value CreateNativeRoot(napi_env env, napi_callback_info info) {
       size_t argc = 1;
       napi_value args[1] = {nullptr};
   
       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);

       // 获取NodeContent。
       ArkUI_NodeContentHandle contentHandle;
       OH_ArkUI_GetNodeContentFromNapiValue(env, args[0], &contentHandle);
       if (contentHandle == nullptr) {
           return nullptr;
       }
       NativeEntry::GetInstance()->SetContentHandle(contentHandle);

       auto *nodeAPI = reinterpret_cast<ArkUI_NativeNodeAPI_1 *>(
           OH_ArkUI_QueryModuleInterfaceByName(ARKUI_NATIVE_NODE, "ArkUI_NativeNodeAPI_1"));
       std::shared_ptr<ArkUIBaseNode> testNode = nullptr;
       if (nodeAPI != nullptr) {
            testNode = testRenderNode(nodeAPI);
       }
       if (testNode == nullptr) {
           return nullptr;
       }
   
       NativeEntry::GetInstance()->SetRootNode(testNode);
       return nullptr;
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

2. 创建渲染节点能力对象。调用createNativeRoot时，需要在NodeContent对象后额外传入UIContext对象（例如this.getUIContext()），用于执行动画。
   ```c
   // NativeEntry.cpp
   // 自定义容器组件示例。
   #include <arkui/native_animate.h>
   #include <arkui/native_render.h>
   #include <arkui/native_type.h>
   #include <arkui/native_node_napi.h>
   #include <bits/alltypes.h>
   
   #include <string>
   
   #include <arkui/native_interface.h>
   #include <arkui/native_node.h>
   #include <native_drawing/drawing_canvas.h>
   #include <native_drawing/drawing_color.h>
   #include <native_drawing/drawing_path.h>
   #include <native_drawing/drawing_pen.h>

   #include "ArkUINode.h"
   #include "NativeEntry.h"

   // 该对象被销毁时，析构函数会自动释放已经成功创建的渲染资源。
   struct RenderNodeResources {
       ArkUI_RenderNodeHandle renderNode = nullptr;
       ArkUI_RenderContentModifierHandle modifier = nullptr;
       ArkUI_FloatAnimatablePropertyHandle width = nullptr;
       ArkUI_FloatAnimatablePropertyHandle height = nullptr;
       ArkUI_Vector2AnimatablePropertyHandle v2 = nullptr;
       ArkUI_ColorAnimatablePropertyHandle color = nullptr;

       ~RenderNodeResources()
       {
           if (width != nullptr) {
               OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty(width);
           }
           if (height != nullptr) {
               OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty(height);
           }
           if (v2 != nullptr) {
               OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty(v2);
           }
           if (color != nullptr) {
               OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty(color);
           }
           if (modifier != nullptr) {
               OH_ArkUI_RenderNodeUtils_DisposeContentModifier(modifier);
           }
           if (renderNode != nullptr) {
               OH_ArkUI_RenderNodeUtils_DisposeNode(renderNode);
           }
       }
   };

   static RenderNodeResources *g_renderNodeResources = nullptr;
   
   std::shared_ptr<ArkUIBaseNode> testRenderNode2(ArkUI_NativeNodeAPI_1 *nodeAPI, ArkUI_ContextHandle context) {
   
       ArkUI_NodeHandle rootColumn = nodeAPI->createNode(ARKUI_NODE_COLUMN);
       ArkUI_NumberValue valueWidth[] = {400};
       ArkUI_AttributeItem itemWidth = {valueWidth, sizeof(valueWidth) / sizeof(ArkUI_NumberValue)};
       nodeAPI->setAttribute(rootColumn, NODE_WIDTH, &itemWidth);
       ArkUI_NumberValue valueHeight[] = {600};
       ArkUI_AttributeItem itemHeight = {valueHeight, sizeof(valueHeight) / sizeof(ArkUI_NumberValue)};
       nodeAPI->setAttribute(rootColumn, NODE_HEIGHT, &itemHeight);
       ArkUI_NumberValue bgColor[] = {{.u32 = 0xff00F100}};
       ArkUI_AttributeItem bgItem = {bgColor, sizeof(bgColor) / sizeof(ArkUI_NumberValue)};
       nodeAPI->setAttribute(rootColumn, NODE_BACKGROUND_COLOR, &bgItem);
   
       ArkUI_NodeHandle column = nodeAPI->createNode(ARKUI_NODE_COLUMN);
       ArkUI_NodeHandle text = nodeAPI->createNode(ARKUI_NODE_TEXT);
       ArkUI_AttributeItem content = {.string = "这是C-API页面"};
   
       nodeAPI->setAttribute(text, NODE_TEXT_CONTENT, &content);
   
       ArkUI_NodeHandle Custom = nodeAPI->createNode(ARKUI_NODE_CUSTOM);
       RenderNodeResources *resources = new RenderNodeResources;
       g_renderNodeResources = resources;
       resources->renderNode = OH_ArkUI_RenderNodeUtils_CreateNode();
       OH_ArkUI_RenderNodeUtils_AddRenderNode(Custom, resources->renderNode);
       OH_ArkUI_RenderNodeUtils_SetSize(resources->renderNode, 1000, 1000);

       // Property的作用是触发set更新，同步更新modifier的Draw方法。
       // 设置基础值。
       resources->width = OH_ArkUI_RenderNodeUtils_CreateFloatAnimatableProperty(1000);
       resources->height = OH_ArkUI_RenderNodeUtils_CreateFloatAnimatableProperty(1000);
       resources->v2 = OH_ArkUI_RenderNodeUtils_CreateVector2AnimatableProperty(1000, 1000);
       resources->color = OH_ArkUI_RenderNodeUtils_CreateColorAnimatableProperty(0xFFFF11FF);
   
       // 关联组件和多个modifier。
       resources->modifier = OH_ArkUI_RenderNodeUtils_CreateContentModifier();
       OH_ArkUI_RenderNodeUtils_AttachContentModifier(resources->renderNode, resources->modifier);
       // 关联modifier和property。
       OH_ArkUI_RenderNodeUtils_AttachFloatAnimatableProperty(resources->modifier, resources->width);
       OH_ArkUI_RenderNodeUtils_AttachFloatAnimatableProperty(resources->modifier, resources->height);
       OH_ArkUI_RenderNodeUtils_AttachVector2AnimatableProperty(resources->modifier, resources->v2);
       OH_ArkUI_RenderNodeUtils_AttachColorAnimatableProperty(resources->modifier, resources->color);
   
       // 设置自定义绘制内容。
       OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw(
           resources->modifier, resources, [](ArkUI_DrawContext *context, void *userData) {
               RenderNodeResources *data = (RenderNodeResources *)userData;
               float width = 0;
               float height = 0;
               uint32_t color = 0;
               ArkUI_Vector2AnimatablePropertyHandle v2 = data->v2;
               // property主要为传值用，这里用x,y来替代width，实际使用时可以通过property来自定义所需参数。
               OH_ArkUI_RenderNodeUtils_GetVector2AnimatablePropertyValue(v2, &width, &height);
               ArkUI_ColorAnimatablePropertyHandle cp = data->color;
               OH_ArkUI_RenderNodeUtils_GetColorAnimatablePropertyValue(cp, &color);
   
   
               auto *canvas1 = OH_ArkUI_DrawContext_GetCanvas(context);
               OH_Drawing_Canvas *canvas = reinterpret_cast<OH_Drawing_Canvas *>(canvas1);
               auto path = OH_Drawing_PathCreate();
               OH_Drawing_PathMoveTo(path, width / 4, height / 4);
               OH_Drawing_PathLineTo(path, width * 3 / 4, height / 4);
               OH_Drawing_PathLineTo(path, width * 3 / 4, height * 3 / 4);
               OH_Drawing_PathLineTo(path, width / 4, height * 3 / 4);
               OH_Drawing_PathLineTo(path, width / 4, height / 4);
               OH_Drawing_PathClose(path);
               auto pen = OH_Drawing_PenCreate();
               OH_Drawing_PenSetWidth(pen, 10);
               OH_Drawing_PenSetColor(pen, color);
               OH_Drawing_CanvasAttachPen(canvas, pen);
               OH_Drawing_CanvasDrawPath(canvas, path);
               OH_Drawing_CanvasDetachPen(canvas);
               OH_Drawing_PenDestroy(pen);
               OH_Drawing_PathDestroy(path);
           });
   
       // 用户自定义参数。
       ArkUI_ContextCallback update = {};
       update.userData = resources;
       update.callback = [](void *user) {
           RenderNodeResources *data = (RenderNodeResources *)user;
           OH_ArkUI_RenderNodeUtils_SetFloatAnimatablePropertyValue(data->width, 100);
           OH_ArkUI_RenderNodeUtils_SetFloatAnimatablePropertyValue(data->height, 100);
           OH_ArkUI_RenderNodeUtils_SetVector2AnimatablePropertyValue(data->v2, 100, 100);
           OH_ArkUI_RenderNodeUtils_SetColorAnimatablePropertyValue(data->color, 0xFF0011FF);
       };
       // 执行对应的动画。
       ArkUI_NativeAnimateAPI_1 *animateApi = nullptr;
       OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_ANIMATE, ArkUI_NativeAnimateAPI_1, animateApi);
   
       // 局部资源对象离开作用域时，析构函数会自动释放动画参数。
       struct AnimateOptionResource {
           ArkUI_AnimateOption *option = nullptr;

           ~AnimateOptionResource()
           {
               if (option != nullptr) {
                   OH_ArkUI_AnimateOption_Dispose(option);
               }
           }
       } optionResource;

       optionResource.option = OH_ArkUI_AnimateOption_Create();
       ArkUI_AnimateOption *option = optionResource.option;
       OH_ArkUI_AnimateOption_SetDuration(option, 2000);
       OH_ArkUI_AnimateOption_SetTempo(option, 1.1);
       OH_ArkUI_AnimateOption_SetCurve(option, ARKUI_CURVE_EASE);
       OH_ArkUI_AnimateOption_SetDelay(option, 20);
       OH_ArkUI_AnimateOption_SetIterations(option, 1);
       OH_ArkUI_AnimateOption_SetPlayMode(option, ARKUI_ANIMATION_PLAY_MODE_REVERSE);
       ArkUI_ExpectedFrameRateRange range = {10, 120, 60};
       OH_ArkUI_AnimateOption_SetExpectedFrameRateRange(option, &range);
       animateApi->animateTo(context, option, &update, nullptr);
   
   
       nodeAPI->setAttribute(Custom, NODE_WIDTH, &itemWidth);
       nodeAPI->setAttribute(Custom, NODE_HEIGHT, &itemHeight);
   
       nodeAPI->addChild(column, text);
       nodeAPI->addChild(column, Custom);
       nodeAPI->addChild(rootColumn, column);
       return std::make_shared<ArkUINode>(rootColumn);
   }

    napi_value CreateNativeRoot(napi_env env, napi_callback_info info) {
       size_t argc = 2;
       napi_value args[2] = {nullptr, nullptr};
   
       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);

       // 获取NodeContent。
       ArkUI_NodeContentHandle contentHandle;
       OH_ArkUI_GetNodeContentFromNapiValue(env, args[0], &contentHandle);
       if (contentHandle == nullptr) {
           return nullptr;
       }
       NativeEntry::GetInstance()->SetContentHandle(contentHandle);

       auto *nodeAPI = reinterpret_cast<ArkUI_NativeNodeAPI_1 *>(
           OH_ArkUI_QueryModuleInterfaceByName(ARKUI_NATIVE_NODE, "ArkUI_NativeNodeAPI_1"));
       std::shared_ptr<ArkUIBaseNode> testNode = nullptr;
       if (nodeAPI != nullptr) {
            // 获取ets侧传入的context。
            ArkUI_ContextHandle context = nullptr;
            // 通过code判断是否获取成功。
            auto code = OH_ArkUI_GetContextFromNapiValue(env, args[1], &context);
            if (code != ARKUI_ERROR_CODE_NO_ERROR) {
                return nullptr;
            }
            testNode = testRenderNode2(nodeAPI, context);
       }
       if (testNode == nullptr) {
           return nullptr;
       }
   
       NativeEntry::GetInstance()->SetRootNode(testNode);
       return nullptr;
   }

   napi_value DestroyNativeRoot(napi_env env, napi_callback_info info) {
       // 先卸载并销毁Native节点，确保绘制回调不再执行。
       NativeEntry::GetInstance()->DisposeRootNode();
       // 删除资源管理对象时，其析构函数会自动释放渲染资源。
       delete g_renderNodeResources;
       g_renderNodeResources = nullptr;
       return nullptr;
   }
      
   ```

## 混排挂载原生组件与渲染节点

从API版本22开始，开发者可以高效地混排挂载原生组件与渲染节点。具体操作为：获取原生组件对应的渲染节点，并将其挂载至非原生组件的渲染节点下，从而实现原生组件的渲染节点与非原生组件的渲染节点混排。

进行混排挂载前，需要对原生组件进行接纳操作。父节点接纳目标子节点后，子节点会成为父节点的附属节点，只有附属节点能够获取渲染节点，并将这个渲染节点挂载至渲染节点树的其他位置上。

### 接纳子节点为附属节点

满足以下任一条件的节点，可以作为[OH_ArkUI_NativeModule_AdoptChild](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_adoptchild)接口中的父节点接纳其他节点：
1. 父节点是C-API侧创建的命令式节点。
2. 父节点是ArkTS侧创建的命令式节点。

满足以下任一条件的节点，可以作为OH_ArkUI_NativeModule_AdoptChild接口中的子节点被其他父节点接纳：
1. 子节点是C-API侧创建的命令式节点。
2. 子节点是ArkTS侧创建的命令式节点。
3. 子节点是BuilderNode下的根节点。

子节点被接纳为附属节点后，不允许再作为常规子节点挂载至其他节点，否则会抛出相应的错误码。但允许该子节点被其他父节点再次接纳，此时该子节点将会成为其他父节点的新附属节点。被接纳的子节点不是其父节点的真实子节点，不在子组件查询接口的查询范围，也不支持像常规子节点那样被操作，同时不接受父节点的测量布局和事件传递，仅接收父节点的[生命周期](../application-models/uiability-lifecycle.md#概述)传递。

### 获取附属节点的渲染节点

节点处于被接纳的附属节点状态下，允许调用[OH_ArkUI_RenderNodeUtils_GetRenderNode](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_getrendernode)获取它对应的RenderNode。

调用[ArkUI_NativeNodeAPI_1](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md)的[disposeNode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#disposenode)接口主动销毁父节点时，需要额外调用[OH_ArkUI_RenderNodeUtils_DisposeNode](../reference/apis-arkui/capi-native-render-h.md#oh_arkui_rendernodeutils_disposenode)释放该渲染节点，否则会发生内存泄漏。


### 操作来自附属节点的渲染节点

从被接纳的附属节点中获取渲染节点后，即可使用该渲染节点进行布局，约束与限制如下：
1. 将来自附属节点的渲染节点挂载至其他渲染节点下。

   来自附属节点的渲染节点只能作为子节点挂载至其他渲染节点下，或者从其他渲染节点下取消挂载，除此之外的任何操作都会执行失败并返回错误码。完成渲染节点挂载后，附属节点将会被绘制在该渲染节点对应的目标位置上。

2. 附属节点的渲染节点依赖离屏挂载状态。

   离屏挂载指子节点被接纳为附属节点后所处的挂载状态：该节点不再是任何父节点的真实子节点，不参与常规组件树的挂载，也不接受父节点的测量布局和事件传递，其对应的渲染节点由开发者在渲染节点树上单独挂载并绘制。

   如果该附属节点被它的父节点调用[OH_ArkUI_NativeModule_RemoveAdoptedChild](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nativemodule_removeadoptedchild)接口取消离屏挂载状态，那么该渲染节点也会随之一同从渲染节点树上被移除。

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

从API版本26.0.1开始，开发者在开发滚动类型自定义组件时，能够通过[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)打开Dvsync开关，对渲染节点的抛滑场景进行插帧，提高抛滑的滚动流畅度。

Dvsync是Decoupled Vsync的缩写，表示一种与硬件Vsync解耦的帧时序管理策略。开发者可以通过[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)开启Dvsync，开启后系统会更及时地响应Vsync请求并更频繁地执行渲染任务，帮助减少掉帧，改善动画的流畅度。

当前Dvsync仅用于渲染节点的抛滑场景。在其他场景通过[OH_ArkUI_NodeUtils_SetUiDvsyncSwitch](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_setuidvsyncswitch)开启Dvsync开关，Dvsync不会生效，请勿在非渲染节点抛滑场景开启Dvsync。使用Dvsync前，请确认当前应用和窗口满足以下条件，使用过程中不满足以下条件会自动关闭，需要重新调用接口开启Dvsync。

| 检查项 | 规则 |
| --- | --- |
| 窗口状态 | 只有前台应用可以开启Dvsync。应用退到后台后，Dvsync会自动关闭。 |
| 窗口焦点 | 开启Dvsync的窗口失去焦点后，Dvsync会自动关闭。 |

<!--RP2--><!--RP2End-->
