# 实现CLI调用

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

在PC/2in1设备上，Agent应用可以通过调用系统预置的CLI工具，实现对其他应用的启动等操作。本文介绍两种实现方式：通过Native（C/C++）层以POSIX子进程执行方式调用CLI，以及在ArkTS层直接调用cliManager接口执行命令。

## 以POSIX子进程执行方式调用CLI

### 场景介绍

以POSIX子进程执行方式调用CLI的整体流程如下图所示：

![cli-invocation-flow](figures/cli-invocation-flow.png)

具体步骤如下：

1. **构造命令参数**：ArkTS层通过Node-API接口调用Native函数，将子命令和参数组织为`char*`数组，数组末尾以`nullptr`结尾。
2. **fork子进程**：Native层调用`fork()`创建子进程。
3. **子进程执行CLI**：在子进程中调用`execvp()`执行CLI可执行程序。
4. **父进程等待**：父进程通过`waitpid()`等待子进程结束并获取退出状态。
5. **返回结果**：根据子进程退出状态（WEXITSTATUS）判断CLI进程是否正常执行完毕，退出码`0`表示进程正常退出。但退出码不反映业务层面的成败（如目标应用不存在、权限不足等业务错误时退出码仍为`0`），业务结果以解析CLI输出的JSON中`status`字段（`"success"`或`"failed"`）为准，详见[CLI命令规范-数据返回规范](cli-command-specification.md#数据返回规范)。

### 环境要求

- **设备与权限要求**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md)。
- **CLI工具**：确保设备已预置CLI工具，预置路径为`/system/bin/cli_tool/executable/`。

### 异常处理

CLI调用过程中可能出现的异常及处理建议：

| 异常场景 | 可能原因 | 处理建议 |
| -------- | -------- | -------- |
| fork失败 | 系统资源不足 | 检查返回的pid值，小于0表示fork失败，可重试。 |
| execvp失败 | CLI路径不存在或无执行权限 | 子进程中execvp失败后会调用`_exit(127)`退出，父进程获取退出码127。确认CLI已安装且路径正确。 |
| 子进程异常退出 | CLI执行过程中崩溃 | 通过WIFEXITED判断子进程是否正常退出，非正常退出时WEXITSTATUS无意义。 |
| 权限不足 | 未申请所需权限 | 检查module.json5中是否声明了`ohos.permission.CUSTOM_SANDBOX`及相关CLI权限。 |
| 目标应用不存在 | bundleName或abilityName错误 | 检查参数值是否正确，确认目标应用已安装。 |

### 调用步骤

应用内调用CLI的完整流程包括以下步骤：

