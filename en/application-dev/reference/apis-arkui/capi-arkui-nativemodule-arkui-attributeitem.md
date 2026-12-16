# ArkUI_AttributeItem
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @piggyguy; @wangyang2022-->
<!--Designer: @piggyguy; @wangyang2022-->
<!--Tester: @fredyuan912-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=87223b0549de24deb19a4e19737d7898a66470fc translatedAt=2026-12-15T01:32:13.126Z pushedAt=2026-12-16T02:28:46.913Z nl=1 -->

```c
typedef struct {...} ArkUI_AttributeItem
```

## Overview

Defines the [setAttribute](capi-arkui-nativemodule-arkui-nativenodeapi-1.md#setattribute) function. This is a general input parameter struct. Individual attribute-setting API can use appropriate member variables within it to store parameter data of specific types.

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**Header file**: [common_type.h](capi-common-type-h.md)

## Summary

### Member Variables

| Name                                | Description|
| ---------------------------------- | --- |
| const [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)* value | Pointer to the numeric array used to store attribute parameters of the numeric type. The array length is specified by **size**. |
| int32_t size                       | Length of the **value** array, which must be used together with the **value** variable.|
| const char* string                 | Pointer to the string used to store attribute parameters of the string type. |
| void* object                       | Pointer to the object data used to store attribute parameters of the object type. |
