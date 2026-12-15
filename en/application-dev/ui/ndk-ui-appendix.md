# UI Structured Data Mapping Appendix

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=8c54d6c63e281fc1883b83bf86c0f86266633040 translatedAt=2026-12-10T02:06:03.105Z pushedAt=2026-12-10T02:40:40.631Z nl=1 -->

## Control Command Parameters and Behaviors

This appendix lists the supported components, parameters, boundary rules, and component behaviors of control commands. For the complete JSON structure, command submission method, and return code descriptions, see [Injecting Control Commands](ndk-ui-command-injection.md). The examples below show only the `cmd` object.

For common parameter conventions, see [Command Usage Recommendations](ndk-ui-command-injection.md#command-usage-recommendations). The following sections supplement the component differences, boundary behaviors, and result handling rules of each command. In this document, `L` indicates the valid content length at the time of the operation, `N` indicates the current number of subitems of the component, and the range `[start, end)` includes the start point but excludes the end point.

### addText

**Example**

```json
{
  "type": "addText",
  "action_info": {
    "value": "Sample text",
    "offset": 5
  }
}
```

**Supported Components**

| Component                | Behavior                                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| [TextInput](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md), [TextArea](../reference/apis-arkui/arkui-ts/ts-basic-components-textarea.md) | When `offset` is omitted or `offset > L`, appends to the end; when `offset < 0`, adjusts it to 0; when `0 <= offset <= L`, inserts at the specified position without replacing the existing selection.               |
| [RichEditor](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md) | The insertion position is restricted to the valid content range and adjusted according to [Span](../reference/apis-arkui/arkui-ts/ts-basic-components-span.md) boundaries, pre-commit text (text that has not yet been confirmed during IME composition input), and special content such as [Symbol](../reference/apis-arkui/arkui-ts/ts-basic-components-symbolSpan.md). The `offset` semantics is the position index of the component content, and cannot be simply understood as the byte offset of a plain string. |

**Parameters**

| Parameter     | Mandatory | Type    | Description                               |
| -------- | ---- | ------- | ---------------------------------- |
| value  | Yes   | string  | Text content to append or insert; no content is inserted when it is an empty string.  |
| offset | No   | integer | Insertion position; appends to the end of the current content when omitted. |

### deleteText

**Example**

```json
{
  "type": "deleteText",
  "action_info": {
    "start": 0,
    "end": 5
  }
}
```

**Supported Components**

| Component                | Behavior                                                                                          |
| ------------------- | --------------------------------------------------------------------------------------------- |
| TextInput, TextArea | Endpoints that are omitted or passed as negative numbers are treated as 0. The endpoints are first restricted to `[0, L]`; when the start point is greater than the end point, the two endpoints are swapped; when the two endpoints are equal, nothing is deleted. |
| RichEditor          | Performs the same default value handling and endpoint adjustment, and further clips according to Span boundaries; nothing is deleted when there is no valid intersection.                |

**Parameters**

| Parameter    | Mandatory | Type    | Description             |
| ------- | ---- | ------- | ---------------- |
| start | No   | integer | Start point of the deletion range. |
| end   | No   | integer | End point of the deletion range. |

**Constraints**

- When `start` or `end` is omitted, the corresponding endpoint is treated as 0. When both are omitted, the deletion range is `[0, 0)`, which is empty, so no content is deleted; the command completes normally but the text remains unchanged.
- To clear the text, you can pass an empty string to `setText` without knowing the content length. Alternatively, you can explicitly pass a range covering all content to `deleteText`, for example, `start` as 0 and `end` not less than the content length (the endpoints are restricted to `[0, L]`).

### selectText

**Example**

```json
{
  "type": "selectText",
  "action_info": {
    "selectionStart": 0,
    "selectionEnd": 5
  }
}
```

**Supported Components**

| Component                                                                                     | Behavior                                                                                                                                                        |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Text](../reference/apis-arkui/arkui-ts/ts-basic-components-text.md) | A negative start point is treated as 0, and a negative end point is treated as `L`. Endpoints beyond the range converge to the valid range. When the start point is greater than the end point, the endpoints are swapped. Equal endpoints form an empty selection. The component must be in a selectable state and have a valid layout. When the component is disabled, occluded, or does not support selection, the command still returns success, but the selection does not take effect. |
| TextInput, TextArea | A negative start point is treated as 0, and a negative end point is treated as `L`. Endpoints beyond the range converge to the valid range. When the start point is greater than the end point, the endpoints are swapped. Equal endpoints form an empty selection. |
| RichEditor | When the component has no focus or is in the [enablePreviewText](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md#enablepreviewtext12) (pre-commit) input period, the selection request is ignored. When both endpoints are -1, all content is selected. In other cases, the endpoints are respectively restricted to `[0, L]`; after restriction, when the start point is greater than or equal to the end point, the selection is cleared without swapping the endpoints. |

**Parameters**

| Parameter             | Mandatory | Type    | Description                 |
| ---------------- | ---- | ------- | -------------------- |
| selectionStart | Yes   | integer | Text position of the selection start point. |
| selectionEnd   | Yes   | integer | Text position of the selection end point. |

### copy

**Example**

```json
{
  "type": "copy",
  "action_info": {}
}
```

**Supported Components**

| Component | Behavior |
| ---- | ---- |
| Text | Performs default copy on the current text selection area. The component must be in a selectable and copyable state and already have selected text. When the component is in a state that does not support selection or copy, default copy is not performed. |
| TextInput, TextArea | Performs default copy on the current text selection area. Copy is rejected in password mode (when [type](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md#type) is [InputType.Password](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md#inputtype)) or when [copyOption](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md#copyoption9) is [None](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#copyoptions9). When there is no selected text or the text selection area is empty, default copy is not performed. |
| RichEditor | Performs default copy on the currently selected text. When the copy capability is disabled, restricted, or blocked by the business [onCopy](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md#oncopy12) callback, default copy is not performed. |

**Parameters**

No additional parameters. `action_info` uses an empty object.

**Constraints**

- A success returned by the completion callback does not mean that the subsequent copy conditions have been met.
- The `copy` command does not automatically select all text. Before executing it, confirm that the text selection area in the component is as expected, and then submit the `copy` command.
- A text selection area refers to a continuous text interval in a text component where the start point is less than the end point. It can be confirmed by user selection operations such as long press or drag, by the component selection API, or by the [selectText](#selecttext) command. The component renders it as highlighted and displays handles and a selection menu. The `copy` command copies the text in this interval by default. For the conditions under which the Text component selection takes effect, see the [selection](../reference/apis-arkui/arkui-ts/ts-basic-components-text.md#selection11) attribute.

### setText

**Example**

```json
{
  "type": "setText",
  "action_info": {
    "value": "Sample text"
  }
}
```

**Supported Components**

| Component                                                                                       | Behavior                                                                                                                       |
| ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| [TextInput](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md), [TextArea](../reference/apis-arkui/arkui-ts/ts-basic-components-textarea.md) | Replaces the current text.                                                                                                              |
| [RichEditor](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md)           | Within the same command execution, first deletes all existing content and then inserts a new text Span. The deletion follows the [deleteText](#deletetext) handling rules, and the insertion follows the [addText](#addtext) handling rules. Both the deletion and the insertion trigger the ([onWillChange](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md#onwillchange12) and [onDidChange](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md#ondidchange12)) callbacks. The original rich text styles and non-text Spans are not retained. |

**Parameters**

| Parameter    | Mandatory | Type   | Description                                       |
| ------- | ---- | ------ | ------------------------------------------ |
| value | Yes   | string | Text content to set; an empty string means setting the content to empty. |

### swiperSwitch

**Example**

```json
{
  "type": "swiperSwitch",
  "action_info": {
    "direction": "index",
    "index": 2
  }
}
```

**Supported Components**

| Component                                                             | Behavior                                                                                                                                                         |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md) | `forward` and `backward` request switching to the next or previous item respectively. When [swipeByGroup](../reference/apis-arkui/arkui-ts/ts-container-swiper.md#displaycount22) is enabled, switching is performed by [displayCount](../reference/apis-arkui/arkui-ts/ts-container-swiper.md#displaycount22) groups; otherwise, switching is performed by single items. When `0 <= index < N`, it requests switching to the specified item. |

**Parameters**

| Parameter        | Mandatory     | Type    | Description                                            |
| ----------- | -------- | ------- | ----------------------------------------------- |
| direction | Yes       | string  | Switching method, with the value `forward`, `backward`, or `index`. |
| index     | Conditionally required | integer | Index of the target item; required when `direction` is `index`.         |

**Constraints**

- When `index < 0` or `index >= N`, the command is rejected during the component execution phase.
- Looping, boundaries, hidden subitems, disabled sliding, fewer than two subitems, insufficient content to scroll, or an ongoing switch may all cause the command to fail during the execution phase and return a failure result through the completion callback. Using the `index` mode cannot bypass the non-scrollable state.
- When `direction` is `forward` or `backward`, an additionally passed `index` does not participate in target selection.

### tabsSwitch

**Example**

```json
{
  "type": "tabsSwitch",
  "action_info": {
    "index": 1
  }
}
```

**Supported Components**

| Component                                                         | Behavior                                                                                                                    |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) | When `0 <= index < N`, it enters the tab click handling process. When subitems exist, `index < 0` or `index >= N` falls back to 0 before entering the tab switch handling. When there are no subitems, no switch is performed. |

**Parameters**

| Parameter    | Mandatory | Type    | Description           |
| ------- | ---- | ------- | -------------- |
| index | Yes   | integer | Specifies the target tab. |

**Constraints**

- Repeatedly selecting the current item or component state restrictions may keep the page unchanged.
- When the tab click handling or content switch is intercepted by business logic, the page remains in its original state.

## Field Parsing of the Control Tree Collection Result

This appendix provides parsing instructions for the control tree collection result. The field names and values in the tables are all literal values output by the collection.

> **NOTE**
>
> - Node fields: Describe the identity, type, and hierarchical relationships of a node in the control tree. All nodes (component nodes and syntax nodes) are output and directly stored at the top level of `treeInfo` or its \$children node object.
> - Component fields: Describe the boundary, state, and attributes of a specific UI component. Only component nodes are output, and they are read by the data group to which they belong. The basic fields and basic interaction/accessibility fields are located at the top level of the node object, component attributes are located in the \$attrs object (read by node.\$attrs.xxx), and the advanced visual field and advanced function field are located in the `advanced.visual` and `advanced.functional` objects respectively.
> - Retained unit: Indicates that the field value is a string with a unit suffix, such as `px`, `vp`, `fp`, `%`, and so on.
> - Placeholders in format strings: `\<length\>` indicates a length string with a unit suffix and two decimal places retained, for example, `10.00vp`. Percentages are output as percentage numbers, for example, `50.00%`. `\<color\>` indicates a color string, and `\<integer\>` indicates an integer string.
> - Content boundary component: Indicates a component whose internal content is carried by another process or a self-drawing mechanism (such as [Web](../reference/apis-arkweb/arkts-basic-components-web.md)<!--Del-->, [UIExtensionComponent](../reference/apis-arkui/arkui-ts/ts-container-ui-extension-component-sys.md)<!--DelEnd-->, and [XComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md)). The collection result includes its node but does not expand its internal content.

### Default Fields

The default information collected from the control tree includes top-level fields, common node fields, and basic attribute fields of components.

- Top-level fields

  The collection result itself is a JSON object, and `schemaVersion` and `treeInfo` are its top-level fields.

  | Field           | Value Type        | Description                                                |
  | --------------- | --------------- | ------------------------------------------------------------------- |
  | schemaVersion | number        | Top-level protocol version. The current value is 1. Before parsing, the value of this field must be verified first to identify and reject unsupported protocol versions, so as to isolate the parsing logic of different protocol versions. |
  | treeInfo      | object / null | Control tree information.                                    |

- Common node fields

  | Field             | Value Type | Description                                 |
  | --------------- | -------- | ------------------------------------ |
  | \$ID           | number | Integer node ID assigned by the framework.               |
  | \$type         | string | Framework node type.                       |
  | type            | string | Node type encoding: `custom` indicates a JsView node, and `build-in` indicates a built-in node. |
  | \$children     | array  | Array of child node objects. It is output only when the node has child nodes and is not a content boundary component. |

- Basic component fields

  | Field             | Value Type | Description |
  | --------------- | -------- | ---- |
  | \$rect           | string | Boundary of the node relative to the window after the transform is applied. The coordinate unit is px, and the origin is the upper-left corner of the window. During parsing, it must be handled as a string and cannot be treated as a numeric array or the [x, y, width, height] layout format. The string format is as follows: [left, top],[right, bottom]. |
  | compid          | string | Component string identifier set by the application. |
  | active          | string | Node activation state. The value is "false". This field is not output when the node is in the activated state. |
  | visible         | string | Node visibility state. The value is "false". This field is not output when the node is visible. |
  | opacity         | number | Node opacity, excluding the accumulated opacity of ancestors. It is output only when set and not equal to 1.0. |
  | backgroundColor | string | Node background color string. It is output only when a background color is set. |
  | \$attrs          | object | Default attributes and collected attributes of the component. |
  | advanced        | object | Advanced visual attributes and advanced function attributes. This field is not output when neither advanced visual field nor advanced function field collection is enabled. It is not output for nodes of content boundary components. |

- Default attribute fields in \$attrs

  Scroll components ([Scroll](../reference/apis-arkui/arkui-ts/ts-container-scroll.md), [List](../reference/apis-arkui/arkui-ts/ts-container-list.md), [Grid](../reference/apis-arkui/arkui-ts/ts-container-grid.md), and [WaterFlow](../reference/apis-arkui/arkui-ts/ts-container-waterflow.md)) output the following default attribute fields in the \$attrs object:

  | Field             | Value Type | Description                                                                                |
  | ----------------- | -------- | ------------------------------------------------------------------------------------- |
  | isScrollable    | string | Scroll direction and boundary state encoding: `false` (the content is non-scrollable), `scrollBackward` (the boundary in the start end direction has been reached), `scrollForward` (the boundary in the end direction has been reached), or `scrollBidirectional` (the boundary has not been reached, and scrolling is possible in both directions). |
  | scrollDirection | string | `vertical` or `horizontal`, indicating the scroll direction of the component.                                            |

### Interaction Information Fields

After [OH_ArkUI_NativeModule_UIAgentTreeRequestSetInteractionInfo](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetinteractioninfo) is set to true, interaction information can be collected. The interaction information fields and their meanings are as follows.

- Basic interaction information fields

  | Field           | Value Type  | Description                             |
  | --------------- | --------- | ---------------------------------- |
  | clickable     | boolean | Whether the node can be clicked. `true` indicates clickable, and `false` indicates not clickable. |
  | longClickable | boolean | Whether the node can be long-pressed. `true` indicates long-pressable, and `false` indicates not long-pressable. |
  | focusable     | boolean | Whether the node can obtain focus. `true` indicates that focus can be obtained, and `false` indicates that focus cannot be obtained. |
  | scrollable    | boolean | Whether the node is scrollable. `true` indicates scrollable, and `false` indicates not scrollable. |
  | editable      | boolean | Whether the node is editable. `true` indicates editable, and `false` indicates not editable. |

- Interaction information fields in \$attrs

  | Component                                                                     | Field           | Value Type  | Description                                         |
  | -------------------------------------------------------------------------- | --------------- | --------- | ---------------------------------------------- |
  | [Toggle](../reference/apis-arkui/arkui-ts/ts-basic-components-toggle.md) | isOn          | string  | Switch state. `true` indicates on, and `false` indicates off.    |
  | Swiper                                                                   | scrollAbility | string  | Swiper scroll capability. See the Swiper scroll capability value table.         |
  | Swiper                                                                   | scrollAxis    | string  | The value is `horizontal` or `vertical`. |
  | Swiper                                                                   | isLoop        | boolean | Whether looping is enabled. `true` indicates enabled, and `false` indicates not enabled.                               |

- Swiper scroll capability value table

  | Value              | Description                   |
  | ----------------- | ------------------------ |
  | forward       | Can scroll in the direction of the next item.   |
  | backward      | Can scroll in the direction of the previous item.   |
  | bidirectional | Can scroll in both forward and backward directions. |
  | unable        | Currently not scrollable.         |

### Accessibility Information Fields

After [OH_ArkUI_NativeModule_UIAgentTreeRequestSetAccessibilityInfo](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetaccessibilityinfo) is set to true, accessibility information can be collected. The accessibility information fields and their meanings are as follows.

| Field                  | Value Type | Description                 |
| ---------------------- | -------- | ---------------------- |
| accessibilityContent | string | Node accessibility description text. It is output only when accessibility text is set. |

### Advanced Visual Fields

After [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectVisualProperties](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectvisualproperties) is set to true, advanced visual information can be collected. The advanced visual fields and their corresponding meanings are as follows.

> **NOTE**
>
> The common format of rectangle fields is RectT (x, y) - [w x h], where x and y are the coordinates of the upper-left corner of the rectangle (that is, left and top), w and h are the width and height of the rectangle, and the rest are fixed strings. All four numeric values retain two decimal places. For example: RectT (10.00, 20.00) - [100.00 x 50.00].

- Common Geometry and Rendering Fields

  | Field                                                                                                       | Value Type | Description                                                                                                        |
  | ----------------------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------- |
  | FrameRect                                                                                                 | string | Layout rectangle of the node in the parent layout coordinate system, in px.          |
  | PaintRectWithoutTransform                                                                                 | string | Drawing rectangle before the transform is applied, using the parent drawing coordinates, in px. |
  | BackgroundAlign                                                                                           | string | Background alignment, in the following format: Alignment (horizontal, vertical). horizontal and vertical retain one decimal place.                   |
  | BorderColor / BorderWidth                                                                                 | string | Border color and width of each edge. See the border field format table.                                                                      |
  | OuterBorderRadius / OuterBorderColor / OuterBorderWidth                                                   | string | Outer border radius, color, and width. See the border field format table.                                                                  |
  | LinearGradient / SweepGradient / RadialGradient / BorderImageGradient                                     | object | Linear/sweep/radial/border image gradient. See the gradient object subfields.                                                             |
  | [BlendMode](../reference/apis-arkui/arkui-ts/ts-universal-attributes-image-effect.md#blendmode11-1) | number | Integer enum value of the background blend mode.                                                                                  |
  | FrontBrightness / FrontGrayScale / FrontContrast / FrontSaturate / FrontSepia                             | string | Configuration string of the foreground brightness/grayscale/contrast/saturation/sepia effect, retaining the unit in the return value.                                      |
  | FrontHueRotate                                                                                            | number | Hue rotation configuration value, in degrees (°).                                                                            |
  | FrontColorBlend / ForegroundColor                                                                         | string | Foreground color blend value/foreground color, for example "#FF000000".                                                                  |
  | SphericalEffect / LightUpEffect                                                                           | number | Spherical effect/light-up effect parameter.                                                                                     |
  | PixelStretchEffect                                                                                        | string | Multi-component configuration description of the pixel stretch effect.                                                                              |
  | DynamicLightUpRate / DynamicLightUpDegree                                                                 | number | Change rate/degree parameter of the dynamic light-up effect.                                                                             |
  | LightIntensity                                                                                            | number | Light intensity.                                                                                                  |
  | LightIlluminated                                                                                          | number | Integer value of the illuminated configuration.                                                                                          |
  | IlluminatedBorderWidth                                                                                    | string | Width of the illuminated border, retaining the length unit.                                                                                |
  | Bloom                                                                                                     | number | Bloom parameter.                                                                                                  |

- Border Field Format Table

  | Field                                 | Format                                                                                           | Description                                                       |
  | -------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
  | BorderColor / OuterBorderColor       | leftColor: [\<color\>]rightColor: [\<color\>]topColor: [\<color\>]bottomColor: [\<color\>]               | Records the border color in the order of left, right, top, and bottom. For example: leftColor: [#FF000000]rightColor: [#FF000000]topColor: [#FF000000]bottomColor: [#FF000000]. The value is a string formed by directly concatenating multiple key-value fragments. The square brackets are literal characters, not an array.                         |
  | BorderWidth / OuterBorderWidth       | [\<left width\>,\<right width\>,\<top width\>,\<bottom width\>]                                                | Records the border width in the order of left, right, top, and bottom, retaining the length unit.           |
  | OuterBorderRadius / hostBorderRadius | radiusTopLeft: [\<length\>]radiusTopRight: [\<length\>]radiusBottomLeft: [\<length\>]radiusBottomRight: [\<length\>] | Records the corner radius of the four corners, retaining the length unit. [NA] is used when there is no corresponding value. |

- Gradient Object Subfields

  The LinearGradient, SweepGradient, RadialGradient, and BorderImageGradient fields in the common geometry and rendering fields have a gradient object as their value, which contains the following subfields:

  | Field                              | Value Type          | Description                                                                                                                                                              |
  | ---------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | type                             | string          | linear, sweep, or radial.                                                                                                                                           |
  | repeating                        | boolean         | Whether the gradient repeats. true indicates repeating, and false indicates not repeating.                                                                                                                                                    |
  | colors                           | array           | Array of gradient colors, where each item is a color and its position.                                                                                                                                                    |
  | colors[].color                   | string          | Gradient color, for example "#FFFF0000".                                                                                                                                       |
  | colors[].colorSpace              | number          | Integer enum value of the color space.                                                                                                                                            |
  | colors[].offset                  | string          | Color position, retaining the length or percentage unit.                                                                                                                                  |
  | colors[].hdr                     | object          | High Dynamic Range (HDR) color information, containing the red, green, blue, alpha, and headRoom (the luminance headroom above the reference white) components.                                                                          |
  | angle                             | number          | Optional angle value of linear, in degrees (°).                                                                                  |
  | direction                         | string          | Optional direction of linear, using the string value of the [GradientDirection](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#gradientdirection) enum. |
  | centerX / centerY                | string          | Optional center X coordinate/Y coordinate configuration of sweep or radial, retaining the unit.                                                                                                                |
  | startAngle / endAngle / rotation | number          | Optional start angle/end angle/rotation value of sweep, all in degrees (°).                                                                                                           |
  | horizontalSize / verticalSize    | string          | Optional horizontal size/vertical size of radial, retaining the unit.                                                                                                                         |
  | shape / sizeType                 | number          | Optional shape/size type integer enum value of radial.                                                                                                                             |

- Text Component Fields

  | Component                                                                                    | Field                              | Value Type | Description                                               |
  | ----------------------------------------------------------------------------------------- | ---------------------------------- | -------- | ---------------------------------------------------- |
  | Text                                                                                    | contentRect                      | string | Rectangle of the text content in the component local coordinates, in px. |
  | Text                                                                                    | fontScale / fontWeightScale      | number | Font scale ratio and font weight scale ratio of the current environment.               |
  | Text                                                                                    | ForegroundColorStrategy          | number | Integer enum value of the foreground color strategy.                           |
  | Text                                                                                    | from TextEngine paragraphs_ info | object | Text paragraph management information. See the Text paragraph information subfields. The space in the field name is a literal component. |
  | TextInput, TextArea | FontColor                        | string | Text color, supporting the component theme color.                       |
  | TextInput, TextArea                                                                     | textRect / contentRect           | string | Text rectangle and content area rectangle in the component local coordinates, in px. |

- Text Paragraph Information Subfields

  | Field                                       | Value Type  | Description                                    |
  | ------------------------------------------- | --------- | ----------------------------------------- |
  | DidExceedMaxLines                         | boolean | Whether the maximum number of lines is exceeded. true indicates exceeded, and false indicates not exceeded.                      |
  | GetTextWidth / GetHeight                  | number  | Text layout width/height, in px.           |
  | GetLineCount                              | number  | Number of layout lines.                              |
  | GetLongestLine / GetLongestLineWithIndent | number  | Longest line width/longest line width including indentation, in px. |

- Scroll Component Fields

  The scroll components Scroll, List, Grid, and WaterFlow have the following specific fields.

  | Field                                   | Value Type          | Description                                                           |
  | --------------------------------------- | ----------------- | ---------------------------------------------------------------- |
  | edgeEffect                            | string          | Edge effect: NONE, SPRING, or FADE.                                 |
  | edgeEffectAlwaysEnabled               | boolean         | Whether the slide effect is still enabled when the content size is smaller than the component itself. true indicates enabled, and false indicates disabled.                |
  | fadingEdge                            | boolean         | Whether the fading edge is enabled. true indicates enabled, and false indicates not enabled.                                 |
  | fadingEdgeLength                      | string          | Length of the fading edge, retaining the unit.                                       |
  | clipContent                           | string          | Clipping mode: DEFAULT, CONTENT_ONLY, BOUNDARY, SAFE_AREA, or CUSTOM. |
  | contentStartOffset / contentEndOffset | string / number | Common scroll offset configuration, indicating the reserved offset at the start and end of the content main axis.<br/>**NOTE:** For the Scroll component, this field is output as a string with the vp unit; for the List component, it is output as a px numeric value. Type compatibility must be handled based on the node type during parsing. |

- Built-in Scrollbar Fields

  The scrollbar that comes with a scroll component is called the built-in scrollbar. It is automatically provided with the container and does not appear in the control tree as an independent node. Its state, geometry, and appearance fields are output on the host (scroll component) node.

  The state fields of the built-in scrollbar are as follows:

  | Field                                   | Value Type          | Description                                                           |
  | --------------------------------------- | ----------------- | ---------------------------------------------------------------- |
  | innerScrollBarState                   | string          | Display mode of the built-in scrollbar: OFF, AUTO, or ON. |

  The geometry fields of the built-in scrollbar are as follows:

  | Field                                   | Value Type          | Description                                                           |
  | --------------------------------------- | ----------------- | ---------------------------------------------------------------- |
  | scrollBarHeight / scrollBarWidth / scrollBarStartMargin | string | Scrollbar height/width/start margin, retaining the unit. |
  | scrollBarMargin                       | string          | Scrollbar margin. See the scrollbar margin format table. |
  | activeRect / trackRect                | string          | Slider/track rectangle of the built-in scrollbar, in px, using the host node local layout coordinates.                                 |
  | touchRegion / hoverRegion             | string          | Touch/hover recognition area rectangle. It may be larger than the actual drawing area and cannot be treated as the node visible boundary.                           |
  | normalWidth / activeWidth / touchWidth / hoverWidth | string | Normal/active/touch/hover width, retaining the unit.                                       |
  | padding.right / padding.left / padding.bottom       | string          | Scrollbar margin field, whose value is a length string with unit. The dot in the field name is a literal component, not a nested path. Only the right, left, and bottom directions are output. |
  | startReservedHeight / endReservedHeight             | string          | Reserved height at the start end/end end of the scrollbar, retaining the unit.                                                       |

  The appearance fields of the built-in scrollbar are as follows:

  | Field                                   | Value Type          | Description                                                           |
  | --------------------------------------- | ----------------- | ---------------------------------------------------------------- |
  | scrollBarColor                        | string          | Scrollbar color.                                                   |
  | shapeMode                             | string          | Shape mode: RECT (rectangle), ROUND (circle), or DEFAULT (default, following the theme).                           |
  | hostBorderRadius                      | string          | Host border radius. See the border field format table.                                                             |

- Scroll, List, ListItem, and ListItemGroup Fields

  | Component                | Field                                                         | Value Type  | Description                                                              |
  | --------------------- | ------------------------------------------------------------- | --------- | ------------------------------------------------------------------- |
  | Scroll              | currentOffset                                               | number  | Current scroll offset of the main axis, in px, not the window absolute coordinate.                    |
  | List                | currentOffset / startMainPos / endMainPos / contentMainSize | number  | Current main axis offset/layout start position/layout end position/content main axis size, all in px. |
  | List                | lanes / laneGutter                                          | number  | Current number of columns/resolved column spacing. The former is an integer, and the latter is in px.               |
  | List                | IsAtTop / IsAtBottom / chainAnimation                       | boolean | Whether the list is at the start boundary/end boundary, and whether the chain animation is used. true indicates yes, and false indicates no.                 |
  | List                | alignListItem                                               | number  | Integer enum value of the list item alignment.                                      |
  | List, [ListItemGroup](../reference/apis-arkui/arkui-ts/ts-container-listitemgroup.md) | divider                                                     | object  | Divider object, containing strokeWidth, startMargin, endMargin, and color.        |
  | [ListItem](../reference/apis-arkui/arkui-ts/ts-container-listitem.md)            | curOffset / startNodeSize / endNodeSize                     | number  | Side slide offset/start-side node size/end-side node size, in px.                |
  | ListItem            | isSelected / isHover / isPressed / isLayouted               | boolean | Whether selected/hovered/pressed/laid out. true indicates yes, and false indicates no.                                       |
  | ListItem            | restoredOpacity                                             | number  | Restored opacity saved when disabled, not the currently effective opacity or a boolean switch.            |
  | ListItemGroup       | headerMainSize / footerMainSize / spaceWidth                | number  | Header/footer main axis size/spacing, in px.                                |
  | ListItemGroup       | lanes / laneGutter                                          | number  | Current number of columns/column spacing. The former is an integer, and the latter is in px.                       |
  | ListItemGroup       | startHeaderPos / endFooterPos                               | number  | Main axis layout position of the header start point/footer end point, in px.                       |

- Grid, GridItem, and WaterFlow Fields

  | Component      | Field                                                                                                | Value Type  | Description                                                                                                                       |
  | ----------- | ---------------------------------------------------------------------------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
  | Grid      | currentOffset / contentEndPadding                                                                  | number  | Current main axis offset/content end padding, in px.                                                                                      |
  | Grid      | startIndex / endIndex / crossCount                                                                 | number  | Layout start index/end index/cross-axis count, all integers.                                                                               |
  | Grid      | RowsTemplate / ColumnsTemplate                                                                     | string  | Row and column template string.                                                                                                           |
  | Grid      | RowsGap / ColumnsGap                                                                               | string  | Row and column spacing, retaining the unit.                                                                                                       |
  | Grid      | MaxCount / MinCount                                                                                | number  | Maximum and minimum number of rows or columns that can be displayed, both integers.                                                                                                 |
  | Grid      | CellLength                                                                                         | string  | Cell length, using a string with the vp unit.                                                                                           |
  | Grid      | AlignItems                                                                                         | string  | DEFAULT or STRETCH of [GridItemAlignment](../reference/apis-arkui/arkui-ts/ts-container-grid.md#griditemalignment12). |
  | [GridItem](../reference/apis-arkui/arkui-ts/ts-container-griditem.md)  | RowStart / RowEnd / ColumnStart / ColumnEnd                                                        | number  | Start row, end row, start column, and end column integer indexes.                                                                                   |
  | GridItem  | isSelected / isHover / isPressed                                                                   | boolean | Whether selected/hovered/pressed. true indicates yes, and false indicates no.                                                                                                       |
  | GridItem  | [GridItemStyle](../reference/apis-arkui/arkui-ts/ts-container-griditem.md#griditemstyle11) | string  | NONE or PLAIN.                                                                                                              |
  | WaterFlow | RowsTemplate / ColumnsTemplate                                                                     | string  | Row and column template string.                                                                                                           |
  | WaterFlow | ItemMinSize / ItemMaxSize                                                                          | object  | Minimum and maximum subitem size, containing width and height.                                                                                      |
  | WaterFlow | footerHeight                                                                                       | number  | Footer height, in px.                                                                                                       |

- Scrollbar Margin Format Table

  | Field                                          | Format                                         | Description                                                                                                                |
  | ----------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
  | scrollBarMargin                               | ScrollBarMargin start: \<length\>, end: \<length\> | Start end and end end margin. See [ScrollBarMargin](../reference/apis-arkui/arkui-ts/ts-types.md#scrollbarmargin20). For example: ScrollBarMargin start: 10.00vp, end: 10.00vp. |
  | padding.right / padding.left / padding.bottom | \<length\>                                     | Scrollbar margin in the corresponding direction. |

- ScrollBar Node Fields

  The standalone [ScrollBar](../reference/apis-arkui/arkui-ts/ts-basic-components-scrollbar.md) component generates a node whose \$type is ScrollBar in the control tree. This table lists the fields output for that node. The built-in scrollbar fields of a scroll component are output on the host node. See the built-in scrollbar fields.

  | Field                                                                | Value Type | Description                                                                        |
  | -------------------------------------------------------------------- | -------- | ----------------------------------------------------------------------------- |
  | Axis | string | Axis of [ScrollBar](../reference/apis-arkui/arkui-ts/ts-basic-components-scrollbar.md): NONE, VERTICAL, HORIZONTAL, or FREE. Axis is an uppercase field name. |
  | outerScrollBarState                                                | string | Scrollbar display mode: OFF, AUTO, or ON. |
  | childRect                                                          | string | Local layout rectangle of the scrollbar child node, with position and size in px.                            |
  | activeRect / trackRect                              | string | Scrollbar slider/track rectangle, in px, using the ScrollBar node local layout coordinates.       |
  | touchRegion / hoverRegion                           | string | Touch/hover recognition area rectangle. It may be larger than the actual drawing area and cannot be treated as the node visible boundary. |
  | normalWidth / activeWidth / touchWidth / hoverWidth | string | Normal/active/touch/hover width, retaining the unit.                           |
  | shapeMode                                           | string | Shape mode: RECT (rectangle), ROUND (circle), or DEFAULT (default, following the theme).                                    |
  | padding.right / padding.left / padding.bottom       | string | Scrollbar margin field, whose value is a length string with unit. The dot in the field name is a literal component, not a nested path. Only the right, left, and bottom directions are output. |
  | hostBorderRadius                                    | string | Host border radius. See the border field format table.                                    |
  | startReservedHeight / endReservedHeight             | string | Reserved height at the start end/end end of the scrollbar, retaining the unit.                             |
  | scrollBarHeight / scrollBarStartMargin              | string | Scrollbar height/start margin, retaining the unit.                                     |
  | scrollBarMargin                                     | string | Scrollbar margin. See the scrollbar margin format table.                                    |

- Swiper, Indicator, and Tab Fields

  The Swiper indicator, Swiper arrow, and TabBar are nodes generated inside the component (for example, the TabBar is generated when Tabs is created, to hold the tabs), not independently declared components. The fields in the table describe the state of these internal nodes themselves.

  | Component                                                                      | Field                                                                                                | Value Type                     | Description                                                                                 |
  | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------- | -------------------------------------------------------------------------------------- |
  | Swiper                                                                    | currentIndex / currentFirstIndex                                                                   | number                     | Current index/current first item index.                                                              |
  | Swiper                                                                    | currentOffset / fadeOffset / currentIndexOffset                                                    | number                     | Current main axis offset/edge fading offset/offset corresponding to the current index, in px.                               |
  | Swiper                                                                    | startMainPos / endMainPos / contentMainSize / contentCrossSize                                     | number                     | Main axis start/end position/content main axis size/content cross-axis size, in px.                            |
  | Swiper                                                                    | SwiperIndicatorType                                                                                | string                     | Current indicator type: DOT (dot), DIGIT (digit), or ARC_DOT (arc).                                                |
  | Swiper                                                                    | TextDirection                                                                                      | number                     | Integer enum value of the resolved layout direction. The Auto direction is resolved to the actual layout direction.                                                         |
  | Swiper                                                                    | curve                                                                                              | string                     | Animation curve description.                                                                       |
  | Swiper indicator                                                              | isHover / isPressed                                                                                 | boolean                    | Whether hovered/whether pressed. true indicates yes, and false indicates no.                                                                      |
  | Swiper indicator                                                              | SwiperIndicatorType                                                                                 | string                     | Indicator type, with the same value as the SwiperIndicatorType of Swiper.                                                                   |
  | Swiper arrow                                                                | isHover / isTouch                                                                                  | boolean                    | Whether hovered/touched. true indicates yes, and false indicates no.                                                                      |
  | TabBar                                                                    | isRTL                                                                                              | boolean                    | Whether the right-to-left layout is used. true indicates yes, and false indicates no.                                                             |
  | TabBar                                                                    | animationCurve                                                                                      | string                     | Animation curve description.                                                                                                     |
  | TabBar                                                                    | animationDuration                                                                                   | number                     | Animation duration, in ms.                                                                                               |
  | TabBar                                                                    | indicator / scrollMargin                                                                           | number                     | Indicator index/scroll margin, the latter in px.                                                  |
  | TabBar                                                                    | region                                                                                             | array                      | State of the tab bar gradient hint area (the gradient effect at the TabBar edge indicating that there are still tabs not displayed): records the switch in the order of each gradient area, where true indicates that the gradient is enabled on that side. When there are still tabs not displayed on a side, the corresponding area is true. |
  | TabBar | Axis | string | NONE, HORIZONTAL, VERTICAL, or FREE.                                                   |
  | [TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md) | [SelectedMode](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#selectedmode10-1) | string                     | INDICATOR indicates the indicator selected style, and BOARD indicates the board selected style.                                 |

- SheetPage Fields

  SheetPage is a node created in the ([semi-modal transition](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md)) scenario. The fields of this node are placed in the advanced.visual["SheetPage Pattern"] object:

  | Field                                                                                                                    | Value Type          | Description                                |
  | ------------------------------------------------------------------------------------------------------------------------ | ----------------- | ------------------------------------- |
  | [SheetType](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#sheettype11)          | number          | Integer enum value of the current Sheet type.         |
  | SheetPage Node Height                                                                                                  | number          | Sheet page height value, in px.         |
  | Sheet Height [start from the bottom, KeyboardHeight = 0]                                                               | number          | Sheet height value measured from the bottom, in px.   |
  | SheetMaxHeight [start from the bottom, pageHeight - sheetTopSafeArea]                                                  | number          | Maximum Sheet height measured from the bottom, in px. |
  | PopupSheet OffsetX / PopupSheet OffsetY                                                                                | number          | X/Y offset of the Sheet, in px.          |
  | SheetMaxWidth / FitContent Height                                                                                      | number          | Maximum width/height of the fit content, in px. |
  | SheetThemeType                                                                                                         | string          | Description of the current Sheet theme type.             |
  | currentOffset                                                                                                          | number          | Current Sheet offset value, in px.         |
  | height                                                                                                                 | string          | Sheet height configuration, whose value is a string with a unit suffix, retaining two decimal places, for example "500.00vp". Percentages are output as percentage numbers. Output only when the height is set. |
  | sheetMode        | number | Integer enum value of the Sheet height mode. See [SheetMode](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#sheetmode12) for the value. Output only when the height mode is set. |

- Lazy Layout Fields

  | Component                                                                                          | Field                                                                 | Value Type | Description                                                          |
  | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------- | --------------------------------------------------------------- |
  | [LazyColumnLayout](../reference/apis-arkui/arkui-ts/ts-container-lazycolumnlayout.md)         | headerMainSize / footerMainSize / space / totalMainSize             | number | Header main axis size/footer main axis size/spacing/total main axis size, in px.         |
  | [LazyVGridLayout](../reference/apis-arkui/arkui-ts/ts-container-lazyvgridlayout.md)           | headerMainSize / footerMainSize / spaceWidth / totalMainSize        | number | Header main axis size/footer main axis size/spacing/total main axis size, in px.         |
  | [LazyVWaterFlowLayout](../reference/apis-arkui/arkui-ts/ts-container-lazyvwaterflowlayout.md) | headerMainSize / footerMainSize / estimatedItemSize / totalMainSize | number | Header main axis size/footer main axis size/estimated subitem size/total main axis size, in px. |

  The total size of a lazy layout may include estimated values.

### Advanced Function Fields

After [OH_ArkUI_NativeModule_UIAgentTreeRequestSetCollectFunctionalProperties](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagenttreerequestsetcollectfunctionalproperties) is set to true, advanced function information can be collected. The advanced function fields and their corresponding meanings are as follows.

- Common configuration

  | Field               | Value type          | Description                                |
  | ------------------- | ----------------- | ------------------------------------- |
  | BackgroundImage   | string / object | Source of the background image.                      |
  | BorderImageSource | string / object | Source of the border image.                      |
  | keyboardShortcuts | array           | Array of shortcut objects, each containing value and keys. |

- Resource reference format table

  The resource formats of BackgroundImage, BorderImageSource, and image URLs are as follows:

  | Source                                       | Value format                             | Description                                                                                        |
  | -------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------- |
  | File, application resource path, network address, or data resource address | string                             | Resource address string.                                                                            |
  | Resource ID                                     | object: {"id": 123}              | Resource ID object.                                                                                |
  | Other sources, for example [PixelMap](../reference/apis-image-kit/arkts-apis-image-PixelMap.md) or embedded image data       | object: {"sourceType": "pixmap"} | Source type object; the value of sourceType is memory, base64, internal, pixmap, astc, stream, or unsupported. |

  Resource fields support string or object format and do not directly include image binary content.

- Image configuration

  | Field      | Value type          | Description         |
  | ---------- | ----------------- | --------------- |
  | url      | string / object | Image source.   |
  | syncLoad | boolean         | Whether to load the image synchronously. true indicates synchronous loading, and false indicates asynchronous loading. |

- Text component configuration

  | Component | Field | Value type | Description |
  | ---- | ---- | ------ | ---- |
  | Text | BindSelectionMenu | boolean | Whether a custom selection menu is bound. true indicates bound, and false indicates not bound. |
  | TextInput and TextArea | CustomKeyboard | boolean | Whether a custom keyboard node or builder function is configured. true indicates configured, and false indicates not configured. |

- Swiper configuration

  | Field          | Value type  | Description           |
  | -------------- | --------- | ---------------- |
  | disableSwipe | boolean | Whether sliding is disabled. true indicates disabled, and false indicates not disabled. |

- SheetPage configuration

  | Field            | Value type  | Description                                       |
  | ----------------- | --------- | -------------------------------------------- |
  | detents Size     | number  | Number of Sheet detent configurations. The space is part of the field name. |
  | IsShouldDismiss | boolean | Whether a close interception callback is configured. true indicates configured, and false indicates not configured.                           |

- Common configuration and callbacks of scroll components

  In this section, "scroll components" include Scroll, List, Grid, and WaterFlow. These components share the common scroll configuration and callback fields.

  | Field                                | Value type  | Description                                                                                                                                                          |
  | ------------------------------------ | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | NestedScroll                       | string  | Nested scroll configuration. See [NestedScrollOptions](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#nestedscrolloptions10) and the nested scroll format table. |
  | backToTop                          | boolean | Whether clicking the status bar to return to the top is supported. true indicates supported, and false indicates not supported.                                                                                                                                                |
  | enableScrollInteraction            | boolean | Whether scroll gestures are supported. true indicates supported, and false indicates not supported.                                                                                                                                                |
  | friction / flingSpeedLimit         | number  | Friction coefficient and inertial scroll speed limit. The speed unit is px/s.                                                                                                                  |
  | hasOnScrollStart / hasOnScrollStop | boolean | Whether the scroll start and stop callbacks are configured. true indicates configured, and false indicates not configured.                                                                                                                                      |
  | hasOnWillScroll / hasOnDidScroll   | boolean | Whether the pre-scroll and post-scroll callbacks are configured. true indicates configured, and false indicates not configured.                                                                                                                                      |
  | hasOnScrollBegin                   | boolean | Whether the scroll frame start callback is configured. true indicates configured, and false indicates not configured.                                                                                                                  |
  | hasOnReachStart / hasOnReachEnd    | boolean | Whether the callbacks for reaching the start and end positions are configured. true indicates configured, and false indicates not configured.                                                                                                                            |
  | autoAdjustScrollBarMargin          | boolean | Whether the scrollbar margin is automatically adjusted. true indicates automatically adjusted, and false indicates not automatically adjusted.                                                                                                                                      |
  | isScrollable                       | boolean | Scrollable state of the scrollbar. true indicates scrollable, and false indicates not scrollable. It is located in advanced.functional and has a different meaning from the isScrollable field with the same name (string scroll state encoding) in \$attrs. |
  | isReverse                          | boolean | Whether reverse scrolling is enabled. In WaterFlow, this field indicates whether the current layout is reversed. true indicates true, and false indicates false.                                                                                                          |

- Nested scroll format table

  | Field         | Format                                                    | Description                                                                                                                   |
  | -------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
  | NestedScroll | NestedScrollOptions forward: \<integer\>, backward: \<integer\> | Records the forward and backward [NestedScrollMode](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#nestedscrollmode10) integer values respectively. |

- Scroll, List, ListItem, Grid, GridItem, and WaterFlow configuration

  | Component               | Field                                                                                                    | Value type  | Description                                           |
  | -------------------- | -------------------------------------------------------------------------------------------------------- | --------- | ------------------------------------------------ |
  | Scroll             | snapAlign                                                                                               | string  | [ScrollSnapAlign](../reference/apis-arkui/arkui-ts/ts-container-list.md#scrollsnapalign10-1) alignment. |
  | Scroll             | snapPagination                                                                                          | object  | Snap interval or position configuration. See the snap pagination format table.         |
  | Scroll             | enableSnapToStart / enableSnapToEnd                                                                     | boolean | Whether snapping to the start and end boundaries is allowed. true indicates allowed, and false indicates not allowed. |
  | Scroll             | enablePaging                                                                                            | string  | ScrollPagingStatus state: NONE (paging not enabled), INVALID (paging configuration invalid), or VALID (paging configuration valid). |
  | Scroll             | initialOffset                                                                                           | string  | Initial offset of the main axis, with the unit retained.                       |
  | Scroll             | hasOnScrollEdge                                                                                         | boolean | Whether the scroll edge callback is configured. true indicates configured, and false indicates not configured. |
  | List               | multiSelectable / maintainVisibleContentPosition / stackFromEnd                                        | boolean | Whether multi-select / maintaining the visible content position / arranging from the end is enabled. true indicates true, and false indicates false.       |
  | List               | sticky / scrollSnapAlign                                                                               | number  | Integer enum values of the sticky policy and scroll snap alignment.           |
  | List               | syncLoad                                                                                               | boolean | Whether all child components in the List area are loaded synchronously. true indicates synchronous loading, and false indicates asynchronous loading.                                 |
  | List               | hasOnScrollIndex / hasOnScrollChange                                                                   | boolean | Whether the index change and visible content change callbacks are configured. true indicates configured, and false indicates not configured.               |
  | ListItem, GridItem | selectable                                                                                             | boolean | Whether the item is selectable. true indicates selectable, and false indicates not selectable.                               |
  | ListItem           | startDeleteAreaDistance / endDeleteAreaDistance                                                        | number  | Distance of the delete area on the start side and the end side, in px.         |
  | ListItem           | hasStartDeleteArea / hasEndDeleteArea                                                                  | boolean | Whether a delete area exists on the start side / end side. true indicates exists, and false indicates does not exist.                   |
  | Grid               | [GridLayoutOptions](../reference/apis-arkui/arkui-ts/ts-container-grid.md#gridlayoutoptions10) | object  | Grid layout options, including the irregularIndexes integer index array. |
  | Grid               | CachedCount                                                                                            | number  | Number of cached items.                                     |
  | Grid               | ShowCache                                                                                              | boolean | Whether cached items are displayed. true indicates displayed, and false indicates not displayed.                               |
  | Grid               | Editable / ScrollEnabled                                                                               | boolean | Whether the grid is editable / scrollable. true indicates true, and false indicates false.                               |
  | WaterFlow          | CachedCount                                                                                            | number  | Number of cached items.                                     |
  | WaterFlow          | footer                                                                                                 | boolean | Whether a tail node exists. true indicates exists, and false indicates does not exist.                                 |
  | WaterFlow          | hasOnScrollIndex                                                                                       | boolean | Whether the index change callback is configured. true indicates configured, and false indicates not configured.                             |
  | WaterFlow          | sections                                                                                               | array   | Array of group configuration objects. For the element subfields, see the WaterFlow group subfields.                             |

- Snap pagination format table

  | Field     | Format   | Description                                     |
  | ---------- | -------- | ------------------------------------------ |
  | interval | string | Snap interval, with the length unit retained.                 |
  | offsets  | array  | Array of snap positions, whose elements are length strings with units. |

- WaterFlow group subfields

  The elements of the sections array in WaterFlow contain the following subfields:

  | Field | Value type | Description |
  | ---- | ------ | ---- |
  | itemsCount | number | Number of subitems in the group. |
  | crossCount | number | Cross-axis count. |
  | columnsGap / rowsGap | string | Column spacing and row spacing, with the unit retained. |
  | margin | object | Group margin object, including left, right, top, bottom, start, and end. |
