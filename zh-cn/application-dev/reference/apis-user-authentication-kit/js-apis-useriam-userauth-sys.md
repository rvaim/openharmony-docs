# @ohos.userIAM.userAuth (用户认证)(系统接口)

<!--Kit: User Authentication Kit-->
<!--Subsystem: UserIAM-->
<!--Owner: @WALL_EYE-->
<!--Designer: @lichangting518-->
<!--Tester: @jane_lz-->
<!--Adviser: @zengyawen-->

**userAuth**模块是OpenHarmony系统中用于用户身份认证的核心模块，提供了设备解锁、支付验证、应用登录等场景下的身份认证能力。

当前页面仅包含本模块中面向系统应用和认证组件开发者的高级能力。这些API提供了认证组件管理、自定义通知发送、认证结果复用查询、隐私密码认证、远程认证等系统级功能。

主要用于以下场景：

- 系统应用需要管理自定义认证组件的生命周期。
- 认证组件需要与认证框架进行双向通信。
- 需要发送认证组件相关的系统通知。
- 需要查询可复用的认证结果以实现无感认证。
- 需要使用隐私密码进行认证。
- 需要指定特定用户或特定凭据进行认证。
- 需要支持远程认证场景，在远程设备发起认证时获取认证页面参数并返回认证结果。
- 不控制认证界面的系统服务需要通过系统认证实例发起身份认证。
- 需要签发定时认证令牌，并在兑换计划窗口内将其兑换为实时认证令牌。

> **说明：**
>
> - 本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[@ohos.userIAM.userAuth (用户认证)](js-apis-useriam-userauth.md)。

