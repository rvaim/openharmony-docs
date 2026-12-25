# Interface (WebDevicePermissionQuery)
<!--Kit: ArkWeb-->
<!--Subsystem: Web-->
<!--Owner: @zhang-yinglie-->
<!--Designer: @handyohos-->
<!--Tester: @ghiker-->
<!--Adviser: @HelloShuo-->

WebDevicePermissionQuery是ArkWeb需要获取完整设备权限配置时使用的查询对象，适用于网页侧发起设备权限请求、应用需要全量定制并统一管理设备权限配置的场景。应用通过本对象的方法返回完整的设备权限配置，全量覆盖ArkWeb当前持有的设备权限配置。

> **说明：**
>
> - 本模块首批接口从API版本26.1.0开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 本Interface首批接口从API版本26.1.0开始支持。
>
> - 应用必须在收到查询后调用本对象的[reply](#reply)或[cancel](#cancel)之一结束本次查询；若均不调用，网页侧的设备权限请求将一直挂起，可能导致页面冻结等异常行为。
>
> - 示例效果请以真机运行为准。

## 导入模块

```ts
import { webview } from '@kit.ArkWeb';
```

## reply

reply(config: Array\<WebDevicePermissionConfig\>): void

返回完整的设备权限配置，全量覆盖ArkWeb当前持有的设备权限配置。与cancel互斥，仅首次调用生效：调用后本次查询结束，后续调用将被忽略。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| config | Array\<[WebDevicePermissionConfig](./arkts-apis-webview-i.md#webdevicepermissionconfig)\> | 是 | 完整的设备权限配置，传入后全量覆盖ArkWeb当前持有的设备权限配置。<br>数组最大长度与[WebHardwareType](./arkts-apis-webview-e.md#webhardwaretype)的枚举数量一致。 |

**示例：**

请参考[onQueryDevicePermission](./arkts-apis-webview-WebDevicePermissionDelegate.md#onquerydevicepermission)的示例，其中包含本接口的调用逻辑。

## cancel

cancel(): void

取消本次查询。与reply互斥，仅首次调用生效：调用后本次查询结束，后续调用将被忽略。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**示例：**

请参考[onQueryDevicePermission](./arkts-apis-webview-WebDevicePermissionDelegate.md#onquerydevicepermission)。
