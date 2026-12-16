# 采集控件树信息

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

从API版本26.1.0开始，应用可以通过[OH_ArkUI_NativeModule_UIAgentGetTreeJson()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejson)或[OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejsonasync)接口采集控件树信息，读取UI实例中的节点层级、整数节点ID和属性。采集范围分为全量树和可见树：全量树包含UI实例中的全部节点；可见树仅包含经过可见性、裁剪、离屏等过滤后的可见节点。应用可根据采集结果定位目标节点，或按需获取组件的交互信息、无障碍信息及高级属性。

本文说明控件树采集从选择树类型、配置采集属性，到调用同步/异步接口采集并解析结果的完整流程，采集结果的字段含义见附录[控件树采集结果的字段解析](ndk-ui-appendix.md#控件树采集结果的字段解析)。

## 约束与限制

采集范围、结果大小和线程条件会影响请求是否成功，调用前应确认以下限制。通用约束见[UI信息采集和交互注入概述](ndk-ui-info-overview.md)。

- 同步和异步采集接口均须在目标UI实例的UI线程调用。
- 单次采集结果最多包含5000个节点，采集结果JSONWrapper对象中的JSON文本大小不超过5MiB（含缩进和换行格式化字符）。上述任一条件超限时，本次请求整体失败，不生成结果对象：同步接口返回[ARKUI_ERROR_CODE_RESULT_TOO_LARGE](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)等对应错误码且输出指针为空，异步接口通过回调报告错误码。
- 控件树采集接口只采集应用进程内的树形结构，[Web](../reference/apis-arkweb/arkts-basic-components-web.md)<!--Del-->、[UIExtensionComponent](../reference/apis-arkui/arkui-ts/ts-container-ui-extension-component-sys.md)<!--DelEnd-->或[XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md)等内容边界组件（内部内容由其他进程或自绘机制承载），其内部内容不会采集。
- 异步返回方式不会消除UI线程上的采集开销。在控件树层级较深或节点较多的复杂场景下，采集操作可能挤占UI线程、影响正常业务或显著增加内存占用，请开发者避免高频调用采集接口。

## 接口说明

控件树采集关键接口如下表所示。具体API说明详见[ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md)。

### 创建或销毁控件树采集请求

| 接口名                                                                                                                                                  | 描述                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestCreate()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestcreate)   | 创建全量控件树或可见控件树采集请求。 |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestdestroy) | 销毁控件树采集请求的对象。           |

### 同步或异步采集控件树

| 接口名                                                                                                                                              | 描述                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| [OH_ArkUI_NativeModule_UIAgentGetTreeJson()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejson)           | 同步采集控件树，并以JSON格式返回。                   |
| [OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejsonasync) | 发起异步控件树采集请求，并通过异步回调接收采集结果。 |

### 配置控件树采集请求

