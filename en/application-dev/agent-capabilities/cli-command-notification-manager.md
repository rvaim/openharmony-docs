# Notification Management Commands (ohos-notificationManager)

<!--Kit: Notification Kit-->
<!--Subsystem: Notification-->
<!--Owner: @HuYueRong-->
<!--Designer: @wangsen1994-->
<!--Tester: @wanghong1997-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=41961e9f2cea55b06f465204d0707848c7c804ef translatedAt=2026-12-29T01:52:40.391Z nl=1 -->

## Overview

`ohos-notificationManager` is an OpenHarmony command-line tool that publishes notifications<!--Del-->, cancels or removes notifications, controls whether notifications are enabled for an app, sets notification channel flags, and queries active notifications<!--DelEnd-->. It does not support notification subscriptions or interactive UI operations. Commands return JSON with error codes, causes, and suggested actions. The tool is installed at `/system/bin/cli_tool/executable/ohos-notificationManager`.

The basic command syntax is as follows:

```bash
ohos-notificationManager <subcommand> [options]
```

## Environment Requirements

- **System service**: The notification service must be running.
- **Invocation method**: Use native C/C++ code in the agent app to run the command as a POSIX subprocess. For details, see [Invoking CLI Commands](cli-invocation-guide.md).

## Viewing Help (help)

### Command Syntax

```bash
# View help for all subcommands.
ohos-notificationManager --help

# View help for a specific subcommand.
ohos-notificationManager <subcommand> --help
```

`ohos-notificationManager help` is equivalent to `ohos-notificationManager --help`. `ohos-notificationManager help <subcommand>` is equivalent to `ohos-notificationManager <subcommand> --help`. Help is returned as plain text, not JSON.

### Code Examples

- View help for the `publish` subcommand:

    ```bash
    ohos-notificationManager publish --help
    ```

## Publishing a Notification (publish)

### Command Syntax

```bash
ohos-notificationManager publish --notificationContent <json> [options]
```

On success, the notification is sent to the system.

### Constraints

- **Permissions**: This command does not require any permissions.
- **Content types**: This command supports only basic text (`basic`), long text (`long_text`), and multiline text (`multiline`) notifications.
- **Channel types**: Custom (4), Live View (5), and emergency information (7) channels are not supported.
- **Length limits**: See the parameters for the maximum length of each field. Any excess text is truncated.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --notificationContent | string(JSON) | Yes | Notification content as a JSON object string. See the field requirements below. |
| --notificationId | integer | No | Notification ID. The default is `0`. |
| --slotType | integer | No | Notification channel type. The default is `3` (other). Supported values are `0` (social communication), `1` (service reminders), `2` (content information), `3` (other), and `6` (customer service messages). |
| --updateOnly | flag | No | Updates an existing notification without creating a new one. This option takes no value. |
| --appMessageId | string | No | App message ID used to identify a specific message. |
| --priorityNotificationType | string | No | Priority notification type. Supported values are `OTHER` (non-priority notification), `PRIMARY_CONTACT` (important contact), `AT_ME` (mention), `URGENT_MESSAGE` (urgent message), and `SCHEDULE_REMINDER` (schedule reminder). |
| --alertOneTime | flag | No | Alerts the user only once, without alerting again on subsequent updates. This option takes no value. |
| --sound | string | No | URI of the custom notification sound. |
| --badgeNumber | integer | No | Amount to add to the app's current badge count. The value must be a nonnegative integer. |
| --autoDeletedTime | number | No | Automatic deletion time, in milliseconds. |
| --label | string | No | Notification label, up to 204 bytes. Any excess text is truncated. |
| --groupName | string | No | Notification group name, up to 204 bytes. Any excess text is truncated. |
| --notificationFlags | string(JSON) | No | Notification alert flags as a JSON object string. These flags turn off specific alerts. See the field requirements below. |
| --help | flag | No | Displays help for the `publish` subcommand. |

The `notificationContent` fields are as follows:

| Field | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| type | string | Yes | Notification content type. Supported values are `basic`, `long_text`, and `multiline`. |
| title | string | Yes | Notification title. It must be a nonempty string, up to 1024 bytes. |
| text | string | Yes | Notification body. It must be a nonempty string, up to 3072 bytes. |
| additionalText | string | No | Additional text, up to 3072 bytes. |
| longText | string | Required for `long_text` | Long-text content. It must be a nonempty string, up to 3072 bytes. |
| expandedTitle | string | Required for `long_text` and `multiline` | Title when expanded. It must be a nonempty string, up to 1024 bytes. |
| briefText | string | Required for `long_text` and `multiline` | Summary text. It must be a nonempty string, up to 1024 bytes. |
| lines | `Array<string>` | Required for `multiline` | Array of text lines. It must not be empty. Only the first three elements can be set, and each can be up to 1024 bytes. |

