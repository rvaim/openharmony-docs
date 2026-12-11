# Samples for Application Package Guides
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=a7d51ef0abd839b7c37f5201782624f20b7d154b translatedAt=2026-12-10T08:36:38.550Z nl=1 -->

| Category | Sample Name | Language | Description |
| -------- | -------- | -------- | -------- |
| Static Shared Package | [HarPackage](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/HarPackage) | ArkTS | Uses a static HAR package to export ArkUI components, APIs, and resources. Shows how to create, use, and integrate a HAR. |
| Dynamic Shared Package | [InAppHsp1](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/InAppHsp1) | ArkTS | Uses a dynamic HSP package to export ArkUI components, APIs, and resources. Shows how to create and reference an in-app HSP. |
| Navigation in a Shared Package | [InAppHsp2](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/InAppHsp2) | ArkTS | Uses HSP and Navigation to navigate from the entry module to a library page and back. |
| Application Configuration | [AppConfigurationFile](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/AppConfigurationFile) | ArkTS | Uses app.json5 to declare global app information such as bundleName, the version number, icons, and the multi-instance mode. |
| Module Configuration | [ModuleConfigurationFile01](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/ModuleConfigurationFile01) | ArkTS | Uses module.json5 to declare module information, including abilities, pages, and metadata. |
| Module Configuration | [ModuleConfigurationFile02](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/ModuleConfigurationFile02) | ArkTS | Uses distributionFilter in module.json5 to distribute HAPs based on device type. |
| Module Configuration | [ModuleConfigurationFile03](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/ModuleConfigurationFile03) | ArkTS | Uses distributionFilter and metadata in module.json5 to configure device-specific distribution across multiple entry modules. |
| Module Configuration | [ModuleConfigurationFile04](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/ModuleConfigurationFile04) | ArkTS | Shows how to configure an atomic service with atomicService in module.json5. |
| Module Configuration | [ModuleConfigurationFile05](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/ModuleConfigurationFile05) | ArkTS | Uses hnpPackages and definePermissions in module.json5 to configure HNP packages and custom permissions. |
| Static Shortcuts | [TypicalScenarioConfiguration](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/TypicalScenarioConfiguration) | ArkTS | Uses shortcuts to create a static shortcut that opens a specific feature when the user touches and holds the app icon. |
| App Clone | [AppClone](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/AppClone) | ArkTS | Uses multiAppMode in app.json5 to configure App Clone so that separate accounts can sign in and run independently. |
| App Multi-Instance | [Multiinstance](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/Multiinstance) | ArkTS | Uses multiAppMode in app.json5 to run multiple processes and accounts on a 2-in-1 device. |
| App Icons | [LayeredImage1](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/LayeredImage1) | ArkTS | Uses app.json5 and module.json5 to configure a single-layer app icon and the app name. |
| App Icons | [LayeredImage2](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/LayeredImage2) | ArkTS | Uses app.json5 and module.json5 to configure a layered app icon and the app name. |
| Alternate Icons | [LayeredImage3](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/LayeredImage3) | ArkTS | Uses alternateIcons and bundleManager to enable, query, and restore an alternate icon. |
| HAR to HSP | [HarToHsp](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/HarToHsp) | ArkTS | Converts a HAR project to an HSP project by changing type, pages, and build tasks. |
| HSP to HAR | [HspToHar](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/HspToHar) | ArkTS | Converts an HSP project to a HAR project by changing type and build tasks. |
| HAP to HAR | [HapToHar](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/HapToHar) | ArkTS | Converts a HAP project to a HAR project by changing module.json5, hvigorfile.ts, and Index.ets. |
| Integrated HSP | [IntegratedHsp](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/IntegratedHsp) | ArkTS | Uses an integrated HSP to share common capabilities across apps. Shows how to decouple bundleName and configure automatic re-signing. |
| Signing Information | [CommonProblemOfApplication](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/CommonProblemOfApplication) | ArkTS | Calls bundleManager.getBundleInfoForSelf to obtain signing information such as the app fingerprint, appId, and appIdentifier. |
<!--RP1--><!--RP1End-->
