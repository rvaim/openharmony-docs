# ArkUI_CustomDialogOptions
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @sun-xinyan-->
<!--Designer: @liyi0309-->
<!--Tester: @lxl007-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=88b8494e0f7ba14695eced810785ed30a3a76d32 translatedAt=2026-12-15T01:35:22.343Z pushedAt=2026-12-16T02:36:21.628Z nl=1 -->

```c
typedef struct ArkUI_CustomDialogOptions ArkUI_CustomDialogOptions
```

## Overview

Defines custom dialog box options. This object does not expose any member fields. You set dialog box attributes (such as the background, rounded corners, shadow, blur, position, and modal) through the APIs prefixed with `OH_ArkUI_CustomDialog_Set` in [ArkUI_NativeModule](capi-arkui-nativemodule.md), and then call `OH_ArkUI_CustomDialog_OpenDialog` to open the dialog box.

**Since**: 19

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**Header file**: [native_dialog.h](capi-native-dialog-h.md)

