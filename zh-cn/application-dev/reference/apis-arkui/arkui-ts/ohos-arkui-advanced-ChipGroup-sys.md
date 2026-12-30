# ChipGroup (系统接口)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->

ChipGroup组件提供操作块群组能力，支持单选或多选模式，可自定义样式、图标和间距，支持选中状态管理和事件回调。适用于文件分类、资源筛选、标签选择、内容分组等多种场景，帮助开发者快速实现选择功能，提供统一的视觉和交互体验。

> **说明：**
>
> - 该组件从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[ChipGroup](ohos-arkui-advanced-ChipGroup.md)。

## ChipGroup

ChipGroup组件的属性。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| activatedVibrancyMode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) | 否 | @Prop | 设置组件激活状态下提亮压暗模式。设置后，前景图标和文本会被提亮或压暗，以提升通透材质（半透明的系统背景材质）背景下的可读性。<br>该效果在高算力和中算力设备上生效，低算力设备上不生效。可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)接口获取设备算力等级，高算力和中算力设备分别对应[MaterialLevel](../arkts-apis-uimaterial.md#materiallevel)的EXQUISITE和GENTLE。<br>默认值：VibrancyMode.DISABLED。当值为undefined时使用默认值。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。<br>**系统接口：** 此接口为系统接口。 |
