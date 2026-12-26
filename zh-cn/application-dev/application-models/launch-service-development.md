---
kits: ["Ability Kit / 程序框架服务"]
description: "介绍LaunchService（启动服务）的完整开发流程：构建可执行文件、集成到应用工程、声明launchServices标签、注册启用服务以及服务的启动、停止与注销。"
keywords: [LaunchService, 启动服务, daemon, 开机自启动, module.json5, launchServices, 注册, 启用, NDK]
doctype: guide
status: active
---

# 使用LaunchService实现开机自启动服务

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @jsjzju-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

当应用需要让无界面的后台业务（如病毒防护、文件自动同步）在独立进程中随设备开机自动运行时，可使用LaunchService组件（从API版本26.1.0开始支持）实现启动服务。

本文介绍启动服务从开发到运行的完整流程：首先实现服务进程并构建可执行文件，随后将其集成到应用工程并在module.json5中进行声明，最后完成服务的注册与启用，即可实现开机自启。开发前，建议先阅读[基于LaunchService的启动服务概述](launch-service-overview.md)，了解启动服务的概念、类型与运行机制；如需实现应用与服务进程间的IPC通信，请参考[实现应用与LaunchService的IPC通信](launch-service-ipc.md)。

## 实现并配置LaunchService

启动服务进程是一个独立的可执行程序，需要在独立工程中实现并构建，再将构建产物集成到应用工程并完成声明。不要在应用工程内构建可执行文件。具体步骤如下：

1. 构建可执行文件。

    启动服务进程通过C/C++实现。以下示例是一个最简单的服务进程，启动后打印一条日志并执行业务逻辑：

    <!-- @[launch_service_demo_daemon](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceBinary/entry/src/main/cpp/demo_daemon.cpp) -->

    ``` C++
    int main()
    {
        OH_LOG_INFO(LOG_APP, "DemoDaemon started");
        // 业务逻辑
        return 0;
    }
    ```

    在CMakeLists.txt中将该源文件编译为可执行程序：

    ``` cmake
    # the minimum version of CMake.
    cmake_minimum_required(VERSION 3.5.0)
    project(LaunchServiceBinary)

    set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

    if(DEFINED PACKAGE_FIND_FILE)
        include(${PACKAGE_FIND_FILE})
    endif()

    include_directories(${NATIVERENDER_ROOT_PATH})

    add_executable(demo_daemon
        demo_daemon.cpp
    )
    target_link_libraries(demo_daemon PUBLIC
        libhilog_ndk.z.so
    )
    ```

    构建方法请参见[使用NDK和CMake构建](../napi/build-with-ndk-cmake.md)。构建完成后，生成可执行文件demo_daemon。

