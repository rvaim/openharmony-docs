# @ohos.net.policy (Network Policy Management)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=ededcdbe6cfe24bf986a081e3232ed6ff3f72bd7 translatedAt=2026-12-15T12:07:29.337Z pushedAt=2026-12-16T07:52:36.388Z nl=1 -->

The **policy** module provides APIs for managing network policies, which allow you to use firewall technology to control and manage the data traffic used.

> **NOTE**
>
> The initial APIs of this module are supported since API version 10. Updates will be marked with a superscript to indicate their earliest API version.


## Modules to Import

```ts
import { policy } from '@kit.NetworkKit';
```

## NetBearType

type NetBearType = connection.NetBearType

Defines the network type.

**System capability**: SystemCapability.Communication.NetManager.Core

| Type  | Description                                                        |
| ------ | ------------------------------------------------------------ |
| [connection.NetBearType](./js-apis-net-connection.md#netbeartype) | Network type.|

## policy.showAppNetPolicySettings<sup>22+</sup>

showAppNetPolicySettings(context: Context): Promise\<void>

Sets whether the current application can connect to the Wi-Fi or cellular network. You can call this API to open the network access settings page of the current application and set the network access permission of the application. This API uses a promise to return the result.

**System capability**: SystemCapability.Communication.NetManager.Core

**Model restriction**: This API can be used only in the stage model.

**Device behavior difference**: This API can be called normally on Phone and Tablet devices, but does not take effect on other devices.


**Parameters**

| **Name**| Type  | **Mandatory**| Description          |
| ------ | ------ | ---- | -------------- |
| context    | [Context](../apis-ability-kit/js-apis-inner-application-context.md) | Yes  | Application context of the stage model. (Only **UIAbilityContext** and **ExtensionContext** are supported.)|

**Return value**

| Type                                                   | Description                         |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<void>  |Promise that returns no value.|

**Example:**

>**NOTE** 
>
>In the sample code provided in this topic, **this.context** is used to obtain **UIAbilityContext**, where **this** indicates a UIAbility instance inherited from **UIAbility**. To use **UIAbilityContext** APIs on pages, see [Obtaining the Context of UIAbility](../../application-models/uiability-usage.md#obtaining-the-context-of-uiability).

<!--code_no_check-->
```ts
import { policy } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';

let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
policy.showAppNetPolicySettings(context).then(() => {
    console.info("showAppNetPolicySettings success");
}).catch(() => {
    console.error("showAppNetPolicySettings failed");
    }
)
```

## policy.getNetAccessPolicy

getNetAccessPolicy(): Promise\<NetAccessPolicy>

Queries the network access policy of an application (whether cellular or Wi-Fi network access is allowed). You can check the policy by choosing **Settings** > **Mobile network** > **Manage data usage** > **Network access**. This API uses a promise to return the result.

**Since**: 26.0.0

**System capability**: SystemCapability.Communication.NetManager.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type                                                   | Description                         |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<[NetAccessPolicy](#netaccesspolicy)>  |Promise used to return the network access policy of the application itself.|

**Error codes**:

For details about the error codes, see [Policy Management Error Codes](errorcode-net-policy.md).

| Error Code| Message                                    |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error, such as nullptr.    |


**Example:**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

policy.getNetAccessPolicy().then((policyInfo: policy.NetAccessPolicy) => {
  console.info(`getNetAccessPolicy success. WiFi: ${policyInfo.allowWiFi}, Cellular: ${policyInfo.allowCellular}`);
}).catch((err: BusinessError) => {
  console.error(`getNetAccessPolicy fail. error info: ${err.code} - ${err.message}`);
});
```

## policy.setAppNetAccessPolicy

setAppNetAccessPolicy(policy: NetAccessPolicy): Promise\<void>

Sets the network access policy of this application (whether to allow the use of Wi-Fi and cellular network access). This API uses a promise to return the result asynchronously.

> **NOTE**
>
> - This policy takes effect in superposition with user settings: if the user has forbidden this application from using the network of the corresponding type in the settings, this application cannot use this network regardless of the setting of this API.
> - This policy is stored only in the memory and does not modify the network access policy in the user settings. It becomes invalid after the application process exits.
> - A successful call to this API does not mean that the policy actually takes effect. The actually effective policy can be queried through [getAppNetAccessPolicy](#policygetappnetaccesspolicy).

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Core

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ------------------------- |
| policy | [NetAccessPolicy](#netaccesspolicy) | Yes | Network access policy to set. |

**Return value**

| Type | Description |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<void>  |Promise that returns no value.|

**Error codes**

For details about the error codes, see [Network Policy Management Error Codes](errorcode-net-policy.md).

| ID | Error Message                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |

**Example**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let policyInfo: policy.NetAccessPolicy = { allowWiFi: true, allowCellular: false };
policy.setAppNetAccessPolicy(policyInfo).then(() => {
  console.info("setAppNetAccessPolicy success");
}).catch((err: BusinessError) => {
  console.error(`setAppNetAccessPolicy fail. error info: ${err.code} - ${err.message}`);
});
```

## policy.getAppNetAccessPolicy

getAppNetAccessPolicy(): Promise\<NetAccessPolicy>

Queries the actually effective network access policy of this application (the superposition of user settings and the application's own settings). This API uses a promise to return the result.

> **NOTE**
>
> - The actually effective policy is the superposition of user settings and the application's own settings: this application can use the network of the corresponding type only when both allow it.
> - If the user has not configured any settings and this application has not called [setAppNetAccessPolicy](#policysetappnetaccesspolicy), the network of the corresponding type is allowed to be used by default.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Core

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type | Description |
| ------------------------------------------------------- | ----------------------------- |
| Promise\<[NetAccessPolicy](#netaccesspolicy)>  |Promise object, which returns the actually effective network access policy of this application.|

**Error codes**

For details about the error codes, see [Network Policy Management Error Codes](errorcode-net-policy.md).

| ID | Error Message                                     |
| --------- | -------------------------------------------- |
| 2100002   | Failed to connect to the service.            |
| 2100003   | System internal error.                       |

**Example**
```ts
import { policy } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

policy.getAppNetAccessPolicy().then((policyInfo: policy.NetAccessPolicy) => {
  console.info(`getAppNetAccessPolicy success. WiFi: ${policyInfo.allowWiFi}, Cellular: ${policyInfo.allowCellular}`);
}).catch((err: BusinessError) => {
  console.error(`getAppNetAccessPolicy fail. error info: ${err.code} - ${err.message}`);
});
```

## NetAccessPolicy

Defines the network access policy information.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Communication.NetManager.Core

| Name| Type  | Read-Only| Optional| Description|
| ------ | ------ | --- |---|------------------------- |
| allowWiFi    | boolean | No| No|Whether to allow Internet access over Wi-Fi.<br>**true**: yes;<br>**false**: no.|
| allowCellular  | boolean | No| No|Whether to allow Internet access over the cellular network.<br>**true**: yes.<br>**false**: no.|