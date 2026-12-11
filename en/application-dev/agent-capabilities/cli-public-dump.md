# Querying Application Information (public-dump)
 
<!--Kit: Ability Kit-->
<!--Subsystem: BundleManager-->
<!--Owner: @wanghang904-->
<!--Designer: @wang19954-->
<!--Tester: @lixueqing513-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=ca8a4da928efb7d65be5020e86ec58161ae580c2 translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

## When to Use

The public-dump command queries installed application packages. It can list all bundle names or debug bundle names, and query details, shortcuts, and display names for installed applications.

## Command Syntax

```bash
ohos-bm public-dump [--all] [--debugBundle] [--bundleName <bundleName>] [--shortcutInfo] [--label] [--help]
```

The system performs the query and returns the result. The application does not need to perform additional processing.

## Constraints

- **Device and permission requirements**: To run this command, you need `ohos.permission.GET_ALL_BUNDLE_INFO`.
- **Option requirements**: Specify at least one query option. Use `--shortcutInfo` only with `--bundleName`, and supply a bundle name as the value of `--bundleName`.
- **User restrictions**: You cannot specify userId. The queried user is derived from the caller's UID.

## Parameters

| Parameter | Type | Required | Description |
| -------- | -------- | -------- | -------- |
| --all | flag | No | Lists all installed bundle names. Use it with `--label` to list all application names. |
| --debugBundle | flag | No | Lists the bundle names of installed debug apps. |
| --bundleName | string | Conditionally required | Specifies the bundle name to query. Used alone, it returns application details. It is required when querying a particular app with `--shortcutInfo` or `--label`. |
| --shortcutInfo | flag | No | Queries shortcuts for an app. Use this option with `--bundleName`. |
| --label | flag | No | Queries application names. Use it with `--all` for all apps or `--bundleName` for a particular app. |
| --help | flag | No | Displays help for public-dump. |

## Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| -------- | -------- | -------- |
| ERR_DUMP_PARAM_ERROR | Invalid arguments: no query option, a missing value for `--bundleName`, an unsupported option, or `--shortcutInfo` without `--bundleName`. | Check the arguments and spelling. Use `--help` for the list of supported options. |
| ERR_APPEXECFWK_SERVICE_INTERNAL_ERROR | The query failed or no result was returned. | Verify that `ohos.permission.GET_ALL_BUNDLE_INFO` was requested and granted, the bundle name is correct, and the target app is installed. |

## Code Example

- List installed apps:

    ```bash
    ohos-bm public-dump --all
    ```

- List installed debug apps:

    ```bash
    ohos-bm public-dump --debugBundle
    ```

- Query details of a specific app:

    ```bash
    ohos-bm public-dump --bundleName com.example.myapplication
    ```

- Query the shortcuts of a specific app:

    ```bash
    ohos-bm public-dump --shortcutInfo --bundleName com.example.myapplication
    ```

- Query the names of installed apps:

    ```bash
    ohos-bm public-dump --all --label
    ```

- Query the name of a specific app:

    ```bash
    ohos-bm public-dump --bundleName com.example.myapplication --label
    ```