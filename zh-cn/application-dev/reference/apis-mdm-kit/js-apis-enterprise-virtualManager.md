# @ohos.enterprise.virtualManager (虚拟服务管理)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->

本模块对设备上的特定虚拟服务提供管控能力。当前提供应用的安装允许名单、安装禁止名单、卸载禁止名单、运行禁止名单能力，并支持安装指定的企业应用。

本模块接口仅对设备管理应用开放，且调用接口前需激活设备管理应用，具体请参考[MDM Kit开发指南](../../mdm/mdm-kit-guide.md)。

**起始版本：** 26.1.0

## 导入模块

```ts
import { virtualManager } from '@kit.MDMKit';
```

## virtualManager.addDisallowedUninstallApps

addDisallowedUninstallApps(packageNames: Array\<string\>, accountId: number): void

将应用添加至指定用户的应用卸载禁止名单。添加后，名单立即生效，名单中的应用无法被卸载。例如，企业可将必要的企业应用添加至卸载禁止名单，防止其被误卸载，保障企业设备管理的安全。

可通过[getDisallowedUninstallApps()](#virtualmanagergetdisalloweduninstallapps)查询当前卸载禁止名单，通过[removeDisallowedUninstallApps()](#virtualmanagerremovedisalloweduninstallapps)将应用从禁止名单中移除。

> **说明：**
>
> 单个用户下的名单总数不能超过200，该数量限制不区分MDM应用，即所有MDM应用为同一用户添加的名单总和的最大限制为200个。例如：若MDM应用A已为用户A添加150个应用，则MDM应用B最多还能通过本接口为用户A添加50个应用。
>
> 在多个MDM应用场景下，遵循[合并](../../mdm/mdm-kit-multi-mdm.md#规则4合并)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名       | 类型                | 必填 | 说明                                                         |
| ------------ | ------------------- | ---- | ------------------------------------------------------------ |
| packageNames | Array\<string\>     | 是   | 待添加至禁止名单的应用包名数组。<br>取值范围：单次数组长度最大为200。 |
| accountId    | number              | 是   | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200006  | The specified account ID is invalid. |
| 9200012  | Parameter verification failed. |
| 9200016  | Service timeout. |
| 9200019  | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

// 需根据实际情况进行替换
let packageNames: Array<string> = ['com.example.myapplication'];
let accountId: number = 100;

try {
  virtualManager.addDisallowedUninstallApps(packageNames, accountId);
  console.info('Succeeded in adding disallowed uninstall apps.');
} catch (err) {
  console.error(`Failed to add disallowed uninstall apps. Code is ${err.code}, message is ${err.message}`);
}
```

## virtualManager.removeDisallowedUninstallApps

removeDisallowedUninstallApps(packageNames: Array\<string\>, accountId: number): void

将应用从指定用户的应用卸载禁止名单中移除。移除后，名单立即生效，应用可正常卸载。例如，当企业不再需要保护某些应用时，可将其从禁止名单中移除，以允许正常卸载。

可通过[getDisallowedUninstallApps()](#virtualmanagergetdisalloweduninstallapps)查询当前卸载禁止名单，通过[addDisallowedUninstallApps()](#virtualmanageradddisalloweduninstallapps)将应用添加至禁止名单。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名       | 类型                | 必填 | 说明                                                         |
| ------------ | ------------------- | ---- | ------------------------------------------------------------ |
| packageNames | Array\<string\>     | 是   | 待从禁止名单中移除的应用包名数组。<br>取值范围：单次数组长度最大为200。 |
| accountId    | number              | 是   | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200006  | The specified account ID is invalid. |
| 9200012  | Parameter verification failed. |
| 9200016  | Service timeout. |
| 9200019  | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

// 需根据实际情况进行替换
let packageNames: Array<string> = ['com.example.myapplication'];
let accountId: number = 100;

try {
  virtualManager.removeDisallowedUninstallApps(packageNames, accountId);
  console.info('Succeeded in removing disallowed uninstall apps.');
} catch (err) {
  console.error(`Failed to remove disallowed uninstall apps. Code is ${err.code}, message is ${err.message}`);
}
```

## virtualManager.getDisallowedUninstallApps

getDisallowedUninstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array\<string\>

获取指定用户的应用卸载禁止名单。例如，企业设备管理员可在下发卸载禁止策略前查询当前已设置的禁止名单，以便确认策略状态或调整管控范围。

通过[addDisallowedUninstallApps()](#virtualmanageradddisalloweduninstallapps)可将应用添加至卸载禁止名单，通过[removeDisallowedUninstallApps()](#virtualmanagerremovedisalloweduninstallapps)可将应用从禁止名单中移除。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名      | 类型                                                          | 必填 | 说明                                                         |
| ----------- | ------------------------------------------------------------- | ---- | ------------------------------------------------------------ |
| accountId   | number                                                        | 是   | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |
| queryPolicy | [common.QueryPolicy](./js-apis-enterprise-common.md#querypolicy) | 否   | 查询策略。如果不指定该参数，则默认使用[common.QueryPolicy.SELF](./js-apis-enterprise-common.md#querypolicy)，即查询当前设备管理应用设置的策略；传入[common.QueryPolicy.ALL](./js-apis-enterprise-common.md#querypolicy)时，可查询当前设备上所有设备管理应用设置的卸载禁止名单。 |

**返回值：**

| 类型                | 说明                                 |
| ------------------- | ------------------------------------ |
| Array\<string\>     | 返回卸载禁止名单中的应用包名。       |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200006  | The specified account ID is invalid. |
| 9200016  | Service timeout. |

**示例：**

```ts
import { virtualManager, common } from '@kit.MDMKit';

let accountId: number = 100;

try {
  let result: Array<string> = virtualManager.getDisallowedUninstallApps(accountId, common.QueryPolicy.SELF);
  console.info(`Succeeded in getting disallowed uninstall apps, result: ${JSON.stringify(result)}`);
} catch (err) {
  console.error(`Failed to get disallowed uninstall apps. Code is ${err.code}, message is ${err.message}`);
}
```

## virtualManager.installVirtualApp

installVirtualApp(filePaths: Array\<string\>, accountId: number): Promise\<void\>

为当前用户安装APK应用。例如，企业可安装指定的企业应用，以满足企业设备管理和测试的需求。使用Promise异步回调。

> **说明：**
>
> APK是一种应用安装包格式，文件后缀为.apk。
>
> 本接口一次仅安装一个应用，待安装完成收到[EnterpriseAdminExtensionAbility.onVirtualAppInstallResult()](./js-apis-EnterpriseAdminExtensionAbility.md#onvirtualappinstallresult)回调后，再继续调用本接口安装其他应用。
>
> 本接口Promise成功返回仅表示安装任务已被受理，不代表应用已安装完成。应用的安装结果通过[EnterpriseAdminExtensionAbility.onVirtualAppInstallResult()](./js-apis-EnterpriseAdminExtensionAbility.md#onvirtualappinstallresult)回调返回，可根据[result](./js-apis-enterprise-common.md#installationresult)对象判断是否安装成功。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名    | 类型             | 必填 | 说明                                                         |
| --------- | ---------------- | ---- | ------------------------------------------------------------ |
| filePaths | Array\<string\>  | 是   | 应用安装包文件路径数组。本接口安装APK应用，数组用于传入属于同一个应用的安装包文件，支持以下三种场景：<br/>- 场景1：安装单个APK。数组中仅传入1个APK文件路径。<br/>- 场景2：安装APK+profile（profile为.dm后缀的应用配置描述文件，需与APK配套安装）。数组第一位传入APK文件路径，第二位传入profile文件路径。<br/>- 场景3：安装split APK（拆分安装包，由一个base APK和若干split APK组成，需组合安装为一个完整应用）。数组第一位传入base APK文件路径，数组后面按需传入split APK文件路径。<br/>取值范围：[1, 20]。路径为调用方沙箱内的文件路径，例如'/data/storage/el2/base/haps/entry/files/entry.apk'，需确保文件存在且可读。<br/>数组长度超过20时，返回错误码9201089。 |
| accountId | number           | 是   | 用户ID，取值范围：大于等于0。<br> accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**返回值：**

| 类型                | 说明                                                         |
| ------------------- | ------------------------------------------------------------ |
| Promise\<void\>     | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001  | The application is not an administrator application of the device. |
| 9200002  | The administrator application does not have permission to manage the device. |
| 9200006  | The specified account ID is invalid.                         |
| 9200016  | Service timeout.                                             |
| 9201072  | Invalid path.                                                |
| 9201088  | The virtual machine has not been started.                    |
| 9201089  | The number of installation packages exceeds the upper limit. |

**示例：**

场景1：安装单个APK。

```ts
import { virtualManager } from '@kit.MDMKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function installVirtualApp() {
  // accountId需为当前用户的账号ID，此处以100为例，需根据实际情况进行替换
  let accountId: number = 100;
  // 调用方沙箱内的APK安装包文件路径，需根据实际情况进行替换
  let filePaths: Array<string> = ['/data/storage/el2/base/haps/entry/files/test.apk'];

  await virtualManager.installVirtualApp(filePaths, accountId)
    .then(() => {
      // 成功返回仅表示安装任务已被受理，安装结果通过EnterpriseAdminExtensionAbility.onVirtualAppInstallResult回调返回
      // 待安装完成收到回调后，可继续调用本接口安装其他应用
      console.info('Succeeded in submitting the virtual app installation task.');
    }).catch((err: BusinessError) => {
      if (err.code === 9201088) {
        // 虚拟服务未启动，需先启动虚拟服务，再重新发起安装
        console.error(`The virtual service has not been started. Please start it first. Code is ${err.code}, message is ${err.message}`);
      } else {
        console.error(`Failed to install virtual app. Code is ${err.code}, message is ${err.message}`);
      }
    });
}
```

场景2：安装APK+profile，数组第一位传入APK，第二位传入.dm后缀的profile文件。

```ts
import { virtualManager } from '@kit.MDMKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function installVirtualAppWithProfile() {
  // accountId需为当前用户的账号ID，此处以100为例，需根据实际情况进行替换
  let accountId: number = 100;
  // 调用方沙箱内的安装包文件路径，需根据实际情况进行替换
  let filePaths: Array<string> = [
    '/data/storage/el2/base/haps/entry/files/test.apk',
    '/data/storage/el2/base/haps/entry/files/test.dm'
  ];

  await virtualManager.installVirtualApp(filePaths, accountId)
    .then(() => {
      console.info('Succeeded in submitting the virtual app installation task.');
    }).catch((err: BusinessError) => {
      if (err.code === 9201088) {
        // 虚拟服务未启动，需先启动虚拟服务，再重新发起安装
        console.error(`The virtual service has not been started. Please start it first. Code is ${err.code}, message is ${err.message}`);
      } else {
        console.error(`Failed to install virtual app. Code is ${err.code}, message is ${err.message}`);
      }
    });
}
```

场景3：安装split APK，数组第一位传入base APK，数组后面按需传入split APK。

```ts
import { virtualManager } from '@kit.MDMKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function installSplitVirtualApp() {
  // accountId需为当前用户的账号ID，此处以100为例，需根据实际情况进行替换
  let accountId: number = 100;
  // 调用方沙箱内的安装包文件路径，需根据实际情况进行替换
  let filePaths: Array<string> = [
    '/data/storage/el2/base/haps/entry/files/base.apk',
    '/data/storage/el2/base/haps/entry/files/split_config.apk',
    '/data/storage/el2/base/haps/entry/files/split_feature.apk'
  ];

  await virtualManager.installVirtualApp(filePaths, accountId)
    .then(() => {
      console.info('Succeeded in submitting the virtual app installation task.');
    }).catch((err: BusinessError) => {
      if (err.code === 9201088) {
        // 虚拟服务未启动，需先启动虚拟服务，再重新发起安装
        console.error(`The virtual service has not been started. Please start it first. Code is ${err.code}, message is ${err.message}`);
      } else {
        console.error(`Failed to install virtual app. Code is ${err.code}, message is ${err.message}`);
      }
    });
}
```

## virtualManager.addAllowedInstallApps

addAllowedInstallApps(packageNames: Array\<string\>, accountId: number): void

将应用添加至指定用户的应用安装允许名单。添加后，名单立即生效，只有名单中的应用可以被安装。例如，企业可将已批准的企业应用添加至安装允许名单，以确保企业设备仅安装经授权的应用。

可通过[getAllowedInstallApps()](#virtualmanagergetallowedinstallapps)查询当前安装允许名单，通过[removeAllowedInstallApps()](#virtualmanagerremoveallowedinstallapps)将应用从允许名单中移除。

> **说明：**
>
> 单个用户下的名单总数不能超过200，该数量限制不区分MDM应用，即所有MDM应用为同一用户添加的名单总和的最大限制为200个。
>
> 在多个MDM应用场景下，遵循[合并](../../mdm/mdm-kit-multi-mdm.md#规则4合并)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string\> | 是 | 待添加至允许名单的应用包名数组。<br>取值范围：单次数组长度最大为200。 |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200010 | A conflict policy has been configured. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp'];
let accountId: number = 100;
try {
  virtualManager.addAllowedInstallApps(packageNames, accountId);
  console.info('Succeeded in adding applications to the installation allowlist.');
} catch (err) {
  console.error(`Failed to add applications to the installation allowlist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.removeAllowedInstallApps

removeAllowedInstallApps(packageNames: Array\<string\>, accountId: number): void

将应用从指定用户的应用安装允许名单中移除。移除后，名单立即生效，应用将不再位于允许名单中。例如，当企业不再允许某些应用在指定用户下安装时，可将其从允许名单中移除。

可通过[getAllowedInstallApps()](#virtualmanagergetallowedinstallapps)查询当前安装允许名单，通过[addAllowedInstallApps()](#virtualmanageraddallowedinstallapps)将应用添加至允许名单。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string\> | 是 | 待从允许名单中移除的应用包名数组。<br>取值范围：单次数组长度最大为200。 |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp'];
let accountId: number = 100;
try {
  virtualManager.removeAllowedInstallApps(packageNames, accountId);
  console.info('Succeeded in removing applications from the installation allowlist.');
} catch (err) {
  console.error(`Failed to remove applications from the installation allowlist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.getAllowedInstallApps

getAllowedInstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array\<string\>

获取指定用户的应用安装允许名单。例如，企业设备管理员可在下发安装允许策略前查询当前已设置的允许名单，以便确认策略状态或调整管控范围。

通过[addAllowedInstallApps()](#virtualmanageraddallowedinstallapps)可将应用添加至安装允许名单，通过[removeAllowedInstallApps()](#virtualmanagerremoveallowedinstallapps)可将应用从允许名单中移除。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |
| queryPolicy | [common.QueryPolicy](./js-apis-enterprise-common.md#querypolicy) | 否 | 查询策略。如果不指定该参数，则默认使用[common.QueryPolicy.SELF](./js-apis-enterprise-common.md#querypolicy)，即查询当前设备管理应用设置的策略；传入[common.QueryPolicy.ALL](./js-apis-enterprise-common.md#querypolicy)时，可查询当前设备上所有设备管理应用设置的应用安装允许名单。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Array\<string\> | 返回安装允许名单中的应用包名。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200016 | Service timeout. |

**示例：**

```ts
import { virtualManager, common } from '@kit.MDMKit';

let accountId: number = 100;
try {
  let apps: Array<string> = virtualManager.getAllowedInstallApps(accountId, common.QueryPolicy.SELF);
  console.info(`Succeeded in getting allowed install apps, result: ${JSON.stringify(apps)}`);
} catch (err) {
  console.error(`Failed to get allowed install apps. Code is ${err.code}, message is ${err.message}`);
}
```

## virtualManager.addDisallowedInstallApps

addDisallowedInstallApps(packageNames: Array\<string\>, accountId: number): void

将应用添加至指定用户的应用安装禁止名单。添加后，名单立即生效，名单中的应用无法被安装。例如，企业可将非企业应用或未授权应用添加至安装禁止名单，防止其在企业设备上安装。

可通过[getDisallowedInstallApps()](#virtualmanagergetdisallowedinstallapps)查询当前安装禁止名单，通过[removeDisallowedInstallApps()](#virtualmanagerremovedisallowedinstallapps)将应用从禁止名单中移除。

> **说明：**
>
> 单个用户下的名单总数不能超过200，该数量限制不区分MDM应用，即所有MDM应用为同一用户添加的名单总和的最大限制为200个。
>
> 在多个MDM应用场景下，遵循[合并](../../mdm/mdm-kit-multi-mdm.md#规则4合并)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string\> | 是 | 待添加至禁止名单的应用包名数组。<br>取值范围：单次数组长度最大为200。 |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200010 | A conflict policy has been configured. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp'];
let accountId: number = 100;
try {
  virtualManager.addDisallowedInstallApps(packageNames, accountId);
  console.info('Succeeded in adding applications to the installation blocklist.');
} catch (err) {
  console.error(`Failed to add applications to the installation blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.removeDisallowedInstallApps

removeDisallowedInstallApps(packageNames: Array\<string\>, accountId: number): void

将应用从指定用户的应用安装禁止名单中移除。移除后，名单立即生效，应用可正常安装。例如，当企业不再需要禁止某些应用安装时，可将其从禁止名单中移除。

可通过[getDisallowedInstallApps()](#virtualmanagergetdisallowedinstallapps)查询当前安装禁止名单，通过[addDisallowedInstallApps()](#virtualmanageradddisallowedinstallapps)将应用添加至禁止名单。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string\> | 是 | 待从禁止名单中移除的应用包名数组。<br>取值范围：单次数组长度最大为200。 |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp'];
let accountId: number = 100;
try {
  virtualManager.removeDisallowedInstallApps(packageNames, accountId);
  console.info('Succeeded in removing applications from the installation blocklist.');
} catch (err) {
  console.error(`Failed to remove applications from the installation blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.getDisallowedInstallApps

getDisallowedInstallApps(accountId: number, queryPolicy?: common.QueryPolicy): Array\<string\>

获取指定用户的应用安装禁止名单。例如，企业设备管理员可在下发安装禁止策略前查询当前已设置的禁止名单，以便确认策略状态或调整管控范围。

通过[addDisallowedInstallApps()](#virtualmanageradddisallowedinstallapps)可将应用添加至安装禁止名单，通过[removeDisallowedInstallApps()](#virtualmanagerremovedisallowedinstallapps)可将应用从禁止名单中移除。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |
| queryPolicy | [common.QueryPolicy](./js-apis-enterprise-common.md#querypolicy) | 否 | 查询策略。如果不指定该参数，则默认使用[common.QueryPolicy.SELF](./js-apis-enterprise-common.md#querypolicy)，即查询当前设备管理应用设置的策略；传入[common.QueryPolicy.ALL](./js-apis-enterprise-common.md#querypolicy)时，可查询当前设备上所有设备管理应用设置的应用安装禁止名单。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Array\<string\> | 返回安装禁止名单中的应用包名。 |

**错误码：**

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200016 | Service timeout. |

**示例：**

```ts
import { virtualManager, common } from '@kit.MDMKit';

let accountId: number = 100;
try {
  let apps: Array<string> = virtualManager.getDisallowedInstallApps(accountId, common.QueryPolicy.SELF);
  console.info(`Succeeded in getting disallowed install apps, result: ${JSON.stringify(apps)}`);
} catch (err) {
  console.error(`Failed to get disallowed install apps. Code is ${err.code}, message is ${err.message}`);
}
```

## virtualManager.addDisallowedRunningApps

addDisallowedRunningApps(packageNames: Array\<string>, accountId: number): void

将应用添加至指定用户的应用运行禁止名单，添加至禁止名单的应用不允许在指定用户下运行。例如，企业可将必要的应用添加至运行禁止名单，禁止其运行，保障企业设备管理的安全。

> **说明：**
>
> 单个用户下的应用运行禁止名单最大配置数量为200个。
>
> 若指定应用正在运行，将其加入禁止名单后，系统将立即终止该应用进程。
>
> 在多个MDM应用场景下，遵循[合并](../../mdm/mdm-kit-multi-mdm.md#规则4合并)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string> | 是 | 应用包名数组，指定具体应用。 |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp'];
let accountId = 100;
try {
  virtualManager.addDisallowedRunningApps(packageNames, accountId);
  console.info('Succeeded in adding the application to the running blocklist.');
} catch (err) {
  console.error(`Failed to add the application to the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.removeDisallowedRunningApps

removeDisallowedRunningApps(packageNames: Array\<string>, accountId: number): void

将应用从指定用户下的应用运行禁止名单中移除。移除后，该应用将允许在指定用户下运行。可移除的应用运行禁止名单由[addDisallowedRunningApps()](#virtualmanageradddisallowedrunningapps)配置。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string> | 是 | 待从应用运行禁止名单中移除的应用包名数组。 |
| accountId | number | 是 | 用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200016 | Service timeout. |
| 9200019 | The policy list has exceeded the limit. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

let packageNames: Array<string> = ['com.example.virtualapp'];
let accountId = 100;
try {
  virtualManager.removeDisallowedRunningApps(packageNames, accountId);
  console.info('Succeeded in removing the application from the running blocklist.');
} catch (err) {
  console.error(`Failed to remove the application from the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.getDisallowedRunningApps

getDisallowedRunningApps(accountId: number, queryPolicy?: common.QueryPolicy): Array\<string>

获取指定用户下的应用运行禁止名单。应用运行禁止名单由[addDisallowedRunningApps()](#virtualmanageradddisallowedrunningapps)配置。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| accountId | number | 是 |用户ID。<br>取值范围：大于等于0。<br>accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId()](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |
| queryPolicy | [common.QueryPolicy](./js-apis-enterprise-common.md#querypolicy) | 否 | 查询策略。如果不指定该参数，则默认使用[common.QueryPolicy.SELF](./js-apis-enterprise-common.md#querypolicy)，即查询当前设备管理应用设置的策略；传入[common.QueryPolicy.ALL](./js-apis-enterprise-common.md#querypolicy)时，可查询当前设备上所有设备管理应用设置的应用运行禁止名单。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Array\<string> | 返回指定用户下的应用运行禁止名单。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200016 | Service timeout. |

**示例：**

```ts
import { virtualManager, common } from '@kit.MDMKit';

let accountId: number = 100;
try {
  let result: Array<string> = virtualManager.getDisallowedRunningApps(accountId, common.QueryPolicy.SELF);
  console.info(`Succeeded in getting the running blocklist. Applications: ${JSON.stringify(result)}`);
} catch (err) {
  console.error(`Failed to get the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```
