# SegmentButtonV2 (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=fca0d71b6e9e7bfa6a3a0b4db2a5ee82b44b6b9f translatedAt=2026-12-10T07:22:22.132Z pushedAt=2026-12-11T06:35:29.770Z nl=1 -->

The segment button component is used to create tab-type, single-selection, or multi-selection capsule segment buttons. It supports multiple option types such as text, icons, and symbols, as well as graphic-text hybrid configurations, and allows customization of fonts, colors, corner radii, and other styles. The tab segment button is suitable for tab switching scenarios, the single-selection capsule segment button is suitable for single-selection switching scenarios, and the multi-selection capsule segment button is suitable for multi-selection filtering scenarios.

> **NOTE**
>
> - This component is supported since API version 18. Newly added content in later versions is marked with a superscript to indicate the version in which it was introduced.
>
> - This page contains only the system APIs of this module. For other public APIs, see [SegmentButtonV2](ohos-arkui-advanced-SegmentButtonV2.md).

## TabSegmentButtonV2

Defines a tab segment button.

**Decorator**: @ComponentV2

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Mandatory | Decorator | Description |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | @Param | Vibrancy mode for the selected state. After setting, the design elements of the selected-state background and foreground (icon/text) are brightened or dimmed to improve readability against a translucent material background.<br>This takes effect only on devices with medium or high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API.<br>Default value: **VibrancyMode.DISABLED**. The default value is used when the value is not configured, is **undefined**, or is invalid.<br>This member is read-only and does not support modification.<br>**Since:** 26.1.0<br>**Model restriction:** This API can only be used under the Stage model.<br>**System API:** This API is a system API. |

## CapsuleSegmentButtonV2

Defines a capsule segment button.

**Decorator**: @ComponentV2

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Mandatory | Decorator | Description |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | @Param | Vibrancy mode for the selected state. After setting, the design elements of the selected-state background and foreground (icon/text) are brightened or dimmed to improve readability against a translucent material background.<br>This takes effect only on devices with medium or high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API.<br>Default value: **VibrancyMode.DISABLED**. The default value is used when the value is not configured, is undefined, or is invalid.<br>This member is read-only and does not support modification.<br>**Since:** 26.1.0<br>**Model restriction:** This API can only be used under the Stage model.<br>**System API:** This API is a system API. |

## MultiCapsuleSegmentButtonV2

Defines a capsule multi-select segment button.

**Decorator**: @ComponentV2

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Mandatory | Decorator | Description |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | @Param | Vibrancy mode for the selected state. After setting, the design elements of the selected-state background and foreground (icon/text) are brightened or dimmed to improve readability against a translucent material background.<br>This takes effect only on devices with medium or high computing power. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API.<br>Default value: **VibrancyMode.DISABLED**. The default value is used when the value is not configured, is **undefined**, or is invalid.<br>This member is read-only and does not support modification.<br>**Since:** 26.1.0<br>**Model restriction:** This API can only be used under the Stage model.<br>**System API:** This API is a system API. |
