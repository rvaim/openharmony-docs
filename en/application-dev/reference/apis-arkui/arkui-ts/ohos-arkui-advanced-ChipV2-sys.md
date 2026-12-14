# ChipV2 (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=fca0d71b6e9e7bfa6a3a0b4db2a5ee82b44b6b9f translatedAt=2026-12-10T07:20:56.518Z pushedAt=2026-12-11T06:35:29.767Z nl=1 -->

The **ChipV2** component is a chip component that delivers rich styles and interaction capabilities. It provides features such as prefix icons, suffix icons, active states, and close buttons, supports the symbol and image icon types, and offers comprehensive accessibility capabilities. This component is suitable for scenarios such as search history, email recipient lists, tag selection, filters, and contact display.

This component is implemented based on [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2). Compared with [state management V1](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1), state management V2 delivers enhanced capabilities for deep observation and management of data objects, and is no longer limited to the component level. With state management V2, you can control component data and state more flexibly, achieving more efficient UI refresh.

> **NOTE**
>
> - The APIs of this module can be used only under the stage model.
>
> - This page contains only the system APIs of this module. For details about other public APIs, see [ChipV2](ohos-arkui-advanced-ChipV2.md).

**Since:** 26.0.0

## IChipV2OptionsConfig

Defines the configuration API of **ChipV2** options.

**Since:** 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode for the component in the activated state. After setting, the foreground icon and text are brightened or dimmed to improve readability on transparent material backgrounds.<br>This takes effect only on devices with medium or high computing power. The device computing power level can be obtained via the [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API.<br>Default value: **VibrancyMode.DISABLED**. When the value is **undefined**, the default value is used.<br>**Since:** 26.1.0<br>**System API:** This API is a system API. |

## ChipV2Options

Defines the style and specific style parameters of the **ChipV2** component.

**Since:** 26.0.0

**Decorator type**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode for the component in the activated state. After setting, the foreground icon and text are brightened or dimmed to improve readability on transparent material backgrounds.<br>This takes effect only on devices with medium or high computing power. The device computing power level can be obtained via the [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API.<br>Default value: **VibrancyMode.DISABLED**. When the value is **undefined**, the default value is used.<br>**Decorator type:** @Trace<br>**Since:** 26.1.0<br>**System API:** This API is a system API. |
