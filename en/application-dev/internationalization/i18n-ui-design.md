# UI Design for Internationalization

<!--Kit: Localization Kit-->
<!--Subsystem: Global-->
<!--Owner: @yliupy-->
<!--Designer: @zw_feifei-->
<!--Tester: @lpw_work-->
<!--Adviser: @ningningW-->
<!-- md-trans-meta sourceCommit=56b0a10651e940b9a4b6d2d28d5e2180049bd801 translatedAt=2026-12-11T06:24:03.526Z nl=1 -->

Internationalized UI layout guidelines help you maintain your product's design identity and keep interactions consistent. Follow these guidelines to improve your app's global readiness.

## Space Reservation and Flexible Layout

Text length can vary significantly between languages. To prevent translated UI strings from being truncated, use a flexible layout in which UI controls resize and reflow based on the length of the text. When a flexible layout is not possible, reserve enough space. The following table shows how much extra space to allow based on the length of the original English string.

**Table 1** Reserved space on the UI for translation

| Number of English Characters| Ratio of Reserved Space| 
| -------- | -------- |
| Less than or equal to 10| 100% to 200% | 
| Greater than or equal to 11, less than or equal to 20 | 80%–100% |
| Greater than or equal to 21, less than or equal to 30 | 60%–80% |
| Greater than or equal to 31, less than or equal to 50 | 40%–60% |
| Greater than or equal to 51, less than or equal to 70 | 30%–40% |
| Greater than or equal to 71| 30% | 

## UI Mirroring

Different countries may have different text alignment modes and reading sequences. For example, English uses a left-to-right (LTR) order, while Arabic uses a right-to-left (RTL) order. To ensure that the UI content conforms to local language conventions, you must ensure that UI element layouts support UI mirroring, as shown in Figure 1 and Figure 2. The key design points for UI element mirroring are as follows:

- UI layout mirroring. The UI layout allows RTL content to be displayed in its original layout, meeting the bidirectional reading experience. For example, "ABC" should be displayed as "ABC" in LTR order and as "CBA" in RTL order.

- UI element mirroring. UI controls and icons with directionality are required to comply with mirroring rules, as shown in Figure 3, Figure 4, and Figure 5. Some icons, for example, the clock face, do not need to be mirrored because they are not directional or related to real objects.

- Touch and operation. The touch or operation on each UI element should comply with the reading sequence of the language in use. For example, if there are multiple tabs, swiping left means to move backward for an LTR language and swiping right means to move backward for an RTL language.

- Support for mixed text. Regarding text direction, the UI should support excellent mixed text rendering (for example, English text is available in bidirectionality, and vice versa).

**Figure 1** Example general layout (English)

![edit-phone-contact](figures/edit-phone-contact.png)

**Figure 2** Example mirroring layout (Arabic)

![edit-phone-contact-01](figures/edit-phone-contact-01.png)

**Figure 3** General icon resources

![phone-volume-right](figures/phone-volume-right.png)

**Figure 4** Icon resources for RTL languages

![phone-volume-left](figures/phone-volume-left.png)

**Figure 5** Mirroring controls for RTL languages

![internationalization-phone-calendar](figures/internationalization-phone-calendar.png)
