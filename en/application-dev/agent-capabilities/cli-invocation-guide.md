# Invoking CLI Commands

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=b09e692fe2a985cba0032fc586c23d65a7bb28bf translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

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

> **NOTE**
>
> This section shows key code snippets. For the complete example, see [In-App Invocation](cli-command-aa.md#in-app-invocation) in the ohos-aa guide.

1. **Configure module.json5**: Declare `ohos.permission.CUSTOM_SANDBOX` and the PC/2-in-1 device type in the [module.json5 configuration file](../quick-start/module-configuration-file.md#configuration-file-example). See [Requesting CLI Access Permissions](cli-permission-guide.md).

    ```json5
    {
      "module": {
        "deviceTypes": ["2in1"],
        "requestPermissions": [
          { "name": "ohos.permission.CUSTOM_SANDBOX" }
        ]
      }
    }
    ```

2. **Implement fork and execvp in native code**: Use `fork()` to create a child process and `execvp()` to run the CLI executable in the child. Use `waitpid()` in the parent to wait for the child and obtain its exit code.

    ```cpp
    std::string aaCmd = "/system/bin/cli_tool/executable/ohos-aa";
    std::vector<char*> execArgs;
    // Build the command arguments...
    execArgs.push_back(nullptr);

    pid_t pid = fork();
    if (pid == 0) {
        execvp(aaCmd.c_str(), execArgs.data());
        _exit(127);
    }
    int status = 0;
    waitpid(pid, &status, 0);
    // Use WEXITSTATUS(status) to get the exit code
    ```

3. **Declare the native interface in ArkTS**: Declare the corresponding interface in Index.d.ts.

    ```ts
    // Index.d.ts
    export const forkAndExecute: (bundleName: string, abilityName: string) => number;
    ```

4. **Call the native interface from ArkTS**: Use an event such as a button click to invoke the native interface, which runs the CLI command.

    ```typescript
    import testNapi from 'libentry.so';

    Button($r('app.string.button_start_target_app'))
      .onClick(() => {
        const ret = testNapi.forkAndExecute('com.example.myapp', 'EntryAbility');
      })
    ```
