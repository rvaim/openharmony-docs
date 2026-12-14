# SegmentButton (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=fca0d71b6e9e7bfa6a3a0b4db2a5ee82b44b6b9f translatedAt=2026-12-10T07:22:17.462Z pushedAt=2026-12-11T06:35:29.768Z nl=1 -->

The segment button component includes tab-style segment buttons and capsule-style segment buttons. Tab-style segment buttons are suitable for switching between pages or content areas. Capsule-style segment buttons are suitable for single-select or multi-select scenarios, including capsule-style single-select segment buttons and capsule-style multi-select segment buttons. This component supports custom appearance attributes such as text color, font size, font weight, background color, image size, padding, and background blur material. It supports three button styles: text-only, icon-only, and icon + text. It also provides capabilities such as accessibility reading, layout direction mirroring, custom rounded corners, and property animation, making it suitable for scenarios where you need to quickly build a segmented selection UI that complies with design specifications.

> **NOTE**
>
> - This component is supported since API version 11. Newly added content in later versions is marked with a superscript to indicate its initial version.
>
> - This page contains only the system APIs of this module. For other public APIs, see [SegmentButton](ohos-arkui-advanced-SegmentButton.md).

## SegmentButtonOptions

Provides initial data and custom properties for the **SegmentButton** component.

**Decorator Type**: @Observed

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode for the selected state. After being set, the selected-state backplate and foreground design elements (icon/text) are lightened or darkened to improve readability against a translucent material background.<br>It takes effect only on devices with medium or high compute power. The [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API can be used to obtain the device compute power level.<br>Default value: **VibrancyMode.DISABLED**. The default value is used when the value is not configured, is **undefined**, or is invalid.<br>**Since:** 26.1.0<br>**Model restriction:** This API can be used only on the stage model.<br>**System API:** This is a system API. |

## CommonSegmentButtonOptions

Defines the customizable attributes of a segment button component.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| selectedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode for the selected state. After being set, the selected-state backplate and foreground design elements (icon/text) are lightened or darkened to improve readability against a translucent material background.<br>It takes effect only on devices with medium or high compute power. The [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API can be used to obtain the device compute power level.<br>Default value: **VibrancyMode.DISABLED**. The default value is used when the value is not configured, is **undefined**, or is invalid.<br>**Since:** 26.1.0<br>**Model restriction:** This API can be used only on the stage model.<br>**System API:** This is a system API. |
