# ArkUI_IntOffset
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @fenglinbailu-->
<!--Designer: @fenglinbailu-->
<!--Tester: @liuli0427-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=87223b0549de24deb19a4e19737d7898a66470fc translatedAt=2026-12-15T01:35:59.548Z pushedAt=2026-12-16T02:40:21.365Z nl=1 -->

```c
typedef struct {...} ArkUI_IntOffset
```

## Overview

Defines the offset of the current component relative to its parent component.

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**Header file**: [common_type.h](capi-common-type-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| int32_t x | Horizontal offset, in px. A positive value means the component moves right, and a negative value means it moves left. |
| int32_t y | Vertical offset, in px. A positive value means the component moves down, and a negative value means it moves up. |


