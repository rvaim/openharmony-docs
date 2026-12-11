# Requesting CLI Access Permissions

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=b09e692fe2a985cba0032fc586c23d65a7bb28bf translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

The system controls access to CLI commands through permissions. Before using the CLI, identify the required permissions, request them, and configure the application.

## Permissions and Configuration

CLI permissions depend on how you invoke a command and which command you run. Request the permissions for your use case:

| Invocation Scenario | Required Permission | Description |
| -------- | -------- | -------- |
| Executing a command with cliManager | ohos.permission.EXEC_PUBLIC_CLI_TOOL | Starting from API version 26.0.1, third-party apps can request this permission and use the API to run CLI commands. |
| Querying tools with cliManager | ohos.permission.QUERY_PUBLIC_CLI_TOOL | Supported starting from API version 26.1.0. Only public tools can be queried. |
| Calling ohos-aa directly from an app with fork and execvp | ohos.permission.CUSTOM_SANDBOX | A system-granted (`system_grant`) permission of level `system_basic`. Allows an app to customize its sandbox. |
| Running a specific CLI command | Depends on the command. | Some commands require additional permissions. For example, font management requires ohos.permission.UPDATE_FONT, and window management requires ohos.permission.CONTROL_DEVICE. See the documentation for each command. |

The following example shows how to declare permissions for calling ohos-aa from an app with `fork()` and `execvp()`:

1. Declare `ohos.permission.CUSTOM_SANDBOX` in `requestPermissions` in the application's [module.json5 configuration file](../quick-start/module-configuration-file.md#configuration-file-example). For details, see [Workflow for Requesting Permissions](../security/AccessToken/determine-application-mode.md).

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

2. Install the app and run the CLI command. If the result indicates that the permission check failed, verify the declaration.


## Common Configuration Issues

### In-App CLI Calls Fail with a Permission Error

**Possible cause**: A permission required for the invocation method was not requested. For example, a cliManager call requires `ohos.permission.EXEC_PUBLIC_CLI_TOOL`, and a direct in-app call to ohos-aa requires `ohos.permission.CUSTOM_SANDBOX`.

**Solution**: Use the scenarios in "Permissions and Configuration" to identify the required permission. Declare it in `requestPermissions` in module.json5.

### Device Type Mismatch

**Possible cause**: The application's `deviceTypes` does not include `2in1`, so it cannot be installed or run on a PC/2-in-1 device.

**Solution**: Add `2in1` to `deviceTypes` in module.json5.