# Interface (WebDevicePermissionRequest)
<!--Kit: ArkWeb-->
<!--Subsystem: Web-->
<!--Owner: @zhang-yinglie-->
<!--Designer: @handyohos-->
<!--Tester: @ghiker-->
<!--Adviser: @HelloShuo-->

WebDevicePermissionRequest表示来自ArkWeb的设备权限选择请求。应用可调用本对象的方法提交用户的选择结果：通过select授权用户选择的设备，或通过cancel取消本次请求。

应用必须在收到请求后调用本对象的[select](#select)或[cancel](#cancel)之一提交结果；若均不调用，网页侧的设备权限请求将一直挂起，可能导致页面冻结等异常行为。

> **说明：**
>
> - 本模块首批接口从API版本26.1.0开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 本Interface首批接口从API版本26.1.0开始支持。
>
> - 示例效果请以真机运行为准。

## 导入模块

```ts
import { webview } from '@kit.ArkWeb';
```

## getRequestInfo

getRequestInfo(): WebDevicePermissionRequestInfo

获取本次设备权限请求的基本信息。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| [WebDevicePermissionRequestInfo](./arkts-apis-webview-i.md#webdevicepermissionrequestinfo) | 本次设备权限请求的基本信息。 |

## getRequestId

getRequestId(): string

获取本次唯一的请求ID，用于匹配后续设备列表更新。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| string | 唯一请求ID。最大长度为63。 |

## getDeviceList

getDeviceList(): Array&lt;WebDeviceIdentifier&gt;

获取本次请求可授权的设备列表。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Array<[WebDeviceIdentifier](./arkts-apis-webview-i.md#webdeviceidentifier)> | 可授权的设备列表。数组最大长度为256；无可用设备时返回空数组。 |

## select

select(device: WebDeviceIdentifier): void

授权用户选择的设备。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| device | [WebDeviceIdentifier](./arkts-apis-webview-i.md#webdeviceidentifier) | 是 | 用户选择的设备。 |

## cancel

cancel(): void

取消本次权限请求，表示用户未选择设备即关闭了选择器。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**示例：**

请参考[onDeviceSelect](./arkts-apis-webview-WebDevicePermissionDelegate.md#ondeviceselect)。
