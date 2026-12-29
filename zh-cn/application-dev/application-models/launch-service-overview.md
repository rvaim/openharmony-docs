---
kits: ["Ability Kit / 程序框架服务"]
description: "介绍LaunchService组件的概念、类型、能力与运行机制，以及启动服务的使用约束。"
keywords: [LaunchService, 启动服务, daemon, 开机自启动, 独立进程]
doctype: guide
status: active
---

# 基于LaunchService的启动服务概述

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @jsjzju-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

随着应用业务的发展，应用需要一些后台业务在应用进程之外独立运行，随设备开机自动启动，并与应用进程保持通信。而普通的后台任务（参考[Background Tasks Kit简介](../task-management/background-task-overview.md)）不能随设备开机自启动，也不能脱离应用进程独立运行。从API版本26.1.0开始，系统提供了LaunchService组件，开发者可基于该组件实现启动服务。每个启动服务对应一个可执行文件，无需界面，运行在独立进程中，可随设备开机自动运行，也可按需启动，并支持与应用进程通信。例如，病毒防护应用可通过启动服务在开机后自动运行查杀逻辑，文件同步应用可在后台持续同步文件，服务进程还可通过IPC接收主进程下发的控制指令、上报运行状态。

启动服务具备以下能力：

- 开机自启动：服务随设备开机自动运行。
- 按需启动与停止：应用可以按业务需要启动、停止服务。
- IPC通信：应用可与LaunchService服务进程建立IPC通道，下发控制指令、获取运行状态。

完整的开发流程请参见[使用LaunchService实现开机自启动服务](launch-service-development.md)；若应用主进程需要与服务进程通信，请参见[实现应用与LaunchService的IPC通信](launch-service-ipc.md)。

## LaunchService类型

当前，LaunchService仅支持daemon类型。daemon类型是一种系统级的启动服务：在独立进程中运行并拥有管理员特权，可执行需要管理员权限的操作；在module.json5中将runAtLoad配置为true后，服务可随设备开机自动启动。提供daemon服务的应用不能上架应用市场。

## 运行机制

LaunchService在module.json5的[launchServices标签](../quick-start/module-configuration-file.md#launchservices标签)中声明，每个服务对应一个可执行文件，以单实例方式在独立进程中运行。服务能否被系统拉起，由服务状态（[LaunchServiceState](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicestate)）决定：

- **未注册（NOT_REGISTERED）**：服务的初始状态。应用安装后由应用注册服务；注销服务后，服务也回到该状态。
- **已禁用（DISABLED）**：应用完成注册后、用户启用前，服务处于该状态；用户禁用后，服务也回到该状态。该状态下，服务不可被系统拉起。
- **已启用（ENABLED）**：用户在“设置 > 隐私和安全 > 高级 > 管理员授权运行的扩展程序”中启用应用后，服务进入该状态。配置了开机自启动的服务，设备开机时由系统自动拉起。

此外，keepAlive配置为true的服务进程退出后，系统会自动将其重新拉起。

下图展示服务状态流转与进程拉起时机：

![launch_service_mechanism](figures/launch_service_mechanism.png)

## 约束与限制

- LaunchService当前仅支持PC/2in1设备。
- 启动服务不支持UI界面。
- 单应用最多支持配置64个启动服务。
- 仅当模块的type字段取值为entry、feature或shared时，才允许配置启动服务。
- 仅允许同开发者的应用启动、停止LaunchService，以及与LaunchService建立IPC连接。
- 需要UI界面的业务、需要上架应用市场的应用，不适合使用启动服务。
