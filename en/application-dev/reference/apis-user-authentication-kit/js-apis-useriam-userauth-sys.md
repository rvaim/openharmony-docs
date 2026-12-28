# @ohos.userIAM.userAuth (User Authentication) (System API)

<!--Kit: User Authentication Kit-->
<!--Subsystem: UserIAM-->
<!--Owner: @WALL_EYE-->
<!--Designer: @lichangting518-->
<!--Tester: @jane_lz-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=65b091f7aee018ab9ea4968381cc886618d5bec4 translatedAt=2026-12-17T06:22:57.782Z pushedAt=2026-12-23T01:42:53.024Z nl=1 -->

The **userAuth** module is the core module for user authentication in OpenHarmony. It provides authentication capabilities in scenarios such as device unlocking, payment verification, and application login.

This topic describes only the advanced capabilities provided by this module for system application and authentication widget developers. These APIs provide system-level features such as authentication widget management, custom notification sending, authentication result reuse query, privacy password authentication, and remote authentication.

You can use them in the following scenarios:

- The system application needs to manage the lifecycle of custom authentication widgets.
- The authentication widget needs to perform bidirectional communication with the authentication framework.
- System notifications related to the authentication widget need to be sent.
- Reusable authentication results need to be queried to implement seamless authentication.
- The privacy password needs to be used for authentication.
- A specific user or credential needs to be specified for authentication.
- Remote authentication is required. When a remote device initiates authentication, the authentication page parameters need to be obtained and the authentication result needs to be returned.
- A system service that does not control the authentication UI is required to initiate identity authentication through a system authentication instance.
- A timed authentication token is required to be issued and redeemed for a real-time authentication token within the redemption schedule window.

> **NOTE**<br>
>
> - The initial APIs of this module are supported since API version 6. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only the system APIs provided by the module. For details about its public APIs, see [@ohos.userIAM.userAuth (User Authentication)](js-apis-useriam-userauth.md).