The `notificationFlags` fields are listed below. Each field in the object must be set to `2` (off). Otherwise, the command fails.

| Field | Type | Description |
| -------- | -------- | -------- |
| soundEnabled | integer | Sound alert flag. Set it to `2` to turn sound alerts off. |
| vibrationEnabled | integer | Vibration alert flag. Set it to `2` to turn vibration alerts off. |
| bannerEnabled | integer | Banner alert flag. Set it to `2` to turn banner alerts off. |
| lockScreenEnabled | integer | Lock screen alert flag. Set it to `2` to turn lock screen alerts off. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | `--notificationContent` or its `type` field is missing. | Supply the notification content as described under Parameters. |
| ERR_ARG_INVALID | An argument is invalid. Examples include a non-object `notificationContent`, an empty `title` or `text`, an unsupported `type`, a missing field required for `long_text` or `multiline`, a `--slotType` value of `4`, `5`, or `7` or outside 0 to 7, a `--badgeNumber` that is not a nonnegative integer, or a `--notificationFlags` value that is not an object or has field values other than `2`. | Check the argument format and values. |
| ERR_UNKNOWN_OPTION | An option is not supported by `publish`. | Run `ohos-notificationManager publish --help` to view supported options. |
| ERR_NOTIFICATION_CLOSED | Notifications are disabled for the app. | Run `enableNotification` to enable notifications for the app. |
| ERR_SLOT_CLOSED | The notification channel is disabled. | Run `setSlotFlags` to set the channel flags or check the app's channel settings. |
| ERR_OVER_MAX_NUM_PER_SECOND | The notification rate limit was reached. | Reduce the notification rate and try again. |
| ERR_REJECTED_WITH_DISABLE_NOTIFICATION | The app is prevented from sending notifications. | Check the app's notification permission settings. |
| ERR_INIT_FAILED | The notification service could not be initialized. | Check that the notification service is running. |
| ERR_SERVICE_CONNECT_ERROR | Failed to connect to the notification service. | Check that the notification service is running. |
| ERR_IPC_ERROR | An IPC error occurred. | Try again or check the system service status. |
| ERR_INTERNAL_ERROR | An internal error occurred. | Try again or check the notification service status. |

### Code Examples

- Publish a basic text notification:

    ```bash
    ohos-notificationManager publish --notificationContent "{\"type\":\"basic\",\"title\":\"Meeting reminder\",\"text\":\"Meeting at 3 p.m. in the conference room\"}"
    ```

- Publish a long-text notification:

    ```bash
    ohos-notificationManager publish --notificationId 1 --slotType 1 --notificationContent "{\"type\":\"long_text\",\"title\":\"Schedule reminder\",\"text\":\"You have two events today\",\"longText\":\"Project review at 9 a.m. and client meeting at 3 p.m.\",\"expandedTitle\":\"Today's schedule\",\"briefText\":\"2 events\"}"
    ```

- Publish a multiline notification:

    ```bash
    ohos-notificationManager publish --notificationContent "{\"type\":\"multiline\",\"title\":\"Task list\",\"text\":\"Today's tasks\",\"expandedTitle\":\"Today's tasks\",\"briefText\":\"3 tasks\",\"lines\":[\"Complete the weekly report\",\"Reply to emails\",\"Review code\"]}"
    ```

- Turn off sound and vibration alerts:

    ```bash
    ohos-notificationManager publish --notificationContent "{\"type\":\"basic\",\"title\":\"Silent message\",\"text\":\"This notification has sound and vibration turned off\"}" --notificationFlags "{\"soundEnabled\":2,\"vibrationEnabled\":2}"
    ```

- Sample output (publish succeeded):

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- Sample output (publish failed):

    ```json
    {
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "Invalid channel type: The value must be in the range 0-7, excluding 4 (CUSTOM), 5 (LIVE_VIEW), and 7 (EMERGENCY_INFORMATION).",
      "status": "failed",
      "suggestion": "Use a supported channel type. For example, --slotType 3 (OTHER) or --slotType 6 (CUSTOMER_SERVICE).",
      "type": "result"
    }
    ```

