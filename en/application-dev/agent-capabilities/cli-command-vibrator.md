# Vibrator Control Tool (ohos-vibratorControl)

<!--Kit: Sensor Service Kit-->
<!--Subsystem: Sensors-->
<!--Owner: @maan4-->
<!--Designer: @maan4-->
<!--Tester: @maan4-->
<!--Adviser: @maan4-->
<!-- md-trans-meta sourceCommit=314398971faa69caf4468f8eb0b6fcc0ead234aa translatedAt=2026-12-29T01:52:41.045Z nl=1 -->

Use ohos-vibratorControl to start a preset vibration effect or check whether a device supports it. You can use these effects to provide haptic feedback for alarms, notifications, and charging alerts. The tool supports only preset effects, not custom vibrations. It is installed at `/system/bin/cli_tool/executable/ohos-vibratorControl`.

## Starting Vibration (startVibrator)

### When to Use

Use `startVibrator` to play a preset vibration effect once to provide haptic feedback for an interaction. Supported effects vary by device. Before running this command, we recommend using [isSupportEffect](#checking-effect-support-issupporteffect) to check whether the device supports the effect.

### Command Syntax

```bash
ohos-vibratorControl startVibrator --effectId <string>
```

On success, the device starts vibrating with the specified preset effect.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. Request the [ohos.permission.VIBRATE](../security/AccessToken/permissions-for-all.md#ohospermissionvibrate) permission before running this command. The permission level is `normal` and the grant mode is `system_grant`.
- **Effects**: Only preset vibration effects are supported. You cannot use custom vibrations. The available effects depend on the device.
- **Parameters**: `--effectId` is required. Its value cannot exceed 256 characters or start with a hyphen (-).

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --effectId | string | Yes | Preset vibration effect ID, for example, `haptic.clock.timer`. Use either `--effectId <value>` or `--effectId=<value>`. |

The following table lists common preset effect IDs. Support varies by device. We recommend using [isSupportEffect](#checking-effect-support-issupporteffect) to check support first.

| Effect ID | Description |
| -------- | -------- |
| haptic.clock.timer | Vibration for a timer alert. |
| haptic.notice.success | Vibration to indicate success. |
| haptic.notice.fail | Vibration to indicate failure. |
| haptic.notice.warning | Vibration for a warning. |
| haptic.charging | Vibration for a charging alert. |
| haptic.long_press.light | Light vibration on a long press. |
| haptic.long_press.medium | Medium vibration on a long press. |
| haptic.long_press.heavy | Strong vibration on a long press. |
| haptic.effect.hard | Hard vibration. |
| haptic.effect.soft | Soft vibration. |
| haptic.effect.sharp | Sharp vibration. |

### Return Values

The `data` field in the response contains the following information:

| Field | Description |
| -------- | -------- |
| effectId | ID of the vibration effect that started. |
| status | Vibration status. The value `"vibrating"` indicates that vibration has started. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_VIB_ARG_MISSING | The required parameter `--effectId` is missing. | Run `ohos-vibratorControl startVibrator --help` for help. |
| ERR_VIB_ARG_TOO_LONG | The effect ID exceeds 256 characters. | Specify a shorter effect ID. |
| ERR_VIB_START_FAILED | Failed to start vibration. For example, the device may not support the effect. | Use `isSupportEffect` to check whether the device supports the effect first. |

### Examples

- Start a preset vibration effect:

    ```bash
    ohos-vibratorControl startVibrator --effectId haptic.clock.timer
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"effectId":"haptic.clock.timer","status":"vibrating"}}
    ```

- Sample output when a required parameter is missing:

    ```json
    {"type":"result","status":"failed","errCode":"ERR_VIB_ARG_MISSING","errMsg":"Missing required parameter: --effectId","suggestion":"Run 'ohos-vibratorControl startVibrator --help' for usage details"}
    ```

## Checking Effect Support (isSupportEffect)

### When to Use

Use `isSupportEffect` to check whether the device supports a specific preset vibration effect. The command returns a Boolean value. You can run it before [startVibrator](#starting-vibration-startvibrator) to make sure the effect is available.

### Command Syntax

```bash
ohos-vibratorControl isSupportEffect --effectId <string>
```

On success, the command returns whether the device supports the specified effect.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. This command requires no permissions.
- **Parameters**: `--effectId` is required. Its value cannot exceed 256 characters or start with a hyphen (-).

### Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --effectId | string | Yes | ID of the preset vibration effect to check, for example, `haptic.clock.timer`. Use either `--effectId <value>` or `--effectId=<value>`. |

### Return Values

The `data` field in the response contains the following information:

| Field | Description |
| -------- | -------- |
| effectId | ID of the effect queried. |
| isSupported | Whether the device supports the effect. The value is `true` if supported and `false` otherwise. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| ERR_VIB_ARG_MISSING | The required parameter `--effectId` is missing. | Run `ohos-vibratorControl isSupportEffect --help` for help. |
| ERR_VIB_ARG_TOO_LONG | The effect ID exceeds 256 characters. | Specify a shorter effect ID. |
| ERR_VIB_QUERY_FAILED | Failed to check whether the effect is supported. | Check the effect ID format and try again. |

### Examples

- Check whether a preset effect is supported:

    ```bash
    ohos-vibratorControl isSupportEffect --effectId haptic.clock.timer
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"effectId":"haptic.clock.timer","isSupported":true}}
    ```

- Sample output for an unsupported effect:

    ```json
    {"type":"result","status":"success","data":{"effectId":"haptic.custom.effect","isSupported":false}}
    ```

## help

Display the list of commands, parameter descriptions, and examples, or view detailed help for a specific subcommand.

```bash
# Display general help.
ohos-vibratorControl --help
ohos-vibratorControl help

# Display help for a specific subcommand.
ohos-vibratorControl startVibrator --help
ohos-vibratorControl isSupportEffect --help
```

If you request help for a subcommand that does not exist, the tool returns `ERR_VIB_INVALID_COMMAND`. Run `ohos-vibratorControl --help` to list the available commands.
