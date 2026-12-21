# ArkUI_NumberValue
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @wangyang2022-->
<!--Designer: @wangyang2022-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=87223b0549de24deb19a4e19737d7898a66470fc translatedAt=2026-12-15T01:40:24.456Z pushedAt=2026-12-16T02:50:50.166Z nl=1 -->

```c
typedef union {...} ArkUI_NumberValue
```

## Overview

Defines a numeric type used by ArkUI on the native side, including floating-point, signed integer, and unsigned integer types.

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**Header file**: [common_type.h](capi-common-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| float f32 | Variable of floating-point type, used to store floating-point values.|
| int32_t i32 | Variable of signed integer type, used to store signed integer values.|
| uint32_t u32 | Variable of unsigned integer type, used to store unsigned integer values.|
