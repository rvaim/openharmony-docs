# Ability管理工具（ohos-aa）

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

ohos-aa是Ability管理命令行工具，为Agent提供Ability管理相关的系统级命令调用能力，执行结果以JSON格式输出。当前支持start命令，用于启动指定的应用组件。

## 启动应用命令（start）

### 场景介绍

start命令用于启动一个Ability组件，目标组件可以是[Stage模型](../application-models/ability-terminology.md#stage-modelstage模型)的[UIAbility](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md)，支持[显式启动](../application-models/explicit-implicit-want-mappings.md#显式want匹配原理)和[隐式启动](../application-models/explicit-implicit-want-mappings.md#隐式want匹配原理)。

### 命令格式

显式启动：

```bash
ohos-aa start --bundlename <bundleName> --abilityname <abilityName> [--modulename <moduleName>]
```

隐式启动：

```bash
ohos-aa start [--action <action>] [--uri <uri>] [--entity <entity>] [--type <type>]
```

命令执行后，在目标Ability启动完成后返回。启动操作由系统完成，应用侧无需额外处理。

### 约束限制

- **设备与权限要求**：详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)。
- **exported标签约束**：目标组件配置文件中的[exported标签](../quick-start/module-configuration-file.md#abilities标签)不能配置为`false`，否则启动失败。
- **显式启动约束**：显式启动时`--bundlename`和`--abilityname`必须同时提供，仅提供`--abilityname`而未提供`--bundlename`将导致错误。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --bundlename | string | 显式启动时必填 | 目标应用的Bundle名称。与`--abilityname`同时使用实现显式启动。 |
| --abilityname | string | 显式启动时必填 | 目标Ability的名称。与`--bundlename`同时使用实现显式启动。 |
| --modulename | string | 否 | 目标Ability所属的模块名称。多HAP应用中用于指定模块。 |
| --action | string | 否 | 指定隐式启动的action。隐式启动时建议提供。 |
| --uri | string | 否 | 指定隐式启动的URI。仅支持传递字符串。隐式启动时建议提供。 |
| --entity | string | 否 | 指定隐式启动的entity。 |
| --type | string | 否 | 指定隐式启动的MIME类型。 |
| --time | flag | 否 | 等待Ability启动完成并测量启动耗时。 |
| --pi | string | 否 | 整型参数键值对，JSON格式，如`'{"key1":100,"key2":101}'`。 |
| --ps | string | 否 | 字符串参数键值对，JSON格式，如`'{"key1":"value1","key2":"value2"}'`。 |
| --pb | string | 否 | 布尔参数键值对，JSON格式，如`'{"key1":true,"key2":false}'`。 |
| --creatorBundle | string | 否 | 沙箱分身应用的创建方包名。 |
| --help | flag | 否 | 显示start子命令的帮助信息。 |


### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| ERR_ABILITY_VISIBLE_FALSE_DENY_REQUEST | 目标Ability可见性校验失败。 | 检查目标应用module.json5中exported标签是否为true。 |
| ERR_ABILITY_NOT_FOUND | 指定的Ability不存在。 | 检查bundleName和abilityName是否正确，确认目标应用已安装。 |
| ERR_ABILITY_SERVICE_NOT_CONNECTED | Ability服务连接失败。 | 尝试重启设备重新执行。 |
| ERR_GET_ABILITY_SERVICE_FAILED | 获取Ability信息失败。 | 检查bundleName对应的应用是否已安装。 |
| ERR_APP_RESOLVE_APP_ERR | 获取应用信息失败。 | 检查bundleName和abilityName是否正确，确认目标应用已安装。 |
| ERR_ABILITY_NO_FOUND_ABILITY_BY_CALLER | 不支持通过ohos-aa启动UIExtensionAbility。 | start命令不支持启动UIExtensionAbility，请使用其他方式。 |
| ERR_ABILITY_IMPLICIT_START_ABILITY_FAIL | 隐式启动未找到匹配应用。 | 确保隐式启动参数配置正确，且匹配的HAP包已安装。 |
| ERR_APP_CLONE_INDEX_INVALID | appCloneIndex参数无效。 | 确认sandboxCloneIndex参数值是否合法（取值范围：2000-3000）。 |
| ERR_UNLOCK_SCREEN_FAILED_IN_DEVELOPER_MODE | 开发者模式下解锁屏幕失败。 | 解锁屏幕后重新尝试。 |
| ERR_APP_CONTROLLED | 目标应用被管控。 | 检查目标应用是否被管控，如开发证书过期、应用市场管控等。 |
| ERR_STATIC_CFG_PERMISSION | 指定进程权限校验失败。 | 确认是否已申请`ohos.permission.CUSTOM_SANDBOX`权限。 |
| ERR_INNER_ERR_START | 内部错误。 | 系统内部错误，尝试重启设备或稍后重试。 |

### 示例代码

- 显式启动应用：

    ```bash
    ohos-aa start --bundlename com.example.myapplication --abilityname EntryAbility
    ```

- 显式启动并指定模块名：

    ```bash
    ohos-aa start --bundlename com.example.myapplication --abilityname EntryAbility --modulename entry
    ```

- 隐式启动（通过URI）：

    ```bash
    ohos-aa start --uri myscheme://www.test.com:8080/path
    ```

- 隐式启动（通过action和URI）：

    ```bash
    ohos-aa start --action ohos.want.action.viewData --uri https://www.example.com
    ```