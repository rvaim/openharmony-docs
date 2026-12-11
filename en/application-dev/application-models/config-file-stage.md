---
kits: ["Ability Kit"]
description: "Provides an overview of the purpose and composition of the Stage model application configuration file, and describes how app.json5 and module.json5 are used in the compilation and build, distribution and runtime phases."
keywords: [Stage model, configuration file, app.json5, module.json5, application configuration, application distribution]
doctype: guide
status: active
---
# Application Configuration File

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @li-weifeng2024-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=a1d9e9480675783d1b3e40efa6d0d69b49968592 translatedAt=2026-12-09T07:47:20.351Z pushedAt=2026-12-10T09:32:28.160Z nl=1 -->

The application configuration file contains information about the application's configuration, components, and permissions, as well as custom information. The information will be provided for the compiler, application market, and operating system in the build, distribution, and running phases.

The application project code developed based on the [stage model](ability-terminology.md#stage-model) contains one **app.json5** file and one or more **module.json5** files. For details about common configuration items, see [Application- or Component-Level Configuration (Stage Model)](application-component-configuration-stage.md). For details about the two files, see [Application Configuration File Overview (Stage Model)](../quick-start/application-configuration-file-overview-stage.md).