<!--Del-->
## Canceling a Notification by ID (cancelById)

### Command Syntax

```bash
ohos-notificationManager cancelById --bundleOption <json> --notificationId <id>
```

On success, the notification with the specified ID is canceled for the specified app.

### Constraints

- **Permissions**: This command requires [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller) and [ohos.permission.NOTIFICATION_AGENT_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_agent_controller).
- **Target app**: Specify the target app using `--bundleOption`. This command cannot cancel notifications without a target app.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | Yes | Target app information as a JSON object string. It contains `bundleName` (a nonempty app bundle name) and `uid` (the app UID, a nonnegative integer). |
| --notificationId | integer | Yes | ID of the notification to cancel. |
| --help | flag | No | Displays help for the `cancelById` subcommand. |

Use `listAllNotification` to obtain the bundle name and UID of the app that owns the notification, as well as the notification ID.

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | `--notificationId`, `bundleName`, or `uid` is missing. The last two fields belong to `--bundleOption`. | Supply the target app information and notification ID as described under Parameters. |
| ERR_ARG_INVALID | An argument is invalid. For example, `--bundleOption` is not a JSON object or `--notificationId` is not an integer. | Check the argument format. |
| ERR_UNKNOWN_OPTION | An option is not supported by `cancelById`. | Run `ohos-notificationManager cancelById --help` to view supported options. |
| ERR_PERMISSION_DENIED | Required permissions have not been granted. | Request [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller) and [ohos.permission.NOTIFICATION_AGENT_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_agent_controller). |
| ERR_NOTIFICATION_NOT_EXIST | The specified notification does not exist. | Check that the notification ID and target app match the published notification. |
| ERR_NOTIFICATION_UNREMOVABLE | The notification cannot be removed. | The notification is marked as unremovable and cannot be canceled with this command. |
| ERR_INIT_FAILED | The notification service could not be initialized. | Check that the notification service is running. |
| ERR_SERVICE_CONNECT_ERROR | Failed to connect to the notification service. | Check that the notification service is running. |
| ERR_IPC_ERROR | An IPC error occurred. | Try again or check the system service status. |
| ERR_INTERNAL_ERROR | An internal error occurred. | Try again or check the notification service status. |

### Code Examples

- Cancel the notification with ID `1` for a specific app:

    ```bash
    ohos-notificationManager cancelById --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --notificationId 1
    ```

- Sample output (cancellation succeeded):

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- Sample output (cancellation failed):

    ```json
    {
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "Invalid notificationId: The value must be a valid integer.",
      "status": "failed",
      "suggestion": "Use a valid integer. For example, --notificationId 1.",
      "type": "result"
    }
    ```

## Canceling All Notifications for an App (cancelByBundle)

### Command Syntax

```bash
ohos-notificationManager cancelByBundle --bundleOption <json>
```

On success, all notifications for the specified app are canceled.

### Constraints

- **Permissions**: This command requires [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller).
- **Target app**: Specify the target app using `--bundleOption`. This command cannot cancel notifications without a target app.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | Yes | Target app information as a JSON object string. It contains `bundleName` (a nonempty app bundle name) and `uid` (the app UID, a nonnegative integer). |
| --help | flag | No | Displays help for the `cancelByBundle` subcommand. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | `--bundleOption` is missing or does not contain `bundleName` or `uid`. | Supply the target app information as described under Parameters. |
| ERR_ARG_INVALID | An argument is invalid. For example, `--bundleOption` is not a JSON object. | Check the argument format. |
| ERR_UNKNOWN_OPTION | An option is not supported by `cancelByBundle`. | Run `ohos-notificationManager cancelByBundle --help` to view supported options. |
| ERR_PERMISSION_DENIED | The required permission has not been granted. | Request [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller). |
| ERR_INIT_FAILED | The notification service could not be initialized. | Check that the notification service is running. |
| ERR_SERVICE_CONNECT_ERROR | Failed to connect to the notification service. | Check that the notification service is running. |
| ERR_IPC_ERROR | An IPC error occurred. | Try again or check the system service status. |
| ERR_INTERNAL_ERROR | An internal error occurred. | Try again or check the notification service status. |

### Code Examples

- Cancel all notifications for a specific app:

    ```bash
    ohos-notificationManager cancelByBundle --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}"
    ```