## Modules to Import

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
```

## AuthParam<sup>10+</sup>

Represents the user authentication parameters. This API is used to set parameters for user authentication. This topic defines only the parameters specific to system APIs. For details about the complete parameter definition, see [AuthParam](js-apis-useriam-userauth.md#authparam10).

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name          | Type                              | Read-Only| Optional| Description                                                        |
| -------------- | ---------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| userId<sup>18+</sup> | number | No | Yes | ID of the target user to be authenticated, used to specify the user to be authenticated. Pass this parameter when a specific user rather than the currently logged-in user needs to be authenticated. If not passed, the ID of the currently logged-in user is used by default. The value is a non-negative integer. |
| credentialIdList<sup>23+</sup> | Uint8Array[] | No | Yes | List of credential IDs, used to specify the credentials to be authenticated. Pass this parameter when only specific credentials rather than all credentials of the user need to be authenticated. If not passed or an empty array is passed, all credentials of the user are authenticated by default.<br>**Model restriction:** This API can only be used in the stage model. |
| authIntent | [AuthIntent](#authintent) | No | Yes | Authentication intent, which defaults to **undefined**.<br>**Since:** 26.1.0 |
| remoteAuthOptions | [RemoteAuthOptions](#remoteauthoptions) | No | Yes | Remote authentication options, which default to undefined. Cannot be specified together with scheduledAuthTokenOptions. This parameter is supported only by system authentication (for example, [getSystemUserAuthInstance()](#userauthgetsystemuserauthinstance)). Specifying it in [getUserAuthInstance()](js-apis-useriam-userauth.md#userauthgetuserauthinstance10) causes a parameter error.<br>**Since:** 26.1.0 |
| additionalInfo | string | No | Yes | Additional information of identity authentication, which defaults to **undefined**. The maximum length is 10000 characters.<br>**Since:** 26.1.0<br>**Model restriction:** This API can only be used in the stage model. |
| scheduledAuthTokenOptions | [TokenRedemptionSchedule](#tokenredemptionschedule)[] | No | Yes | Options for issuing timed authentication tokens, which default to undefined. If not specified, a common authentication token is issued. Cannot be specified together with **remoteAuthOptions**. This parameter is supported only by system authentication (for example, [getSystemUserAuthInstance()](#userauthgetsystemuserauthinstance)). Specifying it in [getUserAuthInstance()](js-apis-useriam-userauth.md#userauthgetuserauthinstance10) causes a parameter error.<br>**Since:** 26.1.0<br>**Model restriction:** This API can only be used in the stage model. |

## WindowModeType<sup>10+</sup>

Enumerates the display types of the user authentication screen. This enum defines the display modes that can be used on the authentication screen and is used to control the window style of the system authentication widget.

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name      | Value  | Description      |
| ---------- | ---- | ---------- |
| DIALOG_BOX | 1    | Dialog box type. The authentication screen is displayed in dialog box mode, which is applicable to most authentication scenarios and provides good user experience.|
| FULLSCREEN | 2    | Full screen. The authentication screen is displayed in full screen mode, which is applicable to scenarios that require immersive authentication experience or scenarios where a large amount of authentication information needs to be displayed.|

## WidgetParam<sup>10+</sup>

Represents the information presented on the user authentication page. This API is used to configure the display style and interaction mode of the authentication screen. This topic defines only the parameters specific to system APIs. For details about the complete parameter definition, see [WidgetParam](js-apis-useriam-userauth.md#widgetparam10).

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name                | Type                               | Read-Only| Optional| Description                                                        |
| -------------------- | ----------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| windowMode           | [WindowModeType](#windowmodetype10) | No   | Yes   | Window mode of the user authentication UI. **DIALOG_BOX** applies to most authentication scenarios (with a better user experience), and **FULLSCREEN** applies to scenarios that require an immersive authentication experience or contain a large amount of authentication information. If not passed, it defaults to **WindowModeType.DIALOG_BOX**. |
| appWindow          | [window.Window](../apis-arkui/arkts-apis-window-Window.md) | No   | Yes   | Application window object. It is used to display the identity authentication dialog box in modal application pop-up mode, and applies to scenarios where the display of the authentication dialog box needs to be controlled through the window object. If this parameter is provided, **uiContext** is ignored. If not passed, the display of the authentication UI is controlled by **uiContext**.<br>**Since:** 26.0.0<br>**Model restriction:** This API can only be used in the stage model.<br>**Atomic service API:** Since API version 26.0.0, this API supports use in atomic services. |

## NoticeType<sup>10+</sup>

Enumerates the notification types of user authentication. This enum defines the notification types supported by the system, which are used to identify the source of a notification.

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name         | Value  | Description                |
| ------------- | ---- | -------------------- |
| WIDGET_NOTICE | 1    | The notification is sent by the system authentication widget to notify the user of events related to the authentication framework.|

## userAuth.sendNotice<sup>10+</sup>

sendNotice(noticeType: NoticeType, eventData: string): void

Sends a notification from the user authentication widget. When the unified authentication widget is used for user authentication, this API is used to receive notifications from the unified authentication widget and send the notifications to the user authentication framework.

**Required permissions**: ohos.permission.SUPPORT_USER_AUTH

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name    | Type                       | Mandatory| Description      |
| ---------- | --------------------------- | ---- | ---------- |
| noticeType | [NoticeType](#noticetype10) | Yes  | Notification type. It identifies the source of a notification. Currently, **WIDGET_NOTICE (1)** is supported, indicating that the notification is from the authentication widget.|
| eventData  | string                | Yes  | Event data, in bytes. It is a string in JSON format, containing the notification details, such as the authentication type and ready event. The data length range is (0, 65536). The JSON object must contain the following fields: **widgetContextId** (context ID of the component, number type), **event** (event type, string type), **version** (version number, string type), and **payload** (event payload object, object type).|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID| Error Message                               |
| -------- | --------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | [Sync] Parameter error. Possible causes: <br>1.Mandatory parameters are left unspecified. <br>2.Incorrect parameter types. <br>3.Parameter verification failed.    |
| 12500002 | General operation error.                |

**Example**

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
  const eventData : EventData = {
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
  console.error(`sendNotice failed. Code is ${err?.code}, message is ${err?.message}`);
}
```

## UserAuthWidgetMgr<sup>10+</sup>

Defines the authentication widget manager. It is used to register the custom authentication widget with the **UserAuthWidgetMgr** for unified management and scheduling. The custom authentication widget can receive commands from the user authentication framework and perform corresponding operations.

### on('command')<sup>10+</sup>

on(type: 'command', callback: IAuthWidgetCallback): void