## 导入模块

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
```

## AuthParam<sup>10+</sup>

用户认证相关参数。该接口用于配置用户认证的各项参数。当前文档仅定义系统接口特有的参数，完整参数定义参见[AuthParam](js-apis-useriam-userauth.md#authparam10)。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称           | 类型                               | 只读 | 可选 | 说明                                                         |
| -------------- | ---------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| userId<sup>18+</sup> | number | 否   | 是   | 待认证的目标用户ID，用于指定需要认证的用户。当需要认证特定用户而非当前登录用户时传入此参数；若不传入则默认使用当前登录用户的ID。取值为非负整数。|
| credentialIdList<sup>23+</sup> | Uint8Array[] | 否 | 是 | 凭据ID列表，用于指定需要认证的凭据。当需要只认证特定凭据而非用户的所有凭据时传入此参数；若不传入或传入空数组，则默认认证该用户的所有凭据。<br>**模型约束：** 此接口仅可在Stage模型下使用。|
| authIntent | [AuthIntent](#authintent) | 否 | 是 | 认证意图，默认为undefined。<br>**起始版本：** 26.1.0|
| remoteAuthOptions | [RemoteAuthOptions](#remoteauthoptions) | 否 | 是 | 远程认证选项，默认为undefined。不能与scheduledAuthTokenOptions同时指定。该参数仅系统认证支持（例如[getSystemUserAuthInstance()](#userauthgetsystemuserauthinstance)）；在[getUserAuthInstance()](js-apis-useriam-userauth.md#userauthgetuserauthinstance10)中指定会导致参数错误。<br>**起始版本：** 26.1.0|
| additionalInfo | string | 否 | 是 | 身份认证的附加信息，默认为undefined。最大长度为10000字符。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。|
| scheduledAuthTokenOptions | [TokenRedemptionSchedule](#tokenredemptionschedule)[] | 否 | 是 | 签发定时认证令牌的选项，默认为undefined。不指定时签发普通认证令牌。不能与remoteAuthOptions同时指定。该参数仅系统认证支持（例如[getSystemUserAuthInstance()](#userauthgetsystemuserauthinstance)）；在[getUserAuthInstance()](js-apis-useriam-userauth.md#userauthgetuserauthinstance10)中指定会导致参数错误。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。|

## WindowModeType<sup>10+</sup>

用户认证界面的显示类型枚举。该枚举定义了认证界面可使用的显示模式，用于控制系统身份认证组件的窗口样式。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称       | 值   | 说明       |
| ---------- | ---- | ---------- |
| DIALOG_BOX | 1    | 对话框类型。身份认证界面以对话框形式显示，适用于大多数认证场景，用户体验较好。 |
| FULLSCREEN | 2    | 全屏类型。身份认证界面以全屏形式显示，适用于需要沉浸式认证体验或认证信息较多需要更大展示空间的场景。 |

## WidgetParam<sup>10+</sup>

用户认证界面配置相关参数。该接口用于配置认证界面的显示样式和交互方式。当前文档仅定义系统接口特有的参数，完整参数定义参见[WidgetParam](js-apis-useriam-userauth.md#widgetparam10)。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称                 | 类型                                | 只读 | 可选 | 说明                                                         |
| -------------------- | ----------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| windowMode           | [WindowModeType](#windowmodetype10) | 否   | 是   | 用户认证界面的显示类型。DIALOG_BOX适用于大多数认证场景（用户体验较好），FULLSCREEN适用于需要沉浸式认证体验或认证信息较多的场景。不传入时默认为WindowModeType.DIALOG_BOX。 |
| appWindow          | [window.Window](../apis-arkui/arkts-apis-window-Window.md) | 否   | 是   | 应用窗口对象。用于以模应用弹窗方式显示身份认证对话框，适用于需要通过窗口对象控制认证对话框显示的场景。如果已提供此参数，则uiContext将被忽略；若不传入此参数，则认证界面的显示由uiContext控制。<br>**起始版本：** 26.0.0<br>**模型约束：** 此接口仅可在Stage模型下使用。<br>**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。 |

## NoticeType<sup>10+</sup>

用户身份认证的通知类型枚举。该枚举定义了系统支持的通知类型，用于标识通知的来源。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称          | 值   | 说明                 |
| ------------- | ---- | -------------------- |
| WIDGET_NOTICE | 1    | 表示该通知由系统统一身份认证控件发出，用于通知用户认证框架相关事件。 |

## userAuth.sendNotice<sup>10+</sup>

sendNotice(noticeType: NoticeType, eventData: string): void

发送来自身份认证组件的通知。在使用统一身份认证控件进行用户身份认证时，该接口用于接收来自统一身份认证组件的通知，并将通知发送给用户认证框架。

**需要权限：** ohos.permission.SUPPORT_USER_AUTH

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名     | 类型                        | 必填 | 说明       |
| ---------- | --------------------------- | ---- | ---------- |
| noticeType | [NoticeType](#noticetype10) | 是   | 通知类型。用于标识通知的来源，当前支持WIDGET_NOTICE（1），表示来自身份认证组件的通知。 |
| eventData  | string                | 是   | 事件数据。JSON格式的字符串，包含通知的具体内容，如认证类型就绪事件等。数据长度范围为(0, 65536)字节。JSON对象应包含widgetContextId（number类型，控件上下文ID）、event（string类型，事件类型）、version（string类型，版本号）、payload（object类型，事件载荷对象）等字段。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息                                |
| -------- | --------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | [Sync] Parameter error. Possible causes: <br>1.Mandatory parameters are left unspecified. <br>2.Incorrect parameter types. <br>3.Parameter verification failed.    |
| 12500002 | General operation error.                |

**示例：**

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

interface  EventData {
  widgetContextId: number;
  event: string;
  version: string;
  payload: Payload;
}
interface Payload {
  type: string[];
}
try {
  const eventData: EventData = {
    widgetContextId: 123456,
    event: 'EVENT_AUTH_TYPE_READY',
    version: '1',
    payload: {
      type: ['pin']
    } as Payload,
  };
  const jsonEventData = JSON.stringify(eventData);
  let noticeType = userAuth.NoticeType.WIDGET_NOTICE;
  userAuth.sendNotice(noticeType, jsonEventData);
  console.info('sendNotice successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to send notice. Code: ${err?.code}, message: ${err?.message}`);
}
```

## UserAuthWidgetMgr<sup>10+</sup>

身份认证组件管理器。用于将自定义身份认证控件注册到UserAuthWidgetMgr中进行统一管理和调度。自定义身份认证控件可接收来自用户认证框架的命令并执行相应操作。

### on('command')<sup>10+</sup>

on(type: 'command', callback: IAuthWidgetCallback): void

订阅来自用户认证框架的命令事件。身份认证控件通过此接口订阅来自用户认证框架的命令，以便根据命令执行相应的认证操作。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名   | 类型                                          | 必填 | 说明                                                         |
| -------- | --------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | 'command'                                     | 是   | 订阅事件类型。值为'command'，表明该事件用于用户认证框架向身份认证控件发送命令。 |
| callback | [IAuthWidgetCallback](#iauthwidgetcallback10) | 是   | 回调函数。用于接收来自用户认证框架的命令，身份认证控件需在回调中解析命令并执行相应操作。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息                 |
| -------- | ------------------------ |
| 401      | [Sync] Parameter error. Possible causes: <br>1.Mandatory parameters are left unspecified. <br>2.Incorrect parameter types. <br>3.Parameter verification failed. |
| 12500002 | General operation error. |

**示例：**

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

const userAuthWidgetMgrVersion = 1;
try {
  let userAuthWidgetMgr = userAuth.getUserAuthWidgetMgr(userAuthWidgetMgrVersion);
  console.info('get userAuthWidgetMgr instance successfully.');
  userAuthWidgetMgr.on('command', {
    sendCommand: (cmdData) => {
      console.info(`The cmdData is ${cmdData}`);
    }
  });
  console.info('subscribe authentication event successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to operate userAuthWidgetMgr. Code: ${err?.code}, message: ${err?.message}`);
}
```

### off('command')<sup>10+</sup>

off(type: 'command', callback?: IAuthWidgetCallback): void

取消订阅来自用户认证框架的命令事件。身份认证控件通过此接口取消对用户认证框架命令的订阅。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名   | 类型                                          | 必填 | 说明                                                         |
| -------- | --------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | 'command'                                     | 是   | 订阅事件类型。值为'command'，表明取消订阅用户认证框架向身份认证控件发送命令的事件。 |
| callback | [IAuthWidgetCallback](#iauthwidgetcallback10) | 否   | 回调函数。指定取消注册的回调函数，需与on方法注册时传入的回调一致；若不传入此参数，则取消所有已注册的回调。使用前需确保已通过[on('command')](#oncommand10)方法注册过相应回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息                 |
| -------- | ------------------------ |
| 401      | [Sync] Parameter error. Possible causes: <br>1.Mandatory parameters are left unspecified. <br>2.Incorrect parameter types. <br>3.Parameter verification failed. |
| 12500002 | General operation error. |

**示例：**

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

const userAuthWidgetMgrVersion = 1;
try {
  let userAuthWidgetMgr = userAuth.getUserAuthWidgetMgr(userAuthWidgetMgrVersion);
  console.info('get userAuthWidgetMgr instance successfully.');
  userAuthWidgetMgr.off('command', {
    sendCommand: (cmdData) => {
      console.info(`The cmdData is ${cmdData}`);
    }
  });
  console.info('cancel subscribe authentication event successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to operate userAuthWidgetMgr. Code: ${err?.code}, message: ${err?.message}`);
}
```

## userAuth.getUserAuthWidgetMgr<sup>10+</sup>

getUserAuthWidgetMgr(version: number): UserAuthWidgetMgr

获取身份认证组件管理器对象。用于获取UserAuthWidgetMgr实例，通过该实例可将自定义身份认证控件注册到系统进行统一管理。

> **说明：**
>
> 每个UserAuthWidgetMgr实例可管理一个身份认证控件，若需要管理多个控件则需获取多个实例。

**需要权限：** ohos.permission.SUPPORT_USER_AUTH

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名  | 类型   | 必填 | 说明                 |
| ------- | ------ | ---- | -------------------- |
| version | number | 是   | 身份认证组件的版本号。取值原则：目前仅支持版本1。组件版本决定了组件与框架之间的通信协议和功能支持范围。 |

**返回值：**

| 类型                                      | 说明         |
| ----------------------------------------- | ------------ |
| [UserAuthWidgetMgr](#userauthwidgetmgr10) | 身份认证组件管理器对象。可用于订阅和取消订阅来自用户认证框架的命令。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息                                |
| -------- | --------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error.                |

**示例：**

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userAuthWidgetMgrVersion = 1;
try {
  let userAuthWidgetMgr = userAuth.getUserAuthWidgetMgr(userAuthWidgetMgrVersion);
  console.info('get userAuthWidgetMgr instance successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to operate userAuthWidgetMgr. Code: ${err?.code}, message: ${err?.message}`);
}
```

## IAuthWidgetCallback<sup>10+</sup>

身份认证组件回调接口。认证组件通过该回调接口获取用户认证框架发送的命令，并根据命令内容执行相应的认证操作。

### sendCommand<sup>10+</sup>

sendCommand(cmdData: string): void

回调函数，用于接收来自用户认证框架的命令。用户认证框架通过此回调向身份认证组件发送命令，控件需解析命令内容并执行相应操作。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名  | 类型   | 必填 | 说明                               |
| ------- | ------ | ---- | ---------------------------------- |
| cmdData | string | 是   | 命令数据。JSON格式的字符串，包含用户认证框架向身份认证控件发送的具体命令内容。JSON结构根据不同的命令类型包含相应字段，常见字段包括：commandType（string，命令类型）、authType（array，认证类型列表）、result（number，认证结果码）等。控件需解析此数据并根据命令类型执行相应操作。 |

**示例：**

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

const userAuthWidgetMgrVersion = 1;
try {
  let userAuthWidgetMgr = userAuth.getUserAuthWidgetMgr(userAuthWidgetMgrVersion);
  console.info('get userAuthWidgetMgr instance successfully.');
  userAuthWidgetMgr.on('command', {
    sendCommand: (cmdData) => {
      console.info(`The cmdData is ${cmdData}`);
    }
  });
  console.info('subscribe authentication event successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to operate userAuthWidgetMgr. Code: ${err?.code}, message: ${err?.message}`);
}
```

## UserAuthType<sup>8+</sup>

表示身份认证的凭据类型枚举。当前文档仅定义系统接口特有的认证类型，完整类型定义参见[UserAuthType](js-apis-useriam-userauth.md#userauthtype8)。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称        | 值   | 说明       |
| ----------- | ---- | ---------- |
| RECOVERY_KEY | 8    | 恢复密钥。一种特殊的PIN认证类型。用户忘记PIN后，可使用此前录入的恢复密钥重置PIN。<br>**起始版本：** 26.1.0 |
| PRIVATE_PIN<sup>14+</sup>  | 16   | 隐私密码。一种特殊的PIN认证类型，一般用于解锁后的用户二次访问控制（即在设备解锁后，用户访问特定应用或内容前需再次进行身份验证）。例如用户可以选择使用隐私密码保护应用锁（应用锁是一种对应用启动进行二次验证的功能，可防止他人打开用户的应用），从而阻止知道锁屏密码的家人访问自己的某些应用。 |
| CUSTOM   | 128  | 自定义认证。用户通过预先配置的三方自定义认证凭据完成认证。主要用于使用UKey、短信、扫码等方式登录设备的场景。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。 |

**示例：**

发起用户认证，采用认证可信等级≥ATL3的隐私密码认证，获取认证结果。

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  const randData: Uint8Array = rand?.generateRandomSync(len)?.data;
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PRIVATE_PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const widgetParam: userAuth.WidgetParam = {
    title: '请输入密码',
  };

  const userAuthInstance = userAuth.getUserAuthInstance(authParam, widgetParam);
  console.info('get userAuth instance successfully.');
  // 需要调用UserAuthInstance的start()接口，启动认证后，才能通过onResult获取到认证结果。
  userAuthInstance.on('result', {
    onResult: (result) => {
      console.info(`userAuthInstance callback result = ${result.result}`);
    }
  });
  console.info('auth on successfully.');
  userAuthInstance.start();
  console.info('auth start successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to auth. Code: ${err?.code}, message: ${err?.message}`);
}
```

## AuthIntent

表示认证意图枚举。认证意图标识认证执行的业务场景，便于系统应用对应的认证策略。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称       | 值   | 说明       |
| ---------- | ---- | ---------- |
| UNLOCK     | 1    | 用于解锁设备或应用的认证。 |
| SILENT_AUTH | 2   | 静默认证，认证过程中无需用户交互。 |
| QUESTION_AUTH | 3 | 通过回答预设的安全问题完成认证。用户答对预先设置的安全问题即视为认证成功，常用于用户忘记锁屏密码时的身份认证。 |
| ABANDONED_PIN_AUTH | 4 | 使用已废弃的密码完成认证、锁屏密码修改后，旧密码即被废弃；忘记当前密码的用户可使用旧密码完成认证，认证通过后重置锁屏密码。 |
| SUDO_PIN_AUTH | 5 | 用于提权请求的认证。 |

## RemoteAuthOptions

表示远程认证的可选参数集合。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| verifierNetworkId | string | 否 | 是 | 凭据校验方的网络ID，默认为空字符串。最大长度为64字符。 |
| collectorNetworkId | string | 否 | 是 | 凭据采集方的网络ID，默认为空字符串。最大长度为64字符。 |
| collectorTokenId | number | 否 | 是 | 凭据采集方的令牌ID，默认为undefined。取值限定为整数。 |

## TokenRedemptionSchedule

表示定时认证令牌的兑换计划。整体有效期为[S, E)，其中S为validStartTime的值，E为validEndTime的值。不指定validStartTime时，计划从令牌签发时刻开始；不指定validEndTime时，计划无时间限制。不指定windowConfig时，整个[S, E)为一个可兑换窗口；指定windowConfig时，令牌仅在起点为S + n * windowConfig.repeatInterval（n为非负整数）、长度为windowConfig.windowDuration的窗口内可兑换，每个窗口在E处截断。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| validStartTime | number | 否 | 是 | 整体有效期的开始时间，epoch毫秒，long（64位）类型，同时是第一个兑换窗口的锚点。默认为undefined，表示计划从令牌签发时刻开始。 |
| validEndTime | number | 否 | 是 | 整体有效期的结束时间，epoch毫秒，long（64位）类型，不含该时间点。取值必须大于validStartTime。默认为undefined，表示计划无时间限制。 |
| windowConfig | [RedemptionWindow](#redemptionwindow) | 否 | 是 | 周期性兑换窗口的配置，默认为undefined。不指定时，整个[validStartTime, validEndTime)为一个兑换窗口。 |

## RedemptionWindow

表示定时认证令牌可兑换的周期性窗口。[TokenRedemptionSchedule](#tokenredemptionschedule)的validStartTime为第一个窗口的锚点，每个窗口在validEndTime处截断。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| repeatInterval | number | 否 | 否 | 相邻两个窗口起点之间的间隔，单位：ms。取值必须大于0，且不小于windowDuration，也不小于1小时（3600000毫秒）。 |
| windowDuration | number | 否 | 否 | 每个兑换窗口的时长，单位：ms。取值必须大于0，且不大于repeatInterval。 |

## UserAuthResult<sup>10+</sup>

用户认证结果。当前文档仅定义系统接口特有的参数，完整参数定义参见[UserAuthResult](js-apis-useriam-userauth.md#userauthresult10)。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称     | 类型                           | 只读 | 可选 | 说明       |
| -------- | ------------------------------ | ---- | ---- | ---------- |
| remainingAuthAttempts | number | 否 | 是 | 认证冻结前剩余的认证尝试次数。值为-1表示当前认证不适用剩余次数信息。取值限定为整数。<br>**起始版本：** 26.1.0|
| lockoutDuration | number | 否 | 是 | 认证的锁定时长，单位：ms。值为-1表示认证未被锁定。取值限定为整数。<br>**起始版本：** 26.1.0|
| nextPhaseLockoutDuration | number | 否 | 是 | 下一认证阶段的锁定时长，单位：ms。存在后续锁定阶段时返回该参数；未返回该参数时表示没有后续锁定阶段。取值限定为整数。<br>**起始版本：** 26.1.0|
| credentialId | Uint8Array | 否 | 是 | 当前认证中匹配成功的凭据ID。用于将认证结果与具体凭据关联。<br>**起始版本：** 26.1.0|
| userId | number | 否 | 是 | 完成认证的用户ID。未返回该参数时，表示当前用户。取值限定为整数。<br>**起始版本：** 26.1.0|
| pinValidityPeriod | number | 否 | 是 | 认证使用的锁屏密码的有效期，单位：ms。系统策略配置了锁屏密码有效期时返回该参数；未返回该参数时表示未配置锁屏密码有效期。<br>**起始版本：** 26.1.0|

## AuthTipInfo<sup>20+</sup>

用户认证中间状态。当前文档仅定义系统接口特有的参数，完整参数定义参见[AuthTipInfo](js-apis-useriam-userauth.md#authtipinfo20)。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称     | 类型                           | 只读 | 可选 | 说明       |
| -------- | ------------------------------ | ---- | ---- | ---------- |
| extraInfo | Uint8Array | 否 | 是 | 中间状态对应的扩展信息。该字段仅通过[SystemUserAuthInstance.onAcquireInfo()](#onacquireinfo)返回；对于UserAuthInstance的认证提示回调，该字段为undefined。认证执行器未提供扩展信息时，返回空的Uint8Array。<br>**起始版本：** 26.1.0|

## userAuth.queryReusableAuthResult<sup>20+</sup>

queryReusableAuthResult(authParam: AuthParam): Uint8Array

查询是否有可复用的身份认证结果。该接口用于在发起认证前查询是否存在满足复用条件的认证结果，若存在则直接返回可复用的AuthToken，无需用户再次进行认证交互。

**需要权限：** ohos.permission.ACCESS_USER_AUTH_INTERNAL

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名  | 类型   | 必填 | 说明                 |
| ------- | ------ | ---- | -------------------- |
| authParam | [AuthParam](js-apis-useriam-userauth.md#authparam10) | 是 | 用户认证相关参数。包含挑战值（challenge）、认证类型列表（authType）、认证信任等级（authTrustLevel）以及认证结果复用配置（reuseUnlockResult）。系统会根据这些参数判断是否存在满足条件的可复用认证结果。|

**返回值：**

| 类型        | 说明                                 |
| ---------- | ------------------------------------ |
| Uint8Array | 可复用的认证令牌（AuthToken）。若存在满足条件的可复用认证结果，返回AuthToken数据，最大长度为1024字节；若不存在，则抛出相应错误码。|

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息                                |
| -------- | --------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error.                |
| 12500008 | The parameter is out of range.          |
| 12500017 | Failed to reuse authentication result.       |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  const randData: Uint8Array = rand?.generateRandomSync(len)?.data;
  const reuseUnlockResult: userAuth.ReuseUnlockResult = {
    reuseMode: userAuth.ReuseMode.AUTH_TYPE_RELEVANT,
    reuseDuration: userAuth.MAX_ALLOWABLE_REUSE_DURATION,
  };
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
    reuseUnlockResult: reuseUnlockResult,
  };
  let authToken = userAuth.queryReusableAuthResult(authParam);
  console.info('query reuse auth result successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to query reuse auth result. Code: ${err?.code}, message: ${err?.message}`);
}
```

## UserAuthResultCode<sup>9+</sup>

表示返回码的枚举。当前文档仅定义系统接口特有的错误码，完整错误码定义参见[UserAuthResultCode](js-apis-useriam-userauth.md#userauthresultcode9)。

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

| 名称                    |   值   | 说明                 |
| ----------------------- | ------ | -------------------- |
| AUTH_TOKEN_CHECK_FAILED<sup>18+</sup> | 12500015      | AuthToken校验失败。verifyAuthToken和redeemScheduledAuthToken系统接口错误码，表示令牌完整性校验失败，令牌可能被篡改或损坏。|
| AUTH_TOKEN_EXPIRED<sup>18+</sup>      | 12500016      | AuthToken已过期。verifyAuthToken和redeemScheduledAuthToken系统接口错误码。对于verifyAuthToken，AuthToken的签发时间至发起验证时的时间间隔超过传入的最大有效时长（allowableDuration），或当前时间不在定时认证令牌声明的整体有效期内；对于redeemScheduledAuthToken，当前时间不在令牌声明的整体有效期内。|
| REUSE_AUTH_RESULT_FAILED<sup>20+</sup>| 12500017      | 复用认证结果失败。queryReusableAuthResult系统接口错误码，表示查询可复用的身份认证结果失败，可能原因包括：不存在满足复用条件的认证结果、认证结果已失效或凭据已变更。|
| AUTH_TOKEN_NOT_IN_WINDOW | 12500018 | 当前时间不在定时认证令牌的兑换窗口内。redeemScheduledAuthToken系统接口错误码，表示兑换操作发生在令牌声明的兑换窗口之外。<br>**起始版本：** 26.1.0|
| AUTH_TOKEN_CREDENTIAL_INVALID | 12500019 | 定时认证令牌绑定的凭据已删除或变更。verifyAuthToken和redeemScheduledAuthToken系统接口错误码，表示令牌绑定的凭据与已录入的凭据不再匹配。<br>**起始版本：** 26.1.0|
| AUTH_TOKEN_CALLER_MISMATCH | 12500020 | 兑换调用者与执行认证的调用者不一致。redeemScheduledAuthToken系统接口错误码，表示兑换操作不是由发起认证获取定时认证令牌的应用触发的。<br>**起始版本：** 26.1.0<br>**模型约束：** 此接口仅可在Stage模型下使用。|

## WidgetParamCallback

type WidgetParamCallback = (challenge: Uint8Array) => WidgetParam

获取远程认证页面参数的回调函数类型。该类型用于远程认证场景，在需要获取远程认证界面的配置参数时，系统会调用此回调函数。

**起始版本：** 26.0.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| challenge | Uint8Array | 是 | 随机挑战值，可用于防重放攻击。最大长度为32字节，可传Uint8Array([])。建议使用[加解密算法库框架](../apis-crypto-architecture-kit/js-apis-cryptoFramework.md)生成的随机数作为挑战值，以增强安全性。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [WidgetParam](js-apis-useriam-userauth.md#widgetparam10) | 用户认证界面配置参数。包含认证界面的标题、导航按钮文本等配置信息。 |

## ResultCallback

type ResultCallback = (challenge: Uint8Array, result: UserAuthResult) => void

返回远程认证结果的回调函数类型。该类型用于远程认证场景，在远程认证完成后，系统会调用此回调函数返回认证结果。

**起始版本：** 26.0.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| challenge | Uint8Array | 是 | 挑战值。用于防止重放攻击的一次性随机数，与发起认证时传入的challenge值一致。 |
| result | [UserAuthResult](js-apis-useriam-userauth.md#userauthresult10) | 是 | 用户认证结果。包含认证结果码、认证令牌等信息。 |

## IRemoteAuthCallback

远程认证回调接口。该接口用于远程认证场景，提供获取远程认证页面参数和返回认证结果的回调能力。

**起始版本：** 26.0.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| onGetRemoteAuthWidgetParam | [WidgetParamCallback](#widgetparamcallback) | 否 | 否 | 获取远程认证页面参数的回调函数。在远程设备发起认证请求时，系统会调用此回调获取认证界面配置参数。 |
| onRemoteAuthResult | [ResultCallback](#resultcallback) | 否 | 否 | 返回远程认证结果的回调函数。在远程认证完成后，系统会调用此回调将认证结果返回给发起方。 |

## userAuth.registerRemoteAuthCallback

registerRemoteAuthCallback(callback: IRemoteAuthCallback): void

注册远程认证回调。该接口用于在远程认证场景下注册回调接口，注册后系统可通过回调获取远程认证所需的页面参数，并在认证完成后接收认证结果。不允许重复注册，在不使用时应调用[unregisterRemoteAuthCallback()](#userauthunregisterremoteauthcallback)取消注册，避免回调无法释放。

**起始版本：** 26.0.0

**需要权限：** ohos.permission.ACCESS_USER_AUTH_INTERNAL

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| callback | [IRemoteAuthCallback](#iremoteauthcallback) | 是 | 远程认证回调接口。包含获取认证页面参数和返回认证结果的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { userAuth } from '@kit.UserAuthenticationKit';

let remoteAuthCallback: userAuth.IRemoteAuthCallback = {
  onGetRemoteAuthWidgetParam(challenge: Uint8Array): userAuth.WidgetParam {
    console.info('Received challenge for remote auth, length: ' + challenge.length);
    return {
      title: 'Remote Authentication',
      navigationButtonText: 'Cancel'
    } as userAuth.WidgetParam;
  },
  onRemoteAuthResult(challenge: Uint8Array, result: userAuth.UserAuthResult): void {
    console.info('remote auth result, result: ' + result.result + ', authType: ' + result.authType);
  }
};

try {
  userAuth.unregisterRemoteAuthCallback();
  userAuth.registerRemoteAuthCallback(remoteAuthCallback);
  console.info('Remote auth callback registered successfully');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to register remote auth callback. Code: ${err?.code}, message: ${err?.message}`);
}
```

## userAuth.unregisterRemoteAuthCallback

unregisterRemoteAuthCallback(): void

注销远程认证回调。该接口用于注销已注册的远程认证回调，注销后系统不再接收远程认证的页面参数请求和认证结果通知。

**起始版本：** 26.0.0

**需要权限：** ohos.permission.ACCESS_USER_AUTH_INTERNAL

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  userAuth.unregisterRemoteAuthCallback();
  console.info('Remote auth callback unregistered successfully');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to unregister remote auth callback. Code: ${err?.code}, message: ${err?.message}`);
}
```

## userAuth.getSystemUserAuthInstance

getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance

获取[SystemUserAuthInstance](#systemuserauthinstance)对象，执行系统用户身份认证。该接口面向不控制认证界面的系统服务：不涉及控件配置，认证弹窗由系统托管并采用默认样式。

> **说明：**
>
> 每个SystemUserAuthInstance只能进行一次认证，需要再次认证时，必须重新获取SystemUserAuthInstance。认证完成后（无论成功或失败），该实例将无法再次使用。

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.ACCESS_USER_AUTH_INTERNAL

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| authParam | [AuthParam](#authparam10) | 是 | 用户认证相关参数。包含挑战值、认证类型列表、认证可信等级、待签发认证令牌的选项等。authType必须且只能包含一种认证类型，不支持空列表或多种认证类型。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| [SystemUserAuthInstance](#systemuserauthinstance) | SystemUserAuthInstance对象。获取实例后，需调用[onResult()](#onresult)订阅认证结果，再调用[start()](#start)启动认证。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500005 | The authentication type is not supported. |
| 12500006 | The authentication trust level is not supported. |
| 12500008 | The parameter is out of range. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const systemAuthInstance = userAuth.getSystemUserAuthInstance(authParam);
  console.info('get system userAuth instance successfully.');
  // 需要先订阅认证结果，再调用start()启动认证。
  systemAuthInstance.onResult((result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  });
  // 启动认证。
  systemAuthInstance.start();
  console.info('auth start successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to auth. Code: ${err.code}, message: ${err.message}`);
}
```

## SystemUserAuthInstance

表示系统用户身份认证实例，供系统服务在无控件配置的情况下执行用户身份认证。认证弹窗由系统托管并采用默认样式。通过[getSystemUserAuthInstance()](#userauthgetsystemuserauthinstance)获取实例。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

### onResult

onResult(callback: AuthCallbackOnResultFunc): void

订阅用户身份认证结果。使用callback异步回调。仅最终的认证结果（成功或失败）会通过该回调返回。如需感知认证中间信息，请使用[onAcquireInfo()](#onacquireinfo)。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| callback | [AuthCallbackOnResultFunc](js-apis-useriam-userauth.md#authcallbackonresultfunc) | 是 | 用于返回用户身份认证结果的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 12500002 | General operation error. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const systemAuthInstance = userAuth.getSystemUserAuthInstance(authParam);
  // 订阅认证结果，需在start()前调用。
  systemAuthInstance.onResult((result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  });
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`onResult failed. Code: ${err.code}, message: ${err.message}`);
}
```

