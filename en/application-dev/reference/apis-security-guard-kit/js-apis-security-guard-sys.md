# @ohos.security.securityGuard (Device Risk Management Platform) (System API)
<!--Kit: Security Guard Kit-->
<!--Subsystem: Security-->
<!--Owner: @sunyibo-->
<!--Designer: @shipengfei-->
<!--Tester: @songjinke-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=5d203e6e5be54434d37f589635529df1fd7b9c25 translatedAt=2026-12-09T02:31:06.432Z pushedAt=2026-12-11T01:55:35.656Z nl=1 -->

This module provides device risk management capabilities, including security event collection, reporting, querying, and subscription, obtaining security model detection results, updating policy files, and connecting block service providers to the framework for event blocking decisions. Device operational risks can be analyzed based on event data.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 12. Newly added APIs will be marked with a superscript to indicate their earliest API version.
> - The APIs provided by this module are system APIs.

## Modules to Import

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
```

## SecurityEvent

Defines the security event information, including the event ID, version, content, and timestamp.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| eventId | number | No | No | Security event ID. |
| version | string | No | No | Event version. Different versions correspond to different data formats. Maximum length: 50 bytes (excluding the terminator). |
| content | string | No | No | Event content. Maximum length when reported: 10240 bytes (excluding the terminator). |
| timestamp | string | No | Yes | Event timestamp. The format is YYYYMMDDHHMMSS (14 digits). This field is returned in the query result but not in the subscription callback. |

## SecurityEventRule

Defines the filtering rule for querying security events.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| eventId | number | No | No | ID of the security event to query. |
| beginTime | string | No | Yes | Query start time. The format is **YYYYMMDDHHMMSS** (14 digits). |
| endTime | string | No | Yes | Query end time. The format is **YYYYMMDDHHMMSS** (14 digits). If both **beginTime** and **endTime** are passed in, **beginTime** cannot be later than **endTime**. |
| param | string | No | Yes | Additional query condition. Maximum length: 2000 bytes (excluding the terminator). |

## Querier

Defines the callback object for querying security events. During the query, **onQuery()** is called back in batches, **onComplete()** is called back after all queries are complete, and **onError()** is called back on failure.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

### onQuery

onQuery: (events: Array\<SecurityEvent\>) => void

Triggered when a batch of security events is queried.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| events | Array\<[SecurityEvent](#securityevent)\> | Yes | List of security events queried in this batch. |

**Example**
For details, see the example of the [onError API](#onerror).

### onComplete

onComplete: () => void

Triggered when the query is complete. After triggering, the query session ends, and the querier object no longer needs to be retained.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Example**
For details, see the example of the [onError API](#onerror).

### onError

onError: (message: string) => void

Triggered when the query fails. After triggering, the query session ends.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| message | string | Yes | Error message, filled in by the system when the query fails. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let querier: securityGuard.Querier = {
  onQuery: (events: Array<securityGuard.SecurityEvent>) => {
    hilog.info(0x0000, 'testTag', 'onQuery size %{public}d', events.length);
  },
  onComplete: () => {
    hilog.info(0x0000, 'testTag', 'query complete');
  },
  onError: (message: string) => {
    hilog.error(0x0000, 'testTag', 'query error %{public}s', message);
  }
};
```

## CollectorRule

Defines the rule for starting or stopping a security event collector.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| eventId | number | No | No | ID of the security event to collect. The value must be an event ID defined by the device risk management platform. |
| param | string | No | Yes | Additional collection parameter. Maximum length: 2000 bytes (excluding the terminator). |

## ModelRule

Defines the rule for requesting a security model detection result.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| modelName | string | No | No | Security model name. Maximum length: 64 bytes (excluding the terminator).<br>Currently supported values are as follows:<br>**SecurityGuard_JailbreakCheck**: jailbreak/root detection model.<br>**SecurityGuard_IntegrityCheck**: device integrity detection model.<br>**SecurityGuard_SimulatorCheck**: physical device/emulator detection model.<br>**SecurityGuard_RiskFactorCheck**: security risk factor detection model.<br>**SecurityGuard_WifiCheck**: WLAN risk detection model.<br>Passing any other value throws error code 401.|
| param | string | No | Yes | Additional model parameter. Maximum length: 900 bytes (excluding the terminator). |

## ModelResult

Defines the result of security model detection.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| result | string | No | No | Model detection result. |

