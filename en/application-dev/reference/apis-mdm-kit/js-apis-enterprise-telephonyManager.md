# @ohos.enterprise.telephonyManager (Telephony Management)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=abc6e9ed226d79e638e4b8c63b35d1e97fc9b531 translatedAt=2026-12-09T02:01:54.525Z pushedAt=2026-12-11T01:56:13.443Z nl=1 -->

The **telephonyManager** module provides the telephony management capability.

> **NOTE**
>
> The initial APIs of this module are supported since API version 20. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> The APIs of this module can be used only in the stage model.
>
> The APIs of this module are open only to device management applications. Before calling an API, you must activate the application. For details, see [MDM Kit Development Guide](../../mdm/mdm-kit-guide.md).
>
> Global common restriction policies are provided by restrictions. To globally disable calls, see [@ohos.enterprise.restrictions (Restriction Policies)](js-apis-enterprise-restrictions.md).

## Modules to Import

```ts
import { telephonyManager } from '@kit.MDMKit';
```

## telephonyManager.setSimDisabled

setSimDisabled(admin: Want, slotId: number): void

Disables the SIM card in the specified slot. After being disabled, the SIM card in the specified slot cannot be used for making or receiving calls, sending or receiving SMSs, or accessing the internet. For example, an enterprise device administrator can disable the SIM card when an employee leaves the company or a device is lost, preventing unauthorized use. This is applicable in scenarios where enterprises need to restrict employee devices' communication capabilities, such as preventing SIM card misuse after employee departure or device loss, thereby ensuring enterprise communication security and cost control.