Subscribes to command events from the user authentication framework. The authentication widget uses this API to subscribe to commands from the user authentication framework so that it can perform corresponding authentication operations based on the commands.

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name  | Type                                         | Mandatory| Description                                                        |
| -------- | --------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | 'command'                                     | Yes  | Event type to subscribe to. The value **'command'** indicates that the event is used by the user authentication framework to send commands to the user authentication widget.|
| callback | [IAuthWidgetCallback](#iauthwidgetcallback10) | Yes  | Callback function. It is used to receive commands from the user authentication framework. The authentication widget needs to parse the commands and perform corresponding operations in the callback.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID| Error Message                |
| -------- | ------------------------ |
| 401      | [Sync] Parameter error. Possible causes: <br>1.Mandatory parameters are left unspecified. <br>2.Incorrect parameter types. <br>3.Parameter verification failed. |
| 12500002 | General operation error. |

**Example**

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
  })
  console.info('subscribe authentication event successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`userAuth widgetMgr failed. Code is ${err?.code}, message is ${err?.message}`);
}
```

### off('command')<sup>10+</sup>

off(type: 'command', callback?: IAuthWidgetCallback): void

Unsubscribes from command events from the user authentication framework. The authentication widget uses this API to unsubscribe from commands from the user authentication framework.

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name  | Type                                         | Mandatory| Description                                                        |
| -------- | --------------------------------------------- | ---- | ------------------------------------------------------------ |
| type     | 'command'                                     | Yes  | Event type to subscribe to. The value **'command'** indicates unsubscribing from the event that the user authentication framework sends commands to the identity authentication widget.|
| callback | [IAuthWidgetCallback](#iauthwidgetcallback10) | No | Callback to be unregistered, which must be consistent with the callback passed in the **on** method. If this parameter is not passed, all registered callbacks are unregistered. Before use, ensure that the corresponding callback has been registered through the [on('command')](#oncommand10) method. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID| Error Message                |
| -------- | ------------------------ |
| 401      | [Sync] Parameter error. Possible causes: <br>1.Mandatory parameters are left unspecified. <br>2.Incorrect parameter types. <br>3.Parameter verification failed. |
| 12500002 | General operation error. |

**Example**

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
  })
  console.info('cancel subscribe authentication event successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`userAuth widgetMgr failed. Code is ${err?.code}, message is ${err?.message}`);
}
```

## userAuth.getUserAuthWidgetMgr<sup>10+</sup>

getUserAuthWidgetMgr(version: number): UserAuthWidgetMgr

Obtains the authentication widget manager object. It is used to obtain the **UserAuthWidgetMgr** instance, which can be used to register custom authentication widgets with the system for unified management.

> **NOTE**<br>
>
> Each **UserAuthWidgetMgr** instance can manage one authentication widget. To manage multiple widgets, you need to obtain multiple instances.

**Required permissions**: ohos.permission.SUPPORT_USER_AUTH

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name | Type  | Mandatory| Description                |
| ------- | ------ | ---- | -------------------- |
| version | number | Yes  | Version number of the authentication widget. Currently, only version 1 is supported. The widget version determines the communication protocol and supported features between the widget and the framework.|

**Return value**

