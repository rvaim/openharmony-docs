# OH_ArkUI_KeyboardShortcutKey
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @yao-qianlong-->
<!--Designer: @yao-qianlong-->
<!--Tester: @yao-qianlong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=53d2eab19a97943a4dded8267292b72a5ebd706b translatedAt=2026-12-07T11:39:05.694Z pushedAt=2026-12-08T01:50:38.150Z nl=1 -->

```c
typedef struct OH_ArkUI_KeyboardShortcutKey OH_ArkUI_KeyboardShortcutKey
```

## Overview

Defines the keyboard shortcut key. This struct is used to describe the key type and key value of a shortcut key and to register application-level shortcut keys.<br>Call [OH_ArkUI_KeyboardShortcutKey_Create](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_create) to create a key object.<br>After the object is created, call [OH_ArkUI_KeyboardShortcutKey_SetType](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_settype) to set the key type to a character key.<br>Call [OH_ArkUI_KeyboardShortcutKey_SetCharacter](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_setcharacter) to set the specific character value.<br>After the settings are complete, pass the key object to [OH_ArkUI_ApplicationShortcut_Register](capi-native-key-event-h.md#oh_arkui_applicationshortcut_register) to register the application-level shortcut key.<br>After use, call [OH_ArkUI_KeyboardShortcutKey_Destroy](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_destroy) to destroy the key object.

**Since:** 26.1.0

**Related module**: [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**Header file**: [native_key_event.h](capi-native-key-event-h.md)