> **NOTE**
>
> In the multi-MDM application scenario, the [Strict Control](../../mdm/mdm-kit-multi-mdm.md#rule-1-security-first) rule is followed.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name      | Type                                                   | Mandatory| Description                                                        |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| slotId | number                     | Yes  | Slot ID. Currently, only single-slot and dual-slot devices are supported. The value can be **0** or **1**, where **0** indicates slot 1 and **1** indicates slot 2.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the ID of the slot to be disabled.
  let slotId: number = 0;
  // Disable the SIM card in the specified slot.
  telephonyManager.setSimDisabled(wantTemp, slotId);
  console.info(`Succeeded in setting slotId: ${slotId} disabled.`);
} catch (err) {
  console.error(`Failed to set slotId disabled. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.setSimEnabled

setSimEnabled(admin: Want, slotId: number): void

Enables the SIM card in a specified slot. After it has been disabled with **setSimDisabled**, the card must be turned back on manually in **Settings** > **Mobile network** > **SIM management**, as this **setSimEnabled** API cannot re-enable it directly.

> **NOTE**
>
> In the multi-MDM application scenario, the [Strict Control](../../mdm/mdm-kit-multi-mdm.md#rule-1-security-first) rule is followed.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name      | Type                                                   | Mandatory| Description                                                        |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| slotId | number                     | Yes  |Slot ID. Currently, only single-slot and dual-slot devices are supported. The value can be **0** or **1**, where **0** indicates slot 1 and **1** indicates slot 2. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the ID of the slot to be enabled.
  let slotId: number = 0;
  // Enable the SIM card in the specified slot.
  telephonyManager.setSimEnabled(wantTemp, slotId);
  console.info(`Succeeded in setting slotId: ${slotId} enabled.`);
} catch (err) {
  console.error(`Failed to set slotId enabled. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.isSimDisabled

isSimDisabled(admin: Want, slotId: number): boolean

Checks whether the SIM card in a specified slot is disabled. This API is applicable in scenarios where enterprise administrators need to check whether the SIM card disablement policy has taken effect. It helps administrators confirm the policy enforcement status and ensure that call control policies are correctly implemented.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                  |
| ------ | ------------------------------------------------------- | ---- | -------------------------------------- |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| slotId | number                     | Yes  |Slot ID. Currently, only single-slot and dual-slot devices are supported. The value can be **0** or **1**, where **0** indicates slot 1 and **1** indicates slot 2. |

**Return value**

| Type                              | Description                     |
| ---------------------------------- | ------------------------- |
| boolean | A Boolean value indicating the SIM card status in the specified slot. The value **true** means the SIM card in the specified slot is disabled; the value **false** means the opposite.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the ID of the slot to be queried.
  let slotId: number = 0;
  // Check whether the SIM card in the specified slot is disabled.
  let result: boolean = telephonyManager.isSimDisabled(wantTemp, slotId);
  console.info(`Succeeded in querying slotId: ${slotId} is disabled or not, result: ${result}`);
} catch (err) {
  console.error(`Failed to query sim is disabled or not. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.addOutgoingCallPolicyNumbers

addOutgoingCallPolicyNumbers(admin: Want, policy: adminManager.Policy, numbers: Array\<string>): void

Adds the trustlist or blocklist for outgoing calls. If no list is set, all numbers can make outgoing calls. Once a list is added, only numbers on the list are allowed (or blocked) from making outgoing calls. For example, an enterprise can restrict employees to calling only customer service hotlines, or prohibit them from calling specific numbers.

A policy conflict is reported when this API is called in the following scenarios:

1. The device's call capability has been disabled via [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated), using this API to add an outgoing call trustlist or blocklist will return error code 203. To resolve the conflict, enable the call capability via [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated).
2. If an outgoing call blocklist has been set via this API, using this API again to add an outgoing call trustlist will return error code 9200010. To resolve the conflict, remove the previously set blocklist via the [removeOutgoingCallPolicyNumbers](#telephonymanagerremoveoutgoingcallpolicynumbers) API.
3. If an outgoing call trustlist has been set via this API, using this API again to add an outgoing call blocklist will return error code 9200010. To resolve the conflict, remove the previously set trustlist via the [removeOutgoingCallPolicyNumbers](#telephonymanagerremoveoutgoingcallpolicynumbers) API.


> **NOTE**
>
> In the multi-MDM application scenario, the [Merge](../../mdm/mdm-kit-multi-mdm.md#rule-4-policy-merging) rule is followed.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name   | Type                                                   | Mandatory| Description                                  |
| --------- | ------------------------------------------------------- | ---- | -------------------------------------- |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes  | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist.  |
| numbers | Array\<string>    | Yes  | List of phone numbers. Currently, only full number matching is supported. The total length of the array must not exceed 1,000. For example, if there are already 100 numbers in the current trustlist array, this API supports adding up to 900 more numbers. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200010  | A conflict policy has been configured.                       |
| 9200012  | Parameter verification failed.                       |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { adminManager, telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the policy type to blocklist.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Set the call numbers to be added to the blocklist.
  let numbers: Array<string> = [
    // Replace the value as required.
    "13112345678"
  ];
  // Add the outgoing call blocklist.
  telephonyManager.addOutgoingCallPolicyNumbers(wantTemp, policy, numbers);
  console.info('Succeeded in adding outgoing call policy.');
} catch (err) {
  console.error(`Failed to add outgoing call policy. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.removeOutgoingCallPolicyNumbers

removeOutgoingCallPolicyNumbers(admin: Want, policy: adminManager.Policy, numbers: Array\<string>): void

Removes the trustlist or blocklist for outgoing calls. If the list is not set, the removal fails. For example, an enterprise can use this API when removing call restrictions and restoring normal call permissions for employees.

A policy conflict is reported when this API is called in the following scenario:

If the device's call capability has been disabled via the [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated) API, using this API to remove an outgoing call trustlist or blocklist will return error code 203. To resolve the conflict, enable the call capability via [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated).


> **NOTE**
>
> In the multi-MDM application scenario, the [Merge](../../mdm/mdm-kit-multi-mdm.md#rule-4-policy-merging) rule is followed.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                  |
| ------ | ------------------------------------------------------- | ---- | -------------------------------------- |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes  | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist.  |
| numbers | Array\<string>    | Yes  | List of call numbers to remove. The total length of the array must not exceed 1,000. |


**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.                       |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { adminManager, telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the policy type to blocklist.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Set the call numbers to be removed from the blocklist.
  let numbers: Array<string> = [
    // Replace the value as required.
    "13112345678"
  ];
  // Remove specified numbers from the outgoing call blocklist.
  telephonyManager.removeOutgoingCallPolicyNumbers(wantTemp, policy, numbers);
  console.info('Succeeded in removing outgoing call policy.');
} catch (err) {
  console.error(`Failed to remove outgoing call policy. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.getOutgoingCallPolicyNumbers

getOutgoingCallPolicyNumbers(admin: Want, policy: adminManager.Policy): Array\<string>

Obtains the trustlist or blocklist for outgoing calls.

This API queries the policy set by the corresponding enterprise device management application by passing in a Want. To query the policy that actually takes effect, use the [telephonyManager.getOutgoingCallPolicyNumbers](#telephonymanagergetoutgoingcallpolicynumbers-1) API.

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name    | Type                                                   | Mandatory| Description                                                        |
| ---------- | ------------------------------------ | ---- | ------------------------------------------------------------ |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes   | Enterprise device management extension component. The Want must contain the abilityName of the enterprise device management extension capability and the bundleName of the host application.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes   | Policy for allowing or blocking the list. BLOCK_LIST indicates a blocklist, and TRUST_LIST indicates a trustlist.  |


**Return value**

| Type                                    | Description                   |
| ---------------------------------------- | ----------------------- |
| Array\<string> | An array of numbers in the outgoing call blocklist or trustlist. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| Error Code ID | Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { adminManager, telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace it based on the actual situation.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the policy type to the deny list.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Obtain the call outgoing deny list.
  let numbers: Array<string> = telephonyManager.getOutgoingCallPolicyNumbers(wantTemp, policy);
  console.info(`Succeeded in getting outgoing call policy. result: ${JSON.stringify(numbers)}`);
} catch (err) {
  console.error(`Failed to get outgoing call policy. Code: ${err.code}, message: ${err.message}`);
}
```


## telephonyManager.getOutgoingCallPolicyNumbers

getOutgoingCallPolicyNumbers(admin: Want | null, policy: adminManager.Policy): Array\<string>

Obtains the trustlist or blocklist for outgoing calls.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name    | Type                                                   | Mandatory| Description                                                        |
| ---------- | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) \| null | Yes   | Enterprise Device Management Extension component. The Want must contain the abilityName of the Enterprise Device Management Extension capability and the bundleName of the host application.<br>When multiple MDM applications exist on the device, passing Want queries the policy set by the corresponding Enterprise Device Management application, and passing null queries the policy that actually takes effect.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes  | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist. |

**Return value**

| Type                                    | Description                   |
| ---------------------------------------- | ----------------------- |
| Array\<string> | An array of numbers in the outgoing call blocklist or trustlist.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { adminManager, telephonyManager } from '@kit.MDMKit';

try {
  // Set the policy type to blocklist.
  // Replace the parameters based on the actual situation.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Obtain the outgoing call blocklist.
  let numbers: Array<string> = telephonyManager.getOutgoingCallPolicyNumbers(null, policy);
  console.info(`Succeeded in getting outgoing call policy. result: ${JSON.stringify(numbers)}`);
} catch (err) {
  console.error(`Failed to get outgoing call policy. Code: ${err.code}, message: ${err.message}`);
}
```
## telephonyManager.addIncomingCallPolicyNumbers

addIncomingCallPolicyNumbers(admin: Want, policy: adminManager.Policy, numbers: Array\<string>): void

Adds the trustlist or blocklist for incoming calls. If no list is set, all numbers can make incoming calls. Once a list is added, only numbers on the list are allowed (or blocked) from making incoming calls. For example, an enterprise can restrict employees to answering only calls from customers, or prohibit them from answering harassment calls.

A policy conflict is reported when this API is called in the following scenarios:

1. The device's call capability has been disabled via [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated), using this API to add an incoming call trustlist or blocklist will return error code 203. To resolve the conflict, enable the call capability via [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated).
2. If an incoming call blocklist has been set via this API, using this API again to add an incoming call trustlist will return error code 9200010. To resolve the conflict, remove the previously set blocklist via the [removeIncomingCallPolicyNumbers](#telephonymanagerremoveincomingcallpolicynumbers) API.
3. If an incoming call trustlist has been set via this API, using this API again to add an incoming call blocklist will return error code 9200010. To resolve the conflict, remove the previously set trustlist via the [removeIncomingCallPolicyNumbers](#telephonymanagerremoveincomingcallpolicynumbers) API.

> **NOTE**
>
> In a multi-MDM application scenario, the [Merge](../../mdm/mdm-kit-multi-mdm.md#rule-4-policy-merging) rule applies.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name   | Type                                                   | Mandatory| Description                                  |
| --------- | ------------------------------------------------------- | ---- | -------------------------------------- |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes  | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist.  |
| numbers | Array\<string>    | Yes  | List of phone numbers. Currently, only full number matching is supported. The total length of the array must not exceed 1,000. For example, if there are already 100 numbers in the current trustlist array, this API supports adding up to 900 more numbers. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200010  | A conflict policy has been configured.                       |
| 9200012  | Parameter verification failed.                       |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { adminManager, telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the policy type to blocklist.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Set the call numbers to be added to the blocklist.
  let numbers: Array<string> = [
    // Replace the value as required.
    "13112345678"
  ];
  // Add the incoming call blocklist.
  telephonyManager.addIncomingCallPolicyNumbers(wantTemp, policy, numbers);
  console.info('Succeeded in adding incoming call policy.');
} catch (err) {
  console.error(`Failed to add incoming call policy. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.removeIncomingCallPolicyNumbers

removeIncomingCallPolicyNumbers(admin: Want, policy: adminManager.Policy, numbers: Array\<string>): void

Removes the trustlist or blocklist for incoming calls. If the list is not set, the removal fails. For example, an enterprise can use this API when lifting incoming call restrictions and restoring employees' normal answering permissions.

A policy conflict is reported when this API is called in the following scenario:

1. If the device's call capability has been disabled via the [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated) API, using this API to remove an incoming call trustlist or blocklist will return error code 203. To resolve the conflict, enable the call capability via [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated).


> **NOTE**
>
> In a multi-MDM application scenario, the [Merge](../../mdm/mdm-kit-multi-mdm.md#rule-4-policy-merging) rule applies.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                  |
| ------ | ------------------------------------------------------- | ---- | -------------------------------------- |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes  | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist.  |
| numbers | Array\<string>    | Yes  | List of call numbers to remove. The total length of the array must not exceed 1,000.  |


**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.                       |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { adminManager, telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the policy type to blocklist.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Set the call numbers to be removed from the blocklist.
  let numbers: Array<string> = [
    // Replace the value as required.
    "13112345678"
  ];
  // Remove specified numbers from the incoming call blocklist.
  telephonyManager.removeIncomingCallPolicyNumbers(wantTemp, policy, numbers);
  console.info('Succeeded in removing incoming call policy.');
} catch (err) {
  console.error(`Failed to remove incoming call policy. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.getIncomingCallPolicyNumbers

getIncomingCallPolicyNumbers(admin: Want, policy: adminManager.Policy): Array\<string>

Obtains the trustlist or blocklist for incoming calls.

This API queries the policy set by the corresponding enterprise device management application by passing in a Want. To query the policy that actually takes effect, use the [telephonyManager.getIncomingCallPolicyNumbers](#telephonymanagergetincomingcallpolicynumbers-1) API.

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences:** This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction:** This API can be used only in the Stage model.

**Parameters**

| Name     | Type                                                    | Mandatory | Description                                                         |
| ---------- | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes   | Enterprise Device Management Extension component. The Want must contain the abilityName of the Enterprise Device Management Extension capability and the bundleName of the host application.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes   | Policy for allowing or blocking the list. BLOCK_LIST indicates a blocklist, and TRUST_LIST indicates an allowlist.   |


**Return value**

| Type                                     | Description                    |
| ---------------------------------------- | ----------------------- |
| Array\<string> | Array of numbers in the incoming call blocklist or allowlist. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| Error Code ID | Error Message                                                     |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { adminManager, telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace it based on the actual situation.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Set the policy type to the deny list.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Obtain the call incoming deny list.
  let numbers: Array<string> = telephonyManager.getIncomingCallPolicyNumbers(wantTemp, policy);
  console.info(`Succeeded in getting incoming call policy. result: ${JSON.stringify(numbers)}`);
} catch (err) {
  console.error(`Failed to get incoming call policy. Code: ${err.code}, message: ${err.message}`);
}
```


## telephonyManager.getIncomingCallPolicyNumbers

getIncomingCallPolicyNumbers(admin: Want | null, policy: adminManager.Policy): Array\<string>

Obtains the trustlist or blocklist for incoming calls.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name    | Type                                                   | Mandatory| Description                                                        |
| ---------- | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) \| null | Yes   | Enterprise Device Management Extension component. The Want must contain the abilityName of the Enterprise Device Management Extension Capability and the bundleName of the Host Application.<br>When multiple MDM applications exist on the device, passing Want queries the policy set by the corresponding Enterprise Device Management application, and passing null queries the policy that actually takes effect.|
| policy | [adminManager.Policy](js-apis-enterprise-adminManager.md#policy20)    | Yes  | Policy for trustlist or blocklist. **BLOCK_LIST** indicates a blocklist, and **TRUST_LIST** indicates a trustlist.  |

**Return value**

| Type                                    | Description                   |
| ---------------------------------------- | ----------------------- |
| Array\<string> | An array of numbers in the incoming call blocklist or trustlist.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { adminManager, telephonyManager } from '@kit.MDMKit';

try {
  // Set the policy type to blocklist.
  // Replace the parameters based on the actual situation.
  let policy: adminManager.Policy = adminManager.Policy.BLOCK_LIST;
  // Obtain the incoming call blocklist.
  let numbers: Array<string> = telephonyManager.getIncomingCallPolicyNumbers(null, policy);
  console.info(`Succeeded in getting incoming call policy. result: ${JSON.stringify(numbers)}`);
} catch (err) {
  console.error(`Failed to get incoming call policy. Code: ${err.code}, message: ${err.message}`);
}
```
## telephonyManager.hangupCalling<sup>23+</sup>

hangupCalling(admin: Want): void

Ends the current call. Only carrier calls are supported, excluding MeeTime calls. For example, an enterprise device administrator can forcibly hang up a non-compliant call that an employee is currently on in enterprise security management scenarios.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name      | Type                                                   | Mandatory| Description                                                        |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
try {
  // Hang up the current call.
  telephonyManager.hangupCalling(wantTemp);
} catch (err) {
  console.error(`Failed to hang up calling. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.activeSim

activeSim(admin: Want, slotId: number): void

Enables the SIM card in the specified card slot. After the SIM card is enabled, the SIM card menu item is turned on. This API applies to the scenario where a SIM card has been inserted into the device but not yet enabled. You can use this API to enable the SIM card without requiring the user to enable it manually. After the SIM card is enabled, it can be used for communication. To call this API successfully, a SIM card must be inserted and airplane mode must be turned off.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name      | Type                                                   | Mandatory| Description                                                        |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| slotId | number                     | Yes  | Slot ID. Currently, only single-slot and dual-slot devices are supported. The value can be **0** or **1**, where **0** indicates slot 1 and **1** indicates slot 2.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed. |
| 9201017  | SIM card activation or deactivation failed. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
// Set the ID of the slot to be activated.
let slotId: number = 0;
try {
  // Activate the SIM card in the specified slot.
  telephonyManager.activeSim(wantTemp, slotId);
  console.info(`success in activating SIM card on slot ${slotId}`);
} catch (err) {
  console.error(`Failed to activate SIM on slot ${slotId}. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.deactiveSim

deactiveSim(admin: Want, slotId: number): void

Disables the SIM card in the specified card slot. After the SIM card is disabled, the SIM card menu item is turned off, and the SIM card in this card slot cannot be used to make or receive calls, send or receive SMS messages, or access the Internet. For example, an enterprise can temporarily disable a SIM card while an employee is on leave or during device maintenance. To call this API successfully, a SIM card must be inserted and airplane mode must be turned off.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name      | Type                                                   | Mandatory| Description                                                        |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| slotId | number                     | Yes  | Slot ID. Currently, only single-slot and dual-slot devices are supported. The value can be **0** or **1**, where **0** indicates slot 1 and **1** indicates slot 2.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed. |
| 9201017  | SIM card activation or deactivation failed. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
// Set the ID of the slot to be deactivated.
let slotId: number = 0;
try {
  // Deactivate the SIM card in the specified slot.
  telephonyManager.deactiveSim(wantTemp, slotId);
  console.info(`success in deactivating SIM card on slot ${slotId}`);
} catch (err) {
  console.error(`Failed to deactivate SIM on slot ${slotId}. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.setDefaultData

setDefaultData(admin: Want, slotId: number): void

Sets the SIM card in the specified slot as the default data SIM card. The device will use the data connection from the SIM card in that slot for internet access. For example, in dual-SIM device management scenarios, an enterprise can specify a default data SIM card for employee devices to centrally manage data usage. To successfully call this API, the SIM card must be inserted and airplane mode must be turned off.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name      | Type                                                   | Mandatory| Description                                                        |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| slotId | number                     | Yes  | Slot ID. Currently, only single-slot and dual-slot devices are supported. The value can be **0** or **1**, where **0** indicates slot 1 and **1** indicates slot 2.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed. |
| 9201020  | Failed to set the default data SIM card. The airplane mode is enabled or no SIM card is inserted. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
// Set the slot ID of the SIM card to be used as the default data SIM card.
let slotId: number = 0;
try {
  // Sets the specified slot as the default data SIM.
  telephonyManager.setDefaultData(wantTemp, slotId);
  console.info(`success in setting default data SIM ID on slot ${slotId}`);
} catch (err) {
  console.error(`Failed to set default data on slot ${slotId}. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.getDefaultData

getDefaultData(admin: Want): number

Obtains the slot ID of the SIM card currently used as the default data SIM card on the device. For example, an enterprise device administrator can query the current default data SIM during device management for data usage control or data card configuration switching. If no SIM card is inserted or the device is in airplane mode, the API returns the slot ID of the last used data SIM card. If the device has never had a default data SIM set, the API returns **0**, indicating slot 1.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_TELEPHONY

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name      | Type                                                   | Mandatory| Description                                                        |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin        | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|

**Return value**

| Type                              | Description                     |
| ---------------------------------- | ------------------------- |
| number | Slot ID. Currently, only single-slot and dual-slot devices are supported. The value can be **0** or **1**, where **0** indicates slot 1 and **1** indicates slot 2.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { Want } from '@kit.AbilityKit';
import { telephonyManager } from '@kit.MDMKit';

let wantTemp: Want = {
  // Replace the values as required.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};
let slotId: number = 0;
try {
  // Obtain the slot ID of the SIM card currently used as the default data SIM card.
  slotId = telephonyManager.getDefaultData(wantTemp);
  console.info(`success in getting default data SIM ID on slot ${slotId}`);
} catch (err) {
  console.error(`Failed to get default data on slot ${slotId}. Code: ${err.code}, message: ${err.message}`);
}
```

## telephonyManager.getCallLogs
 
getCallLogs(queryConfig: TelephonyQueryConfig): Promise\<Array\<CallLogInfo\>\>
 
Queries call logs based on the specified time range and phone number. An enterprise MDM application can read device call logs through this API for auditing. This API supports filtered queries by time range and number. The query time range cannot exceed 31 days, and suffix matching is currently supported. A maximum of 5000 call log entries are retained, and the earliest records are automatically deleted when the limit is exceeded. This API uses a promise to return the result asynchronously.

> **NOTE**
>
> Before accessing and using this capability, you need to inform users of the types of personal information collected in the privacy policy (call logs and phone numbers), information such as purpose of use and privacy policy link, and obtain user consent or other legal basis.
> The call logs queried by this API are sensitive user data. When call logs are queried for the first time, the system will send sensitive content access notification to the device user to inform users that the enterprise device management application is querying call logs. It is recommended that enterprise administrators inform end users in advance.

**Since:** 26.1.0
 
**Required permissions:** ohos.permission.ENTERPRISE_READ_CALL_LOG
 
**System capability:** SystemCapability.Customization.EnterpriseDeviceManager
 
**Model restriction:** This API can be used only in the stage model.
 
**Parameters**
 
| Name       | Type                                            | Mandatory | Description                                                         |
| ------------ | ----------------------------------------------- | ---- | ------------------------------------------------------------ |
| queryConfig  | [TelephonyQueryConfig](#telephonyqueryconfig)   | Yes   | Query configuration, including the time range and phone number. If telephoneNumber is not passed or is an empty string, the records are not filtered by number, and all call logs within the time range are returned. |
 
**Return value**
 
| Type                       | Description                                   |
| -------------------------- | -------------------------------------- |
| Promise\<Array\<[CallLogInfo](#callloginfo)\>\> | Promise object that returns the call logs meeting the query conditions. |
 
**Error codes**
 
For details about the error codes, refer to [enterprise device management error code](errorcode-enterpriseDeviceManager.md) and [common error code](../errorcode-universal.md).
 
| ID | Error Message                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed. |
| 9200016  | Service timeout. |
 
**Example**
 
```ts
import { telephonyManager } from '@kit.MDMKit';
 
let queryConfig: telephonyManager.TelephonyQueryConfig = {
  startTime: Math.floor(Date.now() / 1000) - 7 * 24 * 60 * 60, // Query the call log of the last 7 days (second-level timestamp)
  endTime: Math.floor(Date.now() / 1000),
  telephoneNumber: '138xxxxxxxx' // Optional. Filter by number.
};
 
async function queryCallLogs() {
  try {
    // Asynchronously query the call log.
    let callLogs: Array<telephonyManager.CallLogInfo> = await telephonyManager.getCallLogs(queryConfig);
    console.info('Succeeded in getting call logs.');
    for (let log of callLogs) {
      console.info(`Call: number=${log.telephoneNumber}, incoming=${log.isIncoming}, slot=${log.slotId}`);
      console.info(`createTime=${log.createTime}, start=${log.startTime}, end=${log.endTime}`);
    }
  } catch (err) {
    console.error(`Failed to get call logs. Code: ${err.code}, message: ${err.message}`);
  }
}

queryCallLogs();
```

## telephonyManager.getSmsMessages

getSmsMessages(queryConfig: TelephonyQueryConfig): Promise\<Array\<SmsMessageInfo>>

Queries SMS messages based on the specified time range and phone number. Enterprise MDM applications can read device SMS content through this API for auditing, and it supports filtered queries by time range and number. If no SMS messages that meet the conditions are found, an empty array is returned. The maximum SMS query capacity is 128 MB. This API is applicable to enterprise scenarios such as auditing device SMS messages.

> **NOTE**
>
> Before accessing and using this capability, you need to inform users of the types of personal information collected (SMS content and phone number), information such as purpose of use and privacy policy link, and obtain user consent or other legal basis.
> The SMS content queried by this API is sensitive user data. When this API is called for the first time to query SMS messages, the system will send a sensitive content access notification to the device user, informing the user that the enterprise device management application is querying SMS content. It is recommended that enterprise administrators inform end users in advance.

**Since:** 26.1.0

**Requires permission:** ohos.permission.ENTERPRISE_READ_MESSAGES

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name       | Type                                                    | Mandatory | Description                                                         |
| ------------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| queryConfig  | [TelephonyQueryConfig](#telephonyqueryconfig)                                    | Yes   | Query options, including time range and phone number. The time range is from 0 to the current timestamp, in seconds.                           |

**Return value**

| Type                               | Description                      |
| ---------------------------------- | ------------------------- |
| Promise\<Array\<[SmsMessageInfo](#smsmessageinfo)>> | Promise object that returns the list of SMS messages that meet the query conditions. |

**Error codes**

For details about the following error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Common Error Codes](../errorcode-universal.md).

| ID | Error Message                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.                               |
| 9200016  | Service timeout.                                             |

**Example**

```ts
import { telephonyManager } from '@kit.MDMKit';

let queryConfig: telephonyManager.TelephonyQueryConfig = {
  startTime: Math.floor(Date.now() / 1000) - 7 * 24 * 60 * 60, // Query the SMS of the last 7 days (second-level timestamp)
  endTime: Math.floor(Date.now() / 1000),
  telephoneNumber: ''
};

telephonyManager.getSmsMessages(queryConfig).then((result) => {
  console.info(`Succeeded in getting SMS messages, result:${JSON.stringify(result)}`);
}).catch((err) => {
  console.error(`Failed to get SMS messages. Code: ${err.code}, message: ${err.message}`);
});
```

## TelephonyQueryConfig

Defines the query configuration for SMS and call logs. It provides common query parameters for call/SMS queries, including the time range and phone number. The value of startTime must be less than or equal to that of endTime. To query all records, pass in 0 for startTime and the current timestamp for endTime.

**Since:** 26.1.0

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

| Name            | Type   | Read-Only | Optional | Description                                                              |
| --------------- | ------ | ---- | ---- | ----------------------------------------------------------------- |
| startTime       | number | No   | No   | Start time of the query (timestamp in seconds), matched against the creation time of call/SMS records. |
| endTime         | number | No   | No   | End time of the query (timestamp in seconds), matched against the creation time of call/SMS records. |
| telephoneNumber | string | No   | Yes  | Phone number filter. The filter rule is suffix match. The default value is an empty string, which indicates that all records are queried.                |

## SmsMessageInfo

Provides detailed information about an SMS message, including the message content, sender/receiver information, and timestamp.

**Since:** 26.1.0

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

| Name            | Type    | Read-Only | Optional | Description                                                        |
| --------------- | ------- | ---- | ---- | ----------------------------------------------------------- |
| time            | number  | No   | No   | Time when the SMS is received or sent (timestamp, in seconds).                           |
| isSender        | boolean | No   | No   | SMS direction: **true** indicates sending, and **false** indicates receiving.             |
| telephoneNumber | string  | No   | No   | Phone number of the other party.                                              |
| content         | string  | No   | No   | SMS content. There is no length restriction on a single SMS, and the total queried SMS capacity does not exceed 128 MB.                |

## CallLogInfo
 
Call log information. Provides details of a call log, including the call duration, call direction (incoming/outgoing), timestamp, and the SIM slot used.
 
**Since:** 26.1.0
 
**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.
 
| Name              | Type    | Read-Only | Optional | Description                                                      |
| ----------------- | ------- | ---- | ---- | --------------------------------------------------------- |
| createTime        | number  | No   | No   | Time when the call log is created (timestamp, in seconds). For an incoming call, it is the time when ringing starts. For an outgoing call, it is the time when the call is dialed. |
| startTime         | number  | No   | No   | Time when the call is connected (timestamp, in seconds). The value is 0 if the call is not connected.          |
| endTime           | number  | No   | No   | Time when the call ends (timestamp, in seconds). If the call is not connected, it is the time when the call is hung up.    |
| isIncoming        | boolean | No   | No   | Call direction. **true** indicates an incoming call, and **false** indicates an outgoing call.   |
| slotId            | number  | No   | No   | SIM slot ID. 0 indicates SIM slot 1, and 1 indicates SIM slot 2.                      |
| telephoneNumber   | string  | No   | No   | Phone number of the peer.                                            |