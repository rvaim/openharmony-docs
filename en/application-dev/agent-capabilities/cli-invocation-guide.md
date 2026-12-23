# Invoking CLI Commands

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=35cd11e24a4acf67a0f4737251b5354680032f9c translatedAt=2026-12-22T11:40:13.087Z nl=1 -->

## When to Use

On PCs/2-in-1 devices, agent apps use `fork()` and `execvp()` in native C/C++ code to invoke CLI commands, for example, to start another app. The following figure shows the workflow for invoking a CLI command from an app:

![cli-invocation-flow](figures/cli-invocation-flow.png)

The process is as follows:

1. **Build the argument list**: Call a native function from ArkTS through Node-API. Pack the subcommand and options into a `char*` array terminated by `nullptr`.
2. **Create a child process**: Call `fork()` in native code.
3. **Run the CLI in the child process**: Call `execvp()` in the child process to run the CLI executable.
4. **Wait in the parent process**: Call `waitpid()` to wait for the child to finish and obtain its exit status.
5. **Read the result**: Use the child exit status (`WEXITSTATUS`) to check whether the CLI process exited normally. An exit code of `0` indicates a normal exit, not necessarily command success. For example, a missing target app or insufficient permissions can still yield exit code `0`. Parse the CLI JSON and check `status` (`"success"` or `"failed"`). See [Output Format](cli-command-specification.md#output-format).

## Environment Requirements

- **Device and permission requirements**: See [Overview of CLI Commands for Agents](cli-for-agent-overview.md).
- **CLI tools**: Make sure the device has the preset CLI tools in `/system/bin/cli_tool/executable/`.

## Handling Errors

The following issues can occur when calling CLI commands:

| Issue | Possible Cause | Suggested Action |
| -------- | -------- | -------- |
| fork fails | Insufficient system resources | A negative PID returned by fork indicates failure. Try again. |
| execvp fails | The CLI path does not exist or the executable cannot be run. | The child calls `_exit(127)` on failure. The parent receives exit code 127. Check that the CLI is installed and the path is correct. |
| The child terminates abnormally | The CLI crashes. | Use WIFEXITED to check whether the child exited normally. WEXITSTATUS is not meaningful otherwise. |
| Insufficient permissions | Required permissions were not requested. | Check that `ohos.permission.CUSTOM_SANDBOX` and any relevant CLI permissions are declared in module.json5. |
| The target app does not exist | bundleName or abilityName is incorrect. | Check the arguments and make sure the target app is installed. |

## How to Invoke a CLI Command

The complete workflow consists of the following steps:

1. **Configure module.json5**: Declare `ohos.permission.CUSTOM_SANDBOX` and the PC/2-in-1 device type in the [module.json5 configuration file](../quick-start/module-configuration-file.md#configuration-file-example). See [Requesting CLI Access Permissions](cli-permission-guide.md).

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

2. **Implement fork and execvp in native code**: Use `fork()` to create a child process and `execvp()` to run the CLI executable in the child. Use `waitpid()` in the parent to wait for the child and obtain its exit code. This example uses the `start` command of ohos-aa.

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

        // Read the bundleName and abilityName parameters
        const size_t bufSize = 1024;
        char buf[bufSize];
        size_t len = 0;
        napi_get_value_string_utf8(env, args[0], buf, bufSize, &len);
        std::string bundleName = std::string(buf);

        char buf2[bufSize];
        napi_get_value_string_utf8(env, args[1], buf2, bufSize, &len);
        std::string abilityName = std::string(buf2);

        // Build the arguments for ohos-aa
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

        // Fork a child process to run ohos-aa
        pid_t pid = fork();
        if (pid < 0) {
            napi_value result;
            napi_create_int32(env, -1, &result);
            return result;
        }
        if (pid == 0) {
            // Child process: run the ohos-aa command
            execvp(aaCmd.c_str(), execArgs.data());
            const int exitExecFailed = 127;
            _exit(exitExecFailed); // Exit if execvp fails
        }
        // Parent process: wait for the child process to exit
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

3. **Declare the native interface in ArkTS**: Declare the corresponding interface in Index.d.ts.

    <!-- @[cli_start_declare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliInvocation/entry/src/main/cpp/types/libentry/Index.d.ts) -->
    ```ts
    // Index.d.ts
    export const forkAndExecute: (bundleName: string, abilityName: string) => number;
    ```

4. **Call the native interface from ArkTS**: Use an event such as a button click to invoke the native interface and run the CLI command to start the target app.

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

## Debugging and Verification

Install and launch the sample app, then click **Start target application (ohos-aa)**. The sample reports success for a return value of 0 and failure for a nonzero value.

![ohos-aa-pc-guide](figures/ohos-aa-pc.gif)