| 接口名                                                                                                                                                                                                | 描述                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilterpurelayoutnodes)             | 设置是否从返回的UI树中过滤纯布局节点。判定规则见[纯布局节点判定](#纯布局节点判定)。       |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes)                 | 设置是否从返回的UI树中过滤被完全遮挡的节点。 |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold)     | 设置节点作为遮挡方参与遮挡判断时，其最终不透明度必须达到的最小值。       |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetinteractioninfo)                         | 设置是否采集额外的交互信息。         |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetaccessibilityinfo)                     | 设置是否采集额外的无障碍信息。       |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectvisualproperties)         | 设置是否采集高级视觉属性。     |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectfunctionalproperties) | 设置是否采集高级功能属性。     |

上述接口功能相互独立，设置后不会自动开启其他属性组；属性开关对应的字段组明细见附录[控件树采集结果的字段解析](ndk-ui-appendix.md#控件树采集结果的字段解析)。采集只读取控件的配置和状态，不会因此触发快捷键、执行布局或调用事件回调。

### 纯布局节点判定

通过[OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilterpurelayoutnodes)接口启用纯布局节点过滤后，框架先判断节点是否属于候选节点范围，再判断节点是否具有需要保留的语义、交互、状态或显示信息；仅当节点是候选类型且无任何保留信息时，才会从结果树中省略；采集根节点不受该规则约束，始终保留。

过滤只改变返回的JSON树，不修改应用的真实控件树，也不新增表示过滤状态的字段。被省略节点下需保留的子节点，会按原有顺序直接挂载至最近一个未被省略的祖先节点的\$children数组中。

候选节点类型包括：[Row](../reference/apis-arkui/arkui-ts/ts-container-row.md)、[Column](../reference/apis-arkui/arkui-ts/ts-container-column.md)、[Stack](../reference/apis-arkui/arkui-ts/ts-container-stack.md)、[Flex](../reference/apis-arkui/arkui-ts/ts-container-flex.md)和[RelativeContainer](../reference/apis-arkui/arkui-ts/ts-container-relativecontainer.md)。

候选节点命中下列任一条件即被保留，不会从结果树中省略。

- **组件标识**：通过[id()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#id)设置非空标识的节点会保留，结果中通过compid表示该标识。
- **无障碍语义**：设置非空的[accessibilityText()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitytext)、[accessibilityDescription()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitydescription)或[accessibilityRole()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilityrole18)；设置[accessibilityGroup()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitygroup)为true；设置有效的[accessibilityVirtualNode()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilityvirtualnode11)；或显式设置[accessibilitySelected()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilityselected13)、[accessibilityChecked()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitychecked13)状态属性（设为false时同样保留）。
- **交互与焦点**：配置[onClick()](../reference/apis-arkui/arkui-ts/ts-universal-events-click.md#onclick)、[onTouch()](../reference/apis-arkui/arkui-ts/ts-universal-events-touch.md#ontouch)、[onMouse()](../reference/apis-arkui/arkui-ts/ts-universal-mouse-key.md#onmouse)、[手势](../reference/apis-arkui/arkui-ts/ts-gesture-settings.md)、非空的[responseRegion()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-touch-target.md#responseregion)、非默认的[hitTestBehavior()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-hit-test-behavior.md#hittestbehavior)、[focusable()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-focus.md#focusable)、[tabIndex()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-focus.md#tabindex9)或有效的[keyboardShortcut()](../reference/apis-arkui/arkui-ts/ts-universal-events-keyboardshortcut.md#keyboardshortcut)中任一项的节点会保留。
- **回调与状态**：配置[onDragStart()](../reference/apis-arkui/arkui-ts/ts-universal-events-drag-drop.md#ondragstart)、[onAppear()](../reference/apis-arkui/arkui-ts/ts-universal-events-show-hide.md#onappear)、[onAreaChange()](../reference/apis-arkui/arkui-ts/ts-universal-component-area-change-event.md#onareachange)、[onSizeChange()](../reference/apis-arkui/arkui-ts/ts-universal-component-size-change-event.md#onsizechange)中任一回调，或通过[enabled()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-enable.md#enabled)显式禁用的节点会保留。
- **显示与位置**：布局容器自身需要呈现外观或位置时同样会保留。配置非透明[背景](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md)、[边框](../reference/apis-arkui/arkui-ts/ts-universal-attributes-border.md)、[图像效果](../reference/apis-arkui/arkui-ts/ts-universal-attributes-image-effect.md)、[图形变换](../reference/apis-arkui/arkui-ts/ts-universal-attributes-transformation.md)、[形状裁剪](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sharp-clipping.md)、[前景色](../reference/apis-arkui/arkui-ts/ts-universal-attributes-foreground-color.md)或[前景属性](../reference/apis-arkui/arkui-ts/ts-universal-attributes-foreground-effect.md)中任一项的节点会保留。在位置方面，框架依据节点相对父节点的实际布局偏移（含历史产生过的非零偏移）判定节点是否保留，而非依据是否显式设置了位置或尺寸属性。

显示与位置判定的典型场景如下：

- 仅设置[width()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#width)、[height()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#height)等尺寸属性，或将[offset()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-location.md#offset)、[position()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-location.md#position)设置为零偏移，且布局后相对父节点无偏移的节点，仍会作为纯布局容器被省略。
- 未设置任何位置属性，但因父节点布局产生偏移的节点，不会被省略。
- 当前位置为(0, 0)但历史上产生过非零偏移的节点，同样不会被省略。

### 判定遮挡过滤

采集控件树时，可以通过配置遮挡过滤，将被上层内容完全遮挡的节点从结果树中省略。

> **说明：**
>
> 遮挡过滤默认关闭，启用后仅省略能确定被完全遮挡的节点。需要判断用户实际看到的内容时，应结合全量树和业务状态。需要完整结构时，请使用全量树。遮挡判断需要额外计算节点间的覆盖区域，建议在目标页面上比较启用前后的采集耗时和结果大小。

- 配置遮挡过滤。

  配置遮挡过滤的步骤如下，具体示例请参考[创建并配置控件树采集请求](#创建并配置控件树采集请求)。

  1. 创建可见树请求：调用[OH_ArkUI_NativeModule_UIAgentTreeRequestCreate()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestcreate)，树类型传[OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_VISIBLE](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreetype)。
  2. 开启遮挡过滤：调用[OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes)，enabled传true，表示从返回的UI树中过滤被完全遮挡的节点。
  3. 设置阈值：调用[OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold)，取值范围为[0.0, 1.0]。

  阈值调低后，更多半透明节点能作为遮挡方；目标仍需被完全覆盖才会从结果中省略。

- 遮挡过滤判定规则。

  1. 按绘制顺序遍历可见树，记录每个节点的有效可见区域（节点相对窗口的矩形范围，遮挡方的区域还会按祖先裁剪和窗口边界收敛）和最终不透明度。
  2. 最终不透明度达到阈值的节点才能作为遮挡方参与判断，该值由祖先不透明度逐层相乘的结果与自身[backgroundColor()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundcolor)共同决定。
  3. 自上而下累积遮挡区域，判定对象限于能确定完整填充的叶子节点，只有其有效可见区域被完全覆盖时才判定为被遮挡。
  4. 被遮挡的节点从结果树中省略。

- 遮挡过滤典型场景。

  以下场景中，遮挡方的区域能完整盖住目标、不透明度达到阈值时，节点会从结果中省略。

  | 场景 | 省略原因 |
  | --- | --- |
  | 不透明的纯色区域完整覆盖目标 | 全屏蒙层、纯色底板等遮挡方的不透明区域完整包含目标的有效可见区域。 |
  | 多个不透明区域无缝拼接 | 相邻卡片、列表项之间没有缝隙，拼接出的区域完整覆盖目标。 |
  | 半透明遮挡方达到阈值 | 遮挡方的最终不透明度为0.6且阈值设为0.5时，其区域可参与遮挡判断。 |
  | 同层级后绘制的兄弟节点完整覆盖 | 叠放容器中，绘制顺序在后且不透明的兄弟节点完整覆盖先绘制的节点。 |

- 节点保留策略。

  遮挡判断所需的信息无法确定时，节点保留在采集结果中。

  **覆盖判断不成立**：遮挡方的形状、位置或目标的绘制范围无法用矩形完整表达。

  | 场景 | 保留原因 |
  | --- | --- |
  | 遮挡方只覆盖目标的一部分，或两者边缘仅相接 | 区域并集未完全覆盖目标的有效可见区域。 |
  | 遮挡方带圆角、圆形、异形或遮罩裁剪 | 圆角缺口无法用矩形表示，按矩形近似会把目标误判为被遮挡。 |
  | 遮挡方带旋转或3D透视变换 | 变换后的实际覆盖区域无法用矩形表达。 |
  | 遮挡方与目标之间存在缝隙 | 覆盖判断不填充缝隙，目标被缝隙露出的部分仍需保留。 |
  | 目标带溢出内容、阴影或外发光 | 阴影和外发光会超出目标区域，无法确定实际覆盖范围。 |
  | 目标自身带旋转或透视变换 | 无法精确确定目标区域，通常会保留。 |
  | 目标的绘制范围无法确定为自身边界 | 未通过[clip()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sharp-clipping.md#clip12)把绘制裁剪到边界内时，无法确定实际绘制范围；文本、图片和按钮这类节点即使被不透明蒙层完全覆盖，也会保留。 |
  | 覆盖关系仅体现为层级顺序或zIndex高低 | 覆盖判断只依据矩形区域，不按层级顺序或zIndex推算，目标保留。 |

  **不透明性无法确定**：遮挡方或目标的绘制内容无法确定为完整的不透明填充，不能作为遮挡方。

  | 场景 | 保留原因 |
  | --- | --- |
  | 遮挡效果来自文字、图标或图片自身内容 | 字形间隙、透明像素和留白使填充不完整。 |
  | 渐变、模糊、混合、遮罩、前景图或背景图作为遮挡方 | 填充效果无法确定为单一不透明矩形。 |
  | 遮挡方自身或祖先的不透明度低于阈值 | 最终不透明度不足，不能作为遮挡方。 |
  | 遮挡方带边框、外边框或阴影 | 绘制效果超出背景色区域，覆盖范围无法收敛到矩形区域。 |
  | 动画或转场进行中 | 区域和不透明度处于变化中，快照不能作为证据。 |
  | 目标自身带前景、遮罩或图形效果 | 目标不能确定为完整填充，不参与判定。 |
  | 容器节点作为目标 | 可见性由子节点内容决定，无法确定自身完整填充。 |

  **外部内容或超出判定范围**：内容由组件自身或独立进程绘制，目标本身不具备可判定的绘制区域，或不位于本次采集的窗口内。

  | 场景 | 保留原因 |
  | --- | --- |
  | [Web](../reference/apis-arkweb/arkts-basic-components-web.md)、[XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md)、[Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md)、[EmbeddedComponent](../reference/apis-arkui/arkui-ts/ts-container-embedded-component.md)<!--Del-->、[Form](../reference/apis-arkui/arkui-ts/ts-basic-components-formcomponent-sys.md)、[Plugin](../reference/apis-arkui/arkui-ts/ts-basic-components-plugincomponent-sys.md)、[UIExtensionComponent](../reference/apis-arkui/arkui-ts/ts-container-ui-extension-component-sys.md)<!--DelEnd-->作为遮挡方 | 内容由组件自身或独立进程绘制，采集读不到内部绘制内容，无法确定其不透明区域。 |
  | 其他窗口的弹层、子窗口、系统浮窗、软键盘 | 不在本次采集的窗口内，不参与遮挡过滤；本窗口内的弹层参与判定。 |
  | 弹窗组件：[CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md)、[AlertDialog](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md)、[ActionSheet](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md) | 蒙层多为半透明、面板多为圆角且含子节点，无法判断目标是否一定被完全遮挡。 |
  | 菜单与提示组件：[Menu](../reference/apis-arkui/arkui-ts/ts-basic-components-menu.md)、[Toast](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md#showtoast) | 宿主窗口多带透明容器，无法判断目标是否一定被完全遮挡。 |
  | 弹层接口：[bindPopup()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md#bindpopup)、[bindMenu()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindmenu)、[bindContextMenu()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindcontextmenu8)、[bindSheet()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#bindsheet)、[bindContentCover()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md#bindcontentcover) | 蒙层或宿主容器为透明，无法判断目标是否一定被完全遮挡。 |
  | 无障碍焦点框、overlay或自定义绘制阶段 | 属于额外绘制阶段，不作为遮挡方。 |
  | 语法节点作为目标 | 不对应具体绘制，不具备可判定的区域。 |
  | 绘制顺序无法确定，或节点与实际绘制未同步 | 快照不完整，无法给出结论。 |
  | 节点数量、层级深度或遮挡区域复杂程度超出计算上限 | 无法完成判定，本次采集不从结果中省略任何节点。 |

## 开发步骤

本节说明准备ArkUI_ContextHandle、创建并配置采集请求、执行同步或异步采集并解析结果的完整流程。采集可由ArkTS侧页面事件发起，Native侧调用采集接口并把采集结果返回ArkTS侧解析；业务代码也可以完全位于Native侧，直接调用采集接口并解析结果。

控件树采集的整体架构如下图所示。

![控件树采集整体架构](figures/ndk-ui-info-collect-tree-architecture.png)

### 准备采集所需的ArkUI_ContextHandle

分两步完成：

1. ArkTS侧取得当前页面的[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)对象（UIContext三种获取方式见该文档说明），并将其作为参数传给Native函数。示例工程中，ArkTS侧在页面事件内通过调用[getUIContext()](../reference/apis-arkui/arkui-ts/ts-custom-component-api.md#getuicontext)方法获取UIContext对象并传给Native函数collectTree，真实调用代码见[解析控件树采集结果](#解析控件树采集结果)中collect()方法的开头。

2. Native侧调用[OH_ArkUI_GetContextFromNapiValue()](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue)，把传入的UIContext对象映射为[ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md)。[示例工程中的GetContext](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp)只缓存首次获取的句柄，仅适用于单个UI实例。多窗口场景请按下文所示区分UI实例。

### 管理上下文生命周期

同一UI实例多次采集时，应复用首次获取的ArkUI_ContextHandle。缓存不会延长UI实例的生命周期。多个窗口即使共用同一UI线程，也需要按UI实例分别缓存句柄。

以下示例适用于Stage模型。使用时，将示例工程中的单实例缓存和GetContext函数替换为以下代码。每次调用时，先通过传入的[UIContext.getId()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getid22)取得实例ID。仅在当前实例没有缓存时才转换句柄。实例ID为-1时，停止本次采集。

```C++
#include <map>

// 在目标UI实例的UI线程上访问和清理缓存。
thread_local std::map<int32_t, ArkUI_ContextHandle> g_contexts;

ArkUI_ContextHandle GetContext(napi_env env, napi_value value)
{
    napi_value getId = nullptr;
    napi_value id = nullptr;
    int32_t instanceId = -1;
    if (napi_get_named_property(env, value, "getId", &getId) != napi_ok ||
        napi_call_function(env, value, getId, 0, nullptr, &id) != napi_ok ||
        napi_get_value_int32(env, id, &instanceId) != napi_ok || instanceId < 0) {
        bool pending = false;
        if (napi_is_exception_pending(env, &pending) == napi_ok && !pending) {
            napi_throw_type_error(env, nullptr, "Invalid UIContext");
        }
        return nullptr;
    }
    auto it = g_contexts.find(instanceId);
    if (it != g_contexts.end()) {
        return it->second;
    }
    ArkUI_ContextHandle context = nullptr;
    if (OH_ArkUI_GetContextFromNapiValue(env, value, &context) != ARKUI_ERROR_CODE_NO_ERROR ||
        context == nullptr) {
        napi_throw_type_error(env, nullptr, "Cannot obtain the ArkUI context of this UI instance");
        return nullptr;
    }
    g_contexts.emplace(instanceId, context);
    return context;
}

void RemoveCachedContext(int32_t instanceId)
{
    g_contexts.erase(instanceId);
}
```

应用应在UI实例有效时保存实例ID，在实例销毁时将该ID传给示例中的RemoveCachedContext，移除对应的缓存。实例退出后不得再使用原句柄发起请求。

### 创建并配置控件树采集请求

以下示例根据页面选项创建采集全量控件树或采集可见控件树的请求、设置五个采集开关、设置遮挡过滤和遮挡判定所需的不透明度阈值。

<!-- @[ui_tree_create_request](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
// 对全量树请求启用遮挡过滤或设置不透明度阈值会返回
// ARKUI_ERROR_CODE_ATTRIBUTE_OR_EVENT_NOT_SUPPORTED，因此两项配置都放在可见树分支内。
bool ApplyOcclusion(napi_env env, OH_ArkUI_NativeModule_UIAgentTreeRequest* request,
    bool visible, bool occluded, double threshold)
{
    if (!visible) {
        if (occluded) {
            napi_throw_error(env, nullptr, "Occlusion filtering requires a visible-tree request");
            return false;
        }
        return true;
    }
    // 阈值在遮挡过滤关闭时不参与判定，但仍随请求一起下发。
    auto code = OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes(request, occluded);
    if (code == ARKUI_ERROR_CODE_NO_ERROR) {
        code = OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold(request,
            static_cast<float>(threshold));
    }
    if (code != ARKUI_ERROR_CODE_NO_ERROR) {
        Throw(env, "tree occlusion option", code);
        return false;
    }
    return true;
}

Request CreateRequest(napi_env env, napi_value options)
{
    Request request(nullptr, OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy);
    bool visible = false;
    bool occluded = false;
    double threshold = 1.0;
    std::array<bool, TREE_OPTION_COUNT> flags {};
    const char* names[] = {"filterLayout", "interaction", "accessibility", "visual", "functional"};
    if (!ReadBool(env, options, "visibleOnly", visible) ||
        !ReadBool(env, options, "filterOccluded", occluded) ||
        !ReadThreshold(env, options, "occlusionThreshold", threshold)) {
        return request;
    }
    for (size_t index = 0; index < flags.size(); ++index) {
        if (!ReadBool(env, options, names[index], flags[index])) {
            return request;
        }
    }
    OH_ArkUI_NativeModule_UIAgentTreeRequest* raw = nullptr;
    auto code = OH_ArkUI_NativeModule_UIAgentTreeRequestCreate(visible ?
        OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_VISIBLE : OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_FULL, &raw);
    request.reset(raw);
    if (code != ARKUI_ERROR_CODE_NO_ERROR) {
        Throw(env, "tree request", code);
        return request;
    }
    using Setter = ArkUI_ErrorCode (*)(OH_ArkUI_NativeModule_UIAgentTreeRequest*, bool);
    const Setter setters[] = {
        OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes,
        OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo,
        OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo,
        OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties,
        OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties
    };
    for (size_t index = 0; index < flags.size(); ++index) {
        code = setters[index](request.get(), flags[index]);
        if (code != ARKUI_ERROR_CODE_NO_ERROR) {
            Throw(env, "tree option", code);
            request.reset();
            return request;
        }
    }
    if (!ApplyOcclusion(env, request.get(), visible, occluded, threshold)) {
        request.reset();
    }
    return request;
}
```

### 同步采集控件树并读取结果

示例的CollectTree函数先复用上文CreateRequest创建请求并获取ArkUI_ContextHandle，随后调用[OH_ArkUI_NativeModule_UIAgentGetTreeJson()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejson)同步采集控件树；采集成功后，通过辅助函数JsonString读取采集结果并复制为ArkTS字符串供后续解析流程使用。JsonString的实现见[读取JSONWrapper对象内容](ndk-ui-info-data-structure.md#读取jsonwrapper对象内容)。

<!-- @[ui_tree_sync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
napi_value CollectTree(napi_env env, napi_callback_info info)
{
    napi_value args[TREE_ARG_COUNT];
    if (!Arguments(env, info, TREE_ARG_COUNT, args)) {
        return nullptr;
    }
    auto request = CreateRequest(env, args[OPTIONS_ARG]);
    if (!request) {
        return nullptr;
    }
    auto context = GetContext(env, args[CONTEXT_ARG]);
    if (!context) {
        return nullptr;
    }
    OH_ArkUI_NativeModule_UIJsonWrapper* json = nullptr;
    auto code = OH_ArkUI_NativeModule_UIAgentGetTreeJson(context, request.get(),
        OH_ARKUI_NATIVE_MODULE_UI_JSON_COMPACT, &json);
    if (code != ARKUI_ERROR_CODE_NO_ERROR) {
        return Throw(env, "tree collection", code);
    }
    auto result = JsonString(env, json);
    OH_ArkUI_NativeModule_UIJsonWrapperDestroy(json);
    return result;
}
```

### 异步采集控件树并清理结果

以下示例通过[OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejsonasync)接口，实现异步请求提交与请求对象生命周期的解耦：请求对象仅承载本次采集配置，提交后即可销毁，不必保留到回调结束。

上述机制允许开发者将业务数据和结果对象分别管理。异步采集设置的回调可能在提交调用返回前发生，因此开发者应在提交前准备好回调所需业务数据；回调返回的是采集执行时的界面，不是提交请求时的界面。

<!-- @[ui_tree_async](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
napi_value CollectTreeAsync(napi_env env, napi_callback_info info)
{
    napi_value args[TREE_ARG_COUNT];
    if (!Arguments(env, info, TREE_ARG_COUNT, args)) {
        return nullptr;
    }
    auto request = CreateRequest(env, args[OPTIONS_ARG]);
    if (!request) {
        return nullptr;
    }
    auto context = GetContext(env, args[CONTEXT_ARG]);
    if (!context) {
        return nullptr;
    }
    napi_value promise = nullptr;
    auto token = AddPending(env, promise);
    if (token) {
        uint64_t requestId = 0;
        auto code = OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync(context, request.get(),
            OH_ARKUI_NATIVE_MODULE_UI_JSON_COMPACT, OnTree, reinterpret_cast<void*>(token), &requestId);
        RejectSubmission(token, code);
    }
    return promise;
}
```

示例中的OnTree用于处理回调结果：请求成功（错误码为ARKUI_ERROR_CODE_NO_ERROR）时，回调收到的JSONWrapper对象所有权转移给应用，由owned在回调结束时销毁；请求失败时回调收到的对象为NULL。即使示例页面已退出、不再存在对应Pending任务，也会清理迟到结果。

<!-- @[ui_tree_complete](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
void OnTree(ArkUI_ContextHandle context, uint64_t requestId, ArkUI_ErrorCode code,
    OH_ArkUI_NativeModule_UIJsonWrapper* json, void* userData)
{
    std::unique_ptr<OH_ArkUI_NativeModule_UIJsonWrapper,
        decltype(&OH_ArkUI_NativeModule_UIJsonWrapperDestroy)> owned(json, OH_ArkUI_NativeModule_UIJsonWrapperDestroy);
    auto job = TakePending(reinterpret_cast<uintptr_t>(userData));
    if (!job) {
        return;
    }
    napi_handle_scope scope = nullptr;
    if (napi_open_handle_scope(job->owner->env, &scope) != napi_ok) {
        return;
    }
    if (code != ARKUI_ERROR_CODE_NO_ERROR) {
        Reject(job, "tree completion", code);
    } else {
        auto value = JsonString(job->owner->env, json);
        if (value) {
            napi_resolve_deferred(job->owner->env, job->deferred, value);
        } else {
            Reject(job, "JSON bridge", BRIDGE_ERROR);
        }
    }
    napi_close_handle_scope(job->owner->env, scope);
}
```

### 控件树采集结果示例

采集成功后，同一节点可以同时具有默认信息、交互信息、无障碍信息和两个高级属性组。高级视觉字段与高级功能字段分别位于advanced.visual和advanced.functional对象下，详细字段、值类型和说明分别见附录中的[高级视觉字段](ndk-ui-appendix.md#高级视觉字段)和[高级功能字段](ndk-ui-appendix.md#高级功能字段)。以下为Text节点的局部格式示例：

```json
{
  "$type": "Text",
  "clickable": true,
  "accessibilityContent": "示例文本",
  "advanced": {
    "visual": {
      "fontScale": 1,
      "fontWeightScale": 1,
      "from TextEngine paragraphs_ info": {
        "DidExceedMaxLines": false,
        "GetTextWidth": 120,
        "GetHeight": 24,
        "GetLineCount": 1,
        "GetLongestLine": 120,
        "GetLongestLineWithIndent": 120
      }
    },
    "functional": {
      "BindSelectionMenu": true
    }
  }
}
```

### 解析控件树采集结果

本节先说明采集结果的数据结构与字段语义，再给出解析和查找目标节点的函数，随后说明节点属性的读取规则，最后以示例页面的collect方法串联从采集到解析的完整流程。

<!-- @[ui_tree_types](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/common/Collection.ets) -->

```TypeScript
export interface TreeNode {
  $ID?: number;
  $type?: string;
  compid?: string;
  $children?: TreeNode[];
}
export interface TreeEnvelope {
  schemaVersion: number;
  treeInfo: TreeNode | null;
}
```

上述结构中，schemaVersion为协议版本，解析前应先校验其取值；treeInfo为根节点对象或null，为null时表示本次无根节点，属正常的成功结果，不应按调用失败处理；节点对象通过\$children组织层级，compid对应组件字符串标识，\$ID为整数节点ID。页面变化后应重新获取目标，不把快照中的整数节点ID视为长期有效引用。

<!-- @[ui_tree_parse_find](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/common/Collection.ets) -->

```TypeScript
export function parseTree(value: string): TreeEnvelope {
  const tree: TreeEnvelope = JSON.parse(value) as TreeEnvelope;
  if (tree.schemaVersion !== 1) {
    throw new Error('Unsupported tree schema');
  }
  return tree;
}

export function findNode(tree: TreeEnvelope, componentId: string): TreeNode | undefined {
  if (tree.treeInfo === null) {
    return undefined;
  }
  const nodes: TreeNode[] = [tree.treeInfo];
  while (nodes.length > 0) {
    const node: TreeNode | undefined = nodes.pop();
    if (node === undefined) {
      continue;
    }
    if (node.compid === componentId) {
      return node;
    }
    if (node.$children !== undefined) {
      for (const child of node.$children) {
        nodes.push(child);
      }
    }
  }
  return undefined;
}
```

parseTree在解析后校验schemaVersion取值，拒绝不支持的协议版本；findNode从treeInfo出发按\$children遍历，按compid匹配目标节点，treeInfo为null或未找到匹配时返回undefined。

解析节点属性时，需先区分两种情况：\$attrs是节点上的嵌套对象，其中的字段（如[Toggle](../reference/apis-arkui/arkui-ts/ts-basic-components-toggle.md)的isOn、Swiper的scrollAxis）按node.\$attrs.isOn层级读取，点访问有效；padding.right则是包含点号的完整字段名，位于advanced.visual下，读取方式为visual["padding.right"]，不能按visual.padding.right逐级取值。除嵌套路径外，字段名的大小写、空格和标点均属于名称的一部分。字段未出现时应按附录[控件树采集结果的字段解析](ndk-ui-appendix.md#控件树采集结果的字段解析)中该字段的说明判断语义。

示例代码的collect方法将采集与解析串联：先通过busy标志位避免重复提交，再按所选路径调用同步或异步采集接口，随后解析结果、查找目标节点并显示。

<!-- @[ui_tree_page_collect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/TreePage.ets) -->

```TypeScript
  private async collect(asynchronous: boolean): Promise<void> {
    if (this.busy) { return; }
    this.busy = true;
    const options: TreeOptions = {
      visibleOnly: this.visibleOnly, filterLayout: this.filterLayout,
      filterOccluded: this.filterOccluded, occlusionThreshold: this.occlusionThreshold,
      interaction: this.interaction, accessibility: this.accessibility,
      visual: this.visual, functional: this.functional
    };
    try {
      const context: UIContext = this.getUIContext();
      const value: string = asynchronous ? await collectTreeAsync(context, options) : collectTree(context, options);
      if (!this.active) { return; }
      const tree: TreeEnvelope = parseTree(value);
      const target: TreeNode | undefined = findNode(tree, 'treeTarget');
      const hidden: TreeNode | undefined = findNode(tree, 'hiddenTarget');
      const occluded: TreeNode | undefined = findNode(tree, 'occludedTarget');
      const faint: TreeNode | undefined = findNode(tree, 'occludedFaintTarget');
      this.status = `schema=${tree.schemaVersion}; target=${target !== undefined}; ` +
        `hidden=${hidden !== undefined}; occluded=${occluded !== undefined}; ` +
        `faint=${faint !== undefined}; nodes=${countNodes(tree)}`;
      this.result = target === undefined ? value.slice(0, OUTPUT_LIMIT) :
        JSON.stringify(target, null, 2).slice(0, OUTPUT_LIMIT);
    } catch (error) {
      if (this.active) { this.status = failure(error); }
    } finally {
      if (this.active) { this.busy = false; }
    }
  }
```

## 常见问题

以下提供采集结果结构、字段解析和错误处理的常见问题的解决措施，帮助区分过滤结果与调用失败。

### 控件树采集结果中的节点数少于页面声明的组件数

**问题现象**

页面声明了若干组件，控件树采集调用成功，但结果中的节点数量少于预期。

**可能原因**

- 使用可见树采集，被可见性、裁剪、离屏过滤的节点不在结果中。
- 部分节点尚未创建或已销毁，不在当前界面树中。
- 开启纯布局过滤后，无保留信息的纯布局容器节点被省略。
- 可见树开启遮挡过滤后，被完全遮挡的节点从结果中移除。
- Web<!--Del-->、UIExtensionComponent<!--DelEnd-->、XComponent等内容边界组件仅采集节点本身，不展开内部内容。

**解决措施**

- 先使用全量树并关闭纯布局过滤检查结构，确认目标节点是否存在。
- 逐项开启可见树、纯布局过滤、遮挡过滤等选项比较差异，定位被过滤的节点。
- 内容边界组件的内部节点不采集属预期行为，按其承载机制单独获取内部信息。

### 控件树采集结果未输出部分字段或advanced对象

**问题现象**

采集调用成功，但结果中缺少部分字段或整个advanced对象，无法区分是采集失败还是字段本身未输出。

**可能原因**

- advanced对象未输出：视觉和功能开关均关闭时，组件节点不输出advanced对象；开关开启后，语法节点（不对应独立组件实体，如自定义组件包装节点JsView、行内文本[Span](../reference/apis-arkui/arkui-ts/ts-basic-components-span.md)、渲染控制[ForEach](../reference/apis-arkui/arkui-ts/ts-rendering-control-foreach.md)等）以及内容边界组件（Web<!--Del-->、UIExtensionComponent<!--DelEnd-->、XComponent等）的节点仍不输出advanced。
- 属性组为空对象：开启的属性组没有可采集字段时，组对象为`{}`，不代表采集失败。
- 字段未输出，常见原因包括：
  - 开关未开启：交互信息、无障碍信息、高级视觉、高级功能开关分别控制各自的字段组。
  - 字段不属于该组件：各字段表按组件列出适用字段，如scrollAxis仅适用于[Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md)。
  - 属性未设置：组件未设置对应属性时，相关字段不输出，如compid、backgroundColor。
  - 特定输出条件：如active、visible仅在对应状态为false时输出，未出现即表示相反状态；opacity仅在已设置且不等于1.0时输出。

**解决措施**

- 确认采集开关已开启，且目标节点属于会输出该字段的节点范围；语法节点和内容边界组件的节点不输出advanced对象，属预期行为，无需按失败处理。
- 按附录[控件树采集结果的字段解析](ndk-ui-appendix.md#控件树采集结果的字段解析)中该字段的输出条件判断字段是否应输出。
- 组件未设置对应属性时，先在页面设置属性后重新采集验证采集功能是否正常。

