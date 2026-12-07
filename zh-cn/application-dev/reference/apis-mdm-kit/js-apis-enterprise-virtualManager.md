# @ohos.enterprise.virtualManager (虚拟设备管理)
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->

virtualManager模块提供虚拟设备管理能力，包括按账号添加、移除和查询应用运行禁止名单。

**使用场景**：适用于企业设备管理场景。企业管理员可维护虚拟设备中的应用运行禁止名单，用于阻止非企业或未授权应用运行，并查询或移除已有名单项。

**起始版本：** 26.1.0

> **说明：**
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

将应用添加至运行禁止名单。添加后，名单中的应用无法运行。例如，企业可将非企业应用或未授权应用添加至运行禁止名单，防止其在企业设备上运行。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string> | 是 | 待添加至禁止名单的应用包名数组。 |
| accountId | number | 是 | 用户账号ID，取值需大于等于0。 |

**错误码**：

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

let packageNames: Array<string> = ['com.example.virtualapp']; // 请替换为实际应用包名。
let accountId = 100; // 请替换为实际账号ID。
try {
  virtualManager.addDisallowedRunningApps(packageNames, accountId);
  console.info('Succeeded in adding the application to the running blocklist.');
} catch (err) {
  console.error(`Failed to add the application to the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.removeDisallowedRunningApps

removeDisallowedRunningApps(packageNames: Array\<string>, accountId: number): void

将应用从运行禁止名单中移除。移除后，应用可正常运行。例如，当企业不再需要禁止某些应用运行时，可将其从禁止名单中移除。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| packageNames | Array\<string> | 是 | 待从禁止名单中移除的应用包名数组。 |
| accountId | number | 是 | 用户账号ID，取值需大于等于0。 |

**错误码**：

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

let packageNames: Array<string> = ['com.example.virtualapp']; // 请替换为实际应用包名。
let accountId = 100; // 请替换为实际账号ID。
try {
  virtualManager.removeDisallowedRunningApps(packageNames, accountId);
  console.info('Succeeded in removing the application from the running blocklist.');
} catch (err) {
  console.error(`Failed to remove the application from the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```

## virtualManager.getDisallowedRunningApps

getDisallowedRunningApps(accountId: number, queryPolicy?: common.QueryPolicy): Array\<string>

获取应用运行禁止名单。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_VIRTUAL

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| accountId | number | 是 | 用户账号ID，取值需大于等于0。 |
| queryPolicy | [common.QueryPolicy](./js-apis-enterprise-common.md#querypolicy) | 否 | 查询策略。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Array\<string> | 返回运行禁止名单中的应用包名。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterpriseDeviceManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200006 | The specified account ID is invalid. |
| 9200012 | Parameter verification failed. |
| 9200016 | Service timeout. |

**示例：**

```ts
import { virtualManager } from '@kit.MDMKit';

let accountId = 100; // 请替换为实际账号ID。
try {
  let apps: Array<string> = virtualManager.getDisallowedRunningApps(accountId);
  console.info(`Succeeded in getting the running blocklist. Applications: ${JSON.stringify(apps)}`);
} catch (err) {
  console.error(`Failed to get the running blocklist. Code: ${err.code}, message: ${err.message}`);
}
```
