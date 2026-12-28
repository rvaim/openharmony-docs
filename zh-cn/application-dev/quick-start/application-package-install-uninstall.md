---
kits: ["Ability Kit / 程序框架服务"]
description: "介绍应用程序包的安装、卸载流程及两种更新方式，涵盖开发者通过bm工具调试安装卸载与应用市场分发更新两种场景。"
keywords: [应用安装, 应用卸载, 应用更新, bm工具, install, uninstall, versionCode, 应用市场]
doctype: guide
status: active
---
# 应用安装卸载与更新开发指导
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @hanfeng6-->
<!--Tester: @memghaiyang-->
<!--Adviser: @HelloCrease-->

本章节介绍应用程序包的安装卸载流程和两种更新方式。

## 应用程序包的安装卸载
开发者可以通过调试命令安装和卸载应用，安装应用命令参考bm工具中的[install](../tools/bm-tool.md#安装命令install)，卸载应用命令参考bm工具中的[uninstall](../tools/bm-tool.md#卸载命令uninstall)，详情参见[编译发布与上架部署流程图](./application-package-structure-stage.md#发布态包结构)。

**图1** 应用程序包安装和卸载流程（开发者）

![hap-install-uninstall](figures/hap-install-uninstall-developer.png)


应用上架应用市场后，终端设备用户可在设备上通过应用市场安装应用。

**图2** 应用程序包安装和卸载流程（终端设备用户）

![hap-install-uninstall](figures/hap-install-uninstall-user.png)

### 安装包大小限制

从API 26.1.0开始，安装接口支持安装大于4GB的安装包。

如果模块的`module.json5`中，[`deviceTypes`](module-configuration-file.md#devicetypes标签)仅包含`"2in1"`（即`["2in1"]`），该模块仅支持PC/2in1。

- 如果随应用安装的模块均仅支持PC/2in1，安装包大小上限为200GB。其他应用的安装包大小上限为4GB。
- 单个HAP或HSP的大小、一次安装提交的全部HAP和HSP文件的大小之和，以及通过支持App Pack（.app）的入口安装时的.app文件大小，均须符合对应上限。App Pack内的HAP和HSP按从.app中解包后的文件大小计入合计大小。
- 当安装包超过4GB时，随应用安装的每个HAP和HSP都必须在各自的`module.json5`中将`deviceTypes`设置为`["2in1"]`，否则无法完成安装。此要求也适用于大小不超过4GB的子包。每个子包大小均不得超过200GB，超过该上限时无法完成安装。同版本更新时，保留的已安装模块也必须仅支持PC/2in1，否则无法完成更新。

本节的大小按1GB = 1024 × 1024 × 1024字节计算。

## 应用程序包的更新


对于开发者，应用程序包的更新，首先需要更新[app.json5配置文件](./app-configuration-file.md)中的versionCode版本号字段，通过DevEco Studio打包后在应用市场发布，发布流程与首次发布一致。对于终端设备用户，新版本发布后，可以通过以下两种方式更新应用程序包。

- 应用市场内更新：应用市场通知用户该应用有新版本，用户根据通知到应用市场（客户端）进行升级。
- 应用内检测升级：<!--RP1-->应用启动完成或用户在应用中主动检查新版本时，会弹出升级对话框，用户根据对话框提示升级。<!--RP1End-->
