# 实现CLI调用

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

## 场景介绍

在PC/2in1设备上，Agent应用需要通过Native（C/C++）代码以fork+execvp方式调用CLI，实现对其他应用的启动等操作。应用内调用CLI的整体流程如下图所示：

![cli-invocation-flow](figures/cli-invocation-flow.png)

具体步骤如下：

1. **构造命令参数**：ArkTS层通过Node-API接口调用Native函数，将子命令和参数组织为`char*`数组，数组末尾以`nullptr`结尾。
2. **fork子进程**：Native层调用`fork()`创建子进程。
3. **子进程执行CLI**：在子进程中调用`execvp()`执行CLI可执行程序。
4. **父进程等待**：父进程通过`waitpid()`等待子进程结束并获取退出状态。
5. **返回结果**：根据子进程退出状态（WEXITSTATUS）判断CLI进程是否正常执行完毕，退出码`0`表示进程正常退出。但退出码不反映业务层面的成败（如目标应用不存在、权限不足等业务错误时退出码仍为`0`），业务结果以解析CLI输出的JSON中`status`字段（`"success"`或`"failed"`）为准，详见[CLI命令规范-数据返回规范](cli-command-specification.md#数据返回规范)。

## 环境要求

- **设备与权限要求**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md)。
- **CLI工具**：确保设备已预置CLI工具，预置路径为`/system/bin/cli_tool/executable/`。

## 异常处理

CLI调用过程中可能出现的异常及处理建议：

| 异常场景 | 可能原因 | 处理建议 |
| -------- | -------- | -------- |
| fork失败 | 系统资源不足 | 检查返回的pid值，小于0表示fork失败，可重试。 |
| execvp失败 | CLI路径不存在或无执行权限 | 子进程中execvp失败后会调用`_exit(127)`退出，父进程获取退出码127。确认CLI已安装且路径正确。 |
| 子进程异常退出 | CLI执行过程中崩溃 | 通过WIFEXITED判断子进程是否正常退出，非正常退出时WEXITSTATUS无意义。 |
| 权限不足 | 未申请所需权限 | 检查module.json5中是否声明了`ohos.permission.CUSTOM_SANDBOX`及相关CLI权限。 |
| 目标应用不存在 | bundleName或abilityName错误 | 检查参数值是否正确，确认目标应用已安装。 |

## 调用步骤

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

2. **Native层实现fork+execvp**：通过`fork()`创建子进程，在子进程中使用`execvp()`执行CLI可执行程序，父进程通过`waitpid()`等待并获取退出码。以下示例以ohos-aa的start命令为例。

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

## 调试验证

安装并启动示例工程应用后，点击"启动目标应用 (ohos-aa)"按钮，即可通过ohos-aa拉起目标应用。若返回值为0表示启动成功，非0表示启动失败。

![ohos-aa-pc-guide](figures/ohos-aa-pc.gif)
