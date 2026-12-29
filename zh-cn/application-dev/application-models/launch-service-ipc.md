---
kits: ["Ability Kit / 程序框架服务"]
description: "介绍应用与LaunchService（启动服务）进程建立IPC连接的开发方法：服务端通过NDK发布IPC服务，客户端建立连接并通信。"
keywords: [LaunchService, 启动服务, IPC, connectService, disconnectService, OHIPCRemoteStub, rpc, IPCKit, NDK]
doctype: guide
status: active
---

# 实现应用与LaunchService的IPC通信

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @jsjzju-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

本文介绍应用与LaunchService进程建立IPC连接并通信的开发方法（LaunchService从API版本26.1.0开始支持）。启动服务的概念、类型与运行机制，请参见[基于LaunchService的启动服务概述](launch-service-overview.md)。

本文中，提供LaunchService的应用称为服务端，连接该服务的应用称为客户端。服务进程承载无界面的后台业务逻辑，客户端下发控制指令并获取运行结果，适用于多种业务场景，例如：

- 安全防护类应用：服务进程持续执行病毒查杀等后台逻辑，客户端下发“开始扫描”、“停止扫描”等控制指令，并获取扫描进度与结果。
- 文件同步类应用：服务进程持续执行文件同步，客户端查询同步状态并下发同步配置。

## 运行机制

从客户端发起连接到断开连接的完整流程如下：

1. 客户端调用connectService发起连接。
2. 若目标LaunchService进程尚未运行，系统会在建立连接前自动将其启动。
3. 服务进程在初始化阶段发布IPC服务：创建LaunchService实例、注册连接与断开回调，并将其发布至系统。
4. 首个客户端连接触发服务侧的OnConnect回调，回调返回服务侧的OHIPCRemoteStub；系统将其转换为rpc.IRemoteObject，通过客户端onConnect回调下发给客户端。
5. 客户端通过rpc.IRemoteObject与服务进程通信。
6. 客户端调用disconnectService断开连接；当该服务上的所有连接都断开后，触发服务侧的OnDisconnect回调。

![launch_service_ipc](figures/launch_service_ipc.png)

## 实现LaunchService服务端

本节在[使用LaunchService实现开机自启动服务](launch-service-development.md)中已完成服务进程开发与集成的基础上，介绍服务进程发布IPC服务、处理连接回调并实现业务IPC Stub的方法。具体步骤如下：

1. 声明IPC服务。

    提供IPC服务的可执行文件（如demo_daemon_ipc）的构建与集成方式，与[使用LaunchService实现开机自启动服务](launch-service-development.md)中的步骤相同。集成后，在module.json5的launchServices标签中声明该服务，并将`provideIpcService`配置为true，表示该服务支持IPC通信：

    ```json5
    {
      "module": {
        // ...
        "launchServices": [
          {
            "name": "DemoDaemonIpc",
            "binaryPath": "demo_daemon_ipc",
            "runAtLoad": true,
            "keepAlive": false,
            "provideIpcService": true,
            "type": "daemon"
          }
        ],
        // ...
      }
    }
    ```

