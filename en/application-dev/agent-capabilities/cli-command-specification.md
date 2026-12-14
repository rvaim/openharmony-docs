# CLI Command Specification

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=b09e692fe2a985cba0032fc586c23d65a7bb28bf translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

This specification applies to all preset CLI commands.

## Command Syntax

The basic syntax for a CLI command is as follows:

```bash
<cli-name> <subcommand> [options]
```

- **cli-name**: Executable name or full path of the CLI tool. Preset CLI tools are installed in `/system/bin/cli_tool/executable/`. For example, the full path to ohos-aa is `/system/bin/cli_tool/executable/ohos-aa`.
- **subcommand**: Name of the specific operation, such as `start` to start an application or `set-data` to set clipboard data.
- **options**: Required or optional command options in long form, such as `--bundlename` and `--abilityname`. Separate options with spaces.

## Naming Conventions

- **Options**: Use two hyphens (`--`) followed by a lowercase or camelCase name, such as `--bundlename` or `--sandboxCloneIndex`.
- **Option values**: String values cannot start with a hyphen (`-`), or the CLI interprets them as options.

## Common Fields

The following fields apply to all preset CLI commands:

| Field | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --help | flag | No | Displays help for the current command. Use it alone or append it to a subcommand to see help for that subcommand. |
| --bundlename | string | No | Bundle name of the target app. Some commands require this option. See the documentation for the specific command. |

## Output Format

All CLI commands return results in JSON format.

Example of a successful result:

```json
{
  "data": {
    "message": "start ability successfully."
  },
  "status": "success",
  "type": "result"
}
```

Example of a failed result:

```json
{
  "errCode": "ERR_ABILITY_NOT_FOUND",
  "errMsg": "The specified ability does not exist. The specified Ability is not installed.",
  "status": "failed",
  "suggestion": "Check if the parameter abilityName and bundleName are correct. Check if the application corresponding to the specified bundleName is installed.",
  "type": "result"
}
```

The JSON output contains the following fields:

| Field | Type | Description |
| -------- | -------- | -------- |
| data | object | Present only on success. Its `message` field describes the result. |
| errCode | string | Present only on failure. Error code, such as `"ERR_ABILITY_NOT_FOUND"`. |
| errMsg | string | Present only on failure. Describes the reason for the error. |
| suggestion | string | Present only on failure. Suggests what to do next. |
| status | string | Execution status. `"success"` indicates success, and `"failed"` indicates failure. |
| type | string | Result type. `"result"` indicates a command result. |
