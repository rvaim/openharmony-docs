# @ohos.enterprise.deviceInfo (Device Information Management)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=68a9bd462cad3e2f54a7cd651cbde71f232ba906 translatedAt=2026-12-09T01:32:54.175Z pushedAt=2026-12-11T01:56:03.642Z nl=1 -->

This module provides enterprise device information management capabilities and supports obtaining the device serial number, device name, SIM card information, patch information, and more. Enterprise administrators can query detailed device information through this module to implement unified management and tracking of device assets.

**Use cases:**
- Device asset management and tracking
- Enterprise device compliance check
- Device information collection and statistics
- Fault diagnosis and device identification

> **NOTE**
>
> The initial APIs of this module are supported since API version 12. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> The APIs of this module can be used only in the stage model.
>
> The APIs of this module can be called only by a device administrator application that is enabled. For details, see [MDM Kit Development](../../mdm/mdm-kit-guide.md).

## Modules to Import

```ts
import { deviceInfo } from '@kit.MDMKit';
```

## deviceInfo.getDeviceInfo

getDeviceInfo(admin: Want, label: string): string

Obtains device information.

**Required permissions**: ohos.permission.ENTERPRISE_GET_DEVICE_INFO

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | Enterprise device management extension component, which is used to specify the target application that has the device management capability. The **Want** object must contain **abilityName** (extended ability name) and **bundleName** (application bundle name) parameters.                                              |
| label  | string                                                  | Yes  | Device information label that can be obtained.<br>- **deviceName**: device name.<br>- **deviceSerial**: device serial number.<br>- **simInfo**: SIM card information.<!--RP1--><!--RP1End-->|

**Return value**

| Type  | Description                                                        |
| ------ | ------------------------------------------------------------ |
| string | Device information obtained.<br>If **label** is **simInfo**, the return value is the SIM card information in a JSON string. For example, [{"slotId": 0, "MEID": "", "IMSI": "", "ICCID": "", "IMEI": "", "NUMBER": ""}, {"slotId": 1, "MEID": "", "IMSI": "", "ICCID": "", "IMEI": "", "NUMBER": ""}], where **slotId:0** indicates card slot 1, and **slotId:1** indicates card slot 2. **NUMBER** indicates the phone number and is supported since API version 23. The value is in the E.164 international standard format (for example, +8612345678901) that contains the country code.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200007 | The system ability works abnormally. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**Example**

```ts
import { deviceInfo } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  // Replace with actual values.
  let result: string = deviceInfo.getDeviceInfo(wantTemp, 'deviceName');
  console.info(`Succeeded in getting device name, result : ${result}`);
} catch (err) {
  console.error(`Failed to get device name. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceInfo.getPatchInfo

getPatchInfo(): Promise&lt;Array&lt;PatchInfo&gt;&gt;

Obtains device patch information. After this API is called, the system returns a list of information about the patches installed on the device, including the patch name, the device system account used for patch installation, the patch installation time, and the patch description. If no patch is installed on the device, an empty array is returned. This API uses a promise to return the result.

**Since:** 26.1.0

**Requires permission:** ohos.permission.ENTERPRISE_GET_DEVICE_INFO

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| ---- | ---- |
| Promise&lt;Array&lt;[PatchInfo](#patchinfo)&gt;&gt; | Promise used to return the array of device patch information. |

**Error code**

For details about the following error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200016  | Service timeout.                                             |

**Example**

```ts
import { deviceInfo } from '@kit.MDMKit';
import { BusinessError } from '@kit.BasicServicesKit';

deviceInfo.getPatchInfo().then((data: Array<deviceInfo.PatchInfo>) => {
  console.info(`Succeeded in getting patch info, result : ${JSON.stringify(data)}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to get patch info. Code: ${err.code}, message: ${err.message}`);
});
```

## PatchInfo

Describes the device patch information.

**Since:** 26.1.0

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

| Name        | Type                                     | Read-Only | Optional | Description       |
| ----------- | ---------------------------------------- | ---- | ---- | ---------- |
| name        | string                                   | No   | No   | Patch name. |
| accountName | string                                   | No   | No   | Username of the device system account used by the patch installation program. The naming format is subject to the account that actually exists on the device. |
| installTime | number                                   | No   | No   | Patch installation timestamp (Unix timestamp), which indicates the number of milliseconds elapsed since 1970-01-01 00:00:00 UTC, in milliseconds. |
| description | [PatchDescription](#patchdescription) | No   | No   | Patch description. |

## PatchDescription

Describes the patch information.

**Since:** 26.1.0

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

| Name    | Type                                                    | Read-Only | Optional | Description         |
| ------- | ------------------------------------------------------- | --------- | -------- | ------------------- |
| headers | Array&lt;string&gt;                                     | No        | No       | Headers. |
| bodies  | Array&lt;[PatchDescriptionBody](#patchdescriptionbody)&gt; | No        | No       | Body items. |

## PatchDescriptionBody

Defines the patch description body item.

**Since:** 26.1.0

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

| Name     | Type          | Read-Only | Optional | Description           |
| -------- | ------------- | ---- | ---- | -------------- |
| title    | string        | No   | No   | Title of the description body. |
| contents | Array&lt;string&gt; | No   | No   | Content of the description body. |
