# Collecting Component Tree Information

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=55f52392d641f8989d1d024073c2c714912a8e40 translatedAt=2026-12-10T06:33:24.977Z pushedAt=2026-12-10T11:16:57.647Z nl=1 -->

## Overview

Starting from API version 26.1.0, an application can collect component tree information and read the node hierarchy, node IDs, and attributes in a UI instance. Based on the collection result, the application can locate the target node, or obtain the interaction information, accessibility information, and advanced attributes of a component as required. During collection, you can enable pure layout filtering and occlusion filtering as required to reduce the number of nodes in the result.

> **NOTE**
>
> - The examples in this topic provide only the calling methods of the core APIs. For the complete example project, see <!--RP1-->[UI Information Collection and Interaction Injection Example Project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection)<!--RP1End-->.

## Constraints

The collection range, result size, and thread conditions affect whether a request succeeds. Confirm the following limitations before calling the APIs.

- Both the synchronous and asynchronous collection APIs must be called on the UI thread of the target instance. For details, see the API declarations of [OH_ArkUI_NativeModule_UIAgentGetTreeJson](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejson) and [OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejsonasync).
- If a previous asynchronous tree request has not completed, submitting another asynchronous request returns [ARKUI_ERROR_CODE_COMMAND_UNFINISHED](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode).
- A single result contains at most 5000 nodes, and the JSON size does not exceed 5 MiB. The size limit is based on the number of JSON bytes in compact format. If you select the pretty-print format, indentation and line breaks increase the byte count, and a request whose formatted output itself exceeds 5 MiB also fails. When the limit is exceeded, the entire request fails and the collection result is empty.
- This API collects only the tree structure within the application process. If the application uses cross-process components such as [Web](../reference/apis-arkweb/arkts-basic-components-web.md)<!--Del-->, [UIExtensionComponent](../reference/apis-arkui/arkui-ts/ts-container-ui-extension-component-sys.md)<!--DelEnd-->, or [XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md), their internal content is not collected.
- When a field does not appear, do not directly treat its value as false or 0. Determine the semantics based on the output conditions of the field in [Field Parsing of Component Tree Collection Result](ndk-ui-appendix.md#field-parsing-of-the-control-tree-collection-result) in the appendix.
- The asynchronous return mode does not eliminate the collection overhead on the UI thread. Collecting in scenarios where the component tree is overly complex may severely affect the normal service or memory usage of the application. Avoid calling the collection APIs at a high frequency.
- Occlusion filtering takes effect only on visible tree requests. Enabling occlusion filtering for a full tree request fails and the original configuration is retained.

## Available APIs

The following table describes the key APIs for component tree collection. For details about the APIs, see the API reference [ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md).

### Request Object Management

**Table 1** Key APIs for request object management

| API                                                                                                                                                  | Description                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestCreate](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestcreate)   | Creates a full tree or visible tree request. |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestDestroy](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestdestroy) | Destroys the request object.           |

### Collection Configuration

The following describes the purpose of each configuration API. For the parameters, default values, applicable request types, and return values, see the API declarations in [ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md):

**Table 2** Key APIs for collection configuration

| API                                                                                                                                                                                                | Description                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilterpurelayoutnodes)             | Sets whether to filter pure layout nodes.       |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes)                 | Sets whether to filter fully occluded nodes. |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold)     | Sets the occlusion opacity threshold.         |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetinteractioninfo)                         | Sets whether to collect interaction information.         |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetaccessibilityinfo)                     | Sets whether to collect accessibility information.       |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectvisualproperties)         | Sets whether to collect advanced visual attributes.     |
| [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectfunctionalproperties) | Sets whether to collect advanced functional attributes.     |