2. 实现业务IPC Stub。

    服务端使用[OH_IPCRemoteStub_Create](../reference/apis-ipc-kit/capi-ipc-cremote-object-h.md#oh_ipcremotestub_create)创建[OHIPCRemoteStub](../reference/apis-ipc-kit/capi-ohipcparcel-ohipcremotestub.md)并处理客户端请求。以下示例实现一个add运算：在请求处理函数中校验接口令牌与命令码，读取两个整数并计算求和，将结果写入回复：

    <!-- @[launch_service_ipc_stub](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceBinary/entry/src/main/cpp/demo_daemon_ipc.cpp) -->

    ``` C++
    int OnRemoteRequest(uint32_t code, const OHIPCParcel *data, OHIPCParcel *reply, void *userData)
    {
        if (data == nullptr || reply == nullptr) {
            return OH_IPC_CHECK_PARAM_ERROR;
        }
        if (!CheckInterfaceToken(data)) {
            return OH_IPC_CHECK_PARAM_ERROR;
        }
        if (code != COMMAND_ADD) {
            return OH_IPC_CHECK_PARAM_ERROR;
        }
        int32_t a = 0;
        int32_t b = 0;
        if (OH_IPCParcel_ReadInt32(data, &a) != OH_IPC_SUCCESS || OH_IPCParcel_ReadInt32(data, &b) != OH_IPC_SUCCESS) {
            return OH_IPC_PARCEL_READ_ERROR;
        }
        int32_t result = a + b;
        if (OH_IPCParcel_WriteInt32(reply, result) != OH_IPC_SUCCESS) {
            return OH_IPC_PARCEL_WRITE_ERROR;
        }
        return OH_IPC_SUCCESS;
    }
    ```

3. 实现OnConnect与OnDisconnect回调。

    服务侧通过两个回调感知客户端的连接与断开：

    <!-- @[launch_service_ipc_on_connect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceBinary/entry/src/main/cpp/demo_daemon_ipc.cpp) -->

    ``` C++
    OHIPCRemoteStub *OnConnect(OH_AbilityRuntime_LaunchServiceHandle service)
    {
        OH_LOG_INFO(LOG_APP, "DemoDaemonIpc OnConnect");
        return g_stub;
    }

    void OnDisconnect(OH_AbilityRuntime_LaunchServiceHandle service)
    {
        OH_LOG_INFO(LOG_APP, "DemoDaemonIpc OnDisconnect");
    }
    ```

    - OnConnect在该轮首个客户端连接时被触发，需返回服务端的OHIPCRemoteStub（示例中的g_stub，需在服务发布前完成初始化，并保持有效），供客户端通信使用。
    - OnDisconnect在该轮所有客户端连接断开时被触发，可在其中执行资源清理等操作，例如清理在OnConnect时为该轮连接创建的临时资源。

4. 创建并发布IPC服务。

    在服务进程的main函数中，先创建业务Stub，再依次创建LaunchService实例、注册回调并发布。IPC服务通常仅在进程初始化阶段发布一次：

    <!-- @[launch_service_ipc_publish](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceBinary/entry/src/main/cpp/demo_daemon_ipc.cpp) -->

    ``` C++
    int main()
    {
        OH_LOG_INFO(LOG_APP, "DemoDaemonIpc started");
        g_stub = OH_IPCRemoteStub_Create(DESCRIPTOR, OnRemoteRequest, nullptr, nullptr);
        if (g_stub == nullptr) {
            OH_LOG_ERROR(LOG_APP, "DemoDaemonIpc create stub failed");
            return 1;
        }
        OH_AbilityRuntime_LaunchServiceHandle service = OH_AbilityRuntime_LaunchService_Create();
        if (service == nullptr) {
            OH_LOG_ERROR(LOG_APP, "DemoDaemonIpc create launch service failed");
            return 1;
        }
        AbilityRuntime_ErrorCode err = OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc(service, OnConnect);
        if (err != ABILITY_RUNTIME_ERROR_CODE_NO_ERROR) {
            OH_LOG_ERROR(LOG_APP, "DemoDaemonIpc register onConnect func failed: %{public}d", err);
            return 1;
        }
        err = OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc(service, OnDisconnect);
        if (err != ABILITY_RUNTIME_ERROR_CODE_NO_ERROR) {
            OH_LOG_ERROR(LOG_APP, "DemoDaemonIpc register onDisconnect func failed: %{public}d", err);
            return 1;
        }
        err = OH_AbilityRuntime_LaunchService_Publish(service);
        if (err != ABILITY_RUNTIME_ERROR_CODE_NO_ERROR) {
            OH_LOG_ERROR(LOG_APP, "DemoDaemonIpc publish failed: %{public}d", err);
            return 1;
        }
        // ...
        return 0;
    }
    ```

    发布流程涉及[OH_AbilityRuntime_LaunchService_Create](../reference/apis-ability-kit/capi-launch-service-h.md#oh_abilityruntime_launchservice_create)、[OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc](../reference/apis-ability-kit/capi-launch-service-h.md#oh_abilityruntime_launchservice_registeronconnectfunc)、[OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc](../reference/apis-ability-kit/capi-launch-service-h.md#oh_abilityruntime_launchservice_registerondisconnectfunc)与[OH_AbilityRuntime_LaunchService_Publish](../reference/apis-ability-kit/capi-launch-service-h.md#oh_abilityruntime_launchservice_publish)四个接口，各接口的详细说明请参见[launch_service.h](../reference/apis-ability-kit/capi-launch-service-h.md)。其中，Publish要求调用进程为LaunchService进程，且module.json5中已将该服务的provideIpcService声明为true。

    此外，实现服务端还需要注意：

    - OnConnect回调为必选：未注册OnConnect回调即发布服务时，发布将返回错误，客户端无法建立连接。
    - OnConnect回调返回的OHIPCRemoteStub在客户端连接期间保持有效即可；如需主动释放，可调用[OH_IPCRemoteStub_Destroy](../reference/apis-ipc-kit/capi-ipc-cremote-object-h.md#oh_ipcremotestub_destroy)。
    - IPC服务仅在进程初始化阶段发布一次即可，重复发布会返回错误。
    - 通过OH_AbilityRuntime_LaunchService_Create接口创建的实例需要在进程整个生命周期内保持有效，不可显式释放。

5. 配置CMakeLists。

    在CMakeLists.txt中将服务进程源文件编译为可执行程序，并链接IPCKit与Ability Kit的Native库：

    ``` cmake
    add_executable(demo_daemon_ipc
        demo_daemon_ipc.cpp
    )
    target_link_libraries(demo_daemon_ipc PUBLIC
        libhilog_ndk.z.so
        libipc_capi.so
        libability_runtime.so
    )
    ```

## 实现应用（客户端）与LaunchService通信

本节介绍客户端应用与LaunchService进程建立连接、通信及断开连接的方法。具体步骤如下：

1. 申请权限。

    客户端应用需申请[ohos.permission.USE_DAEMON_SERVICE](../security/AccessToken/permissions-for-all.md#ohospermissionuse_daemon_service)权限，并在module.json5的`requestPermissions`中声明：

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

2. 发起连接。

    客户端调用[launchServiceManager.connectService()](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicemanagerconnectservice)发起连接。调用前需注意：

    - 通过LaunchServiceDescriptor指定目标服务，`bundleName`、`moduleName`、`serviceName`与目标服务声明保持一致。
    - 目标服务必须已声明IPC服务（provideIpcService为true），且已完成注册并启用。
    - 目标服务所属应用与调用者必须属于同一个开发者，否则连接失败。
    - 若目标服务进程尚未运行，系统会在建立连接前自动将其启动。

    connectService同步返回连接ID（connectionId）：大于0的值表示连接请求被受理，连接结果通过回调异步下发。

    <!-- @[launch_service_connect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceClient/entry/src/main/ets/pages/Index.ets) -->

    ``` TypeScript
      private connectDaemon(): void {
        const callback: launchServiceManager.LaunchServiceConnectCallback = {
          onConnect: (descriptor: launchServiceManager.LaunchServiceDescriptor, remote: rpc.IRemoteObject): void => {
            this.remote = remote;
            hilog.info(0x0000, TAG, 'DemoDaemonIpc connect success');
          },
          onDisconnect: (descriptor: launchServiceManager.LaunchServiceDescriptor): void => {
            this.remote = null;
            this.connectionId = -1;
            hilog.info(0x0000, TAG, 'DemoDaemonIpc disconnected');
          },
          onFailed: (code: number): void => {
            hilog.error(0x0000, TAG, 'DemoDaemonIpc connect failed: %{public}d', code);
          }
        };
        try {
          const descriptor: launchServiceManager.LaunchServiceDescriptor = {
            bundleName: 'com.samples.launchserviceservice',
            moduleName: 'entry',
            serviceName: 'DemoDaemonIpc'
          };
          this.connectionId = launchServiceManager.connectService(descriptor, callback);
        } catch (error) {
          const err = error as BusinessError;
          hilog.error(0x0000, TAG, 'DemoDaemonIpc connect failed: %{public}s', `${err.code} ${err.message}`);
        }
      }
    ```

    回调的含义如下：

    | 回调 | 触发时机 | 说明 |
    | --- | --- | --- |
    | onConnect | 连接建立时 | 参数remote为rpc.IRemoteObject实例，用于与LaunchService通信，建议保存以便后续使用。 |
    | onDisconnect | 连接中断时 | 可在其中清理已保存的通信对象与连接状态。 |
    | onFailed | 连接失败时 | 参数code为错误码，如服务未找到、服务被禁用、连接超时等，具体请参见[LaunchServiceConnectCallback](../reference/apis-ability-kit/js-apis-app-ability-launchServiceConnectCallback.md)。 |

    若连接失败，onFailed回调会下发对应错误码，常见的失败场景及处理方式如下：

    - 16000211：目标服务未找到，需检查服务是否已声明IPC服务（provideIpcService为true）、是否已完成注册、客户端应用与LaunchService应用是否属于同一开发者。
    - 16000213：目标服务未启用，需先由用户在“设置”中启用提供服务的应用。
    - 16000219：连接超时，需检查服务进程是否已正确发布IPC服务（OnConnect回调是否返回有效的OHIPCRemoteStub）。

3. 与服务端通信。

    连接建立后，在onConnect回调中保存rpc.IRemoteObject，即可通过[MessageSequence](../reference/apis-ipc-kit/js-apis-rpc.md#messagesequence9)与[sendMessageRequest](../reference/apis-ipc-kit/js-apis-rpc.md#sendmessagerequest9)向服务端发送请求；请求中携带的接口令牌、命令码及数据格式需与服务端约定一致。MessageSequence的序列化方法、同步与异步请求等RPC通信机制的详细说明，请参见[@ohos.rpc (RPC通信)](../reference/apis-ipc-kit/js-apis-rpc.md)。以下示例调用服务端的add运算：

    <!-- @[launch_service_call_add](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceClient/entry/src/main/ets/pages/Index.ets) -->

    ``` TypeScript
      private async callAdd(): Promise<void> {
        if (this.remote === null) {
          hilog.warn(0x0000, TAG, 'DemoDaemonIpc not connected, connect first');
          return;
        }
        const data = rpc.MessageSequence.create();
        const reply = rpc.MessageSequence.create();
        const option = new rpc.MessageOption();
        try {
          data.writeInterfaceToken(INTERFACE_TOKEN);
          data.writeInt(10);
          data.writeInt(20);
          const result: rpc.RequestResult = await this.remote.sendMessageRequest(COMMAND_ADD, data, reply, option);
          if (result.errCode !== 0) {
            hilog.error(0x0000, TAG, 'call add failed: %{public}d', result.errCode);
            return;
          }
          const sum: number = reply.readInt();
          hilog.info(0x0000, TAG, 'add(10, 20) = %{public}d', sum);
        } catch (error) {
          const err = error as BusinessError;
          hilog.error(0x0000, TAG, 'call add failed: %{public}s', `${err.code} ${err.message}`);
        } finally {
          data.reclaim();
          reply.reclaim();
        }
      }
    ```

4. 断开连接。

    不再需要通信时，调用[launchServiceManager.disconnectService()](../reference/apis-ability-kit/js-apis-app-ability-launchServiceManager.md#launchservicemanagerdisconnectservice)断开连接，需传入connectService返回的连接ID：

    <!-- @[launch_service_disconnect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/LaunchServiceClient/entry/src/main/ets/pages/Index.ets) -->

    ``` TypeScript
      private disconnectDaemon(): void {
        if (this.connectionId <= 0) {
          hilog.warn(0x0000, TAG, 'DemoDaemonIpc not connected');
          return;
        }
        try {
          launchServiceManager.disconnectService(this.connectionId).then(() => {
            hilog.info(0x0000, TAG, 'DemoDaemonIpc disconnect success');
            this.remote = null;
            this.connectionId = -1;
          }).catch((error: BusinessError) => {
            hilog.error(0x0000, TAG, 'DemoDaemonIpc disconnect failed: %{public}s', `${error.code} ${error.message}`);
          });
        } catch (error) {
          const err = error as BusinessError;
          hilog.error(0x0000, TAG, 'DemoDaemonIpc disconnect failed: %{public}s', `${err.code} ${err.message}`);
        }
      }
    ```

### 调测验证

IPC通信结果无法直接观察，可通过hilog验证通信是否正常：

1. 连接设备后，执行以下命令过滤客户端日志：

    ```text
    hdc shell hilog -T LaunchServiceClient
    ```

2. 连接DemoDaemonIpc并调用add运算后，预期输出如下日志：

    ```text
    DemoDaemonIpc connect success
    add(10, 20) = 30
    ```
