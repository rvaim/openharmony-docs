# @ohos.userIAM.pinAuth (PIN Authentication Management) (System API)

<!--Kit: User Authentication Kit-->
<!--Subsystem: UserIAM-->
<!--Owner: @WALL_EYE-->
<!--Designer: @lichangting518-->
<!--Tester: @jane_lz-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=78ca9bfbf077e423e885a33c492805bdeed496c2 translatedAt=2026-12-17T06:20:19.125Z pushedAt=2026-12-23T01:42:53.018Z nl=1 -->

The **pinAuth** module is a component of the OpenHarmony user identity and access control management (**UserIAM**) system, dedicated to PIN authentication management. This module provides security policy APIs for system applications to configure PIN authentication.

This module applies to the following scenarios:
- A system application needs to set the PIN validity period and prompt the user to reset the password when the PIN expires.
- A system application needs to prohibit the user from deleting the PIN to ensure that the password credential always exists.
- A system application needs to set the PIN history check range to restrict the user from repeating any of the most recent historical PINs when modifying the PIN.
- A system application needs to set the PIN code complexity check policy to require that the user must meet the complexity requirements when creating or modifying the lock screen password.
- The settings screen needs to query the currently effective PIN policy and echo it.

**Since:** 26.1.0
> **NOTE**
>
> The APIs of this module are system APIs.

## Key Classes and APIs

### Key APIs

