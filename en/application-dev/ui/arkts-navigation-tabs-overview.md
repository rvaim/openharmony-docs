# Tabs Overview
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=4cc20ee269fcba85657b7eeb12b96d4cdf306b07 translatedAt=2026-12-21T02:44:35.017Z pushedAt=2026-12-22T10:47:41.006Z nl=1 -->


When there is a large amount of page information, to enable the user to focus on the currently displayed content, the page content needs to be classified to improve the page space utilization. The [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) component can quickly switch between views on a page, improving information search efficiency and reducing the amount of information that users receive at a time.

## Component Structure

  The **Tabs** component consists of two parts: [TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md) and [TabBar](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#tabbar). **TabContent** is the content page, and **TabBar** is the tab bar. The following figure shows the page structure. The layout varies according to the navigation type. In bottom navigation, top navigation, and side navigation, the navigation bar is located at the bottom, top, and side, respectively.

  **Figure 1** Tabs component layout  

![tabs-layout](figures/tabs-layout.png)

>**NOTE**
>
> - The **TabContent** component does not support setting of the common width attribute. By default, its width is the same as that of the parent **Tabs** component.
>
> - The **TabContent** component does not support setting of the common height attribute. Its height is determined by the height of the parent **Tabs** component and the **TabBar** component.


The **Tabs** component uses braces to wrap **TabContent** child components, as shown in Figure 2.


  **Figure 2** Using Tabs and TabContent  

![tabs-tabscontent](figures/tabs-tabscontent.png)


Each piece of content corresponding to a **TabContent** needs a tab. You can configure the [tabBar](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#tabbar) attribute of **TabContent** to set the content of the corresponding tab. The `tabBar` serves as the tab of the content.

When setting multiple content pages, place multiple [TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md) components in [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) in order.

## Use Cases

The **Tabs** component is suitable for scenarios where page content needs to be classified and views need to be switched quickly. For usage guidelines in different typical scenarios, see the following table:

| Document | Description |
| ----- | ---- |
| [Setting the Tabs Layout](arkts-navigation-tabs-layout.md) | According to the position of the navigation bar, the **Tabs** component can be divided into three layout modes: bottom navigation, top navigation, and side navigation, which are suitable for application main navigation, content subdivision, and wide-screen function switching, respectively. |
| [Setting the Enhanced Side Navigation Bar of Tabs](arkts-navigation-tabs-sidebar.md) | For scenarios on wide-screen devices that require advanced features such as customized area composition, breakpoint adaptation, and expand/collapse, you can use the enhanced side navigation bar of **Tabs**. |<!--RP1-->
| Tabs Typical Scenario Development Guidelines | Guidelines for typical scenarios such as navigation bar sliding restrictions, fixed/scrollable/custom navigation bars, switching to a specified tab, accessibility, and page caching. |<!--RP1End-->