| Type                                     | Description        |
| ----------------------------------------- | ------------ |
| [UserAuthWidgetMgr](#userauthwidgetmgr10) | Authentication widget manager object. It can be used to subscribe to and unsubscribe from commands from the user authentication framework.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID| Error Message                               |
| -------- | --------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error.                |

**Example**

```ts
import { userAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

let userAuthWidgetMgrVersion = 1;
try {
  let userAuthWidgetMgr = userAuth.getUserAuthWidgetMgr(userAuthWidgetMgrVersion);
  console.info('get userAuthWidgetMgr instance successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`userAuth widgetMgr failed. Code is ${err?.code}, message is ${err?.message}`);
}
```

## IAuthWidgetCallback<sup>10+</sup>

Defines the callback of the authentication widget. The authentication widget uses this callback to obtain commands sent by the user authentication framework and perform corresponding authentication operations based on the command content.

### sendCommand<sup>10+</sup>

sendCommand(cmdData: string): void

Triggered to receive commands from the user authentication framework. The user authentication framework uses this callback to send commands to the identity authentication widget. The widget needs to parse the command content and perform corresponding operations.

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name | Type  | Mandatory| Description                              |
| ------- | ------ | ---- | ---------------------------------- |
| cmdData | string | Yes  | Command data. It is a JSON string, containing the command content sent by the user authentication framework to the authentication widget. The JSON structure contains fields based on the command type. Common fields include **commandType** (string, command type), **authType** (array, authentication type list), and **result** (number, authentication result code). The widget needs to parse the data and perform the corresponding operations based on the command type.|

**Example**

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
  })
  console.info('subscribe authentication event successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`userAuth widgetMgr failed. Code is ${err?.code}, message is ${err?.message}`);
}
```

## UserAuthType<sup>8+</sup>

Enumerates the types of credentials for identity authentication. This topic defines only the authentication types specific to system APIs. For details about the complete type definition, see [UserAuthType](js-apis-useriam-userauth.md#userauthtype8).

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name       | Value  | Description      |
| ----------- | ---- | ---------- |
| RECOVERY_KEY | 8    | Recovery key. It is a special PIN authentication type. After the user forgets the PIN, the previously enrolled recovery key can be used to reset the PIN.<br>**Since:** 26.1.0 |
| PRIVATE_PIN<sup>14+</sup>  | 16   | Private PIN. A special PIN authentication type, generally used for secondary access control after the device is unlocked (that is, the user must perform identity authentication again before accessing a specific application or content after the device is unlocked). For example, the user can choose to use the privacy password to protect the app lock (the app lock is a function that performs secondary verification on application startup and can prevent others from opening the user's applications), thereby preventing family members who know the lock screen password from accessing certain applications. |
| CUSTOM   | 128  | Custom authentication. The user completes authentication through a preconfigured third-party custom authentication credential. It is mainly used in scenarios where the user logs in to the device through UKey, SMS, QR code scanning, and the like.<br>**Since:** 26.1.0<br>**Model restriction:** This API can only be used in the stage model. |

**Example**

Initiate privacy PIN authentication with the authentication trust level greater than or equal to ATL3.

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
    title: 'Enter password',
  };

  const userAuthInstance = userAuth.getUserAuthInstance(authParam, widgetParam);
  console.info('get userAuth instance successfully.');
  // The authentication result is returned by onResult() only after the authentication is started by start() of UserAuthInstance.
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
  console.error(`auth failed. Code is ${err?.code}, message is ${err?.message}`);
}
```

## AuthIntent

Enumerates the authentication intents. An authentication intent identifies the business scenario of authentication execution, so that the system application can apply the corresponding authentication policy.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name       | Value   | Description       |
| ---------- | ---- | ---------- |
| UNLOCK     | 1    | Authentication for unlocking the device or application. |
| SILENT_AUTH | 2   | Silent authentication. No user interaction is required during authentication. |
| QUESTION_AUTH | 3 | Authentication by answering preset security questions. Authentication succeeds when the user correctly answers the preconfigured security questions, commonly used for identity verification when the lock screen password is forgotten. |
| ABANDONED_PIN_AUTH | 4 | Authentication using an abandoned PIN. The old PIN becomes abandoned after the lock screen password is changed. Users who forget the current password may authenticate with the old PIN and reset the lock screen password upon successful verification. |
| SUDO_PIN_AUTH | 5 | Authentication for privilege elevation requests. |

## RemoteAuthOptions

Defines the optional parameter set of remote authentication.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| verifierNetworkId | string | No | Yes | Network ID of the credential verifier. Defaults to an empty string. The maximum length is 64 characters. |
| collectorNetworkId | string | No | Yes | Network ID of the credential collector. Defaults to an empty string. The maximum length is 64 characters. |
| collectorTokenId | number | No | Yes | Token ID of the credential collector. Defaults to **undefined**. The value is limited to an integer. |

## TokenRedemptionSchedule

