# Ability Management Tool (ohos-aa)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=b09e692fe2a985cba0032fc586c23d65a7bb28bf translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

ohos-aa is a command-line tool that lets agents run system-level commands to manage abilities. It returns results in JSON. Currently, it supports the `start` command, which starts a specified application component.

## Starting an Application (start)

### When to Use

The `start` command starts an ability component. The target can be a [UIAbility](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md) in the [Stage model](../application-models/ability-terminology.md#stage-model). The command supports both [explicit startup](../application-models/explicit-implicit-want-mappings.md#matching-rules-of-explicit-want) and [implicit startup](../application-models/explicit-implicit-want-mappings.md#matching-rules-of-implicit-want).

### Command Syntax

Explicit startup:

```bash
ohos-aa start --bundlename <bundleName> --abilityname <abilityName> [--modulename <moduleName>]
```

Implicit startup:

```bash
ohos-aa start [--action <action>] [--uri <uri>] [--entity <entity>] [--type <type>]
```

The command returns after the target ability starts. The system handles startup, so the application does not need to do anything else.

### Constraints

- **Device and permission requirements**: For details, see [Constraints](cli-for-agent-overview.md#constraints).
- **exported constraint**: In the target component's configuration file, the exported field in [abilities](../quick-start/module-configuration-file.md#abilities) cannot be set to `false`. Otherwise, startup fails.
- **Explicit startup constraint**: For explicit startup, provide both `--bundlename` and `--abilityname`. Providing `--abilityname` without `--bundlename` causes an error.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --bundlename | string | Yes for explicit startup | Bundle name of the target application. Use it with `--abilityname` for explicit startup. |
| --abilityname | string | Yes for explicit startup | Name of the target ability. Use it with `--bundlename` for explicit startup. |
| --modulename | string | No | Name of the module to which the target ability belongs. Use this option to specify a module in a multi-HAP application. |
| --action | string | No | Action for implicit startup. Recommended for implicit startup. |
| --uri | string | No | URI for implicit startup. Only strings are supported. Recommended for implicit startup. |
| --entity | string | No | Entity for implicit startup. |
| --type | string | No | MIME type for implicit startup. |
| --time | flag | No | Waits for the ability to start and measures startup time. |
| --pi | string | No | Integer parameter key-value pairs in JSON, for example, `'{"key1":100,"key2":101}'`. |
| --ps | string | No | String parameter key-value pairs in JSON, for example, `'{"key1":"value1","key2":"value2"}'`. |
| --pb | string | No | Boolean parameter key-value pairs in JSON, for example, `'{"key1":true,"key2":false}'`. |
| --creatorBundle | string | No | Bundle name of the application that created the sandbox clone. |
| --help | flag | No | Displays help for the start subcommand. |


### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_ABILITY_VISIBLE_FALSE_DENY_REQUEST | The target ability failed the visibility check. | Check whether the exported field in the target application's module.json5 file is set to true. |
| ERR_ABILITY_NOT_FOUND | The specified ability does not exist. | Check bundleName and abilityName, and make sure the target application is installed. |
| ERR_ABILITY_SERVICE_NOT_CONNECTED | Failed to connect to the ability service. | Restart the device and run the command again. |
| ERR_GET_ABILITY_SERVICE_FAILED | Failed to obtain ability information. | Check whether the application specified by bundleName is installed. |
| ERR_APP_RESOLVE_APP_ERR | Failed to obtain application information. | Check bundleName and abilityName, and make sure the target application is installed. |
| ERR_ABILITY_NO_FOUND_ABILITY_BY_CALLER | ohos-aa does not support starting a UIExtensionAbility. | Use a different method to start the UIExtensionAbility. |
| ERR_ABILITY_IMPLICIT_START_ABILITY_FAIL | Implicit startup found no matching application. | Make sure the implicit startup parameters are correct and the matching HAP is installed. |
| ERR_APP_CLONE_INDEX_INVALID | The appCloneIndex parameter is invalid. | Check whether sandboxCloneIndex is within the valid range (2000 to 3000). |
| ERR_UNLOCK_SCREEN_FAILED_IN_DEVELOPER_MODE | Failed to unlock the screen in developer mode. | Unlock the screen and try again. |
| ERR_APP_CONTROLLED | The target application is subject to restrictions. | Check whether the application is restricted, for example, because its development certificate expired or because of app store controls. |
| ERR_STATIC_CFG_PERMISSION | The specified process failed the permission check. | Check whether the `ohos.permission.CUSTOM_SANDBOX` permission has been requested. |
| ERR_INNER_ERR_START | Internal error. | Restart the device or try again later. |

### Code Example

- Start an application explicitly:

    ```bash
    ohos-aa start --bundlename com.example.myapplication --abilityname EntryAbility
    ```

- Start an application explicitly with a module name:

    ```bash
    ohos-aa start --bundlename com.example.myapplication --abilityname EntryAbility --modulename entry
    ```

- Start an application implicitly using a URI:

    ```bash
    ohos-aa start --uri myscheme://www.test.com:8080/path
    ```

- Start an application implicitly using an action and a URI:

    ```bash
    ohos-aa start --action ohos.want.action.viewData --uri https://www.example.com
    ```

## Invocation Methods

You can run ohos-aa commands through APIs or from native code within an application. This section uses the `start` command as an example.

### API Invocation

To run an ohos-aa command from an application without writing native code, use the [cliManager](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md) APIs. To call execCmd on a PC, request the `ohos.permission.EXEC_PUBLIC_CLI_TOOL` permission. The typical workflow is as follows:

1. Query the CLI tools available on the current device (optional).

    Call [queryToolSummaries](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md#climanagerquerytoolsummaries) to obtain the name, version, and description of each CLI tool and verify that ohos-aa is preinstalled.

    > **NOTE**
    >
    > To call this API, request the `ohos.permission.QUERY_PUBLIC_CLI_TOOL` permission.

    <!-- @[cli_api_query_tools](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliApiInvocation/entry/src/main/ets/pages/Index.ets) -->
    ```ts
    import { cliManager } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';

    const DOMAIN: number = 0x0000;

    // Query the CLI tools available on the current device and return tool information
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

2. Call [execCmd](../reference/apis-ability-kit/js-apis-app-cli-cliManager.md#climanagerexeccmd) to run the `ohos-aa start` command.

    Set cmd to the complete command string and specify options in the "--key value" format. When you supply a callback, the system automatically subscribes to session events. The onEvent callback delivers live command output and exit events. The following example uses the imports and DOMAIN constant from step 1.

    <!-- @[cli_api_exec_cmd](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliApiInvocation/entry/src/main/ets/pages/Index.ets) -->
    ```ts
    // Call execCmd to run ohos-aa start and return information about the result
    function startAbilityByCli(): Promise<string> {
      let lines: string[] = [];
      let cmd: string = 'ohos-aa start --bundlename com.example.myapplication --abilityname EntryAbility';
      let options: cliManager.ExecCmdOptions = {
        callback: {
          onEvent: (event) => {
            // event.data contains the JSON output from ohos-aa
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

After the command finishes, check the status field of sessionInfo to determine the execution result. Use the result field to obtain details such as the exit code and standard output. For the JSON fields in the ohos-aa output, see [Output Format](cli-command-specification.md#output-format).

### In-App Invocation

The following example shows how to run the `start` command within an application using fork and execvp.

1. Configure the [module.json5 file](../quick-start/module-configuration-file.md#configuration-file-example) to declare the required permissions and device types.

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

2. Run ohos-aa in the native layer using fork and execvp.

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

3. Declare the native API type in the ArkTS layer.

    <!-- @[cli_start_declare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Ability/CliInvocation/entry/src/main/cpp/types/libentry/Index.d.ts) -->
    ```ts
    // Index.d.ts
    export const forkAndExecute: (bundleName: string, abilityName: string) => number;
    ```

4. Call the native API from the ArkTS layer to start the target application.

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

Install and start the sample application, then click "Start target application (ohos-aa)" to launch the target application through ohos-aa. A return value of 0 indicates success. A nonzero value indicates failure.

![ohos-aa-pc-guide](figures/ohos-aa-pc.gif)

<!--no_check-->