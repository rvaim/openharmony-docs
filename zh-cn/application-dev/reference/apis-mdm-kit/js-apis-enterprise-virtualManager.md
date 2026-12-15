# @ohos.enterprise.virtualManager (虚拟服务管理)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->

本模块提供虚拟设备管理能力。

> **说明：**
>
> 本模块首批接口从API version 26.1.0开始支持。
>
> 本模块接口仅可在Stage模型下使用。
>
> 本模块接口仅对设备管理应用开放，且调用接口前需激活设备管理应用，具体请参考[MDM Kit开发指南](../../mdm/mdm-kit-guide.md)。

## 导入模块

```ts
import { virtualManager } from '@kit.MDMKit';
```

## virtualManager.addDisallowedRunningApps

addDisallowedRunningApps(packageNames: Array\<string>, accountId: number): void

添加虚拟设备内的应用至应用运行禁止名单，添加至禁止名单的应用不允许在指定用户下运行。

> **说明：**
>
> 应用运行禁止名单的最大配置数量为200个。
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
| packageNames | Array\<string> | 是 | 应用包名数组，指定具体应用。最大配置数量为200个。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br> accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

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

function addDisallowedRunningApps(): void {
  let packageNames: Array<string> = ['com.example.virtualapp'];
  let accountId = 100;
  try {
    virtualManager.addDisallowedRunningApps(packageNames, accountId);
    console.info('Succeeded in adding the application to the running blocklist.');
  } catch (err) {
    console.error(`Failed to add the application to the running blocklist. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## virtualManager.removeDisallowedRunningApps

removeDisallowedRunningApps(packageNames: Array\<string>, accountId: number): void

将应用从指定用户下的应用运行禁止名单中移除。移除后，该应用将允许在指定用户下运行。可移除的应用运行禁止名单由[addDisallowedRunningApps](virtualManager.adddisallowedrunningapps)配置。

> **说明：**
>
> 在多个MDM应用场景下，遵循[合并](../../mdm/mdm-kit-multi-mdm.md#规则4合并)规则。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string> | 是 | 应用包名数组，指定具体应用。最大配置数量为200个。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。<br> accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |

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

function removeDisallowedRunningApps(): void {
  let packageNames: Array<string> = ['com.example.virtualapp'];
  let accountId = 100;
  try {
    virtualManager.removeDisallowedRunningApps(packageNames, accountId);
    console.info('Succeeded in removing the application from the running blocklist.');
  } catch (err) {
    console.error(`Failed to remove the application from the running blocklist. Code: ${err.code}, message: ${err.message}`);
  }
}
```

## virtualManager.getDisallowedRunningApps

getDisallowedRunningApps(accountId: number, queryPolicy?: common.QueryPolicy): Array\<string>

获取指定用户下的应用运行禁止名单。应用运行禁止名单由[addDisallowedRunningApps](virtualManager.adddisallowedrunningapps)配置。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| accountId | number | 是 |用户ID，取值范围：大于等于0。<br> accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId](../apis-basic-services-kit/js-apis-osAccount.md#getosaccountlocalid9-1)等接口来获取。 |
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
import { virtualManager } from '@kit.MDMKit';

function getDisallowedRunningApps(): void {
  let accountId = 100;
  try {
    let apps: Array<string> = virtualManager.getDisallowedRunningApps(accountId);
    console.info(`Succeeded in getting the running blocklist. Applications: ${JSON.stringify(apps)}`);
  } catch (err) {
    console.error(`Failed to get the running blocklist. Code: ${err.code}, message: ${err.message}`);
  }
}
```