1. **配置module.json5**：在[module.json5配置文件](../quick-start/module-configuration-file.md#配置文件示例)中声明`ohos.permission.CUSTOM_SANDBOX`权限和`PC/2in1`设备类型，详见[申请CLI访问权限](cli-permission-guide.md)。

    <!-- @[cli_start_module](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliInvocation/entry/src/main/module.json5) -->
    ```json5
    {
      "module": {
        "name": "entry",
        "type": "entry",
        "deviceTypes": [
          "2in1"
        ],
        "abilities": [
          {
            "name": "EntryAbility",
            "srcEntry": "./ets/entryability/EntryAbility.ets",
            "exported": true
          }
        ],
        "requestPermissions": [
          {
            "name": "ohos.permission.CUSTOM_SANDBOX"
          }
        ]
      }
    }
    ```

2. **Native层实现POSIX子进程执行方式**：通过`fork()`创建子进程，在子进程中使用`execvp()`执行CLI可执行程序，父进程通过`waitpid()`等待并获取退出码。以下示例以ohos-aa的start命令为例。

    <!-- @[cli_start_native](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliInvocation/entry/src/main/cpp/napi_init.cpp) -->
    ```cpp
    #include "napi/native_api.h"
    #include <unistd.h>
    #include <sys/wait.h>
    #include <string>
    #include <vector>

    static napi_value ForkAndExecute(napi_env env, napi_callback_info info)
    {
        size_t argc = 2;
        napi_value args[2] = {nullptr};
        napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);

        // 获取bundleName和abilityName参数
        const size_t bufSize = 1024;
        char buf[bufSize];
        size_t len = 0;
        napi_get_value_string_utf8(env, args[0], buf, bufSize, &len);
        std::string bundleName = std::string(buf);

        char buf2[bufSize];
        napi_get_value_string_utf8(env, args[1], buf2, bufSize, &len);
        std::string abilityName = std::string(buf2);

        // 构造ohos-aa命令参数
        std::string aaCmd = "/system/bin/cli_tool/executable/ohos-aa";
        std::string subCmd = "start";
        std::string optBundleName = "--bundlename";
        std::string optAbilityName = "--abilityname";
        std::vector<char*> execArgs;
        execArgs.push_back(const_cast<char *>(aaCmd.c_str()));
        execArgs.push_back(const_cast<char *>(subCmd.c_str()));
        execArgs.push_back(const_cast<char *>(optBundleName.c_str()));
        execArgs.push_back(const_cast<char *>(bundleName.c_str()));
        execArgs.push_back(const_cast<char *>(optAbilityName.c_str()));
        execArgs.push_back(const_cast<char *>(abilityName.c_str()));
        execArgs.push_back(nullptr);

        // fork子进程执行ohos-aa
        pid_t pid = fork();
        if (pid < 0) {
            napi_value result;
            napi_create_int32(env, -1, &result);
            return result;
        }
        if (pid == 0) {
            // 子进程：执行ohos-aa命令
            execvp(aaCmd.c_str(), execArgs.data());
            const int exitExecFailed = 127;
            _exit(exitExecFailed); // execvp失败时退出
        }
        // 父进程：等待子进程结束
        int status = 0;
        waitpid(pid, &status, 0);
        napi_value result;
        napi_create_int32(env, WIFEXITED(status) ? WEXITSTATUS(status) : -1, &result);
        return result;
    }

    EXTERN_C_START
    static napi_value Init(napi_env env, napi_value exports)
    {
        napi_property_descriptor desc[] = {
            { "forkAndExecute", nullptr, ForkAndExecute, nullptr, nullptr, nullptr, napi_default, nullptr },
        };
        napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
        return exports;
    }
    EXTERN_C_END
    ```

3. **ArkTS层声明Native接口**：在Index.d.ts中声明对应的接口类型。

    <!-- @[cli_start_declare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliInvocation/entry/src/main/cpp/types/libentry/Index.d.ts) -->
    ```ts
    // Index.d.ts
    export const forkAndExecute: (bundleName: string, abilityName: string) => number;
    ```

4. **ArkTS层调用Native接口**：通过按钮点击等事件触发Native接口调用CLI命令，拉起目标应用。

    <!-- @[cli_start_index](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliInvocation/entry/src/main/ets/pages/Index.ets) -->
    ``` TypeScript
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import testNapi from 'libentry.so';

    const DOMAIN = 0x0000;

    @Entry
    @Component
    struct Index {
      @State message: string | Resource = 'Hello World';

      build() {
        Row() {
          Column() {
            Text(this.message)
              .id('text_message')
              .fontSize($r('app.float.page_text_font_size'))
              .fontWeight(FontWeight.Bold)

            Button($r('app.string.button_start_target_app'))
              .id('button_start_target_app')
              .margin({ top: 20 })
              .onClick(() => {
                const ret = testNapi.forkAndExecute('com.example.agentExtension', 'EntryAbility');
                hilog.info(DOMAIN, 'testTag', 'forkAndExecute ret = %{public}d', ret);
                this.message = ret === 0 ? $r('app.string.message_start_success') : $r('app.string.message_start_failed', ret);
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    ```

### 调试验证

安装并启动示例工程应用后，点击"启动目标应用 (ohos-aa)"按钮，即可通过ohos-aa拉起目标应用。若返回值为0表示启动成功，非0表示启动失败。

![ohos-aa-pc-guide](figures/ohos-aa-pc.gif)

## 通过cliManager接口调用CLI

### 场景介绍

在PC/2in1设备上，Agent应用也可以通过[cliManager](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md)接口在ArkTS层直接调用CLI命令，无需编写Native（C/C++）代码。调用[execCmd()](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md#climanagerexeccmd)接口执行完整的命令字符串，命令的实时输出与退出事件通过回调返回，适合希望在ArkTS层直接集成CLI调用、避免Native开发成本的场景。

### 环境要求

- **设备与权限要求**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md)。
- **权限**：PC/2in1上调用[execCmd()](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md#climanagerexeccmd)需申请[ohos.permission.EXEC_PUBLIC_CLI_TOOL](../security/AccessToken/permissions-for-all.md#ohospermissionexec_public_cli_tool)权限，查询工具需申请[ohos.permission.QUERY_PUBLIC_CLI_TOOL](../security/AccessToken/permissions-for-all.md#ohospermissionquery_public_cli_tool)权限，详见[申请CLI访问权限](cli-permission-guide.md)。
- **CLI工具**：确保设备已预置CLI工具，预置路径为`/system/bin/cli_tool/executable/`。

### 异常处理

接口调用过程中可能出现的异常及处理建议：

| 异常场景 | 可能原因 | 处理建议 |
| -------- | -------- | -------- |
| 权限校验失败 | 未申请或未正确声明所需权限 | 检查module.json5中的权限声明，详见[申请CLI访问权限](cli-permission-guide.md)。 |
| 设备能力不支持 | 当前设备不支持CLI调用能力 | 确认设备支持情况后再调用。 |
| 并发工具进程数达上限 | 已达到最大并发工具进程数 | 等待已有会话结束后重试。 |
| 系统服务连接或通信失败 | 系统内部错误 | 可稍后重试，若持续失败可重启设备。 |

### 调用步骤

接口调用的完整流程包括以下步骤（下文以ohos-aa为例进行说明）：

1. 查询当前设备可用的CLI工具（可选）。

    调用[queryToolSummaries](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md#climanagerquerytoolsummaries)接口获取CLI工具的摘要信息（名称、版本、描述），确认设备上已预置ohos-aa工具。

    <!-- @[cli_api_query_tools](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliApiInvocation/entry/src/main/ets/pages/Index.ets) -->
    ```ts
    import { cliManager } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';

    const DOMAIN: number = 0x0000;

    // 查询当前设备可用的CLI工具，返回工具列表信息
    function queryTools(): Promise<string> {
      return cliManager.queryToolSummaries().then((toolSummaries) => {
        let lines: string[] = [`tool count: ${toolSummaries.length}`];
        for (const summary of toolSummaries) {
          lines.push(`tool: ${summary.name}, version: ${summary.version}`);
          hilog.info(DOMAIN, 'CliManager', 'tool: %{public}s, version: %{public}s', summary.name, summary.version);
        }
        return lines.join('\n');
      }).catch((error: BusinessError) => {
        hilog.error(DOMAIN, 'CliManager', 'queryToolSummaries failed, code: %{public}d, message: %{public}s',
          error.code, error.message);
        return `queryToolSummaries failed, code: ${error.code}, message: ${error.message}`;
      });
    }
    ```

2. 调用[execCmd](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md#climanagerexeccmd)执行ohos-aa start命令。

    cmd为完整的命令字符串，选项需采用"--key value"格式；提供callback后系统自动订阅会话事件，命令的实时输出与退出事件通过onEvent回调返回。以下示例沿用步骤1中导入的模块及定义的DOMAIN常量。

    <!-- @[cli_api_exec_cmd](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliApiInvocation/entry/src/main/ets/pages/Index.ets) -->
    ```ts
    // 调用execCmd执行ohos-aa start命令，返回执行结果信息
    function startAbilityByCli(): Promise<string> {
      let lines: string[] = [];
      let cmd: string = 'ohos-aa start --bundlename com.example.myapplication --abilityname EntryAbility';
      let options: cliManager.ExecCmdOptions = {
        callback: {
          onEvent: (event) => {
            // event.data为ohos-aa输出的JSON结果
            hilog.info(DOMAIN, 'CliManager', 'event type: %{public}s, data: %{public}s', event.toolEventType, event.data);
            lines.push(`[event] type: ${event.toolEventType}, data: ${event.data}`);
          }
        }
      };
      return cliManager.execCmd(cmd, options).then((sessionInfo) => {
        hilog.info(DOMAIN, 'CliManager', 'execCmd done, sessionId: %{public}s, status: %{public}s',
          sessionInfo.sessionId, sessionInfo.status);
        lines.push(`[session] sessionId: ${sessionInfo.sessionId}, status: ${sessionInfo.status}`);
        if (sessionInfo.result) {
          lines.push(`[result] exitCode: ${sessionInfo.result.exitCode}, outputText: ${sessionInfo.result.outputText}` +
            `, errorText: ${sessionInfo.result.errorText}, timeOut: ${sessionInfo.result.timeOut}`);
        }
        return lines.join('\n');
      }).catch((error: BusinessError) => {
        hilog.error(DOMAIN, 'CliManager', 'execCmd failed, code: %{public}d, message: %{public}s', error.code, error.message);
        return `execCmd failed, code: ${error.code}, message: ${error.message}`;
      });
    }
    ```

命令执行完成后，通过sessionInfo的status字段判断执行结果，result字段获取退出码、标准输出等详细信息；ohos-aa输出的JSON结果字段说明详见[CLI命令规范-数据返回规范](cli-command-specification.md#数据返回规范)。
