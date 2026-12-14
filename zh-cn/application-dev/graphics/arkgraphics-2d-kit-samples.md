---
kits: ["ArkGraphics 2D / 方舟2D图形服务"]
description: "汇总ArkGraphics 2D图形相关指南的配套示例代码，覆盖字体、文本测量、文本排版绘制等场景。"
keywords: [示例代码, 主题字体, 自定义字体, 系统字体, 文本测量, 文本绘制]
doctype: guide
status: active
---

# ArkGraphics 2D指南配套示例代码
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @oh_wangxk; @hangmengxin-->
<!--Designer: @KejiePeng; @wanyanglan-->
<!--Tester: @LiTongguan2026; @nobuggers; @yhl010-->
<!--Adviser: @ge-yafang-->

## 文本
| 场景分类 | Sample名称 | 语言 | 场景介绍 |
| -------- | -------- | -------- | -------- |
| 主题字体 | [ThemeFont](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/ThemeFont) | ArkTS | 使用FontCollection全局字体集使能主题字体，演示订阅字体变更事件并在主题切换后实时刷新页面文字。 |
| 自定义字体 | [CustomFont](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/CustomFont) | ArkTS | 使用loadFontSync注册ttf、otf自定义字体，演示通过字体家族名将字体应用于文本渲染及用unloadFontSync注销字体。 |
| 系统字体信息获取 | [SystemFontInfoGet](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/SystemFontInfoGet) | ArkTS | 使用getUIFontConfig获取系统字体配置信息，演示如何在文本样式中按字体家族名切换使用HarmonyOS Sans系统字体。 |
| 文本测量 | [TextMetrics](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/TextMetrics) | ArkTS | 使用排版接口测量文本，演示获取行宽、行数与行度量，并支持限定区域排版、按坐标查询字符位置及字形范围转换。 |
| 简单文本绘制 | [SimpleTextDrawing](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/SimpleTextDrawing) | ArkTS | 使用ParagraphBuilder设置文本颜色与字号样式，经段落排版后在Canvas上绘制标签、按钮文字等简单静态文本。 |
| 复杂文本绘制 | [ComplexTextDrawing](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/ComplexTextDrawing) | ArkTS | 使用@ohos.graphics.text模块绘制多语言混排与装饰线、文本阴影等复杂样式文本，并结合TextLine与TextBlob演示自定义排版与逐字形绘制。 |
| 字体管理 | [NDKThemFontAndCustomFontText](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKThemFontAndCustomFontText) | C/C++ | 使用Native Drawing字体接口接入主题字体、注册注销自定义字体并获取系统字体信息，演示三类字体的配置与文本渲染。 |
| 文本测量 | [NDKTextMeasurement](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKTextMeasurement) | C/C++ | 使用OH_Drawing_Typography系列接口测量文本，演示获取最长行宽度、行数与行度量，并支持限定行宽排版与字形位置查询。 |
| 简单文本绘制 | [NDKDrawingSimpleText](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKDrawingSimpleText) | C/C++ | 使用OH_Drawing_TypographyHandler构建文本排版，演示设置对齐、颜色、字号等样式并绘制到画布及内存释放全流程。 |
| 复杂文本绘制 | [NDKComplexText1](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkGraphics2D/TextEngine/NDKComplexText1) | C/C++ | 使用Native Drawing排版接口绘制多语言混排与多样式文本，并通过TextLine与TextBlobBuilder演示自定义排版与逐字形绘制。 |