- Sample output (cancellation succeeded):

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- Sample output (cancellation failed):

    ```json
    {
      "errCode": "ERR_ARG_MISSING",
      "errMsg": "bundleName is missing from bundleOption. Specify the target app's bundle name.",
      "status": "failed",
      "suggestion": "Provide a JSON argument containing bundleName. For example, --bundleOption \"{\\\"bundleName\\\":\\\"com.example\\\",\\\"uid\\\":10100}\"",
      "type": "result"
    }
    ```

## Canceling Notifications in Batches (batchCancel)

### Command Syntax

```bash
ohos-notificationManager batchCancel --hashcodes <json>
```

On success, the notifications matching the supplied hash codes are canceled.

### Constraints

- **Permissions**: This command requires [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller).

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --hashcodes | string(JSON) | Yes | Notification hash codes as a nonempty JSON string array, for example, `"[\"hash1\",\"hash2\"]"`. Use `listAllNotification` to obtain hash codes. |
| --help | flag | No | Displays help for the `batchCancel` subcommand. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | `--hashcodes` is missing, is not a JSON array, or is an empty array or an array with no string elements. | Supply an array of notification hash codes as described under Parameters. |
| ERR_ARG_INVALID | An argument is invalid. For example, `--hashcodes` is not a valid JSON string. | Check that the argument is valid JSON. |
| ERR_UNKNOWN_OPTION | An option is not supported by `batchCancel`. | Run `ohos-notificationManager batchCancel --help` to view supported options. |
| ERR_PERMISSION_DENIED | The required permission has not been granted. | Request [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller). |
| ERR_INIT_FAILED | The notification service could not be initialized. | Check that the notification service is running. |
| ERR_SERVICE_CONNECT_ERROR | Failed to connect to the notification service. | Check that the notification service is running. |
| ERR_IPC_ERROR | An IPC error occurred. | Try again or check the system service status. |
| ERR_INTERNAL_ERROR | An internal error occurred. | Try again or check the notification service status. |

### Code Examples

- Cancel notifications in batches by hash code:

    ```bash
    ohos-notificationManager batchCancel --hashcodes "[\"hash1\",\"hash2\"]"
    ```

- Sample output (cancellation succeeded):

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- Sample output (cancellation failed):

    ```json
    {
      "errCode": "ERR_PERMISSION_DENIED",
      "errMsg": "Failed to cancel notifications in batches: [201] Permission denied",
      "status": "failed",
      "suggestion": "Make sure the caller has the ohos.permission.NOTIFICATION_CONTROLLER permission. For example, ohos-notificationManager batchCancel --hashcodes \"[\\\"hash1\\\"]\"",
      "type": "result"
    }
    ```

## Enabling or Disabling Notifications (enableNotification)

### Command Syntax

```bash
ohos-notificationManager enableNotification --bundleOption <json> [--enabled]
```

On success, the command updates the notification switch for the specified app. Pass `--enabled` to enable notifications, or omit it to disable them.

### Constraints

- **Permissions**: This command requires [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller).
- **Target app**: Specify the target app using `--bundleOption`. This command cannot update notification settings without a target app.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | Yes | Target app information as a JSON object string. It contains `bundleName` (a nonempty app bundle name) and `uid` (the app UID, a nonnegative integer). |
| --enabled | flag | No | Enables notifications for the specified app. This option takes no value. Omit it to disable notifications. |
| --help | flag | No | Displays help for the `enableNotification` subcommand. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | `--bundleOption` is missing or does not contain `bundleName` or `uid`. | Supply the target app information as described under Parameters. |
| ERR_ARG_INVALID | An argument is invalid. For example, `--bundleOption` is not a JSON object. | Check the argument format. |
| ERR_UNKNOWN_OPTION | An option is not supported by `enableNotification`. | Run `ohos-notificationManager enableNotification --help` to view supported options. |
| ERR_PERMISSION_DENIED | The required permission has not been granted. | Request [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller). |
| ERR_INIT_FAILED | The notification service could not be initialized. | Check that the notification service is running. |
| ERR_SERVICE_CONNECT_ERROR | Failed to connect to the notification service. | Check that the notification service is running. |
| ERR_IPC_ERROR | An IPC error occurred. | Try again or check the system service status. |
| ERR_INTERNAL_ERROR | An internal error occurred. | Try again or check the notification service status. |

### Code Examples

- Enable notifications for a specific app:

    ```bash
    ohos-notificationManager enableNotification --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --enabled
    ```

- Disable notifications for a specific app:

    ```bash
    ohos-notificationManager enableNotification --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}"
    ```

