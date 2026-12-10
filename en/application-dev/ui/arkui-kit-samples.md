# ArkUI Guide Sample Code
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @oh_wangxk-->
<!--Designer: @wulong158-->
<!--Tester: @LiTongguan2026-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=0029720f3882557109ff0f9963c31c0998f1b0a9 translatedAt=2026-12-10T01:57:10.515Z pushedAt=2026-12-10T02:02:01.116Z nl=1 -->

## Window and Screen Management

| Scenario Category | Sample Name | Language | When to Use |
| -------- | -------- | -------- | -------- |
| Screen property query and status listening | [DisplayBasicSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/DisplayBasicSample) | ArkTS | Uses the @ohos.display module to obtain the property information of the default screen and all screens (resolution, pixel density, refresh rate, punch-hole information, screenshot/screen recording status, and so on), and listens for status changes such as screen plug/unplug, rotation, resolution, and refresh rate, as well as fold status changes of foldable devices. |
| Extended screen coordinate conversion | [DisplayBasicSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/DisplayBasicSample) | ArkTS | Queries the display mode (primary screen/extended screen) of each screen in extended mode and listens for changes, obtains the position of the screen in the global coordinate system, implements mutual conversion between global coordinates and relative coordinates, and determines the screen where the global coordinates are located. |
| Display size scaling factor (Density) adaptation | [WindowDensitySample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/ArkUIWindowSamples/WindowDensitySample) | ArkTS | Uses the Window APIs to query and listen for the Density information of the screen where the window is located, and demonstrates the following strategies for the main window Density (default Density, system Density, and custom Density) and Density adaptation after the window moves across screens. |
| Screen property query and status listening | [NativeDisplayBasicSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/NativeDisplayBasicSample) | C/C++ | Uses OH_DisplayManager to query basic properties such as screen Rotation and punch-hole information, and listens for screen status changes and fold status changes of foldable devices. |