- **[PinComplexityPolicy](#pincomplexitypolicy)**: Defines the PIN code complexity check policy, which contains the complexity check regular expression and the policy description.

### Key Functions

- **[pinAuth.setPinValidityPeriod()](#pinauthsetpinvalidityperiod)**: Sets the PIN validity period.
- **[pinAuth.getPinValidityPeriod()](#pinauthgetpinvalidityperiod)**: Queries the PIN validity period.
- **[pinAuth.clearPinValidityPeriod()](#pinauthclearpinvalidityperiod)**: Clears the PIN code validity period policy.
- **[pinAuth.setPinDeletionDisabledState()](#pinauthsetpindeletiondisabledstate)**: Sets the disabled status of the PIN code deletion function.
- **[pinAuth.getPinDeletionDisabledState()](#pinauthgetpindeletiondisabledstate)**: Queries the disabled status of the PIN code deletion function.
- **[pinAuth.clearPinDeletionDisabledState()](#pinauthclearpindeletiondisabledstate)**: Clears the disabled status of the PIN code deletion function.
- **[pinAuth.setPinHistoryCheckRange()](#pinauthsetpinhistorycheckrange)**: Sets the PIN code history check range.
- **[pinAuth.getPinHistoryCheckRange()](#pinauthgetpinhistorycheckrange)**: Queries the PIN code history check range.
- **[pinAuth.clearPinHistoryCheckRange()](#pinauthclearpinhistorycheckrange)**: Clears the PIN code history check range policy.
- **[pinAuth.setPinComplexityPolicy()](#pinauthsetpincomplexitypolicy)**: Sets the PIN code complexity check policy.
- **[pinAuth.getPinComplexityPolicy()](#pinauthgetpincomplexitypolicy)**: Queries the PIN code complexity check policy.
- **[pinAuth.clearPinComplexityPolicy()](#pinauthclearpincomplexitypolicy)**: Clears the PIN code complexity check policy.

## APIs Used in Combination

The typical process of using the **pinAuth** module is as follows:

```ts
// The following is pseudocode for illustrating the call logic. It provides only step descriptions, not detailed executable code.
// 1. Set the PIN validity period (for example, 7 days).
pinAuth.setPinValidityPeriod(7 * 24 * 60 * 60 * 1000, userId);

// 2. Set the PIN code complexity check policy.
pinAuth.setPinComplexityPolicy({
  complexityReg: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\w]).{8,}$',
  policyDescription: 'The password length must be at least 8 characters, and it must contain uppercase letters, lowercase letters, digits, and special characters'
}, userId);

// 3. Prohibit user deletion of the PIN.
pinAuth.setPinDeletionDisabledState(true, userId);

// 4. Set the PIN code history check range (for example, the most recent 5 times).
pinAuth.setPinHistoryCheckRange(5, userId);

// 5. Clear the PIN code history check range policy.
pinAuth.clearPinHistoryCheckRange(userId);

// 6. Clear the PIN validity period policy.
pinAuth.clearPinValidityPeriod(userId);

// 7. Clear the disabled status of the PIN deletion function.
pinAuth.clearPinDeletionDisabledState(userId);

// 8. Clear the PIN code complexity check policy.
pinAuth.clearPinComplexityPolicy(userId);

// 9. Query the currently effective policy for echo on the settings screen.
let validityPeriod = pinAuth.getPinValidityPeriod(userId);
let deletionDisabled = pinAuth.getPinDeletionDisabledState(userId);
let historyRange = pinAuth.getPinHistoryCheckRange(userId);
let complexityPolicy = pinAuth.getPinComplexityPolicy(userId);
```

## Modules to Import

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## PinComplexityPolicy

Defines the PIN code complexity check policy and description. Used to define the complexity rules that a newly registered user or a user modifying the lock screen PIN must satisfy, and the description of the rules.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| complexityReg | string | No | No | Regular expression for the PIN code complexity check. After the policy is set successfully, the PIN code newly registered and modified by the user must match this regular expression; otherwise, the check fails. |
| policyDescription | string | No | No | Description of the PIN code complexity policy. It is used to describe the specific requirements of the complexity rules for display to users or administrators. |

## pinAuth.setPinValidityPeriod

setPinValidityPeriod(validityPeriod: number, userId?: number): void

Sets the PIN code validity period. After setting the policy, when the code expires, a security prompt is displayed to require the user to reset the PIN.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| validityPeriod | number | Yes | PIN code validity period. The valid value must be greater than 0 and less than 2 to the power of 50.<br>Unit: millisecond. |
| userId | number | No | User ID. If this parameter is not passed, the configuration is a global configuration; otherwise, it is an individual configuration for the specified user. The individual configuration takes precedence over the global configuration. If no individual configuration exists, the global configuration is used.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

// User ID. The policy takes effect for this user.
let userId: number = 100;
// PIN code validity period, in milliseconds, set to 7 days here.
let validityPeriod: number = 7 * 24 * 60 * 60 * 1000;

try {
  pinAuth.setPinValidityPeriod(validityPeriod, userId);
  console.info('set pin validity period successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinValidityPeriod

getPinValidityPeriod(userId?: number): number | undefined

Obtains the PIN code validity period. If the individual configuration of the specified user exists, return the individual configuration; otherwise, return the global configuration.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is queried; otherwise, the individual configuration of the specified user is queried. The individual configuration takes precedence over the global configuration. If no individual configuration exists, use the global configuration.<br>The value must be an integer. |

**Return value**

| Type | Description |
| ---- | ---- |
| number \| undefined | PIN code validity period. The unit is milliseconds. If neither the individual configuration nor the global configuration is set, undefined is returned. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let validityPeriod: number | undefined = pinAuth.getPinValidityPeriod(userId);
  if (validityPeriod === undefined) {
    console.info('pin validity period is not set.');
  } else {
    console.info(`pin validity period is ${validityPeriod} ms.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinValidityPeriod

clearPinValidityPeriod(userId?: number): void

Clears the PIN code validity period policy. After clearing the policy, the PIN will no longer expire.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is cleared; otherwise, clear the individual configuration of the specified user.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinValidityPeriod(userId);
  console.info('clear pin validity period successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin validity period. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.setPinDeletionDisabledState

setPinDeletionDisabledState(isDisabled: boolean, userId?: number): void

Sets the disabled status of the PIN code deletion function. After setting the policy, the user cannot delete the PIN when the function is disabled.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| isDisabled | boolean | Yes | Whether to disable the PIN code deletion function. true indicates that the PIN code deletion function is prohibited. false indicates that the PIN code deletion function is allowed. |
| userId | number | No | User ID. If this parameter is not passed, the configuration is a global configuration; otherwise, it is the individual configuration of the specified user. The individual configuration takes precedence over the global configuration. If no individual configuration exists, use the global configuration.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  // Prohibit user deletion of the PIN.
  pinAuth.setPinDeletionDisabledState(true, userId);
  console.info('set pin deletion disabled state successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinDeletionDisabledState

getPinDeletionDisabledState(userId?: number): boolean | undefined

Obtains the disabled status of the PIN code deletion function. If the individual configuration of the specified user exists, the individual configuration is returned; otherwise, the global configuration is returned.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is queried; otherwise, the individual configuration of the specified user is queried. The individual configuration takes precedence over the global configuration. If no individual configuration exists, the global configuration is used.<br>The value must be an integer. |

**Return value**

| Type | Description |
| ---- | ---- |
| boolean \| undefined | If the PIN code deletion function is disabled, return true; otherwise, return false. If neither the individual configuration nor the global configuration is set, return undefined. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let isDisabled: boolean | undefined = pinAuth.getPinDeletionDisabledState(userId);
  if (isDisabled === undefined) {
    console.info('pin deletion disabled state is not set.');
  } else {
    console.info(`pin deletion disabled state is ${isDisabled}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinDeletionDisabledState

clearPinDeletionDisabledState(userId?: number): void

Clears the disabled status of the PIN code deletion function. After clearing the policy, the user can delete the PIN again.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is cleared; otherwise, clear the individual configuration of the specified user.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinDeletionDisabledState(userId);
  console.info('clear pin deletion disabled state successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin deletion disabled state. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.setPinHistoryCheckRange

setPinHistoryCheckRange(historyRange: number, userId?: number): void

Sets the number of most recent historical PIN codes to be checked when changing the PIN. After setting the policy, the user cannot reuse the specified quantity of most recent historical PIN codes when changing the PIN.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| historyRange | number | Yes | Number of the most recent historical PINs to be checked. The value ranges from 1 to 5.<br>The value must be an integer. |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is used; otherwise, the individual configuration of the specified user is used. The individual configuration takes precedence over the global configuration. If no individual configuration exists, use the global configuration.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;
// PIN code history check range. Set to 5 indicates that the user cannot reuse the most recent 5 historical PIN codes when modifying the PIN.
let historyRange: number = 5;

try {
  pinAuth.setPinHistoryCheckRange(historyRange, userId);
  console.info('set pin history check range successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinHistoryCheckRange

getPinHistoryCheckRange(userId?: number): number | undefined

Obtains the number of most recent historical PIN codes to be checked when changing the PIN. If the individual configuration of the specified user exists, the individual configuration is returned; otherwise, the global configuration is returned.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is queried; otherwise, the individual configuration of the specified user is queried. The individual configuration takes precedence over the global configuration. If no individual configuration exists, the global configuration is used.<br>The value must be an integer. |

**Return value**

| Type | Description |
| ---- | ---- |
| number \| undefined | Number of most recent history PINs to be checked. If neither the individual configuration nor the global configuration is set, undefined is returned. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let historyRange: number | undefined = pinAuth.getPinHistoryCheckRange(userId);
  if (historyRange === undefined) {
    console.info('pin history check range is not set.');
  } else {
    console.info(`pin history check range is ${historyRange}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinHistoryCheckRange

clearPinHistoryCheckRange(userId?: number): void

Clears the PIN code history check range policy. After clearing the policy, the user can reuse any historical PIN code when changing the PIN.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is cleared; otherwise, clear the individual configuration of the specified user.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinHistoryCheckRange(userId);
  console.info('clear pin history check range successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin history check range. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.setPinComplexityPolicy

setPinComplexityPolicy(policy: PinComplexityPolicy, userId?: number): void

Sets the PIN code complexity check policy and description information. After setting the policy, the PIN codes newly registered and modified by the user must match the specified complexity regular expression.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| policy | [PinComplexityPolicy](#pincomplexitypolicy) | Yes | PIN code complexity check policy and description. The complexityReg and policyDescription in policy cannot be empty. |
| userId | number | No | User ID. If this parameter is not passed, the configuration is a global configuration; otherwise, it is the individual configuration of the specified user. The individual configuration takes precedence over the global configuration. If no individual configuration exists, use the global configuration.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;
let policy: pinAuth.PinComplexityPolicy = {
  complexityReg: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\w]).{8,}$',
  policyDescription: 'The password length must be at least 8 characters, and it must contain uppercase letters, lowercase letters, digits, and special characters'
};

try {
  pinAuth.setPinComplexityPolicy(policy, userId);
  console.info('set pin complexity policy successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to set pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.getPinComplexityPolicy

getPinComplexityPolicy(userId?: number): PinComplexityPolicy | undefined

Obtains the PIN code complexity check policy and description. If an individual configuration for the specified user exists, the individual configuration is returned; otherwise, the global configuration is returned.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is queried; otherwise, the individual configuration of the specified user is queried. The individual configuration takes precedence over the global configuration. If no individual configuration exists, use the global configuration.<br>The value must be an integer. |

**Return value**

| Type | Description |
| ---- | ---- |
| [PinComplexityPolicy](#pincomplexitypolicy) \| undefined | PIN code complexity check policy and description. If neither the individual configuration nor the global configuration is set, undefined is returned. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  let policy: pinAuth.PinComplexityPolicy | undefined = pinAuth.getPinComplexityPolicy(userId);
  if (policy === undefined) {
    console.info('pin complexity policy is not set.');
  } else {
    console.info(`pin complexity policy is ${policy.complexityReg}, description: ${policy.policyDescription}.`);
  }
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to get pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```

## pinAuth.clearPinComplexityPolicy

clearPinComplexityPolicy(userId?: number): void

Clears the PIN code complexity check policy. After clearing the policy, the PIN code complexity check will no longer be performed.

**Since:** 26.1.0

**Required permissions**: ohos.permission.USE_USER_ACCESS_MANAGER

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| userId | number | No | User ID. If this parameter is not passed, the global configuration is cleared; otherwise, the individual configuration of the specified user is cleared.<br>The value must be an integer. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | ------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500008 | The parameter is out of range. |

**Example**

```ts
import { pinAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userId: number = 100;

try {
  pinAuth.clearPinComplexityPolicy(userId);
  console.info('clear pin complexity policy successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to clear pin complexity policy. Code: ${err.code}, message: ${err.message}`);
}
```
