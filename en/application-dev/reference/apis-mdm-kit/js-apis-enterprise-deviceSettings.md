# @ohos.enterprise.deviceSettings (Device Settings Management)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=e4d1218a16451ba02bb900954bc5f995e3395a9e translatedAt=2026-12-09T01:37:34.639Z pushedAt=2026-12-11T01:56:05.523Z nl=1 -->

This module provides enterprise device settings capabilities, including setting and obtaining the device screen-off time, system time, power policy, Eye Comfort mode, default input method, wallpaper, and hidden setting items.

> **NOTE**
>
> The initial APIs of this module are supported since API version 12. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> The APIs of this module can be used only in the stage model.
>
> The APIs of this module can be called only by a device administrator application that is enabled. For details, see [MDM Kit Development](../../mdm/mdm-kit-guide.md).

## Modules to Import

```ts
import { deviceSettings } from '@kit.MDMKit';
```

## deviceSettings.setValue

setValue(admin: Want, item: string, value: string): void

Sets the device policy.

> **NOTE**
>
> In scenarios with multiple MDM applications, follow the [configuration](../../mdm/mdm-kit-multi-mdm.md#rule-3-latest-configuration-precedence) rules.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

<!--Table: 10%; 10%; 10%; 70%-->
| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| item   | string                                                  | Yes  | Type of the policy to set.<br>- **screenOff**: device screen-off policy. For PCs/2-in-1 devices, the device power policy can be set for both battery and power modes.<br>- **dateTime**: system time settings.<br>- **powerPolicy**: device power policy. This capability is supported only on PCs/2-in-1 devices. After the policy is set, the **Settings** > **Power & battery** screen is not refreshed. The settings do not take effect on phones or tablets.<br>For PCs/2-in-1 devices, the device power policy can be set only for battery supply. When the sleep delay policy upon device screen-off due to timeout is set, the sleep action takes effect after the sleep time shown in the **Settings** > **Power & battery** screen, followed by an additional **delayTime**.<br>- **eyeComfort**: eye comfort mode. This parameter is supported since API version 23. This mode can only be enabled all day or disabled.<br>- **defaultInputMethod**: default input method. This parameter is supported since API version 23.|
| value  | string                                                  | Yes  | Policy type value.<br>If **item** is **screenOff**, **value** is the screen-off time, in ms. It is recommended that **value** be consistent with the options in the drop-down list box on the settings page. Passing **-1** to set the screen to never turn off is supported only on PCs/2‑in‑1 devices. This value does not take effect on other device types.<br>If **item** is **dateTime**, **value** is the system time to set, in ms.<br>If **item** is **powerPolicy**, **value** is a JSON string in {"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}} format.<br>**powerScene** indicates the power policy scenario. The following values are supported:<br>- **0**: screen-off due to timeout.<br>**powerPolicyAction** indicates the sleep action policy scenario. The following values are supported:<br>- **0**: No action is performed.<br>- **1**: enter sleep mode automatically.<br>- **2**: forcibly enter sleep mode.<br>- **3**: enter sleep mode. This policy does not take effect currently.<br>- **4**: power off.<br>**delayTime** indicates the delay time (unit: ms). The value cannot be **30000**. Other values are allowed.<br>If **item** is **eyeComfort**, **value** is a string indicating the status of the eye comfort mode.<br>- **on**: The eye comfort mode is enabled all day.<br>- **off**: The eye comfort mode is disabled.<br>If **item** is **defaultInputMethod**, **value** is a string indicating the name of the input method application bundle.<br>- You can use [getCurrentInputMethod](../apis-ime-kit/js-apis-inputmethod.md#inputmethodgetcurrentinputmethod9) to obtain the current input method application bundle name.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';
import { inputMethod } from '@kit.IMEKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// Set the device screen-off time to 3 seconds.
try {
  // Replace with actual values.
  deviceSettings.setValue(wantTemp, 'screenOff', '3000');
  console.info(`Succeeded in setting screen off time.`);
} catch (err) {
  console.error(`Failed to set screen off time. Code: ${err.code}, message: ${err.message}`);
}

// Set the system time. The value is the system time to set (unit: millisecond).
try {
  // Replace it with the actual value.
  deviceSettings.setValue(wantTemp, 'dateTime', '1698768000000');
  console.info(`Succeeded in setting date time.`);
} catch (err) {
  console.error(`Failed to set date time. Code: ${err.code}, message: ${err.message}`);
}

// Set the device power policy. The device automatically enters sleep after the screen turns off upon timeout, with a delay of 60000 milliseconds. (This capability is supported only on PC/2-in-1 devices.)
try {
  // Replace it with the actual value.
  let powerPolicyString: string = JSON.stringify({
    powerPolicyAction: 1,
    delayTime: 60000
  });
  let value: string = JSON.stringify({
    powerScene: 0,
    powerPolicy: powerPolicyString
  });
  deviceSettings.setValue(wantTemp, 'powerPolicy', value);
  console.info(`Succeeded in setting power policy.`);
} catch (err) {
  console.error(`Failed to set power policy. Code: ${err.code}, message: ${err.message}`);
}

// Set Eye Comfort Mode to be enabled all day. The value can be set to on or off.
try {
  // Replace it with the actual value.
  deviceSettings.setValue(wantTemp, 'eyeComfort', 'on');
  console.info(`Succeeded in setting eye comfort.`);
} catch (err) {
  console.error(`Failed to set eye comfort. Code: ${err.code}, message: ${err.message}`);
}

// Set the default input method. The value is the bundle name of the input method application.
try {
  // Replace it with the actual value.
  let currentInputMethod: inputMethod.InputMethodProperty = inputMethod.getCurrentInputMethod();
  deviceSettings.setValue(wantTemp, 'defaultInputMethod', currentInputMethod.name);
  console.info(`Succeeded in setting default input method.`);
} catch (err) {
  console.error(`Failed to set default input method. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getValue

getValue(admin: Want, item: string): string

Obtains a device setting policy.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| item   | string                                                  | Yes  | Type of the policy to set.<br>- **screenOff**: device screen-off policy. For PCs/2-in-1 devices, the screen-off policy for battery supply can be queried.<br>- **powerPolicy**: device power policy, which takes effect only for PCs/2-in-1 devices. Only the power policy for battery supply can be queried.<br>- **eyeComfort**: eye comfort mode. This parameter is supported since API version 23.|

**Return value**

| Type  | Description                                                        |
| ------ | ------------------------------------------------------------ |
| string | Policy type value.<br/>When **item** is **screenOff**, returns the screen-off time of the device (in milliseconds). For PCs/2-in-1 devices, returns the screen-off time of the device on battery power (in milliseconds).<br/>When **item** is **powerPolicy**, returns the power policy. For PCs/2-in-1 devices, returns the power policy of the device on battery power, in the JSON string format: {"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}. powerScene indicates the power policy scenario; **delayTime** indicates the delay time (in milliseconds); **powerPolicyAction** indicates the sleep policy.<br/>Power policy scenario:<br/>- 0: Timeout scenario.<br/>Sleep policy:<br/>- 0: No action.<br/>- 1: Automatically enter sleep.<br/>- 2: Forcibly enter sleep.<br/>- 3: Enter hibernation. This policy is not effective yet.<br/>- 4: Power off.<br/>When **item** is **eyeComfort**, the return value is a string indicating the Eye Comfort Mode switch state.<br/>- **on**: Eye Comfort Mode is enabled all day.<br/>- **off**: Eye Comfort Mode is disabled.<br/>- **unknown**: other modes. |

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// Obtain the screen-off time of the device, and return the screen-off time of the device (unit: millisecond).
try {
  // Replace parameters with actual values.
  let result: string = deviceSettings.getValue(wantTemp, 'screenOff');
  console.info(`Succeeded in getting screen off time, result : ${result}`);
} catch (err) {
  console.error(`Failed to get screen off time. Code: ${err.code}, message: ${err.message}`);
}

// Obtain the power policy of the device (supported only on PC/2-in-1 devices), and return the JSON string {"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}.
try {
  // Replace the parameters based on the actual situation.
  let result: string = deviceSettings.getValue(wantTemp, 'powerPolicy');
  console.info(`Succeeded in getting power policy, result : ${result}`);
} catch (err) {
  console.error(`Failed to get power policy. Code: ${err.code}, message: ${err.message}`);
}

// Obtain the switch state of Eye Comfort Mode. The return value is on, off, or unknown.
try {
  // Replace the parameters based on the actual situation.
  let result: string = deviceSettings.getValue(wantTemp, 'eyeComfort');
  console.info(`Succeeded in getting eye comfort, result : ${result}`);
} catch (err) {
  console.error(`Failed to get eye comfort. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setHomeWallpaper<sup>20+</sup>

setHomeWallpaper(admin: Want, fd: number): Promise&lt;void&gt;

Sets the home screen wallpaper. Foldable devices support setting only a single-screen wallpaper. This API uses a promise to return the result.

> **NOTE**
>
> In scenarios with multiple MDM applications, follow the [configuration](../../mdm/mdm-kit-multi-mdm.md#rule-3-latest-configuration-precedence) rules.

**Required permissions**: ohos.permission.ENTERPRISE_SET_WALLPAPER

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the Stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| fd     | number                                                  | Yes  | File descriptor of the image to be set as the home screen wallpaper. The file descriptor of an image in the application's sandbox directory can be obtained via the file.fs.[openSync](../apis-core-file-kit/js-apis-file-fs.md#fileioopensync) API. The size of the wallpaper image must not exceed 100 MB.|

**Return value**

| Type                  | Description                     |
| --------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. An error object is thrown when the home screen wallpaper fails to be set.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.                               |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |

**Example**

<!--code_no_check-->
```ts
import { deviceSettings } from '@kit.MDMKit';
import { common, Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// Obtain the context from the component and ensure that the return value of this.getUIContext().getHostContext() is UIAbilityContext.
const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
// Replace parameters with actual values.
let filename: string = "homewallpaper.jpg";
let filePath: string = context.filesDir + '/' + filename;
let fd: number = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE).fd;
deviceSettings.setHomeWallpaper(wantTemp, fd).then(() => {
  console.info('Succeeded in setting home wallpaper');
}).catch((err: BusinessError) => {
  console.error(`Failed to set home wallpaper. Code: ${err.code}, message: ${err.message}`);
}).finally(() => {
  fileIo.closeSync(fd);
});
```
## deviceSettings.setUnlockWallpaper<sup>20+</sup>

setUnlockWallpaper(admin: Want, fd: number): Promise&lt;void&gt;

Sets the lock screen wallpaper. Foldable devices support setting only a single-screen wallpaper. This API uses a promise to return the result. Enterprise device administrator applications can use this API to uniformly set the lock screen wallpaper for enterprise devices for scenarios such as corporate image display or security control.

> **NOTE**
>
> In scenarios with multiple MDM applications, follow the [configuration](../../mdm/mdm-kit-multi-mdm.md#rule-3-latest-configuration-precedence) rules.

**Required permissions**: ohos.permission.ENTERPRISE_SET_WALLPAPER

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the Stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| fd     | number                                                  | Yes  | File descriptor of the image to be set as the lock screen wallpaper. The file descriptor of an image in the application's sandbox directory can be obtained via the file.fs.[openSync](../apis-core-file-kit/js-apis-file-fs.md#fileioopensync) API. The size of the wallpaper image must not exceed 100 MB.|

**Return value**

| Type                  | Description                     |
| --------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. An error object is thrown when the lock screen wallpaper fails to be set.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.                               |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |

**Example**

<!--code_no_check-->
```ts
import { deviceSettings } from '@kit.MDMKit';
import { common, Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

// Obtain the context from the component and ensure that the return value of this.getUIContext().getHostContext() is UIAbilityContext.
const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
// Replace parameters with actual values.
let filename: string = "lockwallpaper.jpg";
let filePath: string = context.filesDir + '/' + filename;
let fd: number = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE).fd;
deviceSettings.setUnlockWallpaper(wantTemp, fd).then(() => {
  console.info('Succeeded in setting lock wallpaper');
}).catch((err: BusinessError) => {
  console.error(`Failed to set lock wallpaper. Code: ${err.code}, message: ${err.message}`);
}).finally(() => {
  fileIo.closeSync(fd);
});
```

## deviceSettings.setValueForAccount<sup>24+</sup>

setValueForAccount(admin: Want, item: SettingsItem, accountId: number, value: string): void

Sets the device policy for a specified user. This API allows you to set a specific parameter for a given user, such as setting the device name for user 100.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| item   | [SettingsItem](#settingsitem24)                                                  | Yes  | Type of the policy to set.|
| accountId | number                                                 | Yes  | User ID, which must be greater than or equal to 0.<br>**accountId** can be obtained via APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1).                      |
| value  | string                                                  | Yes  | Policy type value.<br>When **item** is set to [SettingsItem.DEVICE_NAME](#settingsitem24), **value** indicates the device name, which is a character string. The string length ranges from 1 to 100. Only the device name of the current user can be set. If the device name of another user is set, error code 9200012 is returned.<br>When **item** is set to [SettingsItem.FLOATING_NAVIGATION](#settingsitem24), this API can be called properly on phones and tablets but returns error code 801 on other devices. Only the three-button navigation of the current user can be set. Setting other users' three-button navigation does not take effect. The **value** parameter indicates the three-button navigation switch state.<br>- **'0'**: Three-button navigation is enabled. (If the Kiosk mode has been entered via [enterKioskMode](../apis-ability-kit/js-apis-app-ability-kioskManager.md#kioskmanagerenterkioskmode), the display of three-button navigation requires that the bottom gesture is enabled. Specifically, three-button navigation is displayed only when both the three-button navigation switch and the bottom gesture switch are enabled. The bottom gesture can be enabled or disabled using the [applicationManager.setKioskFeatures](./js-apis-enterprise-applicationManager.md#applicationmanagersetkioskfeatures20) API.)<br>- **'1'**: Three-button navigation is disabled.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  // Replace with actual values.
  let accountId = 100;
  let deviceName: string = "deviceName";
  deviceSettings.setValueForAccount(wantTemp, deviceSettings.SettingsItem.DEVICE_NAME, accountId, deviceName);
  console.info('Succeeded in setting device name.');
} catch (err) {
  console.error(`Failed to set device name. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getValueForAccount<sup>24+</sup>

getValueForAccount(admin: Want, item: SettingsItem, accountId: number): string

Obtains the device policy of a specified user. This API allows you to obtain a specific parameter of a given user, such as obtaining the device name of user 100.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| item   | [SettingsItem](#settingsitem24)                         | Yes  | Type of the policy to set. The following policy types are supported: **DEVICE_NAME** (device name) and **FLOATING_NAVIGATION** (three-button navigation).|
| accountId | number                                                 | Yes  | User ID, which must be greater than or equal to 0.<br>**accountId** can be obtained via APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1). |

**Return value**

| Type  | Description                                                        |
| ------ | ------------------------------------------------------------ |
| string | Policy type value.<br/>When item is [SettingsItem.DEVICE_NAME](#settingsitem24), the device name of the current user is returned. Querying the device name of a non-current user returns error code 9200012. <br/>When **item** is [SettingsItem.FLOATING_NAVIGATION](#settingsitem24), the three-key navigation switch state of the specified user is returned. This feature can be called normally in phones and tablets, and error code 801 is returned in other devices.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  // Replace with actual values.
  let accountId = 100;
  let result: string = deviceSettings.getValueForAccount(wantTemp, deviceSettings.SettingsItem.DEVICE_NAME, accountId);
  console.info(`Succeeded in getting device name, result : ${result}`);
} catch (err) {
  console.error(`Failed to get device name. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.addHiddenSettingsMenu<sup>24+</sup>

addHiddenSettingsMenu(admin: Want, menusToHidden: Array\<SettingsMenu>): void

Adds a setting item to the hidden setting item list of the current user. Then the setting item is hidden in the current user's settings menu and cannot be found in settings search. Even if the setting item is located through some means, it cannot be opened when tapped. The settings take effect immediately after the API is called. The Settings application does not need to be restarted.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| menusToHidden | Array\<[SettingsMenu](#settingsmenu24)>          | Yes  | Hidden setting item list.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 9200016  | Service timeout. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

let menusToHidden: Array<deviceSettings.SettingsMenu> = [
  // Replace or add items as needed.
  deviceSettings.SettingsMenu.ACCOUNT_ID,
  deviceSettings.SettingsMenu.WIFI
];

try {
  deviceSettings.addHiddenSettingsMenu(wantTemp, menusToHidden);
  console.info('Succeeded in adding hidden settings menu.');
} catch (err) {
  console.error(`Failed to add hidden settings menu. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.removeHiddenSettingsMenu<sup>24+</sup>

removeHiddenSettingsMenu(admin: Want, menusToHidden: Array\<SettingsMenu>): void

Removes a setting item from the hidden setting item list of the current user. Setting items in the hidden setting item list are hidden in the current user's settings menu and cannot be found in settings search. Even if a setting item is located through some means, it cannot be opened when tapped. If the remaining hidden setting item list is empty after the removal, all setting items are displayed. The settings take effect immediately after the API is called. The Settings application does not need to be restarted.

Since API version 26.0.0, if you call [setDisallowedPolicyForAccount](./js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicyforaccount) to disable [SUPER_HUB](./js-apis-enterprise-restrictions.md#featureforaccount) and then call this API to remove SuperHub from the hidden setting item list, a policy conflict occurs and error code 9200010 is reported.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|
| menusToHidden | Array\<[SettingsMenu](#settingsmenu24)>          | Yes  | Hidden setting item list.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200010  | A conflict policy has been configured. <br>Applicable version: 26.0.0+|
| 9200012  | Parameter verification failed.  |
| 9200016  | Service timeout. |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

let menusToHidden: Array<deviceSettings.SettingsMenu> = [
  // Replace or add items as needed.
  deviceSettings.SettingsMenu.ACCOUNT_ID,
  deviceSettings.SettingsMenu.WIFI
];

try {
  deviceSettings.removeHiddenSettingsMenu(wantTemp, menusToHidden);
  console.info('Succeeded in removing hidden settings menu.');
} catch (err) {
  console.error(`Failed to remove hidden settings menu. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getHiddenSettingsMenu<sup>24+</sup>

getHiddenSettingsMenu(admin: Want): Array\<SettingsMenu>

Obtains the hidden setting item list of the current user.

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Device behavior differences**: This API can be properly called on phones and tablets. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type                                                   | Mandatory| Description                                                        |
| ------ | ------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| admin  | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.|

**Return value**

| Type                                                        | Description                |
| ------------------------------------------------------------ | -------------------- |
| Array\<[SettingsMenu](#settingsmenu24)> | Hidden setting item list.|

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
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  const rawList: Array<number> = deviceSettings.getHiddenSettingsMenu(wantTemp) as Array<number>;
  for (const item of rawList) {
    const menu: deviceSettings.SettingsMenu = item as deviceSettings.SettingsMenu;
    console.info(`Valid SettingsMenu item: ${item} -> ${menu}`);
  }
  console.info('Succeeded in getting hidden settings menu.');
} catch (err) {
  console.error(`Failed to get hidden settings menu. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setSwitchStatus

setSwitchStatus(admin: Want, key: SwitchKey, status: SwitchStatus): void

Sets the switch state. This API supports setting the state of NearLink, Bluetooth, Wi-Fi, and NFC to on or off. After the setting is complete, users can manually toggle the switch. This API also supports setting the state of Bluetooth and NFC to force enable. After the setting is complete, users cannot manually toggle the switch. If a switch has been disabled through the [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated) API, setting the state of this switch through this API throws error code 203. In this case, you need to remove the switch disabling policy through the [setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicydeprecated) API. When a device has multiple MDM applications, the switch states set by different MDM applications do not conflict, and the last configured policy takes effect. The three states, on (users can manually turn on and off), off (users can manually turn on and off), and force enable (users cannot manually turn off), can be switched freely without conflicts.

> **NOTE**
>
> In scenarios with multiple MDM applications, follow the [configuration](../../mdm/mdm-kit-multi-mdm.md#rule-3-latest-configuration-precedence) rules.

**Since**: 26.0.0

**Required permissions**: ohos.permission.ENTERPRISE_MANAGE_SETTINGS or ohos.permission.PERSONAL_MANAGE_RESTRICTIONS

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name  | Type                                          | Mandatory  | Description                                 |
| ------- | ---------------------------------------------- | ---- |------------------------------------------------------------|
| admin   | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | Yes  | EnterpriseAdminExtensionAbility. **Want** must contain the ability name of the EnterpriseAdminExtensionAbility and the bundle name of the application.  |
| key     | [SwitchKey](#switchkey)                        | Yes     | Switch name. An application that has obtained the ohos.permission.PERSONAL_MANAGE_RESTRICTIONS permission and has been activated as the built-in device administrator application via [startAdminProvision](./js-apis-enterprise-adminManager.md#adminmanagerstartadminprovision15) can use this API to set the following switches: NearLink, Bluetooth, and Wi-Fi. Attempting to set the NFC switch will result in error code 9200002.|
| status  | [SwitchStatus](#switchstatus)                  | Yes     | Switch state. An application that has obtained the ohos.permission.PERSONAL_MANAGE_RESTRICTIONS permission and has been activated as the built-in device administrator application via [startAdminProvision](./js-apis-enterprise-adminManager.md#adminmanagerstartadminprovision15) can use this API to set the following states: ON and OFF. Attempting to set the FORCE_ON state will result in error code 9200002.|

**Error codes**

For details about the error codes, see [Enterprise Device Management Error Codes](errorcode-enterpriseDeviceManager.md) and [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200012  | Parameter verification failed.  |
| 9201042  | Failed to toggle the switch state.  |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 203      | This function is prohibited by enterprise management policies. |
| 801      | Capability not supported. Failed to call the API due to limited device capabilities. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';
import { Want } from '@kit.AbilityKit';

let wantTemp: Want = {
  // Replace with actual values.
  bundleName: 'com.example.myapplication',
  abilityName: 'EnterpriseAdminAbility'
};

try {
  // Replace with actual values.
  let key: deviceSettings.SwitchKey = deviceSettings.SwitchKey.BLUETOOTH;
  let status: deviceSettings.SwitchStatus  = deviceSettings.SwitchStatus.ON;
  deviceSettings.setSwitchStatus(wantTemp, key, status);
  console.info(`Succeeded in setting switch status.`);
} catch (err) {
  console.error(`Failed to set switch status. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setValueForAccount

setValueForAccount(item: SettingsItem, accountId: number, value: string): void

Sets the device setting policy of the specified user. After setting, the device setting policy of the specified user can be queried through [getValueForAccount](#devicesettingsgetvalueforaccount).

> **NOTE**
>
> In the multi-MDM application scenario, follow the [configuration](../../mdm/mdm-kit-multi-mdm.md#rule-3-latest-configuration-precedence) rule.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| item | [SettingsItem](#settingsitem24) | Yes | Device setting policy type. |
| accountId | number | Yes | User ID. The value range is greater than or equal to 0.<br/>The accountId can be obtained through APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1). |
| value | string | Yes | Policy type value. For the value range and format corresponding to different policy items, see [SettingsItem](#settingsitem24). |

**Error codes**

For details about the following errors, see [Enterprise Device Management error codes](errorcode-enterpriseDeviceManager.md) and [universal error codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | ------------------------------------------------------------ |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200020 | Cross-user configuration is not supported. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

// Replace as required
let accountId: number = 100;

// Set the screen-off time of the specified user to 15 seconds under battery power supply scenario.
try {
  deviceSettings.setValueForAccount(deviceSettings.SettingsItem.SCREEN_OFF_DC, accountId, '15000');
  console.info('Succeeded in setting screen off time for battery power supply scenario.');
} catch (err) {
  console.error(`Failed to set screen off time for battery power supply scenario. Code: ${err.code}, message: ${err.message}`);
}

// Set the screen-off time of the specified user to 5 minutes under AC power supply scenario.
try {
  deviceSettings.setValueForAccount(deviceSettings.SettingsItem.SCREEN_OFF_AC, accountId, '300000');
  console.info('Succeeded in setting screen off time for AC power supply scenario.');
} catch (err) {
  console.error(`Failed to set screen off time for AC power supply scenario. Code: ${err.code}, message: ${err.message}`);
}

// Set the power policy of the specified user under battery power supply scenario to automatically enter sleep after timeout screen-off, with a delay time of 60000 milliseconds.
try {
  let powerPolicyValue: string = JSON.stringify({
    powerScene: 0,
    powerPolicy: {
      powerPolicyAction: 1,
      delayTime: 60000
    }
  });
  deviceSettings.setValueForAccount(deviceSettings.SettingsItem.POWER_POLICY_DC, accountId, powerPolicyValue);
  console.info('Succeeded in setting power policy for battery power supply scenario.');
} catch (err) {
  console.error(`Failed to set power policy for battery power supply scenario. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.getValueForAccount

getValueForAccount(item: SettingsItem, accountId: number): string

Obtains the device setting policy of the specified user. The device setting policy of the specified user can be set through [setValueForAccount](#devicesettingssetvalueforaccount).

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters:**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| item | [SettingsItem](#settingsitem24) | Yes | Device setting policy type. |
| accountId | number | Yes | User ID. The value range is greater than or equal to 0.<br/>**accountId** can be obtained through APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1). |

**Return value**

| Type | Description |
| ------ | ------------------------------------------------------------ |
| string | Policy type value. If the specified user has never set this policy item, the system default value is returned. For details about the return values corresponding to different policy items, see [SettingsItem](#settingsitem24). |

**Error codes**

For details about the following error codes, see [Enterprise Device Management error codes](errorcode-enterpriseDeviceManager.md) and [universal error codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | ------------------------------------------------------------ |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200020 | Cross-user configuration is not supported. |

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

// Replace it as required.
let accountId: number = 100;

// Query the screen-off time of the specified user under battery power supply scenario, and return the screen-off time (unit: milliseconds).
try {
  let result: string = deviceSettings.getValueForAccount(deviceSettings.SettingsItem.SCREEN_OFF_DC, accountId);
  console.info(`Succeeded in getting screen off time for battery power supply scenario, result: ${result}`);
} catch (err) {
  console.error(`Failed to get screen off time for battery power supply scenario. Code: ${err.code}, message: ${err.message}`);
}

// Query the power policy of the specified user under AC power supply scenario, and return the JSON string {"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}
try {
  let result: string = deviceSettings.getValueForAccount(deviceSettings.SettingsItem.POWER_POLICY_AC, accountId);
  console.info(`Succeeded in getting power policy for AC power supply scenario, result: ${result}`);
} catch (err) {
  console.error(`Failed to get power policy for AC power supply scenario. Code: ${err.code}, message: ${err.message}`);
}
```

## deviceSettings.setControlPanelRestricted

setControlPanelRestricted(restricted: boolean): Promise\<void\>

Sets whether to enable control panel icon cropping control mode. After it is enabled, the control panel displays only the switch items in the available list. If the available list is not configured, all croppable icons in the control panel are hidden. After it is disabled, the available list does not take effect. The setting takes effect immediately and no restart is required. The available list is configured through [setControlPanelTopToggleListForAccount](#devicesettingssetcontrolpaneltoptogglelistforaccount) and [setControlPanelQuickToggleListForAccount](#devicesettingssetcontrolpanelquicktogglelistforaccount). The current control state can be queried through [getControlPanelRestricted](#devicesettingsgetcontrolpanelrestricted), or the icon cropping effect can be viewed by pulling down the control panel.

> **NOTE**
>
> In multiple MDM application scenarios, the [security first](../../mdm/mdm-kit-multi-mdm.md#rule-1-security-first) rule is followed.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description|
| --- | --- | --- | --- |
| restricted | boolean | Yes | Whether to enable control panel icon cropping control mode. The value **true** indicates enabling, and **false** indicates disabling.|

**Return value**

| Type| Description|
| --- | --- |
| Promise\<void\> | Promise that returns no value.|

**Error codes**

For details about the following error codes, see [Enterprise Device Management error code](errorcode-enterpriseDeviceManager.md) and [universal error code](../errorcode-universal.md).

| ID| Error Message|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200016 | Service timeout.|

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function setControlPanelRestricted(): Promise<void> {
  try {
    await deviceSettings.setControlPanelRestricted(true);
    console.info('Succeeded in enabling the control panel restricted mode.');
  } catch (err) {
    console.error(`Failed to set the control panel restricted mode. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.getControlPanelRestricted

getControlPanelRestricted(): Promise\<boolean\>

Queries whether to enable control panel icon cropping control mode. If this policy has not been set, **false** is returned. The control mode can be set through [setControlPanelRestricted](#devicesettingssetcontrolpanelrestricted).

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Return value**

| Type | Description |
| --- | --- |
| Promise\<boolean\> | Promise used to return the result. The value **true** indicates that control is enabled, and **false** indicates that control is not enabled. |

**Error codes**

For details about the following error codes, see [Enterprise Device Management error codes](errorcode-enterpriseDeviceManager.md) and [universal error codes](../errorcode-universal.md).

| ID| Error Message|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200016 | Service timeout.|

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function getControlPanelRestricted(): Promise<void> {
  try {
    const restricted: boolean = await deviceSettings.getControlPanelRestricted();
    console.info(`Succeeded in getting the control panel restricted mode. Restricted: ${restricted}`);
  } catch (err) {
    console.error(`Failed to get the control panel restricted mode. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.setControlPanelTopToggleListForAccount

setControlPanelTopToggleListForAccount(toggleList: Array\<ControlPanelTopToggleType\>, accountId: number): Promise\<void\>

Sets the available list of switch items in the 1×2 area of the control panel, which takes effect for the specified user. When the control mode is enabled, the available list takes effect immediately after being set. When the control mode is not enabled, the available list is still saved but will not take effect. You can call [setControlPanelRestricted](#devicesettingssetcontrolpanelrestricted) to enable the control mode. You can call [getControlPanelTopToggleListForAccount](#devicesettingsgetcontrolpaneltoptogglelistforaccount) to query the configured available list.

> **NOTE**
>
> In multiple MDM application scenarios, follow the [configuration](../../mdm/mdm-kit-multi-mdm.md#rule-3-latest-configuration-precedence) rule.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| toggleList | Array\<[ControlPanelTopToggleType](#controlpaneltoptoggletype)\> | Yes | Available list of switch items in the 1×2 area. The new list overwrites the original list. An empty array indicates that all croppable icons in this area are hidden. |
| accountId | number | Yes | User ID. Value range: greater than or equal to 0.<br/>The accountId can be obtained through APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1). |

**Return value**

| Type | Description |
| --- | --- |
| Promise\<void\> | Promise that returns no value. |

**Error codes**

For details about the following error codes, see [Enterprise Device Management error codes](errorcode-enterpriseDeviceManager.md) and [universal error codes](../errorcode-universal.md).

| ID| Error Message|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200012 | Parameter verification failed.|
| 9200016 | Service timeout.|

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function setTopToggleList(): Promise<void> {
  try {
    await deviceSettings.setControlPanelTopToggleListForAccount([
      deviceSettings.ControlPanelTopToggleType.BRIGHTNESS,
      deviceSettings.ControlPanelTopToggleType.VOLUME
    ], 100);
    console.info('Succeeded in setting the control panel top toggle list.');
  } catch (err) {
    console.error(`Failed to set the control panel top toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.getControlPanelTopToggleListForAccount

getControlPanelTopToggleListForAccount(accountId: number): Promise\<Array\<ControlPanelTopToggleType\>\>

Queries the available list of switch items in the 1×2 area of the control panel of the specified user. The return value is the saved available list, which is set through [setControlPanelTopToggleListForAccount](#devicesettingssetcontrolpaneltoptogglelistforaccount).

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description|
| --- | --- | --- | --- |
| accountId | number | Yes | User ID. The value range is greater than or equal to 0.<br/>The accountId can be obtained through APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1).|

**Return value**

| Type| Description|
| --- | --- |
| Promise\<Array\<[ControlPanelTopToggleType](#controlpaneltoptoggletype)\>\> | Promise used to return the available list of switch items in the 1×2 area. An empty array indicates that no available list is configured or all croppable icons in this area are hidden.|

**Error codes**

For details about the following error codes, see [Enterprise Device Management error codes](errorcode-enterpriseDeviceManager.md) and [universal error codes](../errorcode-universal.md).

| ID| Error Message|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200016 | Service timeout.|

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function getTopToggleList(): Promise<void> {
  try {
    const topList: Array<deviceSettings.ControlPanelTopToggleType> =
      await deviceSettings.getControlPanelTopToggleListForAccount(100);
    console.info(`Succeeded in getting the control panel top toggle list. Size: ${topList.length}`);
  } catch (err) {
    console.error(`Failed to get the control panel top toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.setControlPanelQuickToggleListForAccount

setControlPanelQuickToggleListForAccount(toggleList: Array\<ControlPanelQuickToggleType\>, accountId: number): Promise\<void\>

Sets the available list of switch items in the 1×1 area of the control panel, which takes effect for the specified user. When the control mode is enabled, the available list takes effect immediately after being set. When the control mode is not enabled, the available list is still saved but will not take effect. The control mode can be enabled by calling [setControlPanelRestricted](#devicesettingssetcontrolpanelrestricted). The configured available list can be queried through [getControlPanelQuickToggleListForAccount](#devicesettingsgetcontrolpanelquicktogglelistforaccount).

> **NOTE**
>
> In multiple MDM application scenarios, follow the [configuration](../../mdm/mdm-kit-multi-mdm.md#rule-3-latest-configuration-precedence) rule.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description|
| --- | --- | --- | --- |
| toggleList | Array\<[ControlPanelQuickToggleType](#controlpanelquicktoggletype)\> | Yes | Available list of switch items in the 1×1 area. The new list overwrites the original list, and an empty array indicates that all croppable icons in this area are hidden.|
| accountId | number | Yes | User ID, with a value range greater than or equal to 0.<br/>accountId can be obtained through APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1).|

**Return value**

| Type| Description|
| --- | --- |
| Promise\<void\> | Promise that returns no value.|

**Error codes**

For details about the following error codes, see [Enterprise Device Management error codes](errorcode-enterpriseDeviceManager.md) and [universal error codes](../errorcode-universal.md).

| ID| Error Message|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200012 | Parameter verification failed.|
| 9200016 | Service timeout.|

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function setQuickToggleList(): Promise<void> {
  try {
    await deviceSettings.setControlPanelQuickToggleListForAccount([
      deviceSettings.ControlPanelQuickToggleType.FLASHLIGHT,
      deviceSettings.ControlPanelQuickToggleType.RING_MODE
    ], 100);
    console.info('Succeeded in setting the control panel quick toggle list.');
  } catch (err) {
    console.error(`Failed to set the control panel quick toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## deviceSettings.getControlPanelQuickToggleListForAccount

getControlPanelQuickToggleListForAccount(accountId: number): Promise\<Array\<ControlPanelQuickToggleType\>\>

Queries the available list of 1×1 area switch items in the control panel of the specified user. The return value is the saved available list, which is passed through [setControlPanelQuickToggleListForAccount](#devicesettingssetcontrolpanelquicktogglelistforaccount).

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SETTINGS

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description|
| --- | --- | --- | --- |
| accountId | number | Yes | User ID. Value range: greater than or equal to 0.<br/>The accountId can be obtained through APIs such as [getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1).|

**Return value**

| Type| Description|
| --- | --- |
| Promise\<Array\<[ControlPanelQuickToggleType](#controlpanelquicktoggletype)\>\> | Promise that returns the available list of 1×1 area switch items. An empty array indicates that no available list is configured or all croppable icons in this area are hidden.|

**Error codes**

For details about the following error codes, see [Enterprise Device Management error code](errorcode-enterpriseDeviceManager.md) and [universal error code](../errorcode-universal.md).

| ID| Error Message|
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API.|
| 9200001 | The application is not an administrator application of the device.|
| 9200002 | The administrator application does not have permission to manage the device.|
| 9200006 | The specified account ID is invalid.|
| 9200016 | Service timeout.|

**Example**

```ts
import { deviceSettings } from '@kit.MDMKit';

async function getQuickToggleList(): Promise<void> {
  try {
    const quickList: Array<deviceSettings.ControlPanelQuickToggleType> =
      await deviceSettings.getControlPanelQuickToggleListForAccount(100);
    console.info(`Succeeded in getting the control panel quick toggle list. Size: ${quickList.length}`);
  } catch (err) {
    console.error(`Failed to get the control panel quick toggle list. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## SettingsItem<sup>24+</sup>

Policy type.

> **NOTE**
>
> The [setValueForAccount<sup>24+</sup>](#devicesettingssetvalueforaccount24) and [getValueForAccount<sup>24+</sup>](#devicesettingsgetvalueforaccount24) APIs only support setting **SettingsItem.DEVICE_NAME** and **SettingsItem.FLOATING_NAVIGATION**. Setting other enum values returns error code 801.

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the Stage model.

| Name| Value  | Description          |
| ---- | ---- | -------------- |
| DEVICE_NAME   | 0    | Device name.|
| FLOATING_NAVIGATION   | 1   | Three-Key Navigation. |
| SCREEN_OFF_DC   | 2   | Screen-off policy under the battery power scenario, used to set or query the screen-off time of the specified user's device under the battery power scenario.<br>The value must be greater than or equal to 15000. Passing -1 indicates that the screen never turns off. Passing any other value returns error code 9200012.<br/>After the setting succeeds, the specified user's device turns off the screen according to the delivered screen-off time under the battery power scenario, and the policy takes effect immediately.<br>Desktop computers do not have battery power. Calling the API to set the screen-off and sleep delay policies does not report an error, but the settings will not take effect.<br>Supported only on PCs.<br>**Since:** 26.1.0 |
| SCREEN_OFF_AC   | 3   | Screen-off policy under the AC power supply scenario, used to set or query the screen-off time of the specified user's device under the AC power supply scenario.<br>The value must be greater than or equal to 15000. Passing -1 indicates that the screen never turns off. Passing any other value returns error code 9200012.<br/>After the setting succeeds, the specified user's device turns off the screen according to the delivered screen-off time under the AC power supply scenario, and the policy takes effect immediately.<br>Supported only on PCs.<br>**Since:** 26.1.0 |
| POWER_POLICY_DC   | 4   | Power policy under the battery power scenario, used to set or query the device power policy of the specified user's device under the battery power scenario.<br/>The device power policy is a JSON string in the format {"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}.<br>powerScene is the power policy scenario:<br>- 0: timeout screen-off scenario.<br>powerPolicyAction is the sleep action policy:<br>- 0: No action is performed.<br>- 1: Automatically enter sleep.<br>- 2: Force enter sleep.<br>- 3: Enter hibernation. This policy does not take effect temporarily.<br>- 4: Power off.<br>delayTime is the delay time (unit: millisecond). delayTime does not support being set to 30000 milliseconds. Other values are within the allowed range.<br>Desktop computers do not have battery power. Calling the API to set the screen-off and sleep delay policies does not report an error, but the settings will not take effect.<br>Supported only on PCs.<br>**Since:** 26.1.0 |
| POWER_POLICY_AC   | 5   | Power policy under the AC power supply scenario, used to set or query the device power policy of the specified user's device under the AC power supply scenario.<br/>The device power policy is a JSON string in the format {"powerScene":xx,"powerPolicy":{"powerPolicyAction":xx,"delayTime":xx}}.<br>powerScene is the power policy scenario:<br>- 0: timeout screen-off scenario.<br>powerPolicyAction is the sleep action policy:<br>- 0: no action is performed.<br>- 1: automatically enter sleep.<br>- 2: force enter sleep.<br>- 3: enter hibernation. This policy does not take effect temporarily.<br>- 4: power off.<br>delayTime is the delay time (unit: millisecond). delayTime does not support being set to 30000 milliseconds. Other values are within the allowed range.<br>Supported only on PCs.<br>**Since:** 26.1.0 |

## SettingsMenu<sup>24+</sup>

Describes the setting item list.

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the Stage model.

| Name  | Value| Description        |
| ------ | ------ | ----------- |
| ACCOUNT_ID                  | 0      | Account.|
| WIFI                        | 1      | Wi-Fi.|
| WIFI_PROXY_SETTINGS         | 2      | WLAN proxy.|
| WIFI_IP_SETTINGS            | 3      | WLAN IP.|
| BLUETOOTH                   | 4      | Bluetooth/NearLink & Bluetooth.|
| NETWORK                     | 5      | Network.|
| MOBILE_NETWORK              | 6      | Mobile network.|
| SUPER_DEVICE                | 7      | More connectivity options - Super Device.|
| MORE_CONNECTIVITY_OPTIONS   | 8      | More connectivity options.|
| HOME_SCREEN_STYLE           | 9      | Home screen & style.|
| DISPLAY_BRIGHTNESS          | 10     | Display & brightness.|
| SOUND_VIBRATION             | 11     | Sounds & vibration.|
| NOTIFICATIONS               | 12     | Notifications & status bar.|
| BIOMETRICS_PASSWORD         | 13     | Biometrics & screen lock.|
| APPS_AND_SERVICES           | 14     | Apps & services.|
| BATTERY                     | 15     | Battery.|
| STORAGE                     | 16     | Storage.|
| PRIVACY_AND_SECURITY        | 17     | Privacy & security.|
| DIGITAL_BALANCE             | 18     | Digital Balance.|
| SMART_ASSISTANT             | 19     | Smart assistant.|
| ACCESSIBILITY               | 20     | Accessibility.|
| SYSTEM                      | 21     | System.|
| ABOUT_DEVICE                | 22     | About.|
| SYSTEM_NAVIGATION           | 23     | System - system navigation.|
| LANGUAGE_REGION             | 24     | System - Language & region.|
| INPUT_METHODS               | 25     | System - Input method.|
| DATE_TIME                   | 26     | System - Date & time.|
| DATA_CLONE                  | 27     | System - Data Clone.|
| BACKUP_SETTINGS             | 28     | System - Backup & Restore.|
| RESET                       | 29     | System - Reset.|
| SUPERHUB                    | 30     | System - SuperHub.|
| USER_EXPERIENCE             | 31     | System - User Experience Improvement Program.|
| SCREEN_CAST                 | 32     | More connectivity options - ScreenCast.|
| PRINTERS_SCANNERS           | 33     | Printers & scanners.|
| MOBILE_DATA                 | 34     | Mobile network - Mobile data.|
| PERSONAL_HOTSPOT            | 35     | Mobile network - Personal hotspot.|
| SIM_MANAGEMENT              | 36     | Mobile network - SIM management.|
| AIRPLANE_MODE               | 37     | Mobile network - Airplane mode.|
| MANAGE_DATA_USAGE           | 38     | Mobile network - Management data usage.|
| VPN_SETTINGS                | 39     | Mobile network - VPN.|
| TEXT_DISPLAY_SIZE           | 40     | Display & brightness - Text & display size.|
| APP_DUPLICATOR              | 41     | System - App duplicator.|
| SEARCH                      | 42     | Search.|

## SwitchKey

Enumerates switch names.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

| Name      | Value  | Description      | Required Permission|
| ---------- | --- | -----------|----------|
| NEARLINK  | 0    | NearLink.| ohos.permission.ENTERPRISE_MANAGE_SETTINGS or ohos.permission.PERSONAL_MANAGE_RESTRICTIONS|
| BLUETOOTH | 1    | Bluetooth.| ohos.permission.ENTERPRISE_MANAGE_SETTINGS or ohos.permission.PERSONAL_MANAGE_RESTRICTIONS|
| WIFI      | 2    | Wi-Fi.| ohos.permission.ENTERPRISE_MANAGE_SETTINGS or ohos.permission.PERSONAL_MANAGE_RESTRICTIONS|
| NFC       | 3    | NFC. | ohos.permission.ENTERPRISE_MANAGE_SETTINGS |

## SwitchStatus

Enumerates switch states.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Customization.EnterpriseDeviceManager

| Name| Value  | Description     | Required Permission|
| ----| ---- | ----------|----------|
| ON  | 0    | On.| ohos.permission.ENTERPRISE_MANAGE_SETTINGS or ohos.permission.PERSONAL_MANAGE_RESTRICTIONS|
| OFF | 1    | Off.| ohos.permission.ENTERPRISE_MANAGE_SETTINGS or ohos.permission.PERSONAL_MANAGE_RESTRICTIONS|
| FORCE_ON  | 2    | Forced-on.| ohos.permission.ENTERPRISE_MANAGE_SETTINGS |

## ControlPanelTopToggleType

Enumerates the croppable switch items in the 1×2 area of the control panel.

> **NOTE**
>
> If the device does not have the corresponding capability, the setting does not take effect after being set, and the switch will not be displayed in the control panel. The list of switches actually supported by the current device can be viewed in the control panel editing menu.

**Since:** 26.1.0

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

| Name| Value| Description|
| --- | --- | --- |
| SUPER_DEVICE | 0 | Super Device. |
| BRIGHTNESS | 1 | Screen brightness. Currently only supports phones and tablet devices. |
| SCENARIO_MODE | 2 | Scenario mode. |
| VOLUME | 3 | Volume. Currently only supports phones and tablet devices. |
| VOLUME_BRIGHTNESS_SLIDER | 4 | Vertical slider for volume and brightness. Currently only supports phones and tablet devices. |
| HOTSPOT | 5 | Personal hotspot. Currently only supports phones and tablet devices. |
| MOBILE_DATA | 6 | Mobile data. Currently only supports phones and tablet devices. |
| HARMONY_SHARE | 7 | Harmony Share. Currently only supports tablet and PC/2-in-1 devices. |
| WIRELESS_CAST | 8 | Wireless projection. Currently only supports tablet and PC/2-in-1 devices. |
| KEYBOARD_MOUSE_SHARING | 9 | Keyboard and mouse sharing. Currently only supports PC/2-in-1 devices. |

## ControlPanelQuickToggleType

Enumerates the croppable switch items in the 1×1 area of the control panel.

> **NOTE**
>
> If the device does not have the corresponding capability, the setting does not take effect after being set, and the switch will not be displayed in the control panel. The list of switches actually supported by the current device can be viewed in the control panel edit menu.

**Since:** 26.1.0

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Model restriction:** This API can be used only in the stage model.

| Name| Value| Description|
| --- | --- | --- |
| FLASHLIGHT | 0 | Flashlight. Only supports phone and tablet devices. |
| RING_MODE | 1 | Ring mode. Only supports phone devices. |
| ROTATION_LOCK | 2 | Rotation lock. |
| SCAN | 3 | Scan. Only supports phone and tablet devices. |
| HARMONY_SHARE | 4 | Harmony Share. Only supports phone and tablet devices. |
| AIRPLANE_MODE | 5 | Airplane mode. |
| MOBILE_DATA | 6 | Mobile data. Only supports phone and tablet devices. |
| PERSONAL_HOTSPOT | 7 | Personal hotspot. |
| SCREENSHOT | 8 | Screenshot. |
| SCREEN_RECORDING | 9 | Screen recording. |
| WIRELESS_CAST | 10 | Wireless projection. |
| LOCATION | 11 | Location information. |
| MUSIC_RECOGNITION | 12 | Music recognition. Only supports phone and tablet devices. |
| NFC | 13 | Near-field communication (NFC). Only supports phone and tablet devices. |
| EYE_COMFORT_MODE | 14 | Eye comfort mode. |
| DARK_MODE | 15 | Dark mode. |
| SUPER_PRIVACY | 16 | Super privacy. |
| SUPER_HUB | 17 | Transfer station. Only supports phone and tablet devices. |
| POWER_SAVING_MODE | 18 | Power saving mode. |
| PERFORMANCE_MODE | 19 | Performance mode. |
| YOUTH_MODE | 20 | Youth mode. Only supports phone and tablet devices. |
| EBOOK_MODE | 21 | E-book mode. Only supports phone and tablet devices. |
| SOUND_RECORDER | 22 | Sound recorder. |
| CALCULATOR | 23 | Calculator. |
| CLOCK | 24 | Clock. |
| REMOTE_CONTROL | 25 | Remote control. Only supports phone and tablet devices. |
| CAMERA | 26 | Camera. |
| WIRELESS_REVERSE_CHARGING | 27 | Wireless reverse charging. Only supports phone and tablet devices. |
| QUICK_REMIND | 28 | Smart broadcast. Only supports phone and tablet devices. |
| CELIA_TRANSLATE | 29 | Celia Translate. |
| QUICK_NOTE | 30 | Quick note. |
| MULTI_WINDOW | 31 | Free multi-window. Only supports phone and tablet devices. |
| EXTREME_COOLING | 32 | Extreme cooling. Only supports phone and tablet devices. |
| CELIA_CAPTIONS | 33 | Celia Captions. Only supports phone and tablet devices. |
| SINGLE_HAND_MODE | 34 | One-hand mode. Only supports phone and tablet devices. |
| CELIA_MEETING | 35 | Celia Meeting. |
| EDUCATION_SPACE | 36 | Education space. Only supports tablet devices. |
| COMPUTER_MODE | 37 | PC/tablet mode. Only supports tablets and PCs/2-in-1 devices. |
| ANTI_PEEPING | 38 | Screen anti-peeping. Only supports phones and PCs/2-in-1 devices. |
| MICROPHONE | 39 | Microphone.|
| KEYBOARD_MOUSE_SHARING | 40 | Keyboard and mouse sharing. Only supports PCs/2-in-1 devices. |
| DISPLAY_MODE | 41 | Display mode. Only supports PCs/2-in-1 devices. |
| PARTIAL_SCREENSHOT | 42 | Partial screenshot. Only supports PCs/2-in-1 devices. |
| CLIPBOARD_HISTORY | 43 | Clipboard history. Only supports tablet and PCs/2-in-1 devices. |
| ECG_MEASUREMENT | 44 | ECG measurement. Currently no device supports it. |
| HEART_RATE_MEASUREMENT | 45 | Heart rate measurement. Only supports phone devices. |
| VIRTUAL_TOUCHPAD | 46 | Virtual touchpad. Only supports tablet devices. |
| SELECT_TO_SPEAK | 47 | Smart broadcast. Only supports phone and tablet devices. |
