# ChipGroupV2 (system API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=fca0d71b6e9e7bfa6a3a0b4db2a5ee82b44b6b9f translatedAt=2026-12-10T07:19:55.855Z pushedAt=2026-12-11T06:35:29.765Z nl=1 -->

The **ChipGroupV2** component provides a chip group container that supports single or multiple selection, custom styles and spacing, and custom suffix content. It is suitable for scenarios such as file or resource content categorization, tag selection, and filtering, helping you quickly build visually appealing and interactive chip group UIs.

This component is implemented based on [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2). Compared with [state management V1](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1), state management V2 delivers enhanced capabilities for deep observation and management of data objects, and is no longer limited to the component level. With state management V2, you can control component data and state more flexibly, achieving more efficient UI refresh.

> **NOTE**
>
> - The APIs of this module can be used only under the stage model.
>
> - This page contains only the system APIs of this module. For details about other public APIs, see [ChipGroupV2](ohos-arkui-advanced-ChipGroupV2.md).

**Since:** 26.0.0

## ChipGroupV2ItemStyleConfig

Defines the common attribute configuration of **ChipV2**.

**Since:** 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode when the component is active. After being set, the foreground icon and text are lightened or darkened to improve readability against translucent material backgrounds.<br>This takes effect only on medium- and high-compute-power devices. The [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API can be used to obtain the device compute power level.<br>Default value: **VibrancyMode.DISABLED**. When the value is undefined, the default value is used.<br>**Since:** 26.1.0<br>**System capability:** This API is a system API. |

## ChipGroupV2ItemStyle

Defines the common attribute class of **ChipV2**.

**Since:** 26.0.0

**Decorator type**: @ObservedV2

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | No | Yes | Vibrancy mode when the component is active. After being set, the foreground icon and text are lightened or darkened to improve readability against translucent material backgrounds.<br>This takes effect only on medium- and high-compute-power devices. The [uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel) API can be used to obtain the device compute power level.<br>Default value: **VibrancyMode.DISABLED**. When the value is **undefined**, the default value is used.<br>**Decorator type:** @Trace<br>**Since:** 26.1.0<br>**System capability:** This API is a system API. |