Represents the redemption plan of a timed authentication token. The overall validity period is [S, E), where **S** is the value of **validStartTime** and **E** is the value of **validEndTime**. If **validStartTime** is not specified, the plan starts from the moment the token is issued. If **validEndTime** is not specified, the plan has no time limit. If **windowConfig** is not specified, the entire [S, E) is a redeemable window. If **windowConfig** is specified, the token can be redeemed only within windows whose start point is **S + n × windowConfig.repeatInterval** (where **n** is a non-negative integer) and whose length is **windowConfig.windowDuration**. Each window is truncated at **E**.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| validStartTime | number | No | Yes | Start time of the overall validity period, in epoch milliseconds, of the long (64-bit) type. It is also the anchor of the first redemption window. It defaults to undefined, which indicates that the plan starts from the moment the token is issued. |
| validEndTime | number | No | Yes | End time of the overall validity period, in epoch milliseconds, of the long (64-bit) type. This time point is not included. Its value must be greater than **validStartTime**. It defaults to undefined, which indicates that the plan has no time limit. |
| windowConfig | [RedemptionWindow](#redemptionwindow) | No | Yes | Configuration of the periodic redemption window. It defaults to **undefined**. If it is not specified, the entire [validStartTime, validEndTime) is a redemption window. |

## RedemptionWindow

Represents a periodic window in which a timed authentication token can be redeemed. The **validStartTime** of [TokenRedemptionSchedule](#tokenredemptionschedule) is the anchor of the first window, and each window is truncated at **validEndTime**.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| repeatInterval | number | No | No | Interval between the start times of two adjacent windows, in ms. The value must be greater than 0, not less than **windowDuration**, and not less than 1 hour (3600000 ms). |
| windowDuration | number | No | No | Duration of each redemption window, in ms. The value must be greater than 0 and not greater than **repeatInterval**. |

## UserAuthResult<sup>10+</sup>

Defines the user authentication result. The current topic only defines system API-specific parameters. For the complete parameter definitions, see [UserAuthResult](js-apis-useriam-userauth.md#userauthresult10).

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name     | Type                           | Read-Only | Optional | Description       |
| -------- | ------------------------------ | ---- | ---- | ---------- |
| remainingAuthAttempts | number | No | Yes | Number of remaining authentication attempts before authentication is frozen. The value **-1** indicates that the remaining attempt information is not applicable to the current authentication. The value is limited to an integer.<br>**Since:** 26.1.0|
| lockoutDuration | number | No | Yes | Lockout duration of authentication, in ms. The value **-1** indicates that authentication is not locked. The value is limited to an integer.<br>**Since:** 26.1.0|
| nextPhaseLockoutDuration | number | No | Yes | Lockout duration of the next authentication phase, in ms. This parameter is returned when a subsequent lockout phase exists. If this parameter is not returned, no subsequent lockout phase exists. The value is limited to an integer.<br>**Since:** 26.1.0|
| credentialId | Uint8Array | No | Yes | ID of the credential that is successfully matched during the current authentication. It is used to associate the authentication result with a specific credential.<br>**Since:** 26.1.0|
| userId | number | No | Yes | ID of the user that completes authentication. If this parameter is not returned, it indicates the current user. The value is limited to an integer.<br>**Since:** 26.1.0|
| pinValidityPeriod | number | No | Yes | Validity period of the lock screen password used for authentication, in ms. This parameter is returned when the system policy configures a lock screen password validity period. If this parameter is not returned, no lock screen password validity period is configured.<br>**Since:** 26.1.0|

## AuthTipInfo<sup>20+</sup>

Defines the user authentication intermediate state. The current topic only defines system API-specific parameters. For the complete parameter definition, see [AuthTipInfo](js-apis-useriam-userauth.md#authtipinfo20).

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name     | Type                           | Read-Only | Optional | Description       |
| -------- | ------------------------------ | ---- | ---- | ---------- |
| extraInfo | Uint8Array | No | Yes | Extra information corresponding to the intermediate state. This field is returned only through [SystemUserAuthInstance.onAcquireInfo()](#onacquireinfo). For the authentication tip callback of **UserAuthInstance**, this field is **undefined**. If the authentication executor does not provide extended information, an empty **Uint8Array** is returned.<br>**Since:** 26.1.0|

## userAuth.queryReusableAuthResult<sup>20+</sup>

queryReusableAuthResult(authParam: AuthParam): Uint8Array

Queries whether there is any reusable identity authentication result. This API is used to query whether there is an authentication result that meets the reuse conditions before authentication is initiated. If such a result exists, the **AuthToken** that can be reused is returned directly, and the user does not need to perform authentication again.

**Required permissions**: ohos.permission.ACCESS_USER_AUTH_INTERNAL

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name | Type  | Mandatory| Description                |
| ------- | ------ | ---- | -------------------- |
| authParam | [AuthParam](js-apis-useriam-userauth.md#authparam10) | Yes| Represents the user authentication parameters. The parameters include the challenge value, authentication type list (**authType**), authentication trust level (**authTrustLevel**), and authentication result reuse configuration (**reuseUnlockResult**). Based on these parameters, the system determines whether there are reusable authentication results that meet the requirements.|

**Return value**

| Type       | Description                                |
| ---------- | ------------------------------------ |
| Uint8Array | Reusable authentication token (**AuthToken**). If there are reusable authentication results that meet the requirements, the **AuthToken** data is returned. The maximum length is 1024 bytes. If there are no such results, an error code is returned.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID| Error Message                               |
| -------- | --------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error.                |
| 12500008 | The parameter is out of range.          |
| 12500017 | Failed to reuse authentication result.       |

**Example**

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
  }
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
  console.error(`query reuse auth result failed. Code is ${err?.code}, message is ${err?.message}`);
}
```

## UserAuthResultCode<sup>9+</sup>

Enumerates the authentication result codes. This topic defines only the error codes specific to system APIs. For details about the complete error code definition, see [UserAuthResultCode](js-apis-useriam-userauth.md#userauthresultcode9).

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

| Name                   |   Value  | Description                |
| ----------------------- | ------ | -------------------- |
| AUTH_TOKEN_CHECK_FAILED<sup>18+</sup> | 12500015      | **AuthToken** verification failed. Error code of the **verifyAuthToken** and **redeemScheduledAuthToken** system APIs, indicating that the token integrity verification failed and the token may have been tampered with or corrupted.|
| AUTH_TOKEN_EXPIRED<sup>18+</sup>      | 12500016      | **AuthToken** has expired. Error code of the **verifyAuthToken** and **redeemScheduledAuthToken** system APIs. For **verifyAuthToken**, the interval from the time when the **AuthToken** was issued to the time when verification is initiated exceeds the maximum allowable duration (**allowableDuration**) passed in, or the current time is not within the overall validity period declared by the timed authentication token. For **redeemScheduledAuthToken**, the current time is not within the overall validity period declared by the token.|
| REUSE_AUTH_RESULT_FAILED<sup>20+</sup>| 12500017      | Failed to reuse the authentication result. It is an error code of the system API **queryReusableAuthResult**, indicating that the reusable authentication result fails to be queried. The possible causes are as follows: No authentication result that meets the reuse conditions exists, the authentication result has expired, or the credential has been changed.|
| AUTH_TOKEN_NOT_IN_WINDOW | 12500018 | The current time is not within the redemption window of the timed authentication token. Error code of the **redeemScheduledAuthToken** system API, indicating that the redemption operation occurs outside the redemption window declared by the token.<br>**Since:** 26.1.0|
| AUTH_TOKEN_CREDENTIAL_INVALID | 12500019 | The credential bound to the timed authentication token has been deleted or changed. Error code of the **verifyAuthToken** and **redeemScheduledAuthToken** system APIs, indicating that the credential bound to the token no longer matches the enrolled credential.<br>**Since:** 26.1.0|
| AUTH_TOKEN_CALLER_MISMATCH | 12500020 | The redemption caller is inconsistent with the caller that performed authentication. Error code of the **redeemScheduledAuthToken** system API, indicating that the redemption operation is not triggered by the application that initiated authentication to obtain the timed authentication token.<br>**Since:** 26.1.0<br>**Model restriction:** This API can only be used in the stage model.|

## WidgetParamCallback

type WidgetParamCallback = (challenge: Uint8Array) => WidgetParam

Triggered to obtain remote authentication page parameters. This callback type is used in remote authentication scenarios. When the system needs to obtain the configuration parameters of the remote authentication page, it calls this callback function.

**Since:** 26.0.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| challenge | Uint8Array | Yes| Random challenge value, which can be used to prevent replay attacks. It cannot exceed 32 bytes and can be passed in **Uint8Array([])** format. You are advised to use the random number generated by the [crypto framework](../apis-crypto-architecture-kit/js-apis-cryptoFramework.md) as the challenge value to enhance security.|

**Return value**

| Type| Description|
| -------- | -------- |
| [WidgetParam](js-apis-useriam-userauth.md#widgetparam10) | User authentication page configuration parameters. It includes the title and navigation button text of the authentication page.|

## ResultCallback

type ResultCallback = (challenge: Uint8Array, result: UserAuthResult) => void

Triggered to return the remote authentication result. This callback type is used in remote authentication scenarios. After remote authentication is complete, the system calls this callback function to return the authentication result.

**Since:** 26.0.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| challenge | Uint8Array | Yes| Challenge value. It is a one-time random number used to prevent replay attacks, and is the same as the challenge value passed during authentication initiation.|
| result | [UserAuthResult](js-apis-useriam-userauth.md#userauthresult10) | Yes| User authentication result. It contains information such as the authentication result code and authentication token.|

## IRemoteAuthCallback

Defines the callback of remote authentication. This API is used in remote authentication scenarios to obtain parameters of the remote authentication page and return the authentication result.

**Since:** 26.0.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction:** This API can be used only in the stage model.

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| onGetRemoteAuthWidgetParam | [WidgetParamCallback](#widgetparamcallback) | No| No| Callback triggered to obtain remote authentication page parameters. When a remote device initiates an authentication request, the system calls this callback to obtain the configuration parameters on the authentication page.|
| onRemoteAuthResult | [ResultCallback](#resultcallback) | No| No| Callback triggered to return the remote authentication result. After remote authentication is complete, the system calls this callback to return the authentication result to the initiator.|

## userAuth.registerRemoteAuthCallback

registerRemoteAuthCallback(callback: IRemoteAuthCallback): void

Registers a remote authentication callback. This API is used in remote authentication scenarios. After registration, the system can obtain the page parameters required for remote authentication through the callback and receive the authentication result after the authentication is complete. Duplicate registration is not allowed. When the callback is no longer needed, call [unregisterRemoteAuthCallback()](#userauthunregisterremoteauthcallback) to unregister it to ensure the callback can be released.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ACCESS_USER_AUTH_INTERNAL

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| callback | [IRemoteAuthCallback](#iremoteauthcallback) | Yes| Remote authentication callback API. It contains the callback function for obtaining authentication page parameters and returning the authentication result.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID| Error Message|
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |

**Example**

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
  console.error(`failed to register remote auth callback. Code is ${err?.code}, message is ${err?.message}`);
}
```

## userAuth.unregisterRemoteAuthCallback

unregisterRemoteAuthCallback(): void

Unregisters a remote authentication callback. This API is used to unregister a registered remote authentication callback. After the callback is unregistered, the system does not receive requests for page parameters or authentication result notifications for remote authentication.

**Since:** 26.0.0

**Required permissions**: ohos.permission.ACCESS_USER_AUTH_INTERNAL

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Model restriction:** This API can be used only in the stage model.

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID| Error Message|
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { userAuth } from '@kit.UserAuthenticationKit';

try {
  userAuth.unregisterRemoteAuthCallback();
  console.info('Remote auth callback unregistered successfully');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`failed to unregister remote auth callback. Code is ${err?.code}, message is ${err?.message}`);
}
```

## userAuth.getSystemUserAuthInstance

getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance

Obtains a [SystemUserAuthInstance](#systemuserauthinstance) object to perform system user identity authentication. This API is intended for system services that do not control the authentication interface: it does not involve control configuration, and the authentication dialog is managed by the system and uses the default style.

> **NOTE**
>
> Each **SystemUserAuthInstance** can be used for authentication only once. To perform authentication again, a new **SystemUserAuthInstance** must be obtained. After the authentication is complete (regardless of whether it is successful or fails), the instance cannot be used again.

**Since:** 26.1.0

**System API**: This is a system API.

**Required permissions**: ohos.permission.ACCESS_USER_AUTH_INTERNAL

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| authParam | [AuthParam](#authparam10) | Yes | User authentication related parameters, including the challenge value, authentication type list, authentication trust level, and options for the authentication token to be issued. **authType** must contain only one authentication type. Empty lists or multiple authentication types are not supported. |

**Return value**

| Type | Description |
| ---- | ---- |
| [SystemUserAuthInstance](#systemuserauthinstance) | **SystemUserAuthInstance** object. After the instance is obtained, call [onResult](#onresult) to subscribe to the authentication result, and then call [start](#start) to start authentication. |

**Error Codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |
| 12500005 | The authentication type is not supported. |
| 12500006 | The authentication trust level is not supported. |
| 12500008 | The parameter is out of range. |

**Example**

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
  // Subscribe to authentication result first, and then call start() to start authentication.
  systemAuthInstance.onResult((result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  });
  // Start authentication.
  systemAuthInstance.start();
  console.info('auth start successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to auth. Code: ${err.code}, message: ${err.message}`);
}
```

## SystemUserAuthInstance

Represents a system user identity authentication instance, which is used by system services to execute user identity authentication without widget configuration. The authentication dialog is managed by the system and uses the default style. An instance is obtained through [getSystemUserAuthInstance()](#userauthgetsystemuserauthinstance).

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

### onResult

onResult(callback: AuthCallbackOnResultFunc): void

Subscribes to the user identity authentication result. This API uses an asynchronous callback to return the result. Only the final authentication result (success or failure) is returned through this callback. To obtain the authentication intermediate information, use [onAcquireInfo](#onacquireinfo).

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| callback | [AuthCallbackOnResultFunc](js-apis-useriam-userauth.md#authcallbackonresultfunc) | Yes | Callback invoked to return the user identity authentication result. |

**Error Codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | -------- |
| 12500002 | General operation error. |

**Example**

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
  // Subscribe to authentication result. This must be called before start().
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

Unsubscribes from the user identity authentication result.

> **NOTE**
>
> The [SystemUserAuthInstance](#systemuserauthinstance) instance that subscribes to events must invoke this API to unsubscribe.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| callback | [AuthCallbackOnResultFunc](js-apis-useriam-userauth.md#authcallbackonresultfunc) | No | Callback function for unsubscription. If this parameter is not passed, all callbacks registered through [onResult](#onresult) are unsubscribed. |

**Error Codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | -------- |
| 12500002 | General operation error. |

**Example**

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
  // Subscribe to authentication result.
  systemAuthInstance.onResult(resultCallback);
  // Unsubscribe from authentication result.
  systemAuthInstance.offResult(resultCallback);
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`offResult failed. Code: ${err.code}, message: ${err.message}`);
}
```

### onAcquireInfo

onAcquireInfo(callback: AuthTipCallback): void

Subscribes to standardized authentication intermediate information. This API uses an asynchronous callback to return the result. Only standardized information that can be represented by [UserAuthType](js-apis-useriam-userauth.md#userauthtype8) and [UserAuthTipCode](js-apis-useriam-userauth.md#userauthtipcode20) is returned. Information specific to the authentication executor that cannot be represented by these two enumerations is not returned through this API.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| callback | [AuthTipCallback](js-apis-useriam-userauth.md#authtipcallback20) | Yes | Callback invoked to return the standardized authentication intermediate information. The authentication type, tip code, and extended information are carried by [AuthTipInfo](js-apis-useriam-userauth.md#authtipinfo20). |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | -------- |
| 12500002 | General operation error. |

**Example**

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
  // Subscribe to authentication intermediate information. This must be called before start().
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

Unsubscribes from standardized authentication intermediate information.

> **NOTE**
>
> The [SystemUserAuthInstance](#systemuserauthinstance) instance that needs to use the subscription event invokes this API to unsubscribe.

**Since:** 26.1.0

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| callback | [AuthTipCallback](js-apis-useriam-userauth.md#authtipcallback20) | No | Callback function for unsubscription. If this parameter is not passed, all callbacks registered through [onAcquireInfo](#onacquireinfo) are canceled. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | -------- |
| 12500002 | General operation error. |

**Example**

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
  // Subscribe to authentication intermediate information.
  systemAuthInstance.onAcquireInfo(tipCallback);
  // Unsubscribe from authentication intermediate information.
  systemAuthInstance.offAcquireInfo(tipCallback);
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`offAcquireInfo failed. Code: ${err.code}, message: ${err.message}`);
}
```

### start

start(): void

Initiates system user identity authentication. The authentication dialog is managed by the system and uses the default style.

> **NOTE**
>
> Each **SystemUserAuthInstance** can be used for only one authentication process. To perform authentication again, a new **SystemUserAuthInstance** instance must be obtained.

**Since:** 26.1.0

**System API**: This is a system API.

**Required permissions**: ohos.permission.ACCESS_USER_AUTH_INTERNAL

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**Error code**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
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

**Example**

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
  // Subscribe to authentication result through onResult() first, and then start authentication.
  systemAuthInstance.onResult((result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  });
  // Start authentication.
  systemAuthInstance.start();
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`start failed. Code: ${err.code}, message: ${err.message}`);
}
```

### cancel

cancel(): void

Cancels this authentication.

> **NOTE**
>
> The [SystemUserAuthInstance](#systemuserauthinstance) instance that is being authenticated needs to invoke this API.

**Since:** 26.1.0

**System API**: This is a system API.

**Required permissions**: ohos.permission.ACCESS_USER_AUTH_INTERNAL

**System capability**: SystemCapability.UserIAM.UserAuth.Core

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [User Authentication Error Codes](errorcode-useriam.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 12500002 | General operation error. |

**Example**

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
  // Subscribe to authentication result and start authentication first. During authentication, cancel() can be called to cancel this authentication.
  systemAuthInstance.onResult((result: userAuth.UserAuthResult) => {
    console.info(`systemAuthInstance result = ${result.result}`);
  });
  systemAuthInstance.start();
  // Cancel this authentication.
  systemAuthInstance.cancel();
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`cancel failed. Code: ${err.code}, message: ${err.message}`);
}
```