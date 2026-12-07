# @ohos.enterprise.virtualManager (Virtual Device Management)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->

The **virtualManager** module provides virtual device management capabilities, including adding, removing, and querying application running blocklists by account.

**Use cases**: This module is applicable to enterprise device management scenarios. Enterprise administrators can maintain application running blocklists to prevent non-enterprise or unauthorized applications from running, and can query or remove existing entries.

**Since:** 26.1.0

> **NOTE**
>
> The APIs of this module can be used only in the stage model.
>
> The APIs of this module can be called only by a device administrator application that is enabled. For details, see [MDM Kit Development](../../mdm/mdm-kit-guide.md).

## Modules to Import

```ts
import { virtualManager } from '@kit.MDMKit';
```

## virtualManager.addDisallowedRunningApps

addDisallowedRunningApps(packageNames: Array\<string>, accountId: number): void

Adds applications to the running blocklist. After being added, applications in the blocklist cannot run. For example, an enterprise can add non-enterprise or unauthorized applications to the running blocklist to prevent them from running on enterprise devices.

**Since:** 26.1.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ---- | ---- | --------- | ----------- |
| packageNames | Array\<string> | Yes | Names of the applications to be added to the running blocklist. |
| accountId | number | Yes | User account ID. The value must be greater than or equal to 0. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -- | ------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**Example**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp']; // Replace it with the actual application bundle name.
let accountId = 100; // Replace it with the actual account ID.
try {
  virtualManager.addDisallowedRunningApps(packageNames, accountId);
  console.info('Succeeded in adding the application to the running blocklist.');
} catch (err) {
  console.error(`Failed to add the application to the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.removeDisallowedRunningApps

removeDisallowedRunningApps(packageNames: Array\<string>, accountId: number): void

Removes applications from the running blocklist. After being removed, applications can run normally. For example, an enterprise can remove applications that no longer need to be blocked from the running blocklist.

**Since:** 26.1.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ---- | ---- | --------- | ----------- |
| packageNames | Array\<string> | Yes | Names of the applications to be removed from the running blocklist. |
| accountId | number | Yes | User account ID. The value must be greater than or equal to 0. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -- | ------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**Example**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp']; // Replace it with the actual application bundle name.
let accountId = 100; // Replace it with the actual account ID.
try {
  virtualManager.removeDisallowedRunningApps(packageNames, accountId);
  console.info('Succeeded in removing the application from the running blocklist.');
} catch (err) {
  console.error(`Failed to remove the application from the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.getDisallowedRunningApps

getDisallowedRunningApps(accountId: number, queryPolicy?: common.QueryPolicy): Array\<string>

Obtains the applications in the running blocklist.

**Since:** 26.1.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ---- | ---- | --------- | ----------- |
| accountId | number | Yes | User account ID. The value must be greater than or equal to 0. |
| queryPolicy | [common.QueryPolicy](./js-apis-enterprise-common.md#querypolicy) | No | Query policy. |

**Return value**

| Type | Description |
| ---- | ----------- |
| Array\<string> | Names of the applications in the running blocklist. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -- | ------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |

**Example**

```ts
import { virtualManager } from '@kit.MDMKit';

let accountId = 100; // Replace it with the actual account ID.
try {
  let apps: Array<string> = virtualManager.getDisallowedRunningApps(accountId);
  console.info(`Succeeded in getting the running blocklist. Applications: ${JSON.stringify(apps)}`);
} catch (err) {
  console.error(`Failed to get the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```
