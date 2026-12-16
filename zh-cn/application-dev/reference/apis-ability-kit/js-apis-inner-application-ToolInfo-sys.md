# ToolInfo (CLI工具信息)(系统接口)
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @littlejerry1-->
<!--Designer: @ccllee1-->
<!--Tester: @dsz2025-->
<!--Adviser: @HelloCrease-->

ToolInfo用于描述系统命令行工具（CLI）的基本信息，包括工具名称、版本、描述、可执行路径、输入输出模式等。

**起始版本：** 26.0.0

> **说明：**
>
> 当前页面仅包含本模块的系统接口，其他公开接口参见[ToolInfo (CLI工具信息)](js-apis-inner-application-ToolInfo.md)。

## 导入模块

```ts
import { ToolInfo, SubCommandInfo } from '@kit.AbilityKit';
```

## ToolInfo

描述CLI工具的基本信息。在公开接口[ToolInfo](js-apis-inner-application-ToolInfo.md#toolinfo)的基础上，新增以下系统接口字段。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

| 名称              | 类型    | 只读 | 可选 | 说明                                                         |
| ----------------- | ------- | ---- | ---- | ------------------------------------------------------------ |
| isLongRunningHint | boolean | 是   | 是   | 标识当前工具是否为长时工具，默认为false。<br>注意：本字段仅作为状态声明，不会改变execTool的超时行为。<br>**起始版本：** 26.1.0 |
| cancelable        | boolean | 是   | 是   | 标识当前工具是否支持通过cancelSession进行协作式取消，默认为false。true表示可接收取消信号，false表示不支持接收取消信号。<br>**起始版本：** 26.1.0 |

## SubCommandInfo

描述CLI工具子命令的信息。在公开接口[SubCommandInfo](js-apis-inner-application-ToolInfo.md#subcommandinfo)的基础上，新增以下系统接口字段。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

| 名称              | 类型    | 只读 | 可选 | 说明                                                         |
| ----------------- | ------- | ---- | ---- | ------------------------------------------------------------ |
| isLongRunningHint | boolean | 是   | 是   | 标识当前子命令是否为长时命令，默认为false。<br>注意：本字段仅作为状态声明，不会改变execTool的超时行为。<br>**起始版本：** 26.1.0 |
| cancelable        | boolean | 是   | 是   | 标识当前子命令是否支持通过cancelSession进行协作式取消，默认为false。true表示可接收取消信号，false表示不支持接收取消信号。<br>**起始版本：** 26.1.0 |