2. 集成可执行文件到应用工程。

    <!--RP1--><!--RP1End-->

    先创建一个应用工程（或将服务集成到已有应用工程），然后将构建得到的可执行文件拷贝到应用工程模块的`libs/{abi}`目录下，其中`{abi}`为设备CPU架构类型（如arm64-v8a、x86_64）。工程目录结构如下：

    ```text
    ├── entry/
    │   ├── libs/
    │   │   └── arm64-v8a/
    │   │       └── demo_daemon           # 启动服务可执行文件
    │   └── src/main/
    │       ├── ets/
    │       └── module.json5
    ```

    在module.json5中将[extractNativeLibs](../quick-start/module-configuration-file.md#配置文件标签)配置为true，并通过[executableBinaryPaths标签](../quick-start/module-configuration-file.md#executablebinarypaths标签)声明可执行文件路径，使可执行文件随HAP打包：

    ```json5
    {
      "module": {
        // ...
        "extractNativeLibs": true,
        "executableBinaryPaths": [
          {
            "path": "libs/arm64-v8a/demo_daemon"
          }
        ],
        // ...
      }
    }
    ```

    同时，需要在模块的build-profile.json5中将`collectAllLibs`配置为true，确保`libs`目录下的可执行文件被收集打包：

    ```json5
    {
      // ...
      "buildOptionSet": [
        {
          "name": "debug",
          "nativeLib": {
            "collectAllLibs": true,
            // ...
          }
        },
        {
          "name": "release",
          // ...
          "nativeLib": {
            "collectAllLibs": true,
            // ...
          }
        }
      ]
      // ...
    }
    ```

3. 声明权限。

    注册或注销LaunchService的应用需根据应用类型申请对应权限，并在module.json5的`requestPermissions`中声明：

    - 普通应用：需申请[ohos.permission.REGISTER_DAEMON_SERVICE](../security/AccessToken/permissions-for-all.md#ohospermissionregister_daemon_service)权限。
    - MDM（Mobile Device Management，移动设备管理）应用：需申请[ohos.permission.ENTERPRISE_REGISTER_DAEMON_SERVICE](../security/AccessToken/permissions-for-mdm-apps.md#ohospermissionenterprise_register_daemon_service)权限。

    ```json5
    {
      "module": {
        // ...
        "requestPermissions": [
          {
            "name": "ohos.permission.REGISTER_DAEMON_SERVICE"
          }
        ]
      }
    }
    ```

4. 配置launchServices标签。

    在module.json5中通过`launchServices`标签声明启动服务。每个启动服务对应一个可执行程序，必要字段为`name`（服务名称）和`binaryPath`（可执行文件相对路径，基于模块的`libs/{abi}`目录，即可执行文件在应用工程中放置的目录）。完整字段说明请参见[launchServices标签](../quick-start/module-configuration-file.md#launchservices标签)。

    ```json5
    {
      "module": {
        // ...
        "launchServices": [
          {
            "name": "DemoDaemon",
            "binaryPath": "demo_daemon",
            "runAtLoad": true,
            "keepAlive": false,
            "provideIpcService": false,
            "type": "daemon"
          }
        ],
        // ...
      }
    }
    ```

## 注册与启用LaunchService

应用安装后需完成服务注册，并由用户启用后，服务才会被系统拉起。具体步骤如下：

1. 注册服务。

    应用安装后，由应用自身调用[launchServiceManager.register()](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicemanagerregister)完成服务注册。注册时通过[LaunchServiceDescriptor](../reference/apis-ability-kit/js-apis-app-ability-launchServiceDescriptor.md)指定目标服务：

    - `bundleName`：提供LaunchService的应用的包名。
    - `moduleName`：声明LaunchService的模块名。
    - `serviceName`：launchServices标签中声明的服务名称。
    - `userId`：用户ID，多用户场景下指定目标用户；不指定时默认使用当前用户。
    - `appIndex`：应用分身的索引，用于指定目标分身，缺省值为0，表示主应用。

    以下示例注册前文声明的DemoDaemon服务：

    <!-- @[launch_service_register](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceService/entry/src/main/ets/pages/Index.ets) -->

    ``` TypeScript
      private registerDaemon(): void {
        const descriptor: launchServiceManager.LaunchServiceDescriptor = {
          bundleName: 'com.samples.launchserviceservice',
          moduleName: 'entry',
          serviceName: 'DemoDaemon'
        };
        try {
          launchServiceManager.register(descriptor).then(() => {
            hilog.info(0x0000, TAG, 'DemoDaemon register success');
          }).catch((error: BusinessError) => {
            hilog.error(0x0000, TAG, 'DemoDaemon register failed: %{public}s', `${error.code} ${error.message}`);
          });
        } catch (error) {
          const err = error as BusinessError;
          hilog.error(0x0000, TAG, 'DemoDaemon register failed: %{public}s', `${err.code} ${err.message}`);
        }
      }
    ```

    注册过程中常见的失败场景及处理方式如下：

    - 201：未申请注册权限，需在module.json5的`requestPermissions`中声明对应权限。
    - 16000212：服务已注册，无需重复注册，可直接继续后续操作。

2. 启用服务。

    注册完成后，需用户在“设置 > 隐私和安全 > 高级 > 管理员授权运行的扩展程序”中启用该应用，应用下已注册的LaunchService服务才会被系统拉起。启用为应用级操作，一次启用长期有效：启用后，该应用下所有已注册的LaunchService服务均可使用，后续新注册的服务无需再次启用。

## 启动服务

服务的启动方式分为自动启动与手动启动。

### 自动启动

在module.json5中将`runAtLoad`配置为true，服务由系统自动启动，包括以下场景：

- 服务状态（[LaunchServiceState](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicestate)）为ENABLED时，设备启动后服务自动启动。
- 服务状态由非ENABLED切换为ENABLED时自动启动（如用户在“设置”中启用应用后）。

### 手动启动

应用调用[launchServiceManager.start()](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicemanagerstart)启动服务。调用前，必须确保服务已处于ENABLED状态。

手动启动LaunchService的应用需申请[ohos.permission.USE_DAEMON_SERVICE](../security/AccessToken/permissions-for-all.md#ohospermissionuse_daemon_service)权限，且仅允许同开发者的应用拉起：

```json5
{
  "module": {
    // ...
    "requestPermissions": [
      {
        "name": "ohos.permission.USE_DAEMON_SERVICE"
      }
    ]
  }
}
```

以下示例启动前文声明的DemoDaemon服务：

<!-- @[launch_service_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceClient/entry/src/main/ets/pages/Index.ets) -->

``` TypeScript
  private startDaemon(): void {
    const descriptor: launchServiceManager.LaunchServiceDescriptor = {
      bundleName: 'com.samples.launchserviceservice',
      moduleName: 'entry',
      serviceName: 'DemoDaemon'
    };
    try {
      launchServiceManager.start(descriptor).then(() => {
        hilog.info(0x0000, TAG, 'DemoDaemon start success');
      }).catch((error: BusinessError) => {
        hilog.error(0x0000, TAG, 'DemoDaemon start failed: %{public}s', `${error.code} ${error.message}`);
      });
    } catch (error) {
      const err = error as BusinessError;
      hilog.error(0x0000, TAG, 'DemoDaemon start failed: %{public}s', `${err.code} ${err.message}`);
    }
  }
```

启动过程中常见的失败场景及处理方式如下：

- 201：未申请[ohos.permission.USE_DAEMON_SERVICE](../security/AccessToken/permissions-for-all.md#ohospermissionuse_daemon_service)权限，需在module.json5的`requestPermissions`中声明。
- 16000211：目标服务未找到，需检查服务是否已完成注册、客户端应用与LaunchService应用是否属于同一开发者。
- 16000213：服务未启用，需先由用户在“设置”中启用应用。

### 调测验证

启动服务为后台进程，运行效果无法直接观察，可通过hilog验证服务进程是否正常启动：

1. 连接设备后，执行以下命令过滤服务进程日志：

    ```text
    hdc shell hilog -T DemoDaemon
    ```

2. 启动服务（自动启动或手动启动）后，预期输出如下日志：

    ```text
    DemoDaemon started
    ```

## 停止服务

调用[launchServiceManager.stop()](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicemanagerstop)停止LaunchService进程：

<!-- @[launch_service_stop](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceClient/entry/src/main/ets/pages/Index.ets) -->

``` TypeScript
  private stopDaemon(): void {
    const descriptor: launchServiceManager.LaunchServiceDescriptor = {
      bundleName: 'com.samples.launchserviceservice',
      moduleName: 'entry',
      serviceName: 'DemoDaemon'
    };
    try {
      launchServiceManager.stop(descriptor).then(() => {
        hilog.info(0x0000, TAG, 'DemoDaemon stop success');
      }).catch((error: BusinessError) => {
        hilog.error(0x0000, TAG, 'DemoDaemon stop failed: %{public}s', `${error.code} ${error.message}`);
      });
    } catch (error) {
      const err = error as BusinessError;
      hilog.error(0x0000, TAG, 'DemoDaemon stop failed: %{public}s', `${err.code} ${err.message}`);
    }
  }
```

> **说明：**
>
> keepAlive为true的服务停止后，系统仍会自动重新拉起其进程；如需彻底停止，可注销服务。

## 注销服务

不再需要某项服务时，可调用[launchServiceManager.unregister()](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicemanagerunregister)将其注销。若LaunchService进程正在运行，注销时系统将停止该进程。

<!-- @[launch_service_unregister](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceService/entry/src/main/ets/pages/Index.ets) -->

``` TypeScript
  private unregisterDaemon(): void {
    const descriptor: launchServiceManager.LaunchServiceDescriptor = {
      bundleName: 'com.samples.launchserviceservice',
      moduleName: 'entry',
      serviceName: 'DemoDaemon'
    };
    try {
      launchServiceManager.unregister(descriptor).then(() => {
        hilog.info(0x0000, TAG, 'DemoDaemon unregister success');
      }).catch((error: BusinessError) => {
        hilog.error(0x0000, TAG, 'DemoDaemon unregister failed: %{public}s', `${error.code} ${error.message}`);
      });
    } catch (error) {
      const err = error as BusinessError;
      hilog.error(0x0000, TAG, 'DemoDaemon unregister failed: %{public}s', `${err.code} ${err.message}`);
    }
  }
```