## SecurityEventInfo

Defines the event information specified when subscribing to or unsubscribing from a security event.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| eventId | number | No | No | Security event ID. |

## PolicyFile

Defines the policy file information, used to update the security policy.

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| name | string | No | No | Policy file name. Maximum length: 64 bytes (excluding the terminator). |
| fd | number | No | No | Policy file descriptor. |

## securityGuard.startSecurityEventCollector

startSecurityEventCollector(rule: CollectorRule): void

Starts a security event collector.

**Required permissions:** ohos.permission.QUERY_SECURITY_EVENT

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| rule | [CollectorRule](#collectorrule) | Yes | Collection rule. param is optional. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  // Start collection by event ID and continue until it is actively stopped.
  securityGuard.startSecurityEventCollector({ eventId: 1011015004 });
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.stopSecurityEventCollector

stopSecurityEventCollector(rule: CollectorRule): void

Stops a security event collector.

**Required permissions:** ohos.permission.QUERY_SECURITY_EVENT

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| rule | [CollectorRule](#collectorrule) | Yes | Collection rule. **eventId** must be the same as that used when collection was started. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  securityGuard.stopSecurityEventCollector({ eventId: 1011015004 });
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.querySecurityEvent

querySecurityEvent(rules: Array\<SecurityEventRule\>, querier: Querier): void

Queries collected security events by rule. The query result is returned through the querier asynchronous callback.

- **rules** must be an object array and cannot be null or **undefined**.
- **querier** cannot be null or **undefined**, and must implement **onQuery**, **onComplete**, and **onError**.
- If **beginTime** and **endTime** are passed in, they must be 14-digit strings in the **YYYYMMDDHHMMSS** format.

**Required permissions:** ohos.permission.QUERY_SECURITY_EVENT

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| rules | Array\<[SecurityEventRule](#securityeventrule)\> | Yes | List of query rules. |
| querier | [Querier](#querier) | Yes | Callback object that receives the query result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  let querier: securityGuard.Querier = {
    onQuery: (events: Array<securityGuard.SecurityEvent>) => {
      hilog.info(0x0000, 'testTag', 'onQuery size %{public}d', events.length);
    },
    onComplete: () => {
      hilog.info(0x0000, 'testTag', 'query complete');
    },
    onError: (message: string) => {
      hilog.error(0x0000, 'testTag', 'query error %{public}s', message);
    }
  };
  securityGuard.querySecurityEvent(
    [{ eventId: 1011015004, beginTime: '20240101000000', endTime: '20241231235959' }],
    querier
  );
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.reportSecurityEvent

reportSecurityEvent(securityEvent: SecurityEvent): void

Reports a security event to the device risk management platform. The reported content must contain **eventId**, **version**, and **content**.

**Required permissions:** ohos.permission.REPORT_SECURITY_EVENT

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| securityEvent | [SecurityEvent](#securityevent) | Yes | Security event to report. **eventId**, **version**, and **content** are mandatory. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  let event: securityGuard.SecurityEvent = {
    eventId: 1011015004,
    version: '1.0',
    content: '{"status":0}'
  };
  securityGuard.reportSecurityEvent(event);
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.on('securityEventOccur')

on(type: 'securityEventOccur', securityEventInfo: SecurityEventInfo, callback: Callback\<SecurityEvent\>): void

Subscribes to a specified security event. This API uses an asynchronous callback to return the result.

- **type** must be the string `'securityEventOccur'`.
- The number of parameters must be 3.
- Repeated subscription with the same callback is ignored and does not throw an error.
- After a successful subscription, call [off](#securityguardoffsecurityeventoccur)() at an appropriate time to unsubscribe.

**Required permissions:** ohos.permission.QUERY_SECURITY_EVENT

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| type | 'securityEventOccur' | Yes | Subscription type, fixed to **securityEventOccur**. |
| securityEventInfo | [SecurityEventInfo](#securityeventinfo) | Yes | Subscribed event information, which must contain eventId. |
| callback | Callback\<[SecurityEvent](#securityevent)\> | Yes | Callback function that returns the subscribed security event, including **eventId**, **version**, and **content**. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { Callback } from '@ohos.base';

let callback: Callback<securityGuard.SecurityEvent> = (event: securityGuard.SecurityEvent) => {
  hilog.info(0x0000, 'testTag', 'eventId %{public}d, version %{public}s, content %{public}s',
    event.eventId, event.version, event.content);
};

try {
  securityGuard.on('securityEventOccur', { eventId: 1011015004 }, callback);
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.off('securityEventOccur')

off(type: 'securityEventOccur', securityEventInfo: SecurityEventInfo, callback?: Callback\<SecurityEvent\>): void

Unsubscribes from a specified security event.

- type must be the string `'securityEventOccur'`.
- The number of parameters must be 2 or 3.
- When **callback** is passed in, only the subscription corresponding to that callback is canceled.
- When **callback** is not passed in, all subscriptions under the **eventId** in the current environment are canceled.

**Required permissions:** ohos.permission.QUERY_SECURITY_EVENT

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| type | 'securityEventOccur' | Yes | Subscription type, fixed to **securityEventOccur**. |
| securityEventInfo | [SecurityEventInfo](#securityeventinfo) | Yes | Event information to unsubscribe from, which must contain **eventId**. |
| callback | Callback\<[SecurityEvent](#securityevent)\> | No | Callback function that is the same as that used in **on**. If not passed, all subscriptions under the **eventId** are canceled. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { Callback } from '@ohos.base';

let callback: Callback<securityGuard.SecurityEvent> = (event: securityGuard.SecurityEvent) => {
  hilog.info(0x0000, 'testTag', 'eventId %{public}d', event.eventId);
};

try {
  securityGuard.on('securityEventOccur', { eventId: 1011015004 }, callback);
  // Cancel the subscription of the specified callback.
  securityGuard.off('securityEventOccur', { eventId: 1011015004 }, callback);
  // Cancel all subscriptions under the eventId.
  securityGuard.off('securityEventOccur', { eventId: 1011015004 });
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.getModelResult

getModelResult(rule: ModelRule): Promise\<ModelResult\>

Requests a security model detection result. The timeout is 15000 milliseconds. This API uses a promise to return the result.

**Required permissions:** ohos.permission.QUERY_SECURITY_MODEL_RESULT

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| rule | [ModelRule](#modelrule) | Yes | Model rule. **modelName** is mandatory and must be a supported model name; **param** is optional. |

**Return value**

| Type | Description |
| ---- | ---- |
| Promise\<[ModelResult](#modelresult)\> | Promise used to return the model detection result on success and throws a **BusinessError** on failure. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  securityGuard.getModelResult({ modelName: 'SecurityGuard_JailbreakCheck' })
    .then((modelResult: securityGuard.ModelResult) => {
      hilog.info(0x0000, 'testTag', 'result %{public}s', modelResult.result);
    })
    .catch((error: BusinessError) => {
      hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', error.code, error.message);
    });
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.updatePolicyFile

updatePolicyFile(policyFile: PolicyFile): Promise\<void\>

Updates a security policy file. This API uses a promise to return the result.

**Required permissions:** ohos.permission.MANAGE_SECURITY_GUARD_CONFIG

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| policyFile | [PolicyFile](#policyfile) | Yes | Policy file information. **name** and **fd** are mandatory, and the passed-in file descriptor and file name must be in the open state. |

**Return value**

| Type | Description |
| ---- | ---- |
| Promise\<void\> | Promise used to return the result. **resolve** is triggered on success; **reject** is triggered on failure with a **BusinessError** returned. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | check permission fail |
| 202 | non-system application uses the system API |
| 401 | invalid parameters. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { fileIo } from '@kit.CoreFileKit';

async function updatePolicy(): Promise<void> {
  let file = fileIo.openSync('/data/storage/el2/base/haps/entry/files/policy.cfg', fileIo.OpenMode.READ_ONLY);
  try {
    await securityGuard.updatePolicyFile({ name: 'policy.cfg', fd: file.fd });
    hilog.info(0x0000, 'testTag', 'update policy success');
  } catch (error) {
    let e: BusinessError = error as BusinessError;
    hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
  } finally {
    fileIo.closeSync(file);
  }
}
```


## AuthStrategy

Enumerates the block strategies.

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

| Name | Value | Description |
| ---- | ---- | ---- |
| ALLOW | 0 | Allow, the event is allowed. |
| DENY | 1 | Deny, the event is blocked. |
| TIMEOUT | 2 | Timeout. This result is recorded when the client response times out and the default policy is to allow. |

## AuthEventInfo

Defines the blocking event information.

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| eventId | number | No | No | Event type ID. |
| version | string | No | No | Event version number. |
| content | string | No | No | Event content, in JSON string format. |
| clientStatus | [AuthClientStatus](#authclientstatus)[] | No | Yes | List of client session statuses, used to mark degraded clients. A degraded client only reports notifications and does not participate in strict aggregation. |

## AuthClientStatus

Defines the client session status, marking whether a single client is degraded.

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| clientId | string | No | No | Unique client session identifier. |
| isDegraded | boolean | No | No | Whether the event is degraded. **true** indicates degradation. A degraded event only reports notifications, does not need to receive a block result, and does not participate in strict aggregation. **false** indicates no degradation, and the event normally participates in blocking decisions and strict aggregation. |

## AuthClientInfo

Defines the client session information, delivered by the framework to the block service provider through the [onClientStatusChanged](#onclientstatuschanged)() callback.

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| clientId | string | No | No | Unique client session identifier. |
| bundleName | string | No | No | Application bundle name. |
| subscribedEvents | number[] | No | No | List of event type IDs subscribed to by the client. The block service provider can filter the events of interest based on this list. |
| defaultTimeoutStrategy | [AuthStrategy](#authstrategy) | No | No | Default block policy when the client response times out. |
| defaultTimeoutMs | number | No | No | Client response timeout duration, in milliseconds. The default value is 400. |

## ClientAuthResult

Defines the block result of a single client.

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| clientId | string | No | No | Unique client session identifier. |
| authStrategy | [AuthStrategy](#authstrategy) | No | No | Block policy of the client. |

## AuthResult

Defines the block result of all clients.


**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| mergedAuthStrategy | [AuthStrategy](#authstrategy) | No | No | Block policy aggregated from all clients. |
| clientAuthResult | [ClientAuthResult](#clientauthresult)[] | No | No | List of block results of each client. |

## AuthProviderCallback

Defines the block service provider callback API, passed in when calling [createAuthProvider](#securityguardcreateauthprovider)().

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

### onClientStatusChanged

onClientStatusChanged: (clientInfos: AuthClientInfo[]) => void

Triggered when the client session status changes. It is triggered once immediately after [createAuthProvider](#securityguardcreateauthprovider)() succeeds, delivering the current list of all clients. It is triggered again when a client is subsequently created, destroyed, or its subscription changes.

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| clientInfos | [AuthClientInfo](#authclientinfo)[] | Yes | List of all client session information. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 202 | Permission verification failed. A non-system application calls a system API. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

// onClientStatusChanged is passed in as the callback of createAuthProvider. Only the internal processing logic of the callback is demonstrated here.
let callback: securityGuard.AuthProviderCallback = {
  onClientStatusChanged: (clientInfos: Array<securityGuard.AuthClientInfo>) => {
    hilog.info(0x0000, 'testTag', 'clientCount %{public}d', clientInfos.length);
    for (let info of clientInfos) {
      hilog.info(0x0000, 'testTag', 'clientId %{public}s, events %{public}d',
        info.clientId, info.subscribedEvents.length);
    }
  }
};
```

## AuthProvider

Block service provider class, created by the [createAuthProvider](#securityguardcreateauthprovider)() factory function. The block result of an event can be requested through an instance of this class.

**Since:** 26.1.0

**System capability:** SystemCapability.Security.SecurityGuard

**System API**: This is a system API.

### requestAuthResult

requestAuthResult(event: AuthEventInfo): Promise\<AuthResult\>

Requests the block result of an event. This API uses a promise to return the result.

- The maximum number of concurrent requests for a single provider is 128.
- The framework-side timeout is 400 milliseconds. After the timeout, the result is aggregated according to the default policy of each client.
- Strict aggregation: if any client blocks, the event is blocked; the event is allowed only when all clients allow it.

**Since:** 26.1.0

**Required permissions:** ohos.permission.AUTH_SERVICE_ACCESS

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| event | [AuthEventInfo](#autheventinfo) | Yes | Blocking event information. eventId, version, and content are mandatory. |

**Return value**

| Type | Description |
| ---- | ---- |
| Promise\<[AuthResult](#authresult)\> | Promise used to return the block result on success and throws a BusinessError on failure. |

**Error codes**

For details about the following error codes, see [Universal error codes](../errorcode-universal.md) and [Device risk management error codes](errorcode-securityguard-sys.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed.<br>The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 801 | Capability not supported. Possible causes:<br>1. The hardware does not support the capability.<br>2. The chip does not support the capability.<br>3. A dependent service feature is not supported. |
| 27000001 | Internal system error.<br>The possible causes are as follows:<br>1. The inter-process IPC call fails.<br>2. The system service process is faulty. |
| 27000004 | Concurrent request count has reached the upper limit. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

// provider is created by createAuthProvider. It is assumed here that it has been obtained.
let provider: securityGuard.AuthProvider;

async function requestAuthResult(): Promise<void> {
  let eventInfo: securityGuard.AuthEventInfo = {
    eventId: 1011015004,
    version: '1.0',
    content: '{"status":0}'
  };
  try {
    let result: securityGuard.AuthResult = await provider.requestAuthResult(eventInfo);
    hilog.info(0x0000, 'testTag', 'mergedStrategy %{public}d, clientCount %{public}d',
      result.mergedAuthStrategy, result.clientAuthResult.length);
  } catch (error) {
    let e: BusinessError = error as BusinessError;
    hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
  }
}
```

## securityGuard.createAuthProvider

createAuthProvider(callback: AuthProviderCallback, serviceId: string): AuthProvider

Creates a block service provider session. This API uses an asynchronous callback to return the result. Only one provider instance can be created in the same process, and a maximum of 16 instances can be created globally.

**Since:** 26.1.0

**Required permissions:** ohos.permission.AUTH_SERVICE_ACCESS

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| callback | [AuthProviderCallback](#authprovidercallback) | Yes | Block service provider callback function. When the block service client status changes, the list of all client session information is returned. |
| serviceId | string | Yes | Service identifier. |

**Return value**

| Type | Description |
| ---- | ---- |
| [AuthProvider](#authprovider) | Block service provider instance. |

**Error codes**

For details about the following error codes, see [Universal error codes](../errorcode-universal.md) and [Device risk management error codes](errorcode-securityguard-sys.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed.<br>The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 801 | Capability not supported. Possible causes:<br>1. The hardware does not support the capability.<br>2. The chip does not support the capability.<br>3. A dependent service feature is not supported. |
| 27000001 | Internal system error.<br>The possible causes are as follows:<br>1. The inter-process IPC call fails.<br>2. The system service process is faulty. |
| 27000002 | Provider count of the current process has reached the upper limit. |
| 27000003 | Global provider count has reached the upper limit. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let provider: securityGuard.AuthProvider;

try {
  provider = securityGuard.createAuthProvider(
    {
      onClientStatusChanged: (clientInfos: Array<securityGuard.AuthClientInfo>) => {
        hilog.info(0x0000, 'testTag', 'clientCount %{public}d', clientInfos.length);
        for (let info of clientInfos) {
          hilog.info(0x0000, 'testTag', 'clientId %{public}s, events %{public}d',
            info.clientId, info.subscribedEvents.length);
        }
      }
    },
    'myAuthService'
  );
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```

## securityGuard.destroyAuthProvider

destroyAuthProvider(provider: AuthProvider): void

Destroys a block service provider session.

**Since:** 26.1.0

**Required permissions:** ohos.permission.AUTH_SERVICE_ACCESS

**System capability:** SystemCapability.Security.SecurityGuard

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| provider | [AuthProvider](#authprovider) | Yes | Block service provider instance to destroy. It cannot be used after destruction. |

**Error codes**

For details about the following error codes, see [Universal error codes](../errorcode-universal.md) and [Device risk management error codes](errorcode-securityguard-sys.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed.<br>The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 801 | Capability not supported. Possible causes:<br>1. The hardware does not support the capability.<br>2. The chip does not support the capability.<br>3. A dependent service feature is not supported. |
| 27000001 | Internal system error.<br>The possible causes are as follows:<br>1. The inter-process IPC call fails.<br>2. The system service process is faulty. |

**Example**

```ts
import { securityGuard } from '@kit.SecurityGuardKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

// provider is created by createAuthProvider. It is assumed here that it has been obtained.
let provider: securityGuard.AuthProvider;

try {
  securityGuard.destroyAuthProvider(provider);
  hilog.info(0x0000, 'testTag', 'destroy provider success');
} catch (error) {
  let e: BusinessError = error as BusinessError;
  hilog.error(0x0000, 'testTag', 'errorCode %{public}d, errorMessage %{public}s', e.code, e.message);
}
```
