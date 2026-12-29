# OH_ArkUI_BackgroundColorStyle
 <!--Kit: ArkUI-->
 <!--Subsystem: ArkUI-->
 <!--Owner: @carnivore233-->
 <!--Designer: @carnivore233-->
 <!--Tester: @mateng_Holtens-->
 <!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=dd5f5184946a370be059b349ca0e3437cf4bc207 translatedAt=2026-12-15T01:41:27.374Z pushedAt=2026-12-16T06:07:54.664Z nl=1 -->

```c
typedef struct OH_ArkUI_BackgroundColorStyle OH_ArkUI_BackgroundColorStyle
```

## Overview

Defines a background color style, which supports customizing the background color, corner radius, and border style. It is used to set a background highlight effect for a styled string, for example, search result highlighting, key text marking, and label-style text display, to improve the visual hierarchy and recognizability of text.<br>Call [OH_ArkUI_BackgroundColorStyle_Create](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_create) to create a background color style object.<br>After the object is created, call [OH_ArkUI_BackgroundColorStyle_SetColor](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_setcolor) and [OH_ArkUI_BackgroundColorStyle_SetRadius](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_setradius) to set the background color and corner radius.<br>Call [OH_ArkUI_BackgroundColorStyle_GetColor](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_getcolor) and [OH_ArkUI_BackgroundColorStyle_GetRadius](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_getradius) to obtain the background color and corner radius.<br>Since API version 26.1.0, call [OH_ArkUI_BackgroundColorStyle_SetBorderWidth](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_setborderwidth) and [OH_ArkUI_BackgroundColorStyle_SetBorderColor](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_setbordercolor) to set the border width and border color.<br>Since API version 26.1.0, call [OH_ArkUI_BackgroundColorStyle_GetBorderWidth](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_getborderwidth) and [OH_ArkUI_BackgroundColorStyle_GetBorderColor](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_getbordercolor) to obtain the border width and border color.<br>After use, call [OH_ArkUI_BackgroundColorStyle_Destroy](capi-styled-string-h.md#oh_arkui_backgroundcolorstyle_destroy) to destroy the background color style object.

**Since**: 24

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**Header file**: [styled_string.h](capi-styled-string-h.md)