- Sample output (update succeeded):

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- Sample output (update failed):

    ```json
    {
      "errCode": "ERR_ARG_MISSING",
      "errMsg": "uid is missing or invalid in bundleOption. Specify a valid app UID.",
      "status": "failed",
      "suggestion": "Provide a JSON argument containing uid. For example, --bundleOption \"{\\\"bundleName\\\":\\\"com.example\\\",\\\"uid\\\":10100}\"",
      "type": "result"
    }
    ```

## Setting Notification Channel Flags (setSlotFlags)

### Command Syntax

```bash
ohos-notificationManager setSlotFlags --bundleOption <json> --flags <flags>
```

On success, the command sets the notification channel flags for the specified app. These flags control how the app alerts users. The individual bits are listed below:

| Bit | Decimal Value | Description |
| -------- | -------- | -------- |
| bit0 | 1 | Sound alert |
| bit1 | 2 | Lock screen display |
| bit2 | 4 | Banner notification |
| bit3 | 8 | Wake screen |
| bit4 | 16 | Vibration alert |
| bit5 | 32 | Status bar icon |

### Constraints

- **Permissions**: This command requires [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller).
- **Target app**: Specify the target app using `--bundleOption`. This command cannot set channel flags without a target app.
- **Flag bits**: Only bits `bit0` to `bit5` are valid, and `--flags` must be between 0 and 63. The system keeps wake screen (`bit3`) and the status bar icon (`bit5`) enabled. You cannot turn them off.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --bundleOption | string(JSON) | Yes | Target app information as a JSON object string. It contains `bundleName` (a nonempty app bundle name) and `uid` (the app UID, a nonnegative integer). |
| --flags | integer | Yes | Channel flag bitmask. Use a decimal value or a hexadecimal value prefixed with `0x`. The valid range is 0 to 63. |
| --help | flag | No | Displays help for the `setSlotFlags` subcommand. |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | `--flags` or `--bundleOption` is missing, or `--bundleOption` does not contain `bundleName` or `uid`. | Supply the target app information and channel flags as described under Parameters. |
| ERR_ARG_INVALID | An argument is invalid. For example, `--bundleOption` is not a JSON object or `--flags` is greater than 63. | Check the argument format and values. |
| ERR_UNKNOWN_OPTION | An option is not supported by `setSlotFlags`. | Run `ohos-notificationManager setSlotFlags --help` to view supported options. |
| ERR_PERMISSION_DENIED | The required permission has not been granted. | Request [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller). |
| ERR_INIT_FAILED | The notification service could not be initialized. | Check that the notification service is running. |
| ERR_SERVICE_CONNECT_ERROR | Failed to connect to the notification service. | Check that the notification service is running. |
| ERR_IPC_ERROR | An IPC error occurred. | Try again or check the system service status. |
| ERR_INTERNAL_ERROR | An internal error occurred. | Try again or check the notification service status. |

### Code Examples

- Enable all alert methods. The hexadecimal equivalent is `0x3F`:

    ```bash
    ohos-notificationManager setSlotFlags --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --flags 63
    ```

- Enable sound alerts and banner notifications only:

    ```bash
    ohos-notificationManager setSlotFlags --bundleOption "{\"bundleName\":\"com.example.app\",\"uid\":10100}" --flags 5
    ```

- Sample output (update succeeded):

    ```json
    {
      "data": null,
      "status": "success",
      "type": "result"
    }
    ```

- Sample output (update failed):

    ```json
    {
      "errCode": "ERR_ARG_INVALID",
      "errMsg": "Invalid channel flag value: The value must be between 0 and 63 (0b111111).",
      "status": "failed",
      "suggestion": "Use a valid channel flag value (0-63). For example, --flags 63.",
      "type": "result"
    }
    ```

## Querying Active Notifications (listAllNotification)

### Command Syntax

```bash
ohos-notificationManager listAllNotification
```

On success, the command returns a list of active notifications.

### Constraints

- **Permissions**: This command requires [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller).
- **Query scope**: This command cannot query notifications for other users.

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for the `listAllNotification` subcommand. |

### Return Fields

On success, `data` contains `notifications` (an array of active notifications) and `total` (the total number of notifications). Each element in `notifications` contains the following fields:

