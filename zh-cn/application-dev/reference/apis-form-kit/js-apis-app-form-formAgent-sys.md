# @ohos.app.form.formAgent (FormAgent)(系统接口)
<!--Kit: Form Kit-->
<!--Subsystem: Ability-->
<!--Owner: @Qian-Win-->
<!--Designer: @cx983299475-->
<!--Tester: @mahailong123456-->
<!--Adviser: @HelloShuo-->

FormAgent模块提供了卡片代理相关接口的能力，包括请求发布卡片、跨应用更新卡片、请求删除已添加的卡片等。适用于系统应用需要将卡片发布到使用方（如桌面）、删除已添加卡片的场景，能够帮助系统应用便捷地管理卡片，简化卡片管理流程。

> **说明：**
>
> 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 本模块接口为系统接口。

## 导入模块

```ts
import { formAgent } from '@kit.FormKit';
```

## formAgent.requestPublishForm

requestPublishForm(want: Want, callback: AsyncCallback&lt;string&gt;): void

请求发布一张卡片到使用方，使用callback异步回调。使用方通常为桌面。适用于系统应用需要主动将卡片添加到桌面的场景。

**需要权限：** ohos.permission.AGENT_REQUIRE_FORM

**系统能力：** SystemCapability.Ability.Form

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名   | 类型                                | 必填 | 说明                                                         |
| -------- | ----------------------------------- | ---- | ------------------------------------------------------------ |
| want     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 发布请求，需包含以下字段。<br>bundleName: 目标卡片所属应用的bundleName<br>abilityName: 目标卡片所属应用的Ability<br>parameters:<br>- ohos.extra.param.key.form_dimension: 目标卡片规格，取值原则：1-2x2、2-2x4、3-4x4等，具体规格见卡片配置<br>- ohos.extra.param.key.form_name: 目标卡片名<br>- ohos.extra.param.key.module_name: 目标卡片moduleName|
| callback | AsyncCallback&lt;string&gt; | 是 | 回调函数，用于异步返回卡片标识。回调参数：error为错误对象（成功时为null），data为卡片标识（string类型）。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[卡片错误码](errorcode-form.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 202 | The application is not a system application. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2.Incorrect parameter types; 3.Parameter verification failed. |
| 16500050 | IPC connection error. |
| 16500100 | Failed to obtain the configuration information. |
| 16501000 | An internal functional error occurred. |
| 16501002 | The number of forms exceeds the maximum allowed. <br/>**起始版本：** 26.0.1 |
| 16501008 | Waiting for the form addition to the desktop timed out. <br/>适用版本：12+ |
| 16501017 | There is no space to publish form. <br/>**起始版本：** 26.0.1 |
| 16501018 | This form does not support publishing. <br/>**起始版本：** 26.0.1 |

**示例：**

```ts
import { formAgent } from '@kit.FormKit';
import { Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let want: Want = {
  bundleName: 'com.ohos.exampledemo',
  abilityName: 'FormAbility',
  parameters: {
    'ohos.extra.param.key.form_dimension': 2,
    'ohos.extra.param.key.form_name': 'widget',
    'ohos.extra.param.key.module_name': 'entry'
  }
};
try {
  formAgent.requestPublishForm(want, (error: BusinessError, data: string) => {
    if (error) {
      console.error(`callback error, code: ${error.code}, message: ${error.message}`);
      return;
    }
    console.info(`formAgent requestPublishForm, form ID is: ${data}`);
  });
} catch (error) {
  console.error(`catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## formAgent.requestPublishForm

requestPublishForm(want: Want): Promise&lt;string&gt;

请求发布一张卡片到使用方，使用Promise异步回调。使用方通常为桌面。适用于系统应用需要主动将卡片添加到桌面的场景。

**需要权限：** ohos.permission.AGENT_REQUIRE_FORM

**系统能力：** SystemCapability.Ability.Form

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名          | 类型                                                         | 必填 | 说明                                                         |
| --------------- | ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| want     | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是   | 发布请求，需包含以下字段。<br>bundleName: 目标卡片所属应用的bundleName<br>abilityName: 目标卡片所属应用的Ability<br>parameters:<br>- ohos.extra.param.key.form_dimension: 目标卡片规格<br>- ohos.extra.param.key.form_name: 目标卡片名<br>- ohos.extra.param.key.module_name: 目标卡片moduleName |

**返回值：**

| 类型          | 说明                                |
| :------------ | :---------------------------------- |
| Promise&lt;string&gt; | Promise对象。返回卡片标识。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[卡片错误码](errorcode-form.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 202 | The application is not a system application. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2.Incorrect parameter types; 3.Parameter verification failed. |
| 16500050 | IPC connection error. |
| 16500100 | Failed to obtain the configuration information. |
| 16501000 | An internal functional error occurred. |
| 16501002 | The number of forms exceeds the maximum allowed. <br/>**起始版本：** 26.0.1 |
| 16501008 | Waiting for the form addition to the desktop timed out. <br/>适用版本：12+ |
| 16501017 | There is no space to publish form. <br/>**起始版本：** 26.0.1 |
| 16501018 | This form does not support publishing. <br/>**起始版本：** 26.0.1 |

**示例：**

```ts
import { formAgent } from '@kit.FormKit';
import { Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let want: Want = {
  bundleName: 'com.ohos.exampledemo',
  abilityName: 'FormAbility',
  parameters: {
    'ohos.extra.param.key.form_dimension': 2,
    'ohos.extra.param.key.form_name': 'widget',
    'ohos.extra.param.key.module_name': 'entry'
  }
};
try {
  formAgent.requestPublishForm(want).then((data: string) => {
    console.info(`formAgent requestPublishForm success, form ID is : ${data}`);
  }).catch((error: BusinessError) => {
    console.error(`promise error, code: ${error.code}, message: ${error.message}`);
  });
} catch (error) {
  console.error(`catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## formAgent.updateFormCrossBundle

updateFormCrossBundle(formId: string, formBindingData: formBindingData.FormBindingData): Promise&lt;void&gt;

跨应用更新卡片，使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限**：ohos.permission.UPDATE_FORM_CROSS_BUNDLE

**系统能力：** SystemCapability.Ability.Form

**系统接口：** 此接口为系统接口。

**起始版本：** 26.0.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ------ | ---- | -------|
| formId | string | 是 | 待更新的卡片标识。|
| formBindingData | [formBindingData.FormBindingData](js-apis-app-form-formBindingData.md#formbindingdata) | 是 | 用于更新的卡片数据。|

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise&lt;void&gt; | 无返回结果的Promise对象。|

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[卡片错误码](errorcode-form.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permissions denied. |
| 202 | The application is not a system application. |
| 16500050 | Possible cause IPC connection error. Such as the remote object does not exist. |
| 16500060 | Possible cause Service State error. Such as the form is recovering. |
| 16501000 | Possible cause internal functional error. Such as virtualization failed. |
| 16501001 | The ID of the form to be operated does not exist. |
| 16501003 | The form to be operated has been deleted already. |
| 16501007 | The form to be operated is not trusted. |

**示例：**

```ts
import { formBindingData, formAgent } from '@kit.FormKit';
import { BusinessError } from '@kit.BasicServicesKit';

let formId: string = '123456789'; // 卡片的formId，请替换为实际的formId。
try {
  let param: Record<string, string> = {
    'temperature': '22c',
    'time': '22:00'
  };
  let obj: formBindingData.FormBindingData = formBindingData.createFormBindingData(param);
  formAgent.updateFormCrossBundle(formId, obj).then(() => {
    console.info('formAgent updateFormCrossBundle success');
  }).catch((error: BusinessError) => {
    console.error(`promise error, code: ${error?.code}, message: ${error?.message}`);
  });
} catch (error) {
  console.error(`catch error, code: ${error?.code}, message: ${error?.message}`);
}
```

## formAgent.getAvailableFormHostServices

getAvailableFormHostServices(): Promise&lt;Array&lt;formInfo.PeerFormHostServiceInfo&gt;&gt;

获取可用的卡片使用方服务信息列表。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.AGENT_REQUIRE_FORM

**系统能力：** SystemCapability.Ability.Form

**系统接口：** 此接口为系统接口。

**起始版本：** 26.0.1

**返回值：**

| 类型                                                                                                                          | 说明                          |
|----------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| Promise&lt;Array&lt;[formInfo.PeerFormHostServiceInfo](js-apis-app-form-formInfo-sys.md#peerformhostserviceinfo)&gt;&gt; | Promise对象，返回可用的卡片使用方服务信息列表。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[卡片错误码](errorcode-form.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permissions denied. |
| 202 | The application is not a system application. |
| 16500050 | IPC connection error. |
| 16501000 | An internal functional error occurred. |

**示例：**

```ts
import { formAgent, formInfo } from '@kit.FormKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  formAgent.getAvailableFormHostServices().then((data: formInfo.PeerFormHostServiceInfo[]) => {
    console.info(`formAgent getAvailableFormHostServices success, service count: ${data.length}`);
  }).catch((error: BusinessError) => {
    console.error(`promise error, code: ${error.code}, message: ${error.message}`);
  });
} catch (error) {
  console.error(`catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## formAgent.requestPublishFormCrossDevice

requestPublishFormCrossDevice(peerServiceInfo: formInfo.PeerFormHostServiceInfo, want: Want, formBindingData?: formBindingData.FormBindingData): Promise&lt;formInfo.PublishFormCrossDeviceResult&gt;

请求将卡片发布到远端设备的卡片使用方服务。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.AGENT_REQUIRE_FORM

**系统能力：** SystemCapability.Ability.Form

**系统接口：** 此接口为系统接口。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ------ | ---- | -------|
| peerServiceInfo | [formInfo.PeerFormHostServiceInfo](js-apis-app-form-formInfo-sys.md#peerformhostserviceinfo) | 是 | 远端设备的卡片使用方服务信息。 |
| want | [Want](../apis-ability-kit/js-apis-app-ability-want.md) | 是 | 发布请求，需包含以下字段。<br>bundleName: 目标卡片所属应用的bundleName。<br>abilityName: 目标卡片所属应用的Ability。<br>parameters:<br>- ohos.extra.param.key.form_dimension: 目标卡片规格。<br>- ohos.extra.param.key.form_name: 目标卡片名。<br>- ohos.extra.param.key.module_name: 目标卡片moduleName。 |
| formBindingData | [formBindingData.FormBindingData](js-apis-app-form-formBindingData.md#formbindingdata) | 否 | 用于更新的卡片数据。 |

**返回值：**

| 类型                                                                                                                  | 说明                          |
|--------------------------------------------------------------------------------------------------------------------|-----------------------------|
| Promise&lt;[formInfo.PublishFormCrossDeviceResult](js-apis-app-form-formInfo-sys.md#publishformcrossdeviceresult)&gt; | Promise对象，返回跨设备发布卡片的结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[卡片错误码](errorcode-form.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permissions denied. |
| 202 | The application is not a system application. |
| 16500050 | IPC connection error. |
| 16501020 | Remote form service is unavailable. |
| 16501021 | The peer form application is not installed or the version is too old. |
| 16501002 | The number of forms exceeds the maximum allowed. |
| 16501017 | There is no space to publish the form. |
| 16501018 | This form does not support publishing. |
| 16501000 | An internal functional error occurred. |
| 16501008 | Waiting for the form addition to the desktop timed out. |

**示例：**

```ts
import { formBindingData, formAgent, formInfo } from '@kit.FormKit';
import { Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let want: Want = {
  bundleName: 'com.ohos.exampledemo',
  abilityName: 'FormAbility',
  parameters: {
    'ohos.extra.param.key.form_dimension': 2,
    'ohos.extra.param.key.form_name': 'widget',
    'ohos.extra.param.key.module_name': 'entry'
  }
};
let peerServiceInfo: formInfo.PeerFormHostServiceInfo = {
  serviceName: 'serviceName',
  serviceDisplayName: 'serviceDisplayName',
  displayId: '0',
  deviceId: 'deviceId',
  networkId: 'networkId',
  serviceId: 'serviceId'
};
let param: Record<string, string> = {
  'temperature': '22c',
  'time': '22:00'
};
let obj: formBindingData.FormBindingData = formBindingData.createFormBindingData(param);
try {
  formAgent.requestPublishFormCrossDevice(peerServiceInfo, want, obj).then((data: formInfo.PublishFormCrossDeviceResult) => {
    console.info(`formAgent requestPublishFormCrossDevice success, form ID is: ${data.formId}`);
  }).catch((error: BusinessError) => {
    console.error(`promise error, code: ${error.code}, message: ${error.message}`);
  });
} catch (error) {
  console.error(`catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## formAgent.requestDeleteForms

requestDeleteForms(formIds: Array&lt;string&gt;): Promise&lt;number&gt;

请求删除调用方已添加的卡片，使用Promise异步回调。尽力而为（best-effort）语义：卡片管理服务通过onUninstall通知各卡片使用方，由使用方自行删除卡片；卡片ID不存在或卡片不属于调用方时跳过该卡片，不中断批次中其余卡片的处理。仅当所有卡片均处理失败时，Promise以最后一个错误码拒绝。

**需要权限：** ohos.permission.AGENT_REQUIRE_FORM

**系统能力：** SystemCapability.Ability.Form

**系统接口：** 此接口为系统接口。

**起始版本：** 26

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ------ | ---- | -------|
| formIds | Array&lt;string&gt; | 是 | 待删除的卡片ID列表。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise&lt;number&gt; | Promise对象，返回成功处理（已通知）的卡片数量。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[卡片错误码](errorcode-form.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 202 | The application is not a system application. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2.Incorrect parameter types; 3.Parameter verification failed. |
| 16500001 | Internal system error. |
| 16501001 | The ID of the form to be operated does not exist. |
| 16501003 | The form cannot be operated by the current application. |

**错误码返回对应场景：**

| 错误码ID | 触发场景 | 处理方式 |
| -------- | -------- | -------- |
| 202 | 调用方不是系统应用。 | 调用级失败，Promise立即reject。 |
| 401 | 参数校验失败：formIds非Array&lt;string&gt;类型、包含无法解析为卡片ID的元素或数量超过1024（调用时同步抛出异常，不返回Promise）；formIds为空数组（经服务校验后Promise reject）。 | 调用级失败，整批不处理。 |
| 16500001 | 卡片管理服务内部执行异常。 | 调用级失败，Promise立即reject。 |
| 16501001 | 对应卡片ID不存在。 | 单卡片级失败：跳过该卡片并继续处理批内其余卡片；仅当批内所有卡片均处理失败时，Promise以最后遇到的错误码reject。 |
| 16501003 | 对应卡片不属于调用方（非调用方添加的卡片）。 | 单卡片级失败：跳过该卡片并继续处理批内其余卡片；仅当批内所有卡片均处理失败时，Promise以最后遇到的错误码reject。 |

> **说明：**
> - 部分成功时Promise resolve，返回值为成功处理（已通知）的卡片数量，失败卡片数量可通过formIds.length减去返回值推算。
> - resolve仅表示删除通知已发出，实际删除由各卡片使用方收到onUninstall回调后自行调用formHost.deleteForm异步完成。

**示例：**

```ts
import { formAgent } from '@kit.FormKit';
import { BusinessError } from '@kit.BasicServicesKit';

let formIds: string[] = ['123456789']; // 卡片ID列表，请替换为实际要删除的卡片ID。
try {
  formAgent.requestDeleteForms(formIds).then((data: number) => {
    console.info(`formAgent requestDeleteForms success, notified count: ${data}`);
  }).catch((error: BusinessError) => {
    console.error(`promise error, code: ${error.code}, message: ${error.message}`);
  });
} catch (error) {
  console.error(`catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

**建议测试场景：**

| 场景 | 预期结果 |
| ---- | -------- |
| 系统应用传入全部有效（本应用添加）的卡片ID | Promise resolve，返回值等于有效卡片数量；各卡片使用方收到onUninstall回调。 |
| 传入混合有效与无效的卡片ID（不存在或非本应用添加） | 无效卡片被跳过，Promise resolve返回有效卡片数量，批内其余卡片处理不受影响。 |
| 传入的所有卡片ID均无效 | Promise reject，错误码为批内最后遇到的单卡片级错误码（16501001或16501003）。 |
| formIds类型错误、包含无法解析为卡片ID的元素或数量超过1024 | 同步抛出BusinessError 401（需通过try/catch捕获）。 |
| 传入空数组 | Promise reject，错误码401。 |
| 非系统应用调用本接口 | Promise reject，错误码202。 |
| 与使用方删除流程联动 | 使用方收到onUninstall回调后调用formHost.deleteForm完成实际删除；删除完成后该卡片不再出现在卡片提供方的卡片查询结果中。 |