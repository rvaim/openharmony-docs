# NavDestination (System API)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @tsj_20201-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=a18c24f3c72ea0d451301dcb5037eebbec59a92c translatedAt=2026-12-07T11:56:06.156Z pushedAt=2026-12-08T06:38:19.623Z nl=1 -->

**NavDestination** serves as the root container of a child page of [Navigation](ts-basic-components-navigation.md), and is used to display the content area of **Navigation**. It supports customizing title bars and toolbars, managing page lifecycle, configuring system/custom transition animations, and binding with scrollable components for linkage. Use this component when you need to implement multi-page navigation, manage page states, or customize page interaction effects.

> **NOTE**
>
> - This component is supported since API version 9. Updates will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only system APIs provided by the module. For details about its public APIs, see [NavDestination](ts-basic-components-navdestination.md).

## Attributes

[Universal attributes](ts-component-general-attributes.md) are supported.

### backButtonIcon

backButtonIcon(icon: ResourceStr | PixelMap | SymbolGlyphModifier, accessibilityText?: ResourceStr, options?: Optional\<NavigationBackButtonOptions\>)

Sets the back button icon, accessibility text, and back button options of the title bar.

> **NOTE**
>
> The **fontSize** attribute of the **SymbolGlyphModifier** object cannot be used to change the icon size, the **effectStrategy** attribute cannot be used to change the animation effect, and the **symbolEffect** attribute cannot be used to change the animation effect type.

**Since:** 26.1.0

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type                                                         | Mandatory | Description               |
| ------ | ------------------------------------------------------------ | ---- | ------------------ |
| icon  | [ResourceStr](ts-types.md#resourcestr)&nbsp;\|&nbsp;[PixelMap](../../apis-image-kit/arkts-apis-image-PixelMap.md)&nbsp;\|&nbsp;[SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier)  | Yes   | Back button icon of the title bar. |
| accessibilityText | [ResourceStr](ts-types.md#resourcestr) | No | Accessibility text for the back button.<br/>Default value: **back** when the system language is English. |
| options | Optional<[NavigationBackButtonOptions](ts-basic-components-navigation-sys.md#navigationbackbuttonoptions)> | No | Back button options. The [materialColor](ts-basic-components-navigation-sys.md#navigationbackbuttonoptions) in **options** takes effect only when the overall system material of the title bar (the **systemMaterial** attribute of [NavigationTitleOptions](ts-basic-components-navigation.md#navigationtitleoptions11)) has been set. |