| Field | Type | Description |
| -------- | -------- | -------- |
| notificationId | integer | Notification ID. |
| createTime | integer | Notification creation timestamp, in milliseconds. |
| ownerUid | integer | UID of the app that owns the notification. |
| ownerUserId | integer | User ID of the notification owner. |
| ownerBundleName | string | Bundle name of the app that owns the notification. |
| label | string | Notification label. |
| appInstanceKey | string | App instance key. |
| slotType | integer | Notification channel type. |
| notificationContent | object | Notification content. Fields vary by `type`, as described below. |
| actionButtons | `Array<object>` | List of action buttons. Each element contains a `title` field. Omitted if the notification has no action buttons. |
| notificationFlags | object | Alert flags: `soundEnabled`, `vibrationEnabled`, `bannerEnabled`, and `lockScreenEnabled`. The values are `0` (not set), `1` (on), and `2` (off). Omitted if no alert flags are set. |
| hashCode | string | Notification hash code. It can be passed to `--hashcodes` in the `batchCancel` command. |

All `notificationContent` types contain `type`, `title`, and `text`. If additional text is set, they also contain `additionalText`. The fields specific to each type are as follows:

| type | Description | Type-Specific Fields |
| -------- | -------- | -------- |
| basic | Basic text notification. | None. |
| long_text | Long-text notification. | `longText` (long-text content), `expandedTitle` (title when expanded), and `briefText` (summary text). |
| multiline | Multiline text notification. | `expandedTitle` (title when expanded), `briefText` (summary text), and `lines` (array of text lines). |
| picture | Picture notification. | `expandedTitle` (title when expanded) and `briefText` (summary text). |
| conversation | Conversation notification. | `conversationTitle` (conversation title), `isGroup` (whether it is a group chat), and `messages` (array of messages, each containing `text`, `arrivedTime`, `senderName`, and `senderKey`). |
| media | Media notification. | `shownActions` (array of indices of displayed action buttons). |
| live_view | Live View notification. | `liveViewStatus` (Live View status) and `version` (version number). |
| local_live_view | Local Live View notification. | `liveViewType` (Live View type). |

### Error Codes

If the command fails, the `errCode` field in the JSON output returns one of the following error codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_UNKNOWN_OPTION | An option is not supported by `listAllNotification`. | Run `ohos-notificationManager listAllNotification --help` to view supported options. |
| ERR_PERMISSION_DENIED | The required permission has not been granted. | Request [ohos.permission.NOTIFICATION_CONTROLLER](../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller). |
| ERR_INIT_FAILED | The notification service could not be initialized. | Check that the notification service is running. |
| ERR_SERVICE_CONNECT_ERROR | Failed to connect to the notification service. | Check that the notification service is running. |
| ERR_IPC_ERROR | An IPC error occurred. | Try again or check the system service status. |
| ERR_INTERNAL_ERROR | An internal error occurred. | Try again or check the notification service status. |

### Code Examples

- Query active notifications:

    ```bash
    ohos-notificationManager listAllNotification
    ```

- Sample output (query succeeded with two notifications on the device):

    ```json
    {
      "data": {
        "notifications": [
          {
            "appInstanceKey": "",
            "createTime": 1765852800000,
            "hashCode": "0_10100_com.example.app_mail_1",
            "label": "mail",
            "notificationContent": {
              "text": "You have a new email",
              "title": "Email reminder",
              "type": "basic"
            },
            "notificationId": 1,
            "ownerBundleName": "com.example.app",
            "ownerUid": 10100,
            "ownerUserId": 100,
            "slotType": 3
          },
          {
            "appInstanceKey": "",
            "createTime": 1765852805000,
            "hashCode": "0_10100_com.example.app__2",
            "notificationContent": {
              "briefText": "3 tasks",
              "expandedTitle": "Today's tasks",
              "lines": [
                "Complete the weekly report",
                "Reply to emails",
                "Review code"
              ],
              "text": "Today's tasks",
              "title": "Task list",
              "type": "multiline"
            },
            "notificationId": 2,
            "ownerBundleName": "com.example.app",
            "ownerUid": 10100,
            "ownerUserId": 100,
            "slotType": 3
          }
        ],
        "total": 2
      },
      "status": "success",
      "type": "result"
    }
    ```

- Sample output (query failed):

    ```json
    {
      "errCode": "ERR_PERMISSION_DENIED",
      "errMsg": "Failed to query active notifications: [201] Permission denied",
      "status": "failed",
      "suggestion": "Make sure the caller has the ohos.permission.NOTIFICATION_CONTROLLER permission. For example, ohos-notificationManager listAllNotification",
      "type": "result"
    }
    ```
<!--DelEnd-->
