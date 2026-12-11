---
kits: ["Ability Kit"]
description: "Defines application package terminology in alphabetical order, including App Pack, Bundle, HAP, HAR, HSP, Module, and integrated HSP."
keywords: [App Pack, Bundle, HAP, HAR, HSP, Module, integrated HSP, bm]
doctype: glossary
status: active
---
# Application Package Glossary
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=a7d51ef0abd839b7c37f5201782624f20b7d154b translatedAt=2026-12-10T08:36:38.550Z nl=1 -->

## A

### Application Package (App Pack)

When an app is released to the AppGallery, it must be packaged into a file with the .app file extension for release. This .app file is called an Application Package (App Pack), which contains all HAP and HSP files of the app as well as the pack.info description file, and serves as the basic unit for release.

## B

### Boot on Pseudo Data (BOPD)

An abnormal device mode used to create a virtual data partition for emergency backup and data recovery when the device cannot start normally.

### Bundle

The collection of all HAP and HSP files in an app. Its bundleName is the unique identifier of the app. A Bundle is packaged into an App Pack before being released to the AppGallery.

### Bundle Manager (bm)

A command-line tool for app package management. It supports operations such as installing, uninstalling, and querying apps.

## E

### Entry UIAbility

A UIAbility whose entities under the skills tag contain `"entity.system.home"` and whose actions contain `"ohos.want.action.home"`. It serves as the entry component of an app.

## H

### Harmony Ability Package (HAP)

The basic unit for app installation and running. A HAP file contains all content of an app, including code, resources, third-party libraries, and configuration files, with the .hap file extension. It is classified into entry and feature types and supports independent installation and running.

### Harmony Archive (HAR)

A static shared package used for reuse in the compilation state. It can contain code, C++ libraries, resources, and configuration files, with the .har file extension, and is used to share code and resources. It supports sharing within an app and can also be published to OHPM for use by other apps. However, referencing it from multiple packages causes duplicate copies of code and resources.

### Harmony Shared Package (HSP)

A dynamic shared package reused during runtime. It can contain code, C++ libraries, resources, and configuration files, with the .hsp file extension, and is used to share code and resources. Referencing it from multiple packages does not cause duplicate copies, effectively controlling the app package size.

## I

### Integrated HSP

An intermediate compilation artifact of an in-app HSP, used to resolve the strong coupling between the consumer's `bundleName` and the signature. During build and release, it is not coupled with a specific app bundle name. The toolchain supports automatically replacing the bundle name of the integrated HSP with that of the host app.

## M

### Module

A part of an app. Each module has an independent module.json5 configuration file. In a project, Entry, Feature, HSP, and HAR are all app modules and support independent compilation and feature implementation.

## S

### Shared Library

A Library-type module that builds into an HSP file. Its code and resources can be compiled independently and reused by multiple modules at runtime.

### Static Library

A Library-type module that builds into a HAR file. Its code and resources are compiled together with the consuming module and reused at build time.<!--Del-->

### System-level HSP

An HSP preset in the system by the OEM. As the underlying implementation of Kits, it is indirectly depended on by third-party applications and runs in the third-party process space.
<!--DelEnd-->
