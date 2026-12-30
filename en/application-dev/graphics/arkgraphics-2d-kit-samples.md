# ArkGraphics 2D Kit Samples
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @oh_wangxk; @hangmengxin-->
<!--Designer: @KejiePeng; @wanyanglan-->
<!--Tester: @LiTongguan2026; @nobuggers; @yhl010-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=fad7db588e707a1286c7d86de051e32849f8045a translatedAt=2026-12-29T01:52:17.784Z nl=1 -->

## Text
| Scenario | Sample | Language | Description |
| -------- | ------ | -------- | ----------- |
| Theme fonts | [ThemeFont](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/ThemeFont) | ArkTS | Uses the global **FontCollection** to enable theme fonts. Demonstrates how to subscribe to font change events and refresh the text on the page as soon as the theme changes. |
| Custom fonts | [CustomFont](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/CustomFont) | ArkTS | Demonstrates how to register custom TTF and OTF fonts with **loadFontSync**, render text using the font family name, and unregister the fonts with **unloadFontSync**. |
| System font information | [SystemFontInfoGet](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/SystemFontInfoGet) | ArkTS | Uses **getUIFontConfig** to obtain the system font configuration. Demonstrates how to specify the font family name in the text style to switch to the HarmonyOS Sans system font. |
| Text measurement | [TextMetrics](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/TextMetrics) | ArkTS | Uses text layout APIs to obtain line widths, the line count, and line metrics. Demonstrates how to lay out text within a specified area, locate a character by its coordinates, and convert glyph ranges. |
| Simple text drawing | [SimpleTextDrawing](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/SimpleTextDrawing) | ArkTS | Uses **ParagraphBuilder** to set the text color and font size. Demonstrates how to draw simple static text such as labels and button text on a **Canvas** after laying out the paragraph. |
| Complex text drawing | [ComplexTextDrawing](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/ComplexTextDrawing) | ArkTS | Uses **@ohos.graphics.text** to draw multilingual text with styles such as decoration lines and shadows. Demonstrates how to use **TextLine** and **TextBlob** to customize the layout and draw individual glyphs. |
| Font management | [NDKThemFontAndCustomFontText](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKThemFontAndCustomFontText) | C/C++ | Uses the Native Drawing font APIs to enable theme fonts, register and unregister custom fonts, and obtain system font information. Demonstrates how to configure all three types of fonts and render text with them. |
| Text measurement | [NDKTextMeasurement](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKTextMeasurement) | C/C++ | Uses the **OH_Drawing_Typography** APIs to obtain the width of the longest line, the line count, and line metrics. Demonstrates how to set a maximum line width for layout and query glyph positions. |
| Simple text drawing | [NDKDrawingSimpleText](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKDrawingSimpleText) | C/C++ | Uses **OH_Drawing_TypographyHandler** to lay out text. Demonstrates how to set the alignment, color, and font size, draw the text on the canvas, and release the allocated memory. |
| Complex text drawing | [NDKComplexText1](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKComplexText1) | C/C++ | Uses the Native Drawing text layout APIs to draw text in multiple languages and styles. Demonstrates how to use **TextLine** and **TextBlobBuilder** to customize the layout and draw individual glyphs. |