The switches are independent of each other and do not automatically enable other attribute groups. For the field group details corresponding to each attribute switch, see [Field Parsing of Component Tree Collection Result](ndk-ui-appendix.md#field-parsing-of-the-control-tree-collection-result) in the appendix. For the value range, default value, and effective conditions of the occlusion opacity threshold, see the API declaration of [OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold). Collection only reads the configuration and state of controls and does not trigger shortcut keys, execute layout, or call event callbacks.

### Collection Entry

**Table 3** Key APIs for collection entry

| API                                                                                                                                              | Description       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| [OH_ArkUI_NativeModule_UIAgentGetTreeJson](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejson)           | Synchronous collection. |
| [OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejsonasync) | Asynchronous collection. |

## Filtering Rules and Output Examples

First select the tree range and attribute switches based on the task, and then parse the result based on the actual field paths, types, and appearance conditions.

### Pure Layout Node Determination

After [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterPureLayoutNodes](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilterpurelayoutnodes) is enabled, the framework first determines whether a node falls within the candidate node range, and then determines whether the node has semantic, interaction, state, or display information that needs to be retained. A node is omitted from the result tree only when it is a candidate type and has no information to retain. The collection root node is not subject to this rule and is always retained. Filtering only changes the returned JSON tree; it does not modify the actual component tree of the application, nor does it add a field indicating the filtering state. The retained child nodes of an omitted node are promoted to the `$children` of the nearest retained ancestor in the original order. A node with no retainable child nodes disappears from the result tree.

- **Candidate nodes**: [Row](../reference/apis-arkui/arkui-ts/ts-container-row.md), [Column](../reference/apis-arkui/arkui-ts/ts-container-column.md), [Stack](../reference/apis-arkui/arkui-ts/ts-container-stack.md), [Flex](../reference/apis-arkui/arkui-ts/ts-container-flex.md), and [RelativeContainer](../reference/apis-arkui/arkui-ts/ts-container-relativecontainer.md).

Candidate nodes must also pass the retention determination. The following are reverse conditions; a node that meets any of them is retained and is not omitted from the result tree:

- **Component identifier**: A node with a non-empty identifier set through [id](../reference/apis-arkui/arkui-ts/ts-universal-attributes-component-id.md#id) is retained, and the identifier is represented by compid in the result.
- **Accessibility semantics**: A node with a non-empty [accessibilityText](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitytext), [accessibilityDescription](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitydescription), or [accessibilityRole](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilityrole18); an [accessibilityGroup](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitygroup) with the value true; a valid [accessibilityVirtualNode](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilityvirtualnode11); or explicitly set state attributes such as [accessibilitySelected](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilityselected13) and [accessibilityChecked](../reference/apis-arkui/arkui-ts/ts-universal-attributes-accessibility.md#accessibilitychecked13) (explicitly setting them to false is also valid) is retained.
- **Interaction and focus**: A node configured with [onClick](../reference/apis-arkui/arkui-ts/ts-universal-events-click.md#onclick), [onTouch](../reference/apis-arkui/arkui-ts/ts-universal-events-touch.md#ontouch), [onMouse](../reference/apis-arkui/arkui-ts/ts-universal-mouse-key.md#onmouse), [gestures](../reference/apis-arkui/arkui-ts/ts-gesture-settings.md), a non-empty [responseRegion](../reference/apis-arkui/arkui-ts/ts-universal-attributes-touch-target.md#responseregion), a non-default [hitTestBehavior](../reference/apis-arkui/arkui-ts/ts-universal-attributes-hit-test-behavior.md#hittestbehavior), [focusable](../reference/apis-arkui/arkui-ts/ts-universal-attributes-focus.md#focusable), [tabIndex](../reference/apis-arkui/arkui-ts/ts-universal-attributes-focus.md#tabindex9), or a valid [keyboardShortcut](../reference/apis-arkui/arkui-ts/ts-universal-events-keyboardshortcut.md#keyboardshortcut) is retained.
- **Callbacks and state**: A node configured with callbacks such as [onDragStart](../reference/apis-arkui/arkui-ts/ts-universal-events-drag-drop.md#ondragstart), [onAppear](../reference/apis-arkui/arkui-ts/ts-universal-events-show-hide.md#onappear), [onAreaChange](../reference/apis-arkui/arkui-ts/ts-universal-component-area-change-event.md#onareachange), and [onSizeChange](../reference/apis-arkui/arkui-ts/ts-universal-component-size-change-event.md#onsizechange), or a node explicitly disabled through [enabled](../reference/apis-arkui/arkui-ts/ts-universal-attributes-enable.md#enabled) is retained.
- **Display and position**: A layout container may also be retained when it needs to present its own appearance or position. For example, a non-transparent [backgroundColor](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundcolor), [border](../reference/apis-arkui/arkui-ts/ts-universal-attributes-border.md#border), or similar configuration can retain a node. The setting of position and size attributes does not participate in the determination. For details, see [FAQs](#faqs).

### Occlusion Filtering Determination

When collecting the component tree, you can configure occlusion filtering to omit nodes that are completely occluded by upper-layer content from the result tree.

> **NOTE**
>
> Omitted nodes represent only the parts that can be determined to be occluded. When you need to determine what the user actually sees, combine the full tree with the service state. When you need the complete structure, disable occlusion filtering and use the full tree. Enabling occlusion filtering increases the computation load, which becomes more noticeable as the UI becomes more complex. Enable it only when you need to reduce the result size.

- Configure occlusion filtering.

  The steps for configuring occlusion filtering are as follows. For a specific example, see [Creating and Configuring the Request](#creating-and-configuring-the-request).

  1. Create a visible tree request: Call [OH_ArkUI_NativeModule_UIAgentTreeRequestCreate](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestcreate), and pass [OH_ARKUI_NATIVE_MODULE_UI_AGENT_TREE_VISIBLE](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreetype) as the tree type.
  2. Enable occlusion filtering: Call [OH_ArkUI_NativeModule_UIAgentTreeRequestSetFilterOccludedNodes](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetfilteroccludednodes), and pass true for enabled to filter fully occluded nodes from the returned UI tree.
  3. Set the threshold: Call [OH_ArkUI_NativeModule_UIAgentTreeRequestSetOcclusionOpacityThreshold](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetocclusionopacitythreshold). The value range is [0.0, 1.0].

  After the threshold is lowered, more semi-transparent nodes can serve as occluders. The target is still omitted from the result only when it is completely covered.

- Occlusion filtering determination rules.

  1. Traverse the visible tree in drawing order, and record the effective visible area of each node (the rectangular range of the node relative to the window; the area of an occluder is also clipped by ancestors and converged to the window boundary) and the final opacity.
  2. Only a node whose final opacity reaches the threshold can serve as an occluder and participate in the determination. The final opacity is determined by the product of the ancestor opacities multiplied layer by layer and the node's own [backgroundColor](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundcolor).
  3. Accumulate the occlusion area from top to bottom. The determination targets are limited to leaf nodes whose complete filling can be determined. A node is determined to be occluded only when its effective visible area is completely covered.
  4. Occluded nodes are omitted from the result tree.

- Typical scenarios of occlusion filtering.

  In the following scenarios, when the occluder's area completely covers the target and its opacity reaches the threshold, the node is omitted from the result.

  | Scenario | Reason for omission |
  | --- | --- |
  | An opaque solid-color area completely covers the target | The opaque area of an occluder such as a full-screen mask or a solid-color background completely contains the effective visible area of the target. |
  | Multiple opaque areas are seamlessly joined | There is no gap between adjacent cards or list items, and the joined area completely covers the target. |
  | A semi-transparent occluder reaches the threshold | When the final opacity of the occluder is 0.6 and the threshold is set to 0.5, its area can participate in the occlusion determination. |
  | A sibling node drawn later at the same level completely covers the target | In a stacked container, a later-drawn opaque sibling node completely covers an earlier-drawn node. |

- Node retention policy.

  When the information required for occlusion determination cannot be determined, the node is retained in the collection result.

  **Coverage determination does not hold**: The shape or position of the occluder, or the drawing range of the target, cannot be fully expressed as a rectangle.

  | Scenario | Reason for retention |
  | --- | --- |
  | The occluder covers only part of the target, or their edges only touch | The union of the areas does not completely cover the effective visible area of the target. |
  | The occluder has rounded corners, a circular or irregular shape, or mask clipping | The rounded corner gaps cannot be represented as a rectangle. Approximating them as a rectangle would misjudge the target as occluded. |
  | The occluder has rotation or 3D perspective transformation | The actual covered area after transformation cannot be expressed as a rectangle. |
  | There is a gap between the occluder and the target | The coverage determination does not fill gaps, and the part of the target exposed by the gap must still be retained. |
  | The target has overflow content, shadow, or outer glow | The shadow and outer glow extend beyond the target area, so the actual coverage range cannot be determined. |
  | The target itself has rotation or perspective transformation | The target area cannot be precisely determined, so it is usually retained. |
  | The drawing range of the target cannot be determined to be its own boundary | When drawing is not clipped to the boundary through [clip](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sharp-clipping.md#clip12), the actual drawing range cannot be determined. Nodes such as text, images, and buttons are retained even if they are completely covered by an opaque mask. |
  | The coverage relationship is reflected only by hierarchy order or zIndex | The coverage determination is based only on rectangular areas, not on hierarchy order or zIndex, so the target is retained. |

  **Opacity cannot be determined**: The drawing content of the occluder or the target cannot be determined to be a complete opaque fill, so it cannot serve as an occluder.

  | Scenario | Reason for retention |
  | --- | --- |
  | The occlusion effect comes from the content of text, icons, or images | Glyph gaps, transparent pixels, and blank space make the fill incomplete. |
  | A gradient, blur, blend, mask, foreground image, or background image serves as the occluder | The fill effect cannot be determined to be a single opaque rectangle. |
  | The opacity of the occluder itself or its ancestor is below the threshold | The final opacity is insufficient, so it cannot serve as an occluder. |
  | The occluder has a border, outer border, or shadow | The drawing effect extends beyond the background color area, and the coverage range cannot be converged to a rectangular area. |
  | An animation or transition is in progress | The area and opacity are changing, and a snapshot cannot serve as evidence. |
  | The target itself has a foreground, mask, or graphic effect | The target cannot be determined to be a complete fill, so it does not participate in the determination. |
  | A container node serves as the target | Its visibility is determined by the content of its child nodes, so its own complete filling cannot be determined. |

  **External content or beyond the determination range**: The content is drawn by the component itself or an independent process, the target itself does not have a determinable drawing area, or it is not located in the window of this collection.

  | Scenario | Reason for retention |
  | --- | --- |
  | [Web](../reference/apis-arkweb/arkts-basic-components-web.md), [XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md), [Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md), [EmbeddedComponent](../reference/apis-arkui/arkui-ts/ts-container-embedded-component.md)<!--Del-->, [Form](../reference/apis-arkui/arkui-ts/ts-basic-components-formcomponent-sys.md), [Plugin](../reference/apis-arkui/arkui-ts/ts-basic-components-plugincomponent-sys.md), or [UIExtensionComponent](../reference/apis-arkui/arkui-ts/ts-container-ui-extension-component-sys.md)<!--DelEnd--> serves as the occluder | The content is drawn by the component itself or an independent process, so the collection cannot read the internal drawing content and cannot determine its opaque area. |
  | Pop-up layers, subwindows, system floating windows, or the soft keyboard of other windows | They are not in the window of this collection and do not participate in occlusion filtering. Pop-up layers within this window participate in the determination. |
  | Pop-up components: [CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md), [AlertDialog](../reference/apis-arkui/arkui-ts/ts-methods-alert-dialog-box.md), [ActionSheet](../reference/apis-arkui/arkui-ts/ts-methods-action-sheet.md) | The mask is mostly semi-transparent, and the panel mostly has rounded corners and contains child nodes, so it cannot be determined whether the target is necessarily fully occluded. |
  | Menu and prompt components: [Menu](../reference/apis-arkui/arkui-ts/ts-basic-components-menu.md), [Toast](../reference/apis-arkui/arkts-apis-uicontext-promptaction.md#showtoast) | The host window mostly has a transparent container, so it cannot be determined whether the target is necessarily fully occluded. |
  | Pop-up APIs: [bindPopup](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md#bindpopup), [bindMenu](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindmenu), [bindContextMenu](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindcontextmenu8), [bindSheet](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#bindsheet), [bindContentCover](../reference/apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md#bindcontentcover) | The mask or host container is transparent, so it cannot be determined whether the target is necessarily fully occluded. |
  | Accessibility focus frame, overlay, or custom drawing phase | These belong to additional drawing phases and do not serve as occluders. |
  | A syntax node serves as the target | It does not correspond to specific drawing and does not have a determinable area. |
  | The drawing order cannot be determined, or the node is not synchronized with the actual drawing | The snapshot is incomplete, so no conclusion can be drawn. |
  | The number of nodes, hierarchy depth, or complexity of the occlusion area exceeds the computation limit | The determination cannot be completed, and no node is omitted from the result in this collection. |

The following steps use the sample project as context: obtain the target UI instance, create a request, collect data, and parse the result. Synchronous and asynchronous collection are alternative paths and do not need to be executed in sequence. For guidance on determining and handling the return values of each API, see [Exception Handling](#exception-handling). For error code definitions and the complete set of values, refer to the declaration of each API and [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode).

The development process is as follows:

```json
{
  "$type": "Text",
  "clickable": true,
  "accessibilityContent": "Sample text",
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

## How to Develop

The following steps are described in the context of the sample project: obtain the target UI instance, create a request, collect data, and parse the result. Synchronous and asynchronous collection are alternative paths and do not need to be executed in sequence. For guidance on determining and handling the return value of each API, see [Exception Handling](#exception-handling). Error code definitions and the complete value ranges are subject to each API declaration and [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode).

The development process is as follows:

| Stage       | Main tasks                                                                             | Description                         |
| ------------ | -------------------------------------------------------------------------------------- | ------------------------------ |
| Preparation       | [Preparing the Project and Target Page](#preparing-the-project-and-target-page), [Managing the Context Lifecycle](#managing-the-context-lifecycle) | Obtain and reuse the Context.          |
| Configuration       | [Creating and Configuring the Request](#creating-and-configuring-the-request)                                                    | Select the tree type and enable collection switches.   |
| Collection       | [Synchronous Collection and Reading Results](#synchronous-collection-and-reading-results) or [Asynchronous Collection and Result Cleanup](#asynchronous-collection-and-result-cleanup) | Choose one: synchronous or asynchronous.           |
| Parsing       | [Parsing Results and Calling from the Page](#parsing-results-and-calling-from-the-page)                                        | Verify the protocol version and locate the target node. |
| Return value handling | [Exception Handling](#exception-handling)                                                                | Perform branch handling based on error codes.           |

### Preparing the Project and Target Page

For general NDK project creation, ArkTS-to-Native bridging, and build configuration, see [NDK-Based UI Development Overview](ndk-build-ui-overview.md) and [Accessing the ArkTS Page](ndk-access-the-arkts-page.md). This topic uses an SDK of API version 26.1.0 or later that includes the relevant APIs, and ensures that the device implementation matches the SDK.

Tree collection uses `<arkui/ui_info_collection.h>`, and JSON objects use `<arkui/ui_json_wrapper.h>`. For rules on constructing, reading, and destroying request results, see [UI Information Data Format](ndk-ui-info-data-structure.md).

The collection targets in the example include a normal input field, hidden nodes, and two groups of fully covered demonstration nodes: one group covered by an opaque layer and the other covered by a layer with opacity 0.5. The application obtains the [ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md) through the [UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md) of the current page and invokes collection from a UI thread event. The integer node IDs in the tree differ from the string identifiers set on components through .id(); the two must be distinguished during business locating.

### Managing the Context Lifecycle

The validity periods of the context handle and the UI instance are managed separately. The following restrictions must be observed when obtaining, reusing, and exiting.

> **Note:**
>
> Currently, [OH_ArkUI_GetContextFromNapiValue](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue) does not provide a public handle release method, so repeatedly obtained handles cannot be released. The following bridge snippet demonstrates the calling method and should not be used as a complete solution for repeatedly obtaining handles. Do not write your own release logic, or call free or delete on the handle.

Between multiple business operations on the same valid UI instance, the obtained handle should be stored centrally and reused to avoid re-obtaining it for each collection. Multiple instances should be managed separately and should not be reused across windows; after an instance exits, stop using its handle to initiate requests. The cache only reduces repeated retrieval. Handles acquired repeatedly currently cannot be released, and the cache does not extend the lifecycle of the UI instance itself.

If an asynchronous request is still in progress, the handle, business data, and result object must be managed separately according to the lifecycle requirements of their corresponding APIs. Currently there is no handle release method, so repeatedly obtaining handles may cause leaks; once an API provides a release method, perform cleanup per its API documentation.

### Creating and Configuring the Request

The example's CreateRequest creates a full-tree or visible-tree request based on the page options and sets five switches: pure-layout filtering, interaction information, accessibility information, advanced visual properties, and advanced functional properties. Occlusion filtering and the occlusion opacity threshold are delivered only for visible-tree requests.

<!-- @[ui_tree_create_request](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// Occlusion filtering and its opacity threshold are supported only for visible-tree requests:
// Calling them on a full tree returns ARKUI_ERROR_CODE_ATTRIBUTE_OR_EVENT_NOT_SUPPORTED. Therefore, both configurations are placed in the visible-tree branch.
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
    // The threshold is not involved in the decision when occlusion filtering is disabled, but is still sent with the request.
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

When creating a request, set only the options needed for this collection. For the complete determination of pure-layout nodes and hierarchy changes, see [Pure-Layout Node Determination](#pure-layout-node-determination); for the occlusion filtering determination rules, see [Occlusion Filtering Determination](#occlusion-filtering-determination). Occlusion filtering and its opacity threshold are supported only for visible-tree requests. The example places both configurations in the visible-tree branch: when occlusion filtering is off, the threshold does not participate in determination but is still delivered with the request.

### Synchronous Collection and Reading Results

CollectTree in the same file checks the Context and the request, then calls the synchronous API, copies the result into an ArkTS string, and destroys the JSONWrapper. For the rules on reading JsonString, see [Reading JSONWrapper Object Content](ndk-ui-info-data-structure.md#reading-jsonwrapper-object-content).

<!-- @[ui_tree_sync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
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

### Asynchronous Collection and Result Cleanup

CollectTreeAsync is still submitted from the target UI thread and returns a Promise wrapped by the example. The request object can be destroyed after submission and does not need to be kept until the callback ends; business data and result objects are managed separately. The asynchronous callback may occur before the submission call returns, so prepare the business data required by the callback before submission.

<!-- @[ui_tree_async](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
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

OnTree handles the callback result. The completion callback transfers ownership of the JSONWrapper to the application, and owned is responsible for destroying it; even if the example page has already exited and the corresponding Pending task no longer exists, late results are cleaned up. TakePending, Reject, and the Promise wrapper are all located in the same example file and are not new platform capabilities.

<!-- @[ui_tree_complete](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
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

### Parsing Results and Calling from the Page

In the result, schemaVersion is the protocol version, and treeInfo is the root node object or null. Applications traverse by `$children`, match component string identifiers through compid, and read the `$ID` integer identifiers. After the page changes, re-obtain the target rather than treating the node IDs in the snapshot as long-term valid references.

The example declares the field types it uses and provides parsing and lookup functions. The field model is only for the application to read the required information and is not a substitute for the structs declared by the SDK.

<!-- @[ui_tree_types](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/common/Collection.ets) -->

``` TypeScript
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

<!-- @[ui_tree_parse_find](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/common/Collection.ets) -->

``` TypeScript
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

The collect method in TreePage passes eight options, chooses the synchronous or asynchronous path, and then finds the target node by identifier and updates the state. The page state, imports, and lifecycle functions are in the same file; active prevents the result from updating an exited page and does not cancel the framework request.

<!-- @[ui_tree_page_collect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/TreePage.ets) -->

``` TypeScript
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

## Exception handling

The return values of the APIs are organized into three stages: request creation and configuration, synchronous collection, and asynchronous submission and callback. The handling suggestions are as follows.

### Handling Request Creation and Configuration Return Values

[OH_ArkUI_NativeModule_UIAgentTreeRequestCreate](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestcreate) is used to create a request object. For the return values and possible causes, see the API declaration and [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). After successful creation, configure and use the request, and finally destroy it through the matching destroy API. When the request is null, check the object creation result and do not continue setting options. The request destroy function has no return value.

| Handling scenario             | Suggested handling                                          |
| ---------------------- | --------------------------------------------------- |
| Invalid tree type or output parameter | Use the declared full-tree/visible-tree enumeration and provide valid output storage. |
| Request object cannot be allocated     | Reduce resource usage and retry; do not retry repeatedly in a loop.        |

The example delivers the occlusion configuration within the visible-tree branch and does not call these two APIs on a full tree. For the remaining five switch functions, only check whether the configuration succeeds; when the application directly configures occlusion filtering and the occlusion opacity threshold, also check the tree type and the threshold range:

| Configuration scenario             | Suggested handling                         |
| ---------------------- | ---------------------------------- |
| Enabling occlusion filtering on a full tree | Use a visible-tree request instead, or disable occlusion filtering. |
| Setting the occlusion opacity threshold | Correct the threshold and tree type before configuring.       |

### Handling Synchronous Collection Return Values

[OH_ArkUI_NativeModule_UIAgentGetTreeJson](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejson) performs synchronous collection. For the return value definitions, see the API declaration and [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). On successful collection, read the result and destroy the JSONWrapper object; a null treeInfo may still be a normal result.

| Handling scenario           | Suggested handling                                                |
| -------------------- | --------------------------------------------------------- |
| Invalid request or parameters     | Check the request creation result and parameters, and use the enumeration values declared by the API.          |
| Invalid Context or thread  | Re-obtain the Context in a valid instance, and schedule the call on the target UI thread. |
| Result too large or insufficient resources | Narrow the collection scope, reduce properties, or enable applicable filtering options.          |
| Other public API failures   | Record the return value and calling conditions; do not subdivide business branches by undisclosed reasons.      |

### Handling Asynchronous Submission and Callback Results

The direct return value of [OH_ArkUI_NativeModule_UIAgentGetTreeJsonAsync](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgettreejsonasync) is used to determine whether the request is accepted, and does not represent successful collection; for the specific definitions, see the API declaration and [ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode). After the request is accepted, check the collection result through the callback.

| Submission scenario           | Suggested handling                                       |
| -------------------- | ------------------------------------------------ |
| Invalid request parameters or callback | Correct the request, callback, request ID output parameter, or format before submitting. |
| Invalid UI instance or thread   | Resubmit on the UI thread of a valid instance.                   |
| Previous asynchronous request not completed | Wait for the previous callback to complete before deciding whether to submit; do not retry repeatedly.   |

The error code in the callback parameters (code in the example) represents the collection result. For the ownership rules of the JSON object, see the parameter description of [OH_ArkUI_NativeModule_UIAgentJsonCallback](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentjsoncallback). Do not treat the complete return value table of the synchronous API as the list of direct return values of the asynchronous submission API.

## FAQs

The following questions cover common inquiries about the collection result structure, filtering rules, field parsing, and asynchronous callbacks, helping you distinguish filtered results from call failures.

### Why Are Fewer Nodes Returned Than the Number of Components Declared on the Page

The collection result is affected by the tree type, whether the node has been created, pure layout filtering, occlusion filtering, and content boundary components. First, use the full tree with pure layout filtering disabled to check the structure, then enable each option one by one and compare the differences. When occlusion filtering is enabled for the visible tree, fully occluded nodes are also omitted from the result. Do not assume that collection will create lazy-loaded content that has not been instantiated.

### Why Did the Number of Tree Nodes Not Increase After Lowering the Occlusion Opacity Threshold

The threshold only determines which nodes can participate in the judgment as the occluding side. The target node must still be confirmed as fully filled, and its effective visible area must be completely covered by the occluding side; neither condition changes with the threshold. Most nodes cannot be confirmed as fully filled, so lowering the threshold usually does not cause more nodes to be omitted; it only affects which semi-transparent content can act as the occluding side.

### Why Is a Container Still Included in the Collection Result After Being Fully Covered

Containers do not participate in occlusion filtering; the judgment applies only to leaf nodes that can be confirmed as fully filled. When a container is fully covered, the leaf nodes inside it that can be judged are omitted from the result, while the container itself is retained.

### Why Cannot Node Omission Be Judged Solely by Attribute Settings or the Current Position

The display and position judgment is based on the node's offset information relative to its parent node, including the actual offset produced by the layout and the offsets the node has had. To determine whether a node is kept or omitted, rely on the offset information and other retention conditions rather than the attribute settings. There are three typical scenarios:

- Nodes that only set size attributes such as [width](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#width) and [height](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#height), or set [offset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-location.md#offset) and [position](../reference/apis-arkui/arkui-ts/ts-universal-attributes-location.md#position) to zero offsets and have no offset relative to the parent node after layout, are still omitted as pure layout containers.

- Nodes that do not set any position attributes but have an offset produced by the parent node's layout are not omitted.

- Nodes whose current position is (0, 0) but that have had an offset are also not omitted.

### Is a Null treeInfo After Successful Collection a Collection Failure

No. treeInfo is the root node object or null; an empty collection content may still correspond to a successful JSON object. It is handled as having no root node, traversal is skipped, and the result object is still released according to the ownership rules.

### Why Are Some Fields or the advanced Object Missing from the Collection Result
When a field does not appear, the reason varies with the hierarchy level (the advanced object, the attribute group, or the field), and its value should not be treated as false or 0 by default. Whether each field is output is determined by the description of that field in the appendix [field parsing of component tree collection result](ndk-ui-appendix.md#field-parsing-of-the-control-tree-collection-result). You can troubleshoot at the following levels:
- **The advanced object is not output**: When both the visual and function switches are disabled, the component node does not output the advanced object. After the switches are enabled, syntax nodes (which do not correspond to specific components, such as JsView nodes, Span, and ForEach) and nodes of content boundary components (Web<!--Del-->, UIExtensionComponent<!--DelEnd-->, XComponent, and so on) still do not output advanced. Other component nodes always output advanced.
- **The attribute group is an empty object**: When an enabled attribute group has no collectable fields, the group object is `{}`, which does not indicate a collection failure.
- **The field is not output**. Common reasons include:
  - The switch is not enabled: The interaction information, accessibility information, advanced visual, and advanced features switches control their respective field groups.
  - The field does not belong to the component: Each field table lists the applicable fields by component. For example, scrollAxis applies only to Swiper.

  - The attribute is not set: When the component does not set the corresponding attribute, the related field is not output, such as compid and backgroundColor.

  - Specific output conditions: For example, active and visible are output only when the corresponding state is false, and their absence indicates the opposite state; opacity is output only when it is set and not equal to 1.0.

### Why Cannot Fields Containing a Dot Be Read

You must first distinguish the two cases: `$attrs` is a nested object on the node, and its fields (such as isOn of Toggle and scrollAxis of Swiper) are read at the `node.$attrs.isOn` hierarchy, where dot access is valid. padding.right, however, is a complete field name containing a dot, located under advanced.visual, and is read as visual["padding.right"], not as visual.padding.right level by level. Apart from nested paths, the case, spaces, and punctuation of a field name are all part of the name.

### Why May the Asynchronous Collection Callback Execute Before the Submission Call Returns

After submission, the request enters the asynchronous process, and the callback may be invoked before the submission call returns. Prepare the service data required by the callback before submission. The callback returns the UI at the time of collection execution, not the UI at the time of request submission. The request object can be destroyed after submission, and the service data and result object are managed separately according to their lifecycles.

### Can Node IDs in the Collection Result Be Stored Long-Term for Later Lookup

No. The collection result is a snapshot of the UI. After the page changes, re-acquire the target, and do not treat node IDs from the snapshot as long-term valid references. The `$ID` integer identifier in the tree differs from the compid string identifier set through the component's .id() method, and the two must be distinguished when locating.

### How to Handle an Oversized Result

When you receive the [ARKUI_ERROR_CODE_RESULT_TOO_LARGE](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) error, select the visible tree as required by your service, disable unnecessary advanced attributes, enable layout-only filtering, or enable occlusion filtering for visible tree requests. The API does not support pagination, so do not repeatedly retry the same large request.
