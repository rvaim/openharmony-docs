# OH_ArkUI_ApplicationShortcutCallbackInfo
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @yao-qianlong-->
<!--Designer: @yao-qianlong-->
<!--Tester: @yao-qianlong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=53d2eab19a97943a4dded8267292b72a5ebd706b translatedAt=2026-12-07T11:39:00.880Z pushedAt=2026-12-08T01:49:36.504Z nl=1 -->

```c
typedef struct OH_ArkUI_ApplicationShortcutCallbackInfo OH_ArkUI_ApplicationShortcutCallbackInfo
```

## Overview

Defines the callback information when an application-level shortcut is triggered. This object is valid only during callback execution and must not be retained after the callback returns. You can call [OH_ArkUI_ApplicationShortcutCallbackInfo_GetUIContext](capi-native-key-event-h.md#oh_arkui_applicationshortcutcallbackinfo_getuicontext) to obtain the UI context handle corresponding to the UI instance that triggered the shortcut.

**Since:** 26.1.0

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**Header file**: [native_key_event.h](capi-native-key-event-h.md)