### offResult

offResult(callback?: AuthCallbackOnResultFunc): void

取消订阅用户身份认证结果。

> **说明：**
>
> 需要使用订阅事件时的[SystemUserAuthInstance](#systemuserauthinstance)实例调用该接口进行取消订阅。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| callback | [AuthCallbackOnResultFunc](js-apis-useriam-userauth.md#authcallbackonresultfunc) | 否 | 需要取消订阅的回调函数。不传该参数时，取消通过[onResult()](#onresult)注册的所有回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 12500002 | General operation error. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const systemAuthInstance = userAuth.getSystemUserAuthInstance(authParam);
  const resultCallback = (result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  };
  // 订阅认证结果。
  systemAuthInstance.onResult(resultCallback);
  // 取消订阅认证结果。
  systemAuthInstance.offResult(resultCallback);
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`offResult failed. Code: ${err.code}, message: ${err.message}`);
}
```

### onAcquireInfo

onAcquireInfo(callback: AuthTipCallback): void

订阅标准化的认证中间信息。使用callback异步回调。仅返回能够用[UserAuthType](js-apis-useriam-userauth.md#userauthtype8)和[UserAuthTipCode](js-apis-useriam-userauth.md#userauthtipcode20)表示的标准化信息；认证执行器特有且无法用这两个枚举表示的信息，不会通过该接口返回。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| callback | [AuthTipCallback](js-apis-useriam-userauth.md#authtipcallback20) | 是 | 用于返回标准化认证中间信息的回调函数。认证类型、提示码和扩展信息由[AuthTipInfo](js-apis-useriam-userauth.md#authtipinfo20)承载。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 12500002 | General operation error. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const systemAuthInstance = userAuth.getSystemUserAuthInstance(authParam);
  // 订阅认证中间信息，需在start()前调用。
  systemAuthInstance.onAcquireInfo((authTipInfo: userAuth.AuthTipInfo) => {
    console.info(`onAcquireInfo tipType = ${authTipInfo.tipType}, tipCode = ${authTipInfo.tipCode}`);
  });
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`onAcquireInfo failed. Code: ${err.code}, message: ${err.message}`);
}
```

