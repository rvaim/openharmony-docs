# ChipGroup (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=fca0d71b6e9e7bfa6a3a0b4db2a5ee82b44b6b9f translatedAt=2026-12-10T07:19:51.367Z pushedAt=2026-12-11T06:35:29.764Z nl=1 -->

The **ChipGroup** component provides chip group capabilities, supporting single-selection or multi-selection modes, customizable styles, icons, and spacing, as well as selected state management and event callbacks. It is suitable for various scenarios such as file categorization, resource filtering, tag selection, and content grouping, helping developers quickly implement selection functionality while delivering a consistent visual and interactive experience.

> **NOTE**
>
> - This component is supported since API version 12. Newly added content in later versions will be marked with a superscript to indicate its initial version.
>
> - This page contains only the system APIs of this module. For other public APIs, see [ChipGroup](ohos-arkui-advanced-ChipGroup.md).

## ChipGroup

Defines the attributes of the **ChipGroup** component.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode of the component in the activated state. After this attribute is set, the foreground icons and text are brightened or dimmed to improve readability against a translucent material background.<br>This attribute takes effect only on mid- and high-computing-power devices. The device computing power level can be obtained through the [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API.<br>Default value: **VibrancyMode.DISABLED**. When the value is **undefined**, the default value is used.<br>**Since:** 26.1.0<br>**Model restriction:** This API can be used only in the stage model.<br>**System API:** This is a system API. |
