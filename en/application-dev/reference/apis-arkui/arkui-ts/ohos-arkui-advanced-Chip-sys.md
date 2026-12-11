# Chip (system API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=fca0d71b6e9e7bfa6a3a0b4db2a5ee82b44b6b9f translatedAt=2026-12-10T07:19:46.507Z pushedAt=2026-12-11T06:35:29.761Z nl=1 -->

The **Chip** component is used for label display and interaction scenarios. It supports custom styles, icons, and activated states, and is suitable for scenarios such as search box history records and email recipient lists. It enables quick creation, deletion, and interaction of labels.

> **NOTE**
>
> - This component is supported since API version 11. Updates will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only system APIs provided by the module. For details about its public APIs, see [Chip](ohos-arkui-advanced-Chip.md).

## ChipOptions

Defines the style and specific style parameters of the **Chip** component.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode of the component in the activated state. After this attribute is set, the foreground icon and text are brightened or dimmed to improve readability against a translucent material background.<br>This attribute takes effect only on mid-range and high-end devices. The device capability level can be obtained through the [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API.<br>Default value: **VibrancyMode.DISABLED**. The default value is used when the value is **undefined**.<br>**Since:** 26.1.0<br>**Model restriction:** This API can be used only in the stage model.<br>**System API:** This is a system API. |