### offAcquireInfo

offAcquireInfo(callback?: AuthTipCallback): void

取消订阅标准化的认证中间信息。

> **说明：**
>
> 需要使用订阅事件时的[SystemUserAuthInstance](#systemuserauthinstance)实例调用该接口进行取消订阅。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| callback | [AuthTipCallback](js-apis-useriam-userauth.md#authtipcallback20) | 否 | 需要取消订阅的回调函数。不传该参数时，取消通过[onAcquireInfo()](#onacquireinfo)注册的所有回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 12500002 | General operation error. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const systemAuthInstance = userAuth.getSystemUserAuthInstance(authParam);
  const tipCallback = (authTipInfo: userAuth.AuthTipInfo) => {
    console.info(`tipType = ${authTipInfo.tipType}, tipCode = ${authTipInfo.tipCode}`);
  };
  // 订阅认证中间信息。
  systemAuthInstance.onAcquireInfo(tipCallback);
  // 取消订阅认证中间信息。
  systemAuthInstance.offAcquireInfo(tipCallback);
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`offAcquireInfo failed. Code: ${err.code}, message: ${err.message}`);
}
```

### start

start(): void

发起系统用户身份认证。认证弹窗由系统托管并采用默认样式。

> **说明：**
>
> 每个SystemUserAuthInstance实例只能用于一次认证。需要再次认证时，必须重新获取SystemUserAuthInstance实例。

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.ACCESS_USER_AUTH_INTERNAL

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 801 | Capability not supported. |
| 12500002 | General operation error. |
| 12500003 | Authentication canceled. |
| 12500005 | The authentication type is not supported. |
| 12500006 | The authentication trust level is not supported. |
| 12500009 | Authentication is locked out. |
| 12500010 | The type of credential has not been enrolled. |
| 12500013 | Operation failed because of PIN expired. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const systemAuthInstance = userAuth.getSystemUserAuthInstance(authParam);
  // 需先通过onResult()订阅认证结果，再启动认证。
  systemAuthInstance.onResult((result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  });
  // 启动认证。
  systemAuthInstance.start();
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`start failed. Code: ${err.code}, message: ${err.message}`);
}
```

### cancel

cancel(): void

取消本次认证。

> **说明：**
>
> 需要使用正在认证的[SystemUserAuthInstance](#systemuserauthinstance)实例调用该接口。

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.ACCESS_USER_AUTH_INTERNAL

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[用户认证错误码](errorcode-useriam.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const systemAuthInstance = userAuth.getSystemUserAuthInstance(authParam);
  // 需先订阅认证结果并启动认证，认证过程中可调用cancel()取消本次认证。
  systemAuthInstance.onResult((result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  });
  systemAuthInstance.start();
  // 取消本次认证。
  systemAuthInstance.cancel();
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`cancel failed. Code: ${err.code}, message: ${err.message}`);
